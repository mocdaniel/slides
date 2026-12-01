---
theme: "@netways-managed-services/slidev-theme-nws"
title: "12-Factor-Apps in 36 Minuten"
info: Der Cloud Native Knigge für Entwickler. Eine kurze Einführung in die 12-Factor-Methodik mit Beispielen in Go.
date: 2026-12-16
tags: ["Cloud Native", "Golang", "Best Practices"]
---

# 12-Factor-Apps in 36 Minuten

Der Cloud Native Knigge für Entwickler

---

# Agenda

## Wie entwickle ich meine Services als SaaS?

Oder: _Wie entwickle ich meine Services für cloud-native Umgebungen?_

Betrachtung der _12 Factors_ anhand folgender Punkte:

- **Why?** Was ist das Problem?
- **Do:** Was sollten wir tun?
- **Don't:** Was sollten wir lassen?
- **Beispiele** in Go und aus Docker und Kubernetes

---

# Die 12 Faktoren im Überblick

## Vier Themenblöcke

<FactorOverview />

---

# Woher kommt das Ganze?

## Eine Zeit vor Docker und Kubernetes...

<br />

<ul>
  <li v-click><b>2010:</b> <b>Heroku</b> wird von <b>Salesforce</b> gekauft</li>
  <li v-click><b>2011:</b> Adam Wiggins (Mitgründer von Heroku) veröffentlicht <i>The Twelve-Factor App</i></li>
  <li v-click>Destilliert aus den Erfahrungen mit sehr vielen Apps auf der Heroku-Plattform</li>
  <li v-click><b>2024:</b> Die Methodik wird als <b>Open Source</b> an die <b>CNCF</b> gespendet</li>
</ul>

<br />

<div v-click>

**Ziel:** Apps, die sich als SaaS betreiben lassen: portabel, skalierbar, automatisierbar.

</div>

---
layout: section
---

# Code & Abhängigkeiten

## Faktor 1 und 2

---
routeAlias: factor-1
---

# 1. Codebase

## Eine Codebase im VCS, viele Deployments

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- **1 App = 1 Repository**
- Dev, Staging, Prod sind Deployments **derselben** Codebase
- Gemeinsamer Code wird zur **Library** (und damit zu <Link to="factor-2">Faktor 2</Link>)

</div>
<div>

### ❌ Don't

- Ein Repo für mehrere Apps
- Ein Branch oder Fork pro Umgebung
- Prod-Code, der nirgends eingecheckt ist

</div>
</div>

<div v-click class="m-t-6">

Gut für **Microservices**: jeder Service hat sein eigenes Repo, seine eigene Pipeline, sein eigenes Release.

</div>

---

# 1. Codebase: ein Repo, viele Deployments

<DeploymentsFlow />

---
routeAlias: factor-2
---

# 2. Dependencies

## Abhängigkeiten explizit deklarieren und isolieren

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- Alle Dependencies **mit Version** deklarieren
- **Lockfile** mit Hashes einchecken
- Build in einer **isolierten** Umgebung
- Dependencies **prüfen** (Vetting)

</div>
<div>

### ❌ Don't

- Auf systemweite Pakete verlassen ("curl ist bestimmt installiert")
- `latest` oder nicht gepinnte Versionen
- Dependencies blind aktualisieren

</div>
</div>

---

# 2. Dependencies in Go

```go
// go.mod: explizit deklariert und versioniert
module github.com/acme/orders-service

go 1.26

require (
	github.com/jackc/pgx/v5 v5.7.2
	github.com/prometheus/client_golang v1.20.5
)
```

<ul>
  <li v-click><code>go.sum</code> enthält Hashes aller Module. Manipulierte Dependencies fallen beim Build auf</li>
  <li v-click><b>Vetting:</b> <code>go mod tidy</code>, <code>govulncheck ./...</code>, Renovate/Dependabot, SBOMs...</li>
  <li v-click><b>Isolation:</b> Multi-Stage-Build, am Ende nur ein statisches Binary im Image (<code>CGO_ENABLED=0</code>)</li>
