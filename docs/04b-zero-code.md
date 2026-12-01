# Etap 4b: Instrumentacja zero-code przez OpenTelemetry Operator

**Cel:** zinstrumentować aplikację, która **nie ma ani linijki OpenTelemetry**, bez zmiany jej kodu i obrazu, a potem porównać efekt z instrumentacją ręczną (podinfo, checkout).

**Aplikacja:** [Spring PetClinic](https://github.com/spring-projects/spring-petclinic), klasyczna aplikacja Spring Boot (Java) z bazą H2 w pamięci. Obraz `springcommunity/spring-petclinic:3.5.6` nie zawiera agenta OpenTelemetry.

**Warunek wstępny:** etap 3 (kolektor) działa. Etap 4a nie jest wymagany.

## Jak to działa

```
 Git: Deployment z adnotacją                  OpenTelemetry Operator
 instrumentation.opentelemetry.io/            (mutujący webhook)
   inject-java: "true"                               │
        │                                            │ 2. "zmień tego poda":
        ▼ 1. tworzenie poda                          │   + init container kopiuje agenta Java do wolumenu
   API serwer Kubernetes ──────────────────────────►│   + JAVA_TOOL_OPTIONS=-javaagent:/otel-auto-instrumentation-java/javaagent.jar
        │                                            │   + OTEL_SERVICE_NAME, OTEL_EXPORTER_OTLP_ENDPOINT,
        │ ◄──────────────────────────────────────────┘     OTEL_RESOURCE_ATTRIBUTES (k8s.*), sampler, propagatory
        ▼                                                   (wszystko z obiektu Instrumentation)
   pod z agentem ──OTLP──► nasz kolektor ──► Tempo / Loki / Prometheus
```

Elementy:

| Element | Rola |
|---|---|
| **OpenTelemetry Operator** | Kontroler z webhookiem, który modyfikuje pody przy tworzeniu (*mutating admission webhook*). Umie też zarządzać kolektorami (`OpenTelemetryCollector`), ale tego nie używamy: kolektor mamy z Helma. |
| **`Instrumentation`** (CRD) | Konfiguracja agenta w namespace: dokąd wysyłać, sampling, propagatory, zmienne per język. Odpowiednik `OTEL_*`, ale definiowany raz, centralnie. |
| **Adnotacja `inject-<język>`** | Zgoda aplikacji: „wstrzyknij mi agenta”. Obsługiwane: `java`, `nodejs`, `python`, `dotnet`, `go` (eBPF), `apache-httpd`, `nginx`. |
| **cert-manager** | API serwer łączy się z webhookiem tylko po HTTPS, więc webhook potrzebuje certyfikatu. cert-manager go wystawia, odnawia i wpisuje CA do konfiguracji webhooka. |

Ten sam mechanizm (obraz `autoinstrumentation-nodejs` Operatora) wykorzystuje serwis payment w demo, tylko „zapieczony” w Dockerfile zamiast wstrzykiwany.

**Plan etapu:**

| Krok | Co robisz | Czego się uczysz |
|---|---|---|
| 4b.1 | Instalujesz cert-manager | Certyfikaty dla webhooków, CRD jako zależność |
| 4b.2 | Instalujesz OpenTelemetry Operator | Mutujące webhooki |
| 4b.3 | Wdrażasz PetClinic bez instrumentacji | Punkt wyjścia: brak telemetrii |
| 4b.4 | Instrumentujesz przez `Instrumentation` + adnotację | Zero-code, sync waves |
| 4b.5 | Oglądasz efekt | Co agent widzi sam |
| 4b.6 | Ćwiczenia | Porównanie poziomów, sampling, instrumentacja jako usługa platformy |

---

## 4b.1 cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm search repo jetstack/cert-manager
```

Przeczytaj [values/cert-manager.yaml](../values/cert-manager.yaml): `crds.enabled` instaluje CRD razem z chartem, a `crds.keep` chroni je przed usunięciem razem z aplikacją, bo usunięcie CRD usuwa **wszystkie** certyfikaty w klastrze.

`apps/cert-manager.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cert-manager
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  sources:
    - repoURL: https://charts.jetstack.io
      chart: cert-manager
      targetRevision: v1.21.3
      helm:
        releaseName: cert-manager
        valueFiles:
          - $values/values/cert-manager.yaml
    - repoURL: https://github.com/arturmachura/homlab-edu.git
      targetRevision: main
      ref: values
  destination:
    server: https://kubernetes.default.svc
    namespace: cert-manager
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

Commit i push, potem:

```bash
kubectl -n cert-manager get pods            # cert-manager, cainjector, webhook
kubectl get crd | grep cert-manager.io      # 6 CRD: Certificate, Issuer, ClusterIssuer...
```

Rola `cainjector`: wpisuje certyfikat CA do konfiguracji webhooków, które mają adnotację `cert-manager.io/inject-ca-from`. Za chwilę zobaczysz to przy Operatorze.

## 4b.2 OpenTelemetry Operator

Przeczytaj [values/otel-operator.yaml](../values/otel-operator.yaml). Najważniejsza decyzja: certyfikat webhooka.

> Domyślnie chart generuje certyfikat funkcją Helma `genCA` przy **każdym renderowaniu**. `helm install` renderuje raz, więc to działa. Argo CD renderuje chart przy każdym porównaniu, więc certyfikat byłby co chwilę inny: wieczny `OutOfSync`, a po syncu możliwa niezgodność certyfikatu i CA. To częsta pułapka „Helm + GitOps”: wszystko, co losowe lub zależne od stanu klastra (`randAlphaNum`, `genCA`, `lookup`), sprawia problemy w Argo CD. Dlatego certyfikat wystawia cert-manager.

`apps/otel-operator.yaml`: napisz sam:
- repo `https://open-telemetry.github.io/opentelemetry-helm-charts`, chart `opentelemetry-operator`, wersja `0.129.3`,
- `releaseName: otel-operator`, values `values/otel-operator.yaml`,
- namespace `opentelemetry-operator-system`, `CreateNamespace=true`, `ServerSideApply=true` (duże CRD).

Commit i push, potem:

```bash
kubectl -n opentelemetry-operator-system get pods
kubectl get crd | grep opentelemetry.io     # Instrumentation, OpenTelemetryCollector, ...
kubectl -n opentelemetry-operator-system get certificate,issuer
kubectl get mutatingwebhookconfiguration -o name | grep opentelemetry
kubectl get mutatingwebhookconfiguration otel-operator-opentelemetry-operator-mutation \
  -o jsonpath='{.metadata.annotations}{"\n"}{.webhooks[*].name}{"\n"}'
```

Znajdź webhook `mpod.kb.io`: to on zmienia pody. Sprawdź, że `caBundle` jest wypełniony; zrobił to cainjector.

## 4b.3 PetClinic bez instrumentacji

Manifesty są gotowe w [manifests/petclinic/](../manifests/petclinic/). Zwróć uwagę na `startupProbe`: Spring Boot startuje kilkadziesiąt sekund.

1. Dopisz `petclinic.homelab.local` do pliku hosts (ten sam adres 192.168.1.192).
2. `apps/petclinic.yaml`: napisz sam, wzorując się na `apps/podinfo.yaml` (ścieżka `manifests/petclinic`, namespace `petclinic`).
3. Commit i push, potem otwórz http://petclinic.homelab.local i poklikaj: *Find owners*, *Veterinarians*, dodaj właściciela.

Sprawdź telemetrię:
- Tempo: `{ resource.service.name =~ ".*petclinic.*" }`: **nic**.
- Loki: `{k8s_namespace_name="petclinic"}`: są logi, ale tylko z pliku (`filelog`), bez `trace_id`.
- Prometheus: brak metryk aplikacji.

To typowy stan „przed”: działa, ale nic o sobie nie mówi.

## 4b.4 Instrumentacja: dwa pliki, zero kodu

**a) Konfiguracja agenta:** utwórz `manifests/petclinic/instrumentation.yaml`:

