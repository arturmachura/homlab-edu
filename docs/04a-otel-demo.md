# Etap 4a: OpenTelemetry Demo, czyli prawdziwy system rozproszony

**Cel:** wdrożyć sklep z kilkunastoma zinstrumentowanymi mikroserwisami, podłączyć go do zbudowanej infrastruktury telemetrii i nauczyć się czytać instrumentację w różnych językach.

**Warunek wstępny:** etap 3 działa (Loki, Tempo i kolektor `Healthy`; datasource'y w Grafanie połączone).

**Plan etapu:**

| Krok | Co robisz | Czego się uczysz |
|---|---|---|
| 4a.1 | Poznajesz architekturę demo i chart | Jak podłączyć gotową aplikację do własnego kolektora |
| 4a.2 | Wdrażasz demo przez Git | `envOverrides`, wyłączanie podchartów |
| 4a.3 | Przechodzisz przez sklep | Generator ruchu, feature flagi |
| 4a.4 | Śledzisz zamówienie przez cały system | Trace przez HTTP, gRPC i Kafkę; mapa serwisów |
| 4a.5 | Metryki i logi aplikacji | Metryki biznesowe z OTLP, `job` z `service.name` |
| 4a.6 | Czytasz instrumentację w 6 językach | Trzy poziomy instrumentacji w praktyce |
| 4a.7 | Ćwiczenia | Dashboard jako kod, propagacja przez Kafkę |

---

## 4a.1 Architektura demo

```
 przeglądarka ──► frontend-proxy (Envoy) ──► frontend (Next.js / TypeScript)
                        │                         │ gRPC
                        │ /otlp-http/       ┌─────┼──────────┬──────────────┬────────────┐
                        ▼                   ▼     ▼          ▼              ▼            ▼
                  nasz kolektor           ad   cart     product-catalog  recommendation  currency
                                        (Java) (.NET)        (Go)          (Python)       (C++)
                                                 │                         │
                                            valkey-cart               product-catalog
                    checkout (Go) ── gRPC ──► payment (Node.js), shipping (Rust), email (Ruby), quote (PHP)
                       │
                       └── Kafka "orders" ──► accounting (.NET) ──► astronomy-db (Postgres)
                                          └─► fraud-detection (Kotlin)

 load-generator (Python/Locust) symuluje użytkowników; flagd wstrzykuje awarie (etap 5)
```

Każdy serwis wysyła trace'y, metryki i logi przez OTLP. Demo ma własny stos (kolektor, Jaeger, Prometheus, Grafana, OpenSearch), ale go **wyłączamy**: serwisy mają wysyłać do naszego kolektora, a dane trafiać do Tempo, Loki i Prometheusa.

```bash
helm search repo open-telemetry/opentelemetry-demo
helm show values open-telemetry/opentelemetry-demo --version 0.42.8 > /tmp/demo-defaults.yaml
```

W pliku domyślnym znajdź:
1. `default.env`, czyli zmienne wspólne dla wszystkich serwisów. Zobacz, że `OTEL_COLLECTOR_NAME` ma wartość `otel-collector`, a `OTEL_SERVICE_NAME` jest brany z etykiety poda.
2. `components.checkout.env`: `OTEL_EXPORTER_OTLP_ENDPOINT` = `http://$(OTEL_COLLECTOR_NAME):4318`. To składnia Kubernetes: wartość innej zmiennej z tego samego kontenera.
3. Sekcje `opentelemetry-collector`, `jaeger`, `prometheus`, `grafana`, `opensearch`: podcharty z `enabled: true`.

Przeczytaj [values/otel-demo.yaml](../values/otel-demo.yaml):

| Ustawienie | Po co |
|---|---|
| `default.envOverrides` | Podmienia jedną zmienną we wszystkich serwisach bez przepisywania całej listy. `OTEL_COLLECTOR_NAME` = nasz kolektor w namespace `otel`, więc wszystkie adresy `$(OTEL_COLLECTOR_NAME):43xx` wskazują na niego. |
| `components.frontend.envOverrides` | Przeglądarka też wysyła trace'y (serwis `frontend-web`), domyślnie na `localhost:8080`. U nas sklep jest pod `shop.homelab.local`, a Envoy przekazuje `/otlp-http/` do kolektora. |
| `components.frontend-proxy.ingress` | Wejście do sklepu przez Traefika. |
| `agent/chatbot/mcp: enabled: false` | Komponenty GenAI; skupiamy się na klasycznych mikroserwisach. |
| `opentelemetry-collector/jaeger/prometheus/grafana/opensearch: false` | Wyłączenie wbudowanego stosu. |

Zobacz efekt na jednym serwisie:

```bash
helm template otel-demo open-telemetry/opentelemetry-demo --version 0.42.8 -n otel-demo \
  -f values/otel-demo.yaml | grep -A60 'name: checkout$' | grep -A1 -E 'OTEL_COLLECTOR_NAME|OTLP_ENDPOINT'
```

**To typowy problem Platform Engineera:** gotowa aplikacja z instrumentacją, którą trzeba „przepiąć” na firmową infrastrukturę telemetrii bez zmiany kodu. Działa, bo aplikacja konfiguruje się standardowymi zmiennymi `OTEL_*`.

## 4a.2 Wdrożenie

`apps/otel-demo.yaml`: napisz sam. Wskazówki:
- repo Helm `https://open-telemetry.github.io/opentelemetry-helm-charts`, chart `opentelemetry-demo`, wersja `0.42.8`,
- `releaseName: otel-demo`, values: `values/otel-demo.yaml`,
- namespace `otel-demo` z `CreateNamespace=true`.

Commit i push. Pierwsze uruchomienie trwa kilka minut (~22 obrazy). Obserwuj:

```bash
kubectl -n otel-demo get pods -o wide -w
```

- Żaden pod nie trafia na worker-3 (taint).
- Niektóre serwisy restartują się na starcie, dopóki nie wstanie Kafka albo baza. To normalne w systemach rozproszonych, a demo ma też init containery czekające na zależności.
- Suma limitów pamięci to ok. 4,8 GiB.

```bash
kubectl top pods -n otel-demo --sort-by=memory | head
```

## 4a.3 Sklep

| Adres | Co to jest |
|---|---|
| http://shop.homelab.local | Sklep: przeglądaj produkty, dodaj do koszyka, złóż zamówienie |
| http://shop.homelab.local/loadgen/ | Locust: generator ruchu (domyślnie ok. 10 symulowanych użytkowników) |
| http://shop.homelab.local/feature/ | flagd-ui: feature flagi do wstrzykiwania awarii (etap 5) |

Złóż jedno zamówienie ręcznie i zapamiętaj godzinę. Za chwilę znajdziesz jego trace.

## 4a.4 Zamówienie przez cały system

**Mapa serwisów:** *Explore* → Tempo → *Service Graph*. Graf powstaje z metryk `traces_service_graph_*`, które Tempo liczy z trace'ów (etap 3). Kliknij węzeł `checkout`: widać, kogo wywołuje, z jaką częstotliwością i jakim odsetkiem błędów.

**Trace zamówienia**, TraceQL:

```traceql
{ resource.service.name = "checkout" && name =~ ".*PlaceOrder" }
```

Otwórz trace i prześledź:
1. `frontend-web` (przeglądarka) → `frontend-proxy` → `frontend` → `checkout`: HTTP, potem gRPC.
2. `checkout` wywołuje `cart`, `product-catalog`, `currency`, `shipping`, `payment`, `email`. Spany są równoległe albo sekwencyjne, a widać to na osi czasu.
3. `checkout` → span `orders publish` (Kafka, rodzaj **producer**).
4. `accounting` i `fraud-detection`: spany **consumer** w tym samym trace, choć między nimi jest kolejka, a nie wywołanie HTTP.

Zwróć uwagę na **atrybuty biznesowe** w spanie `PlaceOrder`: `user.id`, `demo.user_context.selected_currency`, zdarzenia (`events`) `prepared`, `charged`, `shipped`. Tego nie wygeneruje żadna autoinstrumentacja.

Inne zapytania:

```traceql
# Najwolniejsze operacje w systemie
{ duration > 1s }

# Błędy w dowolnym serwisie
{ status = error }

# Trace'y, które przeszły przez Kafkę
{ span.messaging.system = "kafka" }

# Rozkład czasu per serwis (TraceQL metrics)
{ } | quantile_over_time(duration, .95) by (resource.service.name)
```

**Drilldown → Traces** pokazuje to samo bez zapytań: wybierz *Errors* albo *Duration* i rozbij po `resource.service.name`.

## 4a.5 Metryki i logi aplikacji

**Metryki** idą przez kolektor do Prometheusa (OTLP). Prometheus zamienia atrybuty zasobu na etykiety:
- `job` = `service.namespace/service.name`, np. `opentelemetry-demo/checkout`,
- `instance` = `service.instance.id`,
- pozostałe atrybuty zasobu trafiają do osobnej metryki `target_info`.

Nazwy są tłumaczone na konwencję Prometheusa: kropki stają się podkreśleniami, a liczniki dostają `_total`, histogramy `_bucket`, jednostki sufiks (np. `_seconds`).

```promql
# Jakie serwisy wysyłają metryki
count by (job) (target_info)

# Metryki biznesowe zdefiniowane w kodzie demo
{__name__=~"demo_.*"}

# Np. transakcje w payment (licznik "demo.payment.transactions" z charge.js)
sum by (job) (rate({__name__=~"demo_payment_transactions.*"}[5m]))

# Metryki HTTP serwera z bibliotek/agentów (semantic conventions)
sum by (job) (rate({__name__=~"http_server_request_duration_seconds_count"}[5m]))
```

Wygodniej jest w **Drilldown → Metrics**: wpisz `demo` albo `http_server` i przeglądaj bez znajomości nazw.

**Logi:** *Explore* → Loki:

```logql
{service_name="checkout"}
{service_namespace="opentelemetry-demo"} | severity_text="ERROR"
```

Rozwiń linię logu checkout z `trace_id` i przejdź do trace'a (*Pokaż trace*). Korelacja z etapu 3 działa teraz na kilkunastu serwisach.

## 4a.6 Czytanie instrumentacji w różnych językach

Te same pytania co przy podinfo (etap 3, ćwiczenie 5), tylko w 6 językach. Wszystkie odnośniki prowadzą do wersji `3.1.0`, którą masz wdrożoną.

| Serwis | Język | Gdzie szukać |
|---|---|---|
| checkout | Go | [main.go](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/checkout/main.go) |
| ad | Java | [Dockerfile](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/ad/Dockerfile), [AdService.java](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/ad/src/main/java/oteldemo/AdService.java) |
| recommendation | Python | [Dockerfile](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/recommendation/Dockerfile), [recommendation_server.py](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/recommendation/recommendation_server.py) |
| payment | Node.js | [Dockerfile](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/payment/Dockerfile), [charge.js](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/payment/charge.js) |
| accounting | .NET | [Dockerfile](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/accounting/Dockerfile), [Consumer.cs](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/accounting/Consumer.cs) |
| fraud-detection | Kotlin | [Dockerfile](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/fraud-detection/Dockerfile), [main.kt](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/fraud-detection/src/main/kotlin/frauddetection/main.kt) |

Dla każdego serwisu odpowiedz:
1. **Poziom instrumentacji:** ręczna (SDK w kodzie), biblioteki instrumentacji czy zero-code (agent)? A może mieszanka?
2. **Gdzie jest init SDK?** W kodzie czy w agencie? Jeśli w agencie, jak jest dołączany: Dockerfile, `JAVA_TOOL_OPTIONS`, `NODE_OPTIONS`, wrapper w `ENTRYPOINT`?
3. **Ręczne spany i atrybuty:** jakie wywołanie API tworzy span w tym języku?
4. **Własne metryki:** czy serwis definiuje metryki biznesowe?

Na koniec wypełnij tabelę porównawczą i porównaj ją z odpowiedziami:

<details>
<summary>Odpowiedzi</summary>

| Serwis | Poziom | Init SDK | Ręczny span / atrybuty | Własne metryki |
|---|---|---|---|---|
| **checkout** (Go) | 1 + 2: ręczny init + biblioteki (`otelgrpc`, `otelhttp`) | W kodzie: `initTracerProvider()`, `initMeterProvider()`, `initLoggerProvider()` (main.go, l. 96–140), osobno dla każdego sygnału, z `Shutdown()` przy wyjściu. Zasób: `sdkresource.Default()` + detektory OS, procesu, kontenera i hosta (`initResource`). `Default()` czyta `OTEL_SERVICE_NAME` i `OTEL_RESOURCE_ATTRIBUTES`, czyli odwrotnie niż w podinfo. | `tracer.Start(ctx, "prepareOrderItemsAndShippingQuoteFromCart")`; w `PlaceOrder` `trace.SpanFromContext(ctx)` + `span.SetAttributes(...)`, `span.AddEvent("charged", ...)` | Metryki runtime Go (`runtime.Start`) |
| **ad** (Java) | 3 + 1: agent + ręczne spany przez API | **Agent:** Dockerfile pobiera `opentelemetry-javaagent.jar` i ustawia `JAVA_TOOL_OPTIONS=-javaagent:...`. W kodzie nie ma inicjalizacji SDK. | `GlobalOpenTelemetry.getTracer("ad")` (API, SDK dostarcza agent); `Span.current().setAttribute(...)`; adnotacja `@WithSpan("getAdsByCategory")`; `tracer.spanBuilder("getRandomAds").startSpan()` | `counterBuilder("demo.ad.requests")` |
| **recommendation** (Python) | 3 + 1 | **Agent:** `ENTRYPOINT ["opentelemetry-instrument", "python", ...]`; `opentelemetry-bootstrap -a install` w Dockerfile doinstalowuje instrumentacje dla użytych bibliotek. Logi skonfigurowane ręcznie w kodzie. | `tracer.start_as_current_span("get_product_list")`, `span.set_attribute("demo.recommendation.cache_hit", ...)` | `init_metrics(meter)` (metrics.py) |
| **payment** (Node.js) | 3 + 1 | **Agent:** `NODE_OPTIONS="--require .../autoinstrumentation.js"`; pliki agenta skopiowane z obrazu **autoinstrumentacji OpenTelemetry Operatora** (`autoinstrumentation-nodejs`). Tego samego mechanizmu użyjesz w etapie 4b. | `tracer.startSpan('charge')`, `span.setAttributes({...})`; odczyt **baggage** (`propagation.getBaggage`) | `meter.createCounter('demo.payment.transactions')` |
| **accounting** (.NET) | 3 + 1 | **Agent:** `ENTRYPOINT ["./instrument.sh", "dotnet", ...]` (.NET automatic instrumentation). Kod nie importuje SDK OpenTelemetry. | `ActivitySource("Accounting.Consumer").StartActivity("order-consumed")`: w .NET span to `Activity` z biblioteki standardowej. Agent zbiera je dzięki `OTEL_DOTNET_AUTO_TRACES_ADDITIONAL_SOURCES=Accounting.Consumer` w Dockerfile. | — |
| **fraud-detection** (Kotlin) | **3: czysty zero-code** | Agent Java przez `JAVA_TOOL_OPTIONS`; w kodzie **zero** API OpenTelemetry. | Brak: spany konsumenta Kafki tworzy agent | — |

**Wnioski:**
- Czysta ręczna instrumentacja (checkout) wymaga najwięcej kodu: osobny init dla trace'ów, metryk i logów, zasób, propagatory, shutdown.
- Najczęstszy wzorzec to **agent + API**: agent daje SDK, eksport i instrumentację bibliotek, a kod dodaje tylko spany i atrybuty biznesowe (ad, recommendation, payment, accounting).
- fraud-detection pokazuje, ile daje sam agent: trace z Kafki przechodzi do niego bez linijki kodu.
</details>

**Propagacja przez Kafkę** (*Kafka* nie ma „nagłówków HTTP”, więc jak trace przechodzi przez kolejkę?): w [checkout/main.go](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/checkout/main.go) znajdź funkcję `createProducerSpan`.

<details>
<summary>Odpowiedź</summary>

```go
spanContext, span := tracer.Start(ctx, fmt.Sprintf("%s publish", msg.Topic),
    trace.WithSpanKind(trace.SpanKindProducer), ...)

carrier := propagation.MapCarrier{}
otel.GetTextMapPropagator().Inject(spanContext, carrier)   // traceparent → mapa
for key, value := range carrier {                            // mapa → nagłówki wiadomości Kafka
    msg.Headers = append(msg.Headers, sarama.RecordHeader{Key: []byte(key), Value: []byte(value)})
}
```

Kontekst trace'a (`traceparent`) jest zapisywany w **nagłówkach wiadomości Kafka**, i to **ręcznie**, bo biblioteka `sarama` nie ma instrumentacji, która zrobiłaby to sama. Po drugiej stronie agenty Java (fraud-detection) i .NET (accounting) odczytują nagłówek automatycznie, bo znają klientów Kafki dla swoich języków. Stąd span consumer jest dzieckiem spana producer w tym samym trace.
</details>

## 4a.7 Ćwiczenia

### Ćwiczenie 1: Dashboard RED jako kod

Gotowych dashboardów demo nie używamy, bo opierały się na wbudowanym stosie. Zbudujesz własny.

1. W Grafanie utwórz dashboard *Astronomy Shop: RED* z trzema panelami opartymi na metrykach z Tempo:
   ```promql
   # Rate
   sum by (service) (rate(traces_spanmetrics_calls_total{span_kind="SPAN_KIND_SERVER"}[5m]))
   # Errors (%)
   100 * sum by (service) (rate(traces_spanmetrics_calls_total{span_kind="SPAN_KIND_SERVER", status_code="STATUS_CODE_ERROR"}[5m]))
     / sum by (service) (rate(traces_spanmetrics_calls_total{span_kind="SPAN_KIND_SERVER"}[5m]))
   # Duration p95
   histogram_quantile(0.95, sum by (le, service) (rate(traces_spanmetrics_latency_bucket{span_kind="SPAN_KIND_SERVER"}[5m])))
   ```
   Dodaj zmienną `service` (*Dashboard settings → Variables*, zapytanie `label_values(traces_spanmetrics_calls_total, service)`) i filtr `service=~"$service"`.
2. Wyeksportuj JSON (*Share → Export → Save to file*).
3. Zapisz go jako ConfigMap w `manifests/monitoring-extras/` z etykietą `grafana_dashboard: "1"`. Sidecar Grafany wczytuje takie ConfigMapy z całego klastra.
4. Usuń dashboard z UI, commit i push. Dashboard wraca, tym razem jako *provisioned*, czyli zarządzany z Gita.

<details>
<summary>Podpowiedź: ConfigMap</summary>

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dashboard-astronomy-shop-red
  labels:
    grafana_dashboard: "1"
data:
  astronomy-shop-red.json: |-
    { ...wklej JSON z wcięciem 4 spacji... }
```

Zamiast wklejać JSON do YAML-a, możesz użyć Kustomize (`configMapGenerator` z `files:`). Wtedy JSON leży w osobnym pliku i łatwiej go edytować.
</details>

### Ćwiczenie 2: Baggage przez cały system

Load generator ustawia **baggage** `synthetic_request=true`, czyli kontekst przekazywany razem z trace'em do wszystkich serwisów.
1. Znajdź w [charge.js](https://github.com/open-telemetry/opentelemetry-demo/blob/3.1.0/src/payment/charge.js) odczyt baggage. Co payment robi z tą informacją?
2. Znajdź w Tempo spany z `span.user_agent.synthetic.type = "test"`. Ile ruchu to syntetyczny ruch z load generatora, a ile Twoje ręczne zakupy?
3. Dlaczego rozróżnianie ruchu syntetycznego od prawdziwego jest ważne dla SLO?

### Ćwiczenie 3: Zasób a etykiety

1. W Prometheusie wykonaj `target_info{job="opentelemetry-demo/checkout"}`. Jakie atrybuty zasobu tam są (np. `host_name`, `os_type`, `process_runtime_name`)?
2. Skąd się wzięły? Porównaj z detektorami w `initResource()` w checkout.
3. Jak połączyć metrykę z `target_info`, żeby filtrować po atrybucie zasobu? (Podpowiedź: `* on (job, instance) group_left(k8s_pod_name) target_info`.)

## Rozwiązywanie problemów

| Objaw | Przyczyna i rozwiązanie |
|---|---|
| Pody w `CrashLoopBackOff` tuż po wdrożeniu | Zależności (Kafka, Postgres, valkey) jeszcze nie działają. Poczekaj 2–3 minuty; jeśli trwa dłużej, sprawdź `kubectl -n otel-demo logs <pod> --previous`. |
| Brak trace'ów w Tempo | `kubectl -n otel-demo get pod <pod> -o yaml \| grep -A1 OTEL_COLLECTOR_NAME`: powinno być `otel-collector.otel.svc.cluster.local`. Potem logi kolektora: `kubectl -n otel logs ds/otel-collector-agent`. |
| Brak `frontend-web` w trace'ach | Konsola przeglądarki (F12 → Network → `otlp-http`): adres powinien być `shop.homelab.local/otlp-http/v1/traces`. |
| Kolektor: `OOMKilled` | Ruch z demo jest dużo większy niż z podinfo. Zwiększ `resources.limits.memory` w `values/otel-collector.yaml` (np. 1Gi). |
| Prometheus: błędy `out of order sample` w logach | Kilka instancji kolektora może wysłać próbki tej samej serii. Rozwiązanie: `prometheusSpec.tsdb.outOfOrderTimeWindow: 30m`. |

## Podsumowanie

- Gotową aplikację z instrumentacją OTel podłączasz do własnej infrastruktury samymi zmiennymi środowiskowymi.
- Trace przechodzi przez HTTP, gRPC i kolejkę Kafka, o ile ktoś (biblioteka, agent albo kod) przekaże kontekst.
- W praktyce dominuje **agent + API**: zero-code dla bibliotek, ręczny kod dla logiki biznesowej.

**Następny krok:** etap 4b, czyli autoinstrumentacja aplikacji, która nie ma ani linijki OpenTelemetry.