</ul>

---
layout: section
---

# Konfiguration & Ressourcen

## Faktor 3 und 4

---
routeAlias: factor-3
---

# 3. Config

## Konfiguration gehört zur Deploymentumgebung

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- **Environment-Variablen** für alles, was zwischen Deployments variiert
- Alternativ: Config-**Files als Volume** gemountet (Kubernetes ConfigMap/Secret)
- Secrets nie im Image

</div>
<div>

### ❌ Don't

- Hardcodierte Hostnamen, Passwörter, oder Feature-Flags
- `config.prod.yaml` im Repo
- `if env == "prod" { ... }` im Code

</div>
</div>

<div v-click class="m-t-6">

**Test:** Könntest du das Repo **heute open-sourcen**, ohne Credentials zu leaken oder den Deploymentprozess in verschiedene Umgebungen beschreiben zu müssen?

</div>

---
layout: two-cols
---

# 3. Config in Go

::left::

```go {all|1-4|6-15}
type Config struct {
	Addr        string
	DatabaseURL string
}

func LoadConfig() (Config, error) {
	cfg := Config{
		Addr: getenv("ADDR", ":8080"),
		DatabaseURL: os.Getenv(
			"DATABASE_URL"),
	}
	if cfg.DatabaseURL == "" {
		return cfg, errors.New(
			"DATABASE_URL required")
	}
	return cfg, nil
}
```

::right::

<div v-click>

Der Wert kommt aus der Umgebung des Deployments:

```yaml
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: orders-db
        key: url
```

Fehlt er, startet die App **gar nicht erst** (Fail Fast).

</div>

---
routeAlias: factor-4
---

# 4. Backing Services

## Datenbanken, Queues, Caches als angehängte Ressourcen behandeln

<br />

<ul>
  <li v-click>Zugriff <b>immer über eine URL</b> aus der Config</li>
  <li v-click><b>Kein Unterschied</b> zwischen lokalem und Third-Party-Service: Postgres im Cluster oder RDS, Redis oder Valkey, interner SMTP oder Mailgun</li>
  <li v-click>Austauschen = <b>Config ändern</b>, kein Code-Change, kein Rebuild</li>
  <li v-click>Jede Instanz ist eine eigene Ressource: <code>PRIMARY_DB_URL</code> und <code>REPLICA_DB_URL</code></li>
</ul>

<br />

<div v-click>

```bash
# Selbes Image, andere Ressource
DATABASE_URL=postgres://orders@db.internal:5432/orders       # selbst betrieben
DATABASE_URL=postgres://orders@xyz.rds.amazonaws.com/orders  # managed
```

</div>

---
layout: section
---

# Build, Run & Prozesse

## Faktor 5 bis 8

---
routeAlias: factor-5
---

# 5. Build, Release, Run

<BuildReleaseRun />

---

# 5. Gates zwischen den Phasen

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- Jedes Release hat eine **eindeutige ID** (Tag, Digest, Commit SHA)
- **Gates** zwischen den Phasen: Tests, Scans, Signatur, Freigabe
- **Rollback** = früheres Release starten

</div>
<div>

### ❌ Don't

- Code auf dem Server patchen
- Zur Laufzeit bauen
- Dasselbe Tag (`:latest`) überschreiben

</div>
</div>

<div v-click>

```yaml
# .github/workflows/release.yaml
jobs:
  build:   { steps: [test, build-image, push-image] }
  scan:    { needs: build, steps: [trivy, cosign-sign] }
  release: { needs: scan,  environment: production }  # evtl. manuell oder in anderem Repo
```

</div>

---
routeAlias: factor-6
---

# 6. Processes

## Apps sind ein oder mehrere _stateless_ Prozesse

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- **Share-nothing:** jeder Prozess ist austauschbar
- State in **Backing Services** (DB, Redis, Object Storage)
- Im Bestfall **ein** Prozess pro Container

</div>
<div>

### ❌ Don't