```yaml
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: java
  annotations:
    # Instrumentation musi istnieć, ZANIM powstanie pod z adnotacją.
    # Inaczej webhook nie znajdzie konfiguracji i pod wystartuje bez agenta.
    argocd.argoproj.io/sync-wave: "-1"
spec:
  exporter:
    # Agent Java domyślnie wysyła OTLP przez HTTP (port 4318).
    endpoint: http://otel-collector.otel.svc.cluster.local:4318
  propagators:
    - tracecontext
    - baggage
  sampler:
    type: parentbased_traceidratio
    argument: "1"            # 100% trace'ów; ćwiczenie 3 to zmieni
```

**b) Zgoda aplikacji:** w [manifests/petclinic/deployment.yaml](../manifests/petclinic/deployment.yaml) dodaj adnotację do **szablonu poda** (`spec.template.metadata`), nie do Deploymentu:

```yaml
  template:
    metadata:
      labels:
        app: petclinic
      annotations:
        instrumentation.opentelemetry.io/inject-java: "true"
```

Commit i push. Zmiana szablonu poda wymusza nowy pod, a webhook go zmodyfikuje.

**Co się zmieniło w podzie:**

```bash
POD=$(kubectl -n petclinic get pod -l app=petclinic -o name | head -1)
kubectl -n petclinic get $POD -o jsonpath='{.spec.initContainers[*].name}{"\n"}'
# opentelemetry-auto-instrumentation-java
kubectl -n petclinic get $POD -o jsonpath='{range .spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}' | grep -E 'OTEL|JAVA_TOOL'
```

