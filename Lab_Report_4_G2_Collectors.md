# Lab Report 4

**Team-Mitglieder:** Dominik Rauscher, Lukas Böhm-Gundacker, Patrick Seper

## Ziel

Beer Tracker per GitOps mit Flux auf minikube ausliefern: zwei Stages, ein k6-Gate als Helm-Test, ein Canary in prod, ein fehlerhafter Canary, den das Gate stoppt, und der Weg zurück per `git revert` ([`docs/lab-4-student-guide.md`](docs/lab-4-student-guide.md)).

Danach die eigentliche Übung ([`docs/lab-4-slow-features.md`](docs/lab-4-slow-features.md)): das langsame Feature unseres Service, `FEATURE_LIVE_TREND` im `statistics-service`, über denselben Weg ausliefern und prüfen, ob unser Gate es bemerkt.

## Aufbau

Jede Änderung an einer Stage ist ein Commit in `deploy/stages/<stage>/helmrelease.yaml`. Flux holt ihn innerhalb einer Minute und führt ein Helm-Upgrade aus. Ist das Gate an, läuft danach ein kurzer k6-Test gegen unsere SLOs aus `load/slo.json` (Profil `gate`: 2 Visits/s für 1 min, Abbruch beim ersten verletzten Threshold):

```mermaid
flowchart LR
    commit["Commit + Push"] --> flux["Flux"]
    flux --> upgrade["Helm-Upgrade"]
    upgrade --> gate1{"k6-Gate"}
    upgrade -.->|Gate aus| ready
    gate1 -->|grün| ready["READY True"]
    gate1 -->|rot| retry["Rollback,<br/>2. Versuch"]
    retry --> gate2{"k6-Gate"}
    gate2 -->|grün| ready
    gate2 -->|rot| stalled["Rollback,<br/>Stalled bis zum<br/>nächsten Commit"]
```

- **staging:** Gate immer an, kein Ingress.
- **prod:** Ingress, Gate standardmäßig aus. Ein Canary ist ein zweites Deployment desselben Service mit eigener Version und eigenen Umgebungsvariablen.

```mermaid
flowchart LR
    users["User"] --> svc["Service<br/>statistics-service"]
    svc --> stable["Pod stable"]
    svc --> canary["Pod canary"]
    gate["k6-Gate"] --> csvc["Service<br/>statistics-service-canary"]
    csvc --> canary
```

Der normale Service verteilt die Requests auf beide Pods. Läuft ein Canary, testet das Gate dagegen nur den Canary, über dessen eigenen Service.

## Durchgeführte Schritte

1. Variante gewählt: `free -g` zeigt 19 GB → **Variante A** (minikube mit 6 GiB, beide Stages):
   ```bash
   devcontainer-minikube-start --memory=6144
   minikube addons enable ingress
   ```
2. Stages und Flux eingerichtet. Das Script baut die fünf Images in minikube, legt pro Stage Namespace, Secret und PostgreSQL an, installiert Flux und verbindet es mit unserem Fork:
   ```bash
   ./scripts/setup-gitops.sh --build-minikube-images latest
   kubectl get helmreleases -A        # beide Zeilen READY True
   ```
3. Neue Versionen des `statistics-service` gebaut: `v2` (unverändert), `v3` (für den fehlerhaften Canary) und `v4` (mit dem Code des neuen Features):
   ```bash
   ./scripts/build-images.sh v2 statistics-service     # ebenso v3 und v4
   ```