- Sticky Sessions
- Uploads ins lokale Dateisystem
- In-Memory-Cache, der für Korrektheit nötig ist

</div>
</div>

<div v-click class="m-t-6">

Lokales Dateisystem und Memory sind **nur Cache**: Der Service darf nie davon ausgehen, dass er beim nächsten Request noch da ist.

</div>

---

# 6. Stateless in Go

```go {all|1-4|6-12}
// ❌ Prozess-lokaler State: bei 2 Replicas kaputt
var sessions = map[string]User{}

func login(w http.ResponseWriter, r *http.Request) { sessions[id] = user }

// ✅ State im Backing Service: jeder Prozess sieht dasselbe
func login(w http.ResponseWriter, r *http.Request) {
	err := rdb.Set(r.Context(), "session:"+id, user, 30*time.Minute).Err()
	// ...
}
```

<div v-click>

In Umgebungen wie Kubernetes können zwei aufeinanderfolgende Requests vom selben Client bei verschiedenen Replikas des Services landen.<br/>
Lokaler Cache kann zu inkonsistentem und langsamerem Verhalten führen.

</div>

---
routeAlias: factor-7
---

# 7. Port Binding

Services exportieren ihre Schnittstelle über einen Port.

<ul>
  <li v-click>Die App ist <b>selbstständig</b> und bringt ihren Server mit (kein Tomcat/Apache, in den sie deployt wird)</li>
  <li v-click>Port kommt aus der <b>Config</b> (<Link to="factor-3">Faktor 3</Link>)</li>
  <li v-click>Jede App kann der <b>Backing Service</b> einer anderen sein (<Link to="factor-4">Faktor 4</Link>)</li>
  <li v-click>Hier laufen auch die <b>Health-Endpoints</b> (<code>/livez</code>, <code>/readyz</code>), siehe <Link to="health-checks">Bonus</Link> nach <Link to="factor-9">Faktor 9</Link></li>
</ul>

<div v-click>

```go
func main() {
	cfg, _ := LoadConfig()
	mux := http.NewServeMux()
	mux.HandleFunc("GET /livez", func(http.ResponseWriter, *http.Request) {})
	log.Fatal(http.ListenAndServe(cfg.Addr, mux))
}
```

</div>

---
routeAlias: factor-8
---

# 8. Concurrency

## Skaliert wird über das Prozess-Modell

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- **Horizontal** skalieren: mehr Prozesse
- Verschiedene Workloads = verschiedene **Prozesstypen** (`web`, `worker`, `cron`)
- Prozess-Management der **Plattform** überlassen

</div>
<div>

### ❌ Don't

- Auf immer größere Maschinen setzen
- Selbst daemonisieren oder PID-Files schreiben
- Web und Worker in einem Prozess

</div>
</div>

<div v-click class="m-t-6">

Threads/Goroutines **innerhalb** eines Prozesses sind okay. Aber darüber hinaus wird mit **mehr Prozessen** skaliert.

</div>

---

# 8. Concurrency in Kubernetes

<div class="grid grid-cols-2 gap-8">
<div>

```yaml
# Prozesstyp: web
kind: Deployment
metadata:
  name: orders-web
  labels:
    app: orders-web
spec:
  replicas: 3
```

</div>
<div>

```yaml
# Prozesstyp: worker
kind: Deployment
metadata:
  name: orders-worker
  labels:
    app: orders-worker
spec:
  replicas: 10
```

</div>
</div>

<div v-click class="m-t-6">

Jeder Prozesstyp skaliert **unabhängig**:

```bash
kubectl scale deployment/orders-worker --replicas=20
```

Oder automatisch per `HorizontalPodAutoscaler`, KEDA, etc.

</div>

---
layout: section
---

# Betrieb

## Faktor 9 bis 12

---
routeAlias: factor-9
---

# 9. Disposability

## Schneller Start, sauberes Beenden

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- **Schneller Start** (Sekunden statt Minuten)
- **Graceful Shutdown** bei `SIGTERM`
- Jobs **idempotent** und wiederholbar
- Robust gegen **plötzliches Sterben**