Zobaczysz m.in.:
- `JAVA_TOOL_OPTIONS=-javaagent:/otel-auto-instrumentation-java/javaagent.jar`: JVM ładuje agenta przy starcie,
- `OTEL_SERVICE_NAME=petclinic`, wyprowadzony z nazwy Deploymentu,
- `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_TRACES_SAMPLER`, `OTEL_PROPAGATORS` z `Instrumentation`,
- `OTEL_RESOURCE_ATTRIBUTES` z `k8s.pod.name`, `k8s.namespace.name` i innymi.

**Pytanie GitOps:** porównaj `kubectl -n petclinic get deploy petclinic -o yaml` z podem. Deployment w klastrze zgadza się z Gitem (Argo: `Synced`), ale pod wygląda inaczej. Czy to łamie zasadę „Git jest źródłem prawdy”? Zastanów się, zanim przeczytasz komentarz.

<details>
<summary>Komentarz</summary>

Argo CD zarządza Deploymentem, a pody tworzy kontroler ReplicaSet i modyfikuje webhook. To deklaratywne: w Gicie jest **intencja** (adnotacja + `Instrumentation`), a mechanizm, który ją realizuje, też jest w Gicie (Operator w `apps/`). Cena: to, co faktycznie działa, widać dopiero w podzie, a nie w manifeście. Przy diagnozie zawsze patrz na `kubectl get pod -o yaml`, nie tylko na repo. Ten sam wzorzec stosują service mesh (Istio wstrzykuje sidecar) i Vault Agent.
</details>

## 4b.5 Co agent widzi sam

Wygeneruj ruch, w tym błąd (`/oups` to celowy wyjątek w PetClinic):

```bash
for i in $(seq 1 50); do
  curl -s -o /dev/null http://petclinic.homelab.local/
  curl -s -o /dev/null "http://petclinic.homelab.local/owners?lastName="
  curl -s -o /dev/null http://petclinic.homelab.local/owners/1
  curl -s -o /dev/null http://petclinic.homelab.local/vets.html
  curl -s -o /dev/null http://petclinic.homelab.local/oups
done
```

**Trace'y** (Tempo, `{ resource.service.name = "petclinic" }`). Otwórz trace dla `/owners/1`:
- span HTTP serwera (`GET /owners/{ownerId}`) z atrybutem `http.route`: z instrumentacji Tomcat i Spring Web MVC,
- spany **SQL** (`SELECT ...`) z treścią zapytania (`db.statement` albo `db.query.text`, zależnie od wersji konwencji): z instrumentacji JDBC.

W szczegółach spana, w sekcji *Scope* (biblioteka instrumentacji), zobaczysz nazwę modułu agenta, który go utworzył (np. `io.opentelemetry.tomcat-10.0`, `io.opentelemetry.jdbc`).

Spanów kontrolerów (`OwnerController.showOwner`) i renderowania widoków domyślnie **nie ma**. Agent 2.x wyłącza je, żeby ograniczyć szum. Możesz je włączyć zmienną `OTEL_INSTRUMENTATION_COMMON_EXPERIMENTAL_CONTROLLER_TELEMETRY_ENABLED=true` (i `..._VIEW_TELEMETRY_ENABLED=true`) w `spec.java.env`, w ten sam sposób jak w ćwiczeniu 2.

**Błąd:** `{ resource.service.name = "petclinic" && status = error }`: span `/oups` z **zdarzeniem `exception`** i pełnym stack trace'em.

**Logi:** `{service_name="petclinic"}` w Loki. Agent przechwytuje logi Logbacka i wysyła je przez OTLP z `trace_id`. Korelacja log ↔ trace działa bez zmian w kodzie. Logi z pliku nadal przychodzą, więc znów są dwie kopie (patrz etap 3, ćwiczenie 1).