4. Jede weitere Änderung als Commit ausgeliefert (siehe [Ergebnisse](#ergebnisse)) und zugesehen:
   ```bash
   git commit -am "<Änderung>" && git push
   kubectl get helmreleases -A -w
   kubectl logs -n <namespace> beer-tracker-k6-gate     # Ergebnis des Gates
   ```
   Unsere SLOs aus Lab 3 waren bereits in `load/slo.json`, wir haben sie nicht geändert.
5. Auswirkung auf die User gemessen (#8): k6-Job auf prod mit den Einstellungen aus `load/k8s/run.env` (Profil `smoke`, 1 VU, 2 min), dazu Anzahl und Dauer der Trend-Requests pro Pod aus den Spring-Metriken:
   ```bash
   kubectl apply -f load/k8s/job.yaml -n beer-tracker-prod
   kubectl logs -f job/k6-load -n beer-tracker-prod
   kubectl delete job k6-load -n beer-tracker-prod
   kubectl exec -n beer-tracker-prod <statistics-pod> -- wget -qO- \
     "http://localhost:8084/actuator/metrics/http.server.requests?tag=uri:/statistics/me/trend"
   ```

## Ergebnisse

Alle Änderungen betreffen den `statistics-service`. ⚡ = Gate abgebrochen, obwohl die Änderung in Ordnung war (siehe [Ursache der fehlgeschlagenen Gates](#ursache-der-fehlgeschlagenen-gates)).

| #   | Commit    | Stage   | Änderung                                                            | Ablauf in Flux / Helm                                                         | Ergebnis                                |
| --- | --------- | ------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------- |
| 1   | `0dbafb3` | staging | `image.tag: v2`                                                     | Upgrade → Gate grün                                                           | ✅ `v2` in staging                      |
| 2   | `9926d50` | prod    | Canary `v2`                                                         | 1. Versuch nach 10 min abgebrochen → Rollback → 2. Versuch erfolgreich        | ✅ 1 Pod `latest`, 1 Canary `v2`        |
| 3   | `7b3833c` | prod    | Gate an, Canary `v3` mit `BEER_TRACKING_INTERNAL_URL` auf Port 9999 | Gate rot → Rollback → Gate rot → Rollback → `Stalled`                         | ✅ gestoppt, prod läuft mit Canary `v2` |
| 4   | `93a1bf8` | prod    | `git revert` von #3                                                 | Upgrade ohne Gate                                                             | ✅ nach ~1 min `READY True`             |
| 5   | `89a933d` | staging | `image.tag: v4`, Flag aus                                           | Gate rot ⚡ → Rollback → Gate grün                                            | ✅ neuer Code, für User unverändert     |
| 6   | `7eadde9` | staging | `env.FEATURE_LIVE_TREND: "true"`                                    | Gate rot (`statistics_trend` zu langsam) → Rollback → Gate rot ⚡ → `Stalled` | ✅ Gate erkennt das Feature             |
| 7   | `571377c` | prod    | Gate an, Canary `v4` mit Flag in `canary.env`                       | Gate rot ⚡ → Rollback → Gate rot (`statistics_trend` zu langsam) → `Stalled` | ✅ Feature erreicht keine User          |
| 8   | `23a534c` | prod    | Gate aus, damit der Canary `v4` mit Flag läuft                      | Upgrade ohne Gate, dann k6-Messung                                            | ✅ Messung, siehe unten                 |
| 9   | `4dbdb37` | beide   | Entscheidung: `v4` mit Flag aus, Canary beendet, Gate an            | Gate grün in beiden Stages                                                    | ✅ beide Stages `READY True`            |

### Übung: Hat unser Gate das langsame Feature bemerkt?

Mit `FEATURE_LIVE_TREND` liest `GET /statistics/me/trend?days=30` den Trend nicht mehr aus dem Cache. Stattdessen ruft der `statistics-service` für jeden der 30 Tage einzeln den `beer-tracking-service` auf. Der Trend ist dadurch immer aktuell, aber langsamer. Betroffen ist der k6-Step `statistics_trend` mit unserem SLO p95 < 300 ms und p99 < 1 s.

#### **Ergebnis:**

| Gate-Lauf             | Flag | `statistics_trend` p50 | p95          | p99        | SLO                              |
| --------------------- | ---- | ---------------------- | ------------ | ---------- | -------------------------------- |
| staging (#5)          | aus  | 6,9 ms                 | 26,9 ms      | 70,4 ms    | ✅                               |
| staging (#6)          | an   | 69,6 ms                | **318,7 ms** | 551,4 ms   | ❌ p95, Abbruch nach 38 s        |
| prod, nur Canary (#7) | an   | 326,8 ms               | **1,04 s**   | **1,10 s** | ❌ p95 und p99, Abbruch nach 2 s |
| prod (#9)             | aus  | 3,8 ms                 | 6,7 ms       | 10,5 ms    | ✅                               |

Mit dem Platzhalter-SLO des Kurses (p95 < 1000 ms) wäre das Feature in staging durchgegangen, unser strengeres SLO aus Lab 2 hat es bei #6 und #7 gestoppt. Bei geringer Last reicht aber auch unser SLO nicht (siehe nächster Abschnitt). Damit das Gate das Feature immer stoppt, müsste der Threshold für `statistics_trend` deutlich enger sein (Schritt 4 der Übung, dort z. B. p95 < 30 ms).

### Übung: Was merken die User?

Bei #7 hat das Gate den Canary gestoppt. Um trotzdem zu sehen, was User mit dem Canary merken, haben wir das Gate in prod für #8 ausgeschaltet. Dann lief der Canary (`v4` mit Flag) neben dem stable-Pod (`latest`), und wir haben mit dem k6-Job über den normalen Service gemessen. Zum Vergleich lief derselbe Job nach #9 ohne Canary. Die Aufteilung auf die Pods und deren Antwortzeiten stammen aus den Spring-Metriken.

| Lauf                                                | Trend-Requests stable / canary | Server-Zeit stable / canary | k6 p50     | p95         | p99     |
| --------------------------------------------------- | ------------------------------ | --------------------------- | ---------- | ----------- | ------- |
| A: ohne Canary (nach #9)                            | 119 / –                        | 1,9 ms / –                  | 2,1 ms     | 3,4 ms      | 5,2 ms  |
| B: Canary mit Flag                                  | 100 / 17                       | 3,5 ms / 28,3 ms            | **4,0 ms** | **30,0 ms** | 36,4 ms |
| C: wie B, jeder Request über eine eigene Verbindung | 54 / 63                        | 2,7 ms / 22,2 ms            | 19,8 ms    | 27,1 ms     | 30,3 ms |

Alle Läufe: rund 700 Requests, 0 Fehler, alle Thresholds grün. Server-Zeit = Mittelwert pro Pod.

- **Der Canary ist 8- bis 10-mal langsamer** (22–28 ms statt ~3 ms), bleibt aber weit unter unserem SLO.
- **Der Median versteckt den langsamen Canary, das p95 zeigt ihn** (Lauf B). 15 % der Trend-Requests gingen an den Canary: p50 bleibt mit 4,0 ms fast auf der Baseline, p95 ist mit 30 ms rund neunmal so hoch. Das passt zur Referenzmessung des Leitfadens (p50 8 ms, p95 39 ms). Landet mehr als die Hälfte beim Canary (Lauf C), zeigt ihn auch der Median.
- **Wie viel beim Canary landet, hängt vom Client ab.** k6 hält pro VU eine Verbindung offen, und Kubernetes wählt den Pod pro Verbindung. Mit einem VU ist die Aufteilung deshalb Zufall (B: 15 % Canary). Ohne Connection-Reuse (C, `K6_NO_CONNECTION_REUSE=true` in einer lokalen Kopie des Jobs) ist sie etwa halbe-halbe. Echte User kommen über ingress-nginx, das jeden Request einzeln auf die Pods verteilt.
- **Bei geringer Last bleibt das Feature unter unserem SLO.** Während der Messung war die Maschine kaum ausgelastet (Load < 1). Ein weiterer Gate-Lauf in staging mit eingeschaltetem Flag war dabei grün: `statistics_trend` p95 45,9 ms statt 318,7 ms bei #6. Während #2 bis #7 war die Maschine dagegen zeitweise stark ausgelastet (bei #2 gemessen: Load 35 auf 15 CPUs). Das ist die wahrscheinlichste Erklärung für die hohen Werte bei #6 und #7. Ob unser Gate das Feature stoppt, hängt also von der Last ab.

## Ursache der fehlgeschlagenen Gates

Bei 3 von 8 Gate-Läufen der Übung (⚡ in der Tabelle oben) brach das Gate ab, obwohl die Änderung in Ordnung war: Ein einzelner `/statistics/me`-Request lief gleich zu Beginn in das Timeout von 10 s (1 von 7 Requests, also 14,3 % statt < 0,5 %). Das passierte auch mit ausgeschaltetem Flag. Der zweite Versuch war meist grün.

Der Grund wurde schließlich in einem Docker Bug gefunden. Dabei verwendete Docker nur E-Cores der Intel CPU und limitierte auch die Anzahl stark. Das konnte schließlich mit einem Docker Update behoben werden, weshalb die Messungen anschließend erfolgreich durchgeführt werden konnten.

## Weitere Probleme und Maßnahmen

| Problem                                                                                                                     | Erklärung                                                                                                                                   | Maßnahme                                                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `setup-gitops.sh` bricht ab mit `invalid reference format (…k6:2.3.0\r)`, `git status` zeigt fast alle Dateien als geändert | Das Repository wurde unter Windows mit `core.autocrlf=true` ausgecheckt (CRLF). Die Scripts im Container lesen das `\r` als Teil der Werte. | `git config core.autocrlf input`, dann `git rm -r --cached -q . && git reset --hard`.                                                                          |
| minikube startet nach einem Neustart nicht: `current system boot ID differs from cached boot ID` (mehrmals)                 | Veralteter Zustand des Podman im Container.                                                                                                 | `rm -rf /run/containers/networks /run/containers/storage /run/libpod`, `devcontainer-cgroup-init`, `devcontainer-minikube-start`. Der Cluster bleibt erhalten. |
| `setup-gitops.sh` dauert ~20 min, obwohl alle Image-Layer im Cache sind                                                     | Das Repository liegt auf `C:\` und ist über einen langsamen WSL-Mount im Container. Jeder Build liest den ganzen Kontext darüber.           | Repository im WSL-Dateisystem oder in einem Container-Volume klonen. Das behebt auch das CRLF-Problem.                                                         |