</div>
<div>

### ❌ Don't

- Warm-up-Zeiten von Minuten
- Abbrechen laufender Requests
- Zustand, der nur beim sauberen Shutdown gesichert wird

</div>
</div>

<div v-click class="m-t-6">

Kubernetes beendet Pods ständig: Rollouts, Node-Drain, Autoscaling, Spot-Instanzen.

</div>

---

# 9. Graceful Shutdown in Go

```go {all|1-2|4-8|10-14}
ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
defer stop()

srv := &http.Server{Addr: cfg.Addr, Handler: mux}
go func() {
	if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
		log.Fatal(err)
	}
}()

<-ctx.Done() // SIGTERM von Kubernetes
shutdownCtx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
defer cancel()
_ = srv.Shutdown(shutdownCtx) // laufende Requests zu Ende bringen
```

<div v-click>

`terminationGracePeriodSeconds` in Kubernetes muss **größer** sein als dein Shutdown-Timeout.

</div>

---
routeAlias: health-checks
---

# 9b. Bonus: Health Checks

Kein offizieller Faktor, aber das Bindeglied zwischen Faktoren <Link to="factor-7">7</Link> und <Link to="factor-9">9</Link>: Die Plattform muss wissen, **wann** sie einem Prozess vertrauen und wann sie ihn ersetzen darf.

<div class="text-sm">

| Probe | Frage | Bei Fehlschlag |
|:--|:--|:--|
| **Startup** | Ist die App fertig gestartet? | Neustart, falls der Start zu lange dauert |
| **Liveness** | Lebt der Prozess, oder hängt er? | Container wird **neu gestartet** |
| **Readiness** | Kann er gerade Traffic bedienen? | Pod bekommt **keinen Traffic** mehr, bleibt aber am Leben |

</div>

<ul>
  <li v-click><b>Liveness</b> prüft nur den Prozess, <b>nicht</b> die DB. Sonst startet ein DB-Ausfall alle Pods neu</li>
  <li v-click><b>Readiness</b> prüft, was für Requests nötig ist (Backing Services erreichbar, Cache warm)</li>
</ul>

---

# 9b. Health Checks in Go und Kubernetes

```go {all|1-4|6-14}
// Liveness: der Prozess antwortet, mehr nicht
mux.HandleFunc("GET /livez", func(w http.ResponseWriter, _ *http.Request) {
	w.WriteHeader(http.StatusOK)
})

// Readiness: sind die Backing Services (Faktor 4) erreichbar?
mux.HandleFunc("GET /readyz", func(w http.ResponseWriter, r *http.Request) {
	if err := db.PingContext(r.Context()); err != nil || shuttingDown.Load() {
		http.Error(w, "not ready", http.StatusServiceUnavailable)
		return
	}
	w.WriteHeader(http.StatusOK)
})
```

<div v-click>

```yaml
livenessProbe:  { httpGet: { path: /livez,  port: 8080 }, periodSeconds: 10, failureThreshold: 3 }
readinessProbe: { httpGet: { path: /readyz, port: 8080 }, periodSeconds: 5 }
startupProbe:   { httpGet: { path: /livez,  port: 8080 }, periodSeconds: 2, failureThreshold: 30 }
```

</div>

<div v-click>

Beim Shutdown (<Link to="factor-9">Faktor 9</Link>) zuerst `shuttingDown.Store(true)`: `/readyz` wird rot, der Traffic bleibt aus, dann erst `srv.Shutdown(...)`.

</div>

---
routeAlias: factor-10
---

# 10. Dev/Prod Parity

Entwicklung, Staging und Produktion so ähnlich wie möglich.

<div class="text-sm">

|  | Traditionell | 12-Factor |
|:--|:--|:--|
| **Zeit** zwischen Deploys | Wochen | Stunden oder Minuten |
| **Personen**: wer schreibt, wer deployt | Dev vs. Ops | dieselben Teams |
| **Tools**: Backing Services | SQLite lokal, Postgres in Prod | **Postgres überall** |