**Metryki** (Prometheus albo *Drilldown → Metrics*):

```promql
# Metryki JVM, których nikt nie zdefiniował w kodzie
{job=~".*petclinic", __name__=~"jvm_.*"}
jvm_memory_used_bytes{job=~".*petclinic"}

# Metryki HTTP serwera (semantic conventions)
histogram_quantile(0.95, sum by (le, http_route) (rate(http_server_request_duration_seconds_bucket{job=~".*petclinic"}[5m])))
```

## 4b.6 Ćwiczenia

### Ćwiczenie 1: Trzy poziomy instrumentacji

Uzupełnij tabelę na podstawie tego, co widzisz w Tempo:

| | podinfo (etap 3) | checkout (etap 4a) | PetClinic (4b) |
|---|---|---|---|
| Kto napisał instrumentację | | | |
| Zmiana kodu / obrazu | | | |
| Spany HTTP / gRPC | | | |
| Spany SQL | | | |
| Nazwy i atrybuty biznesowe | | | |
| Metryki runtime (JVM/Go) | | | |
| Logi z `trace_id` | | | |
| Kontrola nad tym, co i jak jest mierzone | | | |

<details>
<summary>Odpowiedzi</summary>

| | podinfo | checkout | PetClinic |
|---|---|---|---|
| Kto napisał | autor aplikacji | autor aplikacji | nikt: agent |
| Zmiana kodu / obrazu | tak / tak | tak / tak | nie / nie (adnotacja w Deploymencie) |
| Spany HTTP / gRPC | tak (biblioteki `otelmux`, `otelhttp`) | tak (`otelgrpc`, `otelhttp`) | tak (agent) |
| Spany SQL | n/d | n/d | **tak, automatycznie** |
| Nazwy i atrybuty biznesowe | kilka (`delayHandler`) | **dużo** (`user.id`, zdarzenia `charged`, `shipped`) | **brak**: tylko techniczne (trasa HTTP, treść SQL) |
| Metryki runtime | nie | tak (`runtime.Start`) | **tak, automatycznie** (JVM) |
| Logi z `trace_id` | tak (most `otelzap`) | tak (`otelslog`) | **tak, automatycznie** (Logback) |
| Kontrola | pełna | pełna | konfiguracją agenta (`OTEL_*`), bez wpływu na treść |

**Wniosek:** zero-code daje szerokie pokrycie techniczne natychmiast i bez udziału zespołu, ale nie zna domeny. Najlepszy wynik daje połączenie: agent jako baza dostarczana przez platformę plus kilka ręcznych spanów i atrybutów biznesowych od zespołu (jak w serwisie `ad`).
</details>

### Ćwiczenie 2: Wyłączanie modułów agenta

Agent Java ma ponad 100 modułów instrumentacji. Każdy można wyłączyć zmienną.

1. Dodaj do `Instrumentation` (sekcja `spec.java.env`):
   ```yaml
     java:
       env:
         - name: OTEL_INSTRUMENTATION_JDBC_ENABLED
           value: "false"
   ```
2. Commit i push. Czy spany SQL zniknęły? Nie znikną od razu. Dlaczego?
3. Wymuś nowy pod **przez Git**: dodaj w szablonie poda adnotację np. `homelab/config-version: "2"`.
4. Sprawdź ponownie i przywróć JDBC.

<details>
<summary>Odpowiedź na pytanie 2</summary>

Webhook działa **tylko przy tworzeniu poda**. Zmiana `Instrumentation` nie dotyka działających podów, więc nowa konfiguracja zadziała dopiero w nowym podzie. To istotne operacyjnie: zmiana centralnej konfiguracji agenta wymaga restartu aplikacji.
</details>

### Ćwiczenie 3: Sampling

1. Zmień `sampler.argument` na `"0.25"` i wymuś nowy pod jak w ćwiczeniu 2.
2. Wygeneruj 100 żądań do `/vets.html` i policz trace'y w Tempo: `{ resource.service.name = "petclinic" && span.http.route = "/vets.html" }`.
3. Czy liczba wywołań w metrykach `http_server_request_duration_seconds_count` też spadła do 25%? Dlaczego nie?
4. Co oznacza `parentbased_` w nazwie samplera, gdy PetClinic byłby wywoływany przez inny, już próbkowany serwis?

<details>
<summary>Odpowiedzi</summary>

3. Metryki są liczone ze **wszystkich** żądań, a sampling dotyczy tylko trace'ów. Dlatego do liczenia ruchu i błędów używa się metryk, a nie zliczania trace'ów. Uwaga: `traces_spanmetrics_*` z Tempo **są** liczone z próbkowanych trace'ów, więc przy samplingu zaniżają ruch.
4. `parentbased` = „jeśli rodzic zdecydował, rób to samo”. Decyzję podejmuje pierwszy serwis w łańcuchu (nagłówek `traceparent` niesie flagę `sampled`), dzięki czemu trace nie jest „dziurawy”. Współczynnik działa tylko dla trace'ów, które zaczynają się w PetClinic.
</details>

Przywróć `argument: "1"`.

### Ćwiczenie 4: Instrumentacja jako usługa platformy

Zespół zapomniał dodać adnotację, a nowy serwis znów nic nie mówi. Platforma może włączyć instrumentację dla **całego namespace**: Operator respektuje adnotację `instrumentation.opentelemetry.io/inject-java` także na obiekcie Namespace.

1. Namespace `petclinic` tworzy Argo CD (`CreateNamespace=true`). Ustaw mu adnotację przez `spec.syncPolicy.managedNamespaceMetadata` w `apps/petclinic.yaml`. Sprawdź tę opcję w dokumentacji Argo CD.
2. Usuń adnotację z szablonu poda w Deploymencie. Commit i push.
3. Czy nowy pod nadal ma agenta?

<details>
<summary>Rozwiązanie</summary>

```yaml
  syncPolicy:
    managedNamespaceMetadata:
      annotations:
        instrumentation.opentelemetry.io/inject-java: "true"
    syncOptions:
      - CreateNamespace=true
```

Tak, ma: adnotacja namespace'u działa dla wszystkich podów w nim. Platforma może więc powiedzieć: „w namespace'ach aplikacji Java agent jest domyślnie”, a zespół może się z tego wypisać adnotacją `"false"` na podzie. To wzorzec „bezpieczne domyślne + opt-out”.
</details>

## Rozwiązywanie problemów

| Objaw | Przyczyna i rozwiązanie |
|---|---|
| Pod bez init containera `opentelemetry-auto-instrumentation-java` | (1) Adnotacja na Deploymencie zamiast na szablonie poda; (2) pod powstał przed `Instrumentation` (brak `sync-wave: "-1"`); (3) Operator lub webhook nie działa: `kubectl -n opentelemetry-operator-system logs deploy/otel-operator-opentelemetry-operator`. |
| Operator: `CreateContainerConfigError` / brak sekretu certyfikatu | cert-manager nie wystawił certyfikatu: `kubectl -n opentelemetry-operator-system describe certificate`. Czy cert-manager działał przed Operatorem? |
| Sync Operatora: `no matches for kind "Certificate"` | Najpierw cert-manager (krok 4b.1), potem Operator. Argo CD nie czeka na zdrowie innych aplikacji z `root`. |
| W Argo CD pojawiają się pody `...-cert-manager`, `...-metrics-test`, `...-webhook-test` | To testy Helma (`helm.sh/hook: test`), których chart nie pozwala wyłączyć. Nie są potrzebne do działania. |
| PetClinic restartuje się przy starcie z agentem | Agent wydłuża start JVM. `startupProbe` daje 3 minuty; sprawdź `kubectl -n petclinic describe pod`. Przy `OOMKilled` zwiększ limit pamięci (agent też zużywa RAM). |
| Brak trace'ów mimo agenta | `kubectl -n petclinic logs deploy/petclinic \| grep -i otel`: błędy eksportu? Porównaj `OTEL_EXPORTER_OTLP_ENDPOINT` (port **4318** dla HTTP). |

## Podsumowanie

- Zero-code = agent dołączony z zewnątrz. W Kubernetesie robi to Operator przez mutujący webhook, sterowany adnotacją i obiektem `Instrumentation`.
- Daje natychmiast trace'y HTTP, SQL i frameworków, metryki runtime i logi skorelowane z trace'ami, ale nie zna logiki biznesowej.
- Dla Platform Engineera to narzędzie do oferowania obserwowalności „jako usługi”: konfiguracja centralnie, włączanie per namespace, zespoły dokładają tylko to, czego agent nie wie.

**Następny etap:** awarie aplikacyjne z feature flagami w demo i ich diagnoza na zbudowanym stosie.