</div>

<br/>

<div v-click>

```yaml
# compose.yaml: dieselben Services wie in Produktion
services: { db: { image: "postgres:17" }, cache: { image: "valkey/valkey:8" } }
```

</div>

<br/>

<div v-click>

❌ Don't: "Works on my machine." Adapter für verschiedene Datenbanken sind ein Warnsignal.

</div>

---
routeAlias: factor-11
---

# 11. Logs

## Logs sind ein Strom von Events

<div class="grid grid-cols-2 gap-8 m-t-6">
<div>

### ✅ Do

- Auf **stdout/stderr** schreiben, unbuffered
- **Strukturiert** (JSON)
- Um Routing und Speicherung kümmert sich die **Plattform**

</div>
<div>

### ❌ Don't

- Logfiles schreiben und rotieren
- Eigene Log-Shipper im App-Code
- Mehrzeilige Freitext-Logs

</div>
</div>

<div v-click>

```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("order created", "order_id", id, "amount_cents", 4299)
// {"time":"2026-12-01T10:15:00Z","level":"INFO","msg":"order created","order_id":"o-4711","amount_cents":4299}
```

</div>

<div v-click class="m-t-4">

Der Rest ist Plattform: Container Runtime → Collector (Alloy, Fluent Bit, OTel) → Loki, Elasticsearch & Co.

</div>

---
routeAlias: factor-12
---

# 12. Admin Processes

## Verwaltungsaufgaben sind One-off-Prozesse

<br />

<ul>
  <li v-click>Datenbank-Migrationen, Skripte, einmalige Reparaturen</li>
  <li v-click>Laufen mit <b>derselben Codebase, Config und Release</b> wie die App (Faktor <Link to="factor-1">1</Link>, <Link to="factor-3">3</Link>, <Link to="factor-5">5</Link>)</li>
  <li v-click>Entweder als <b>separater Job</b> oder in der Umgebung des laufenden Services</li>
  <li v-click><b>❌ Don't:</b> Skripte, die auf dem Laptop mit Prod-Credentials laufen</li>
</ul>

<br />

<div v-click>

```go
switch os.Args[1] {
case "serve":
	serve(cfg)
case "migrate":
	migrate(cfg) // dasselbe Binary, dieselbe Config
}
```

</div>

---

# 12. Admin Processes in Kubernetes

```yaml {all|1-6|7-17}
apiVersion: batch/v1
kind: Job
metadata: 
  name: orders-migrate-v1-3-7
  labels:
    app: orders-migrate-v1-3-7
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: orders-service:v1.3.7      # dasselbe Image wie die App
          args: ["migrate"]
          envFrom:
            - secretRef:
                name: orders-db
```

<div v-click>

Alternativ: `kubectl exec` bzw. `kubectl debug` in der Umgebung des laufenden Services.

</div>

---

# Alle 12 auf einen Blick

<div class="grid grid-cols-2 gap-x-8 text-sm m-t-4">
<div>

1. **Codebase:** ein Repo, viele Deployments
2. **Dependencies:** explizit und isoliert
3. **Config:** in der Umgebung
4. **Backing Services:** angehängte Ressourcen
5. **Build, Release, Run:** strikt getrennt
6. **Processes:** stateless

</div>
<div>

7. **Port Binding:** Schnittstelle über Ports
8. **Concurrency:** Skalierung über Prozesse
9. **Disposability:** schnell starten, sauber stoppen
10. **Dev/Prod Parity:** so ähnlich wie möglich
11. **Logs:** Event Stream auf stdout
12. **Admin Processes:** One-off-Prozesse

<div class="m-t-4">

➕ **Bonus:** Health Checks (Liveness, Readiness, Startup) als Bindeglied zwischen Faktor <Link to="factor-7">7</Link> und <Link to="factor-9">9</Link>

</div>

</div>
</div>

---
layout: center
---

# Fragen?

📖 [12factor.net](https://12factor.net/)
