# Interview-Vorbereitung L1: Platform Engineering (Kubernetes und OpenShift)

Diese Unterlage schließt die Lücken zwischen deinen Kursnotizen und der Stellenausschreibung (OpenShift, Helm, Prometheus/Grafana, Harbor, GitOps) und enthält Interviewfragen mit Musterantworten. Sie ist für das L1-Interview am Donnerstag gedacht, aber auch als Nachschlagewerk für später.

> **Hinweis zur Veröffentlichung:** Die Helm-Beispiele enthalten `{{ ... }}`. Wenn du diese Datei auf GitHub Pages veröffentlichen willst, muss sie wie die anderen Artikel in einen `raw`-Block gepackt werden. Sag mir Bescheid, dann baue ich ihn ein.

## Inhalt

1. [So läuft ein L1-Interview typischerweise](#1-so-läuft-ein-l1-interview-typischerweise)
2. [Dein Kurzprofil und der ehrliche Umgang mit Lücken](#2-dein-kurzprofil-und-der-ehrliche-umgang-mit-lücken)
3. [OpenShift](#3-openshift)
4. [Helm](#4-helm)
5. [Prometheus und Grafana](#5-prometheus-und-grafana)
6. [Harbor](#6-harbor)
7. [GitOps mit Argo CD und Flux](#7-gitops-mit-argo-cd-und-flux)
8. [Kubernetes im Betrieb: Auffrischung und Troubleshooting](#8-kubernetes-im-betrieb-auffrischung-und-troubleshooting)
9. [Interviewfragen mit Musterantworten](#9-interviewfragen-mit-musterantworten)
10. [Eigene Fragen an das Unternehmen](#10-eigene-fragen-an-das-unternehmen)
11. [Plan bis Donnerstag und Übungen](#11-plan-bis-donnerstag-und-übungen)
12. [Spickzettel mit Befehlen](#12-spickzettel-mit-befehlen)
13. [Checkliste für den Interviewtag](#13-checkliste-für-den-interviewtag)

---

## 1. So läuft ein L1-Interview typischerweise

Ich kenne den Ablauf bei deinem Vermittler oder Kunden nicht. Üblich ist, dass ein **L1-Gespräch** von einem Recruiter, Teamlead oder Fachkollegen geführt wird und drei Dinge klärt:

| Thema | Typische Fragen |
|---|---|
| **Passung** | Wer bist du? Warum diese Rolle? Passt dein Profil zu den Pflichtanforderungen? |
| **Fachliche Grundlagen** | Kurze Wissensfragen zu Kubernetes, OpenShift, Helm, Linux, Git, Ansible/Terraform. Oft mit der Bitte, ein **konkretes Projekt** zu erklären |
| **Rahmenbedingungen** | Verfügbarkeit, Kündigungsfrist, Gehaltsvorstellung, Standort und **1-2 Tage Präsenz pro Monat**, **Deutsch**, **Bereitschaft zur Sicherheitsüberprüfung** |

**Was in dieser Ausschreibung besonders zählt**

- Die Stelle **übernimmt die Aufgaben eines ausscheidenden Kollegen**. Gesucht ist also jemand, der **schnell eigenständig** wird und **Wissenstransfer und Dokumentation** ernst nimmt.
- **Praxis im Betrieb** (near-production oder production) wird verlangt, nicht nur Kurswissen.
- Öffentlicher Sektor heißt oft: **strenge Prozesse, Change-Management, abgeschottete Netze (air-gapped)** und viel Dokumentation.
- **SÜ2 und ZVÜ:** Gemeint ist vermutlich eine erweiterte **Sicherheitsüberprüfung** (nach dem Sicherheitsüberprüfungsgesetz) und eine weitere Zuverlässigkeitsprüfung. Frag den Recruiter, was genau gemeint ist, wie lange das Verfahren dauert und ob ein Start **vor** Abschluss möglich ist. Die Antwort auf "Bist du bereit dazu?" muss ein klares **Ja** sein, wenn es stimmt.

**Grundregel für das Gespräch:** Behaupte nichts, was du nicht kannst. Interviewer fragen bei Behauptungen gezielt nach. Ehrlich benannte Lücken mit einem Plan wirken stärker als aufgeblähte Angaben, die auffliegen.

---
{% raw %}

## 2. Dein Kurzprofil und der ehrliche Umgang mit Lücken

### 2.1 Das 60-Sekunden-Profil (Vorlage)

Ich kenne deine Berufserfahrung nicht. Fülle die Klammern mit **deinen echten Angaben**:

> "Ich bin [Rolle] mit [X] Jahren Erfahrung in [Linux-Administration / DevOps / ...]. Mein Schwerpunkt liegt auf **Linux-Systemen**, **Container-Plattformen mit Docker und Kubernetes** und der **Automatisierung mit Ansible und Terraform**. Versionierung und Prozesse setze ich mit **Git** und **CI/CD (Jenkins)** um. Zuletzt habe ich [konkretes Projekt oder konkrete Aufgabe, z. B. 'einen Kubernetes-Cluster mit ... betrieben']. Aktuell vertiefe ich **OpenShift, Helm, Prometheus/Grafana, Harbor und GitOps**, weil das genau die Plattform dieser Stelle ist. Die Rolle reizt mich, weil [ehrlicher Grund, z. B. 'ich Plattformverantwortung übernehmen und im öffentlichen Sektor langfristig arbeiten möchte']."

### 2.2 Eine Antwort nach dem STAR-Schema

Für jede Erfahrungsfrage ("Erzähl von einem Problem, das du gelöst hast"):

| Buchstabe | Inhalt | Beispiel für eine Formulierung |
|---|---|---|
| **S**ituation | Umfeld in einem Satz | "Auf einem Kubernetes-Cluster startete eine Anwendung nach einem Update nicht mehr." |
| **T**ask | Deine Aufgabe | "Ich sollte den Dienst schnell wieder verfügbar machen." |
| **A**ction | Was **du** getan hast, in Schritten | "Ich habe `kubectl describe` und die Logs geprüft, die Ursache war ..., ich habe ... korrigiert." |
| **R**esult | Ergebnis und Lerneffekt | "Der Dienst lief nach 20 Minuten wieder. Danach habe ich ... dokumentiert und einen Alarm ergänzt." |

### 2.3 Ehrlich mit Lücken umgehen

Wenn du etwas **nur aus Kursen oder Labs** kennst, sage das **offen und konkret**, und zeige dann, was du schon kannst:

> "OpenShift habe ich bisher im Lab und in einer Test-Umgebung eingesetzt, nicht im Produktivbetrieb. Die Grundlagen sind Kubernetes, und das betreibe ich [seit X / in Y]. Die OpenShift-spezifischen Punkte wie **Routes, Security Context Constraints, Operators und `oc`** habe ich mir gezielt erarbeitet und kann sie erklären und im Sandbox-Cluster anwenden. Bei Unsicherheit würde ich die Dokumentation und das Team nutzen und im Gegenzug den Wissenstransfer sauber dokumentieren."

Formel für jede Wissenslücke: **ehrlich benennen → verwandtes Wissen zeigen → Lernplan nennen**.

---

## 3. OpenShift

### 3.1 Was ist OpenShift?

**Red Hat OpenShift Container Platform (OCP)** ist eine **Kubernetes-Distribution für Unternehmen**. Sie bringt Kubernetes mit vielen vorintegrierten Komponenten (Betriebssystem, Netzwerk, Registry, Monitoring, Authentifizierung, Updates, Web-Konsole) und **Support von Red Hat**. **OKD** ist die Community-Variante. Es gibt auch **Managed-Angebote** (ROSA auf AWS, ARO auf Azure, OpenShift Dedicated).

**Wichtige Eigenschaften**

- Die Nodes laufen auf **RHEL CoreOS (RHCOS)**, einem unveränderlichen, über **Machine Config Operator (MCO)** verwalteten Betriebssystem. Container-Runtime ist **CRI-O**.
- **Alles ist als Operator organisiert.** Der **Cluster Version Operator (CVO)** steuert Updates, und viele **Cluster Operators** verwalten die Plattformteile (Netzwerk, Ingress, Authentifizierung, Monitoring und mehr).
- **Updates** laufen über **Update-Kanäle**, per Konsole oder `oc adm upgrade`.
- Standard-Netzwerk-Plugin ist heute **OVN-Kubernetes**.
- Installation: **IPI** (Installer provisioniert die Infrastruktur), **UPI** (du stellst die Infrastruktur), **Assisted/Agent-based Installer** (zum Beispiel für Bare Metal). Im öffentlichen Sektor ist oft ein **Disconnected-/Air-gapped-Betrieb** mit **Mirror-Registry** üblich.

### 3.2 OpenShift im Vergleich zu Kubernetes

| Thema | Kubernetes | OpenShift |
|---|---|---|
| CLI | `kubectl` | **`oc`** (kann alles, was `kubectl` kann, plus `oc login`, `oc new-project`, `oc new-app`, `oc adm`, `oc debug`) |
| Namespace | Namespace | **Project** (Namespace mit zusätzlichen Annotationen und Rechten, angelegt mit `oc new-project`) |
| Zugriff von außen | **Ingress** plus Ingress-Controller deiner Wahl | **Route** über den eingebauten **HAProxy-Router** (Ingress Operator). Ingress-Objekte werden auch unterstützt und in Routes umgesetzt |
| Pod-Sicherheit | Pod Security Admission | **Security Context Constraints (SCC)**. Standard ist **`restricted-v2`** |
| Container-Builds | nicht enthalten | **BuildConfig**, **Source-to-Image (S2I)** und weitere Build-Mittel |
| Registry | extern | **Interne Image-Registry** und **ImageStreams** |
| Deployments | `Deployment` | `Deployment` (empfohlen). **`DeploymentConfig`** ist seit **4.14 veraltet** (deprecated), Red Hat rät zu `Deployment` |
| Authentifizierung | extern konfigurieren | Eingebauter **OAuth-Server** mit Identity Providern (LDAP, OIDC, htpasswd, GitHub) |
| Plattform-Erweiterung | Helm, eigene Controller | **Operators** über **OperatorHub** und **Operator Lifecycle Manager (OLM)** |
| Monitoring | selbst installieren | **Integrierter Monitoring-Stack** mit Prometheus und Alertmanager |
| Web-Konsole | optional | Eingebaut (Administrator- und Developer-Ansicht) |

### 3.3 Security Context Constraints (SCC)

**SCCs** steuern, **was ein Pod darf**: unter welcher **UID** er läuft, ob er **privilegiert** sein darf, welche **Capabilities**, **Volumes** und **Host-Zugriffe** er bekommt. Ein Pod wird nur gestartet, wenn mindestens eine SCC zu ihm passt, die dem **ServiceAccount** (oder Benutzer) erlaubt ist.

- Der Standard **`restricted-v2`** (bei neu installierten Clustern ab 4.11) erzwingt unter anderem: **kein Root**, **keine Privilegieneskalation**, **Capabilities abgegeben**, das Standard-seccomp-Profil, und eine **zufällige UID aus dem Bereich des Projekts**.
- Deshalb scheitern viele fertige Images, die als **Root** laufen oder feste UIDs und Verzeichnisse erwarten.

```bash
oc get scc
oc describe scc restricted-v2
oc get pod mypod -o yaml | grep openshift.io/scc          # welche SCC wurde verwendet?
oc adm policy who-can use scc anyuid                      # wer darf die SCC nutzen?
oc adm policy add-scc-to-user anyuid -z mysa -n myproject # nur wenn nötig
```

**Richtiger Umgang:** das **Image anpassen**, damit es mit beliebiger UID läuft (Schreibverzeichnisse der Gruppe `0` mit Gruppenrechten, keine festen Ports unter 1024, kein `USER root`). Nur wenn es unvermeidbar ist, einem **dedizierten ServiceAccount** eine weniger strenge SCC wie `anyuid` geben, **nie** `privileged` pauschal.

### 3.4 Routes

Eine **Route** macht einen **Service** über einen Hostnamen von außen erreichbar. Standard-Domain ist `*.apps.<cluster>.<domain>`.

| Route-Typ | Bedeutung |
|---|---|
| **edge** | TLS wird am Router beendet, intern HTTP |
| **passthrough** | TLS geht bis zur Anwendung durch, der Router leitet nur weiter |
| **re-encrypt** | TLS am Router beendet, dann neu verschlüsselt zum Pod |

```bash
oc expose service/myapp                                   # einfache HTTP-Route
oc create route edge myapp --service=myapp --hostname=myapp.apps.example.com
oc get route
oc describe route myapp
```

**Typische Fehler:** `Application is not available` (HTTP 503) heißt meist, dass der **Service keine Endpoints** hat (Selector passt nicht, Pod nicht `Ready`, falscher Port). Prüfe `oc get endpoints <service>`.

### 3.5 Operators und OperatorHub

Ein **Operator** ist ein Controller, der eine Anwendung samt Betriebswissen (Installation, Updates, Backup) als **Custom Resources** verwaltet. Der **OLM** installiert und aktualisiert Operatoren.

| Objekt | Bedeutung |
|---|---|
| **OperatorHub** | Katalog mit Operatoren (Red Hat, zertifiziert, Community) |
| **Subscription** | Abonnement mit **Kanal** und Update-Strategie (automatisch oder manuell) |
| **OperatorGroup** | Legt fest, welche Namespaces der Operator überwacht |
| **ClusterServiceVersion (CSV)** | Version des installierten Operators, Status sollte `Succeeded` sein |
| **InstallPlan** | Geplante Installation oder Aktualisierung, bei manueller Strategie zu genehmigen |

```bash
oc get operators
oc get csv -A
oc get subscription -A
oc get installplan -n openshift-operators
oc get clusteroperators            # Kurzform: oc get co (Spalten AVAILABLE, PROGRESSING, DEGRADED)
```

Wichtige zusätzliche Operatoren: **OpenShift GitOps** (Argo CD), **OpenShift Pipelines** (Tekton), **OpenShift Logging**, **Service Mesh**, **cert-manager**.

### 3.6 Projekte, Rechte und Quotas

```bash
oc new-project myproject --display-name="Mein Projekt"
oc projects
oc project myproject
oc adm policy add-role-to-user edit alice -n myproject      # Rollen: admin, edit, view
oc adm policy add-cluster-role-to-user cluster-admin bob    # mit Bedacht vergeben
oc create sa mysa -n myproject
oc get resourcequota,limitrange -n myproject
```

Typisch im öffentlichen Sektor: **Projekt-Vorlagen** mit vordefinierten **NetworkPolicies, ResourceQuotas und LimitRanges**, Anbindung an **LDAP/OIDC**, und strikte **RBAC**-Trennung zwischen Teams.

### 3.7 Builds, ImageStreams und Deployments

- **S2I (Source-to-Image)** baut aus Quellcode und einem **Builder-Image** direkt ein Container-Image: `oc new-app https://git.example.com/team/app.git`.
- **ImageStreams** sind Verweise auf Images (mit Tags). Änderungen können **Deployments auslösen** (Trigger).
- Neue Anwendungen werden mit **`Deployment`** (apps/v1) definiert, nicht mit `DeploymentConfig`.

```bash
oc new-app --name=hello --image=docker.io/openshift/hello-openshift       # Beispiel-Image
oc get all
oc rollout status deployment/hello
oc rollout undo deployment/hello
oc set env deployment/hello STAGE=dev
oc set resources deployment/hello --requests=cpu=100m,memory=128Mi --limits=memory=256Mi
oc import-image myimage:1.0 --from=harbor.example.com/proj/myimage:1.0 --confirm
```

Für den Zugriff auf eine **private Registry** (zum Beispiel Harbor) legst du ein **Pull-Secret** an und verlinkst es:

```bash
oc create secret docker-registry harbor-pull \
    --docker-server=harbor.example.com --docker-username=<user> --docker-password=<token> -n myproject
oc secrets link default harbor-pull --for=pull -n myproject
```

### 3.8 Typische OpenShift-Fehlersuche

| Symptom | Mögliche Ursache | Vorgehen |
|---|---|---|
| Pod startet nicht: `container has runAsNonRoot and image will run as root` oder `permission denied` | Image läuft als Root oder braucht feste UID: **SCC `restricted-v2`** blockiert | Image anpassen. Notfalls dedizierter ServiceAccount mit passender SCC |
| `ImagePullBackOff` bei privater Registry | Pull-Secret fehlt, Zertifikat der Registry wird nicht vertraut | `oc describe pod`, Secret anlegen und verlinken, `additionalTrustedCA` setzen |
| Route zeigt 503 | Keine Endpoints, Readiness-Probe schlägt fehl | `oc get endpoints`, `oc get pods`, `oc logs` |
| Cluster Operator `Degraded` | Fehler in einer Plattformkomponente | `oc get co`, `oc describe co/<name>`, Pods im Namespace `openshift-<name>` prüfen |
| Update hängt | Node-Update über **MachineConfigPool** blockiert | `oc get clusterversion`, `oc get mcp`, `oc describe mcp/worker`, ggf. Drain blockiert (PodDisruptionBudget) |
| Node `NotReady` | kubelet, CRI-O, Netzwerk oder Ressourcen | `oc describe node`, `oc debug node/<node>` und dort `chroot /host`, dann `journalctl -u kubelet` und `crictl ps` |
| `exceeded quota` | ResourceQuota im Projekt | `oc describe quota`, Limits anpassen |
| CSR hängen bei neuen Nodes | Zertifikate nicht freigegeben | `oc get csr`, `oc adm certificate approve <name>` |

Nützliche Diagnose-Befehle:

```bash
oc get events --sort-by=.lastTimestamp -n myproject
oc adm top nodes; oc adm top pods -n myproject
oc adm must-gather                      # sammelt Diagnosedaten für den Support
oc debug node/worker-1 -- chroot /host systemctl status kubelet
oc adm drain worker-1 --ignore-daemonsets --delete-emptydir-data
oc adm uncordon worker-1
```

### 3.9 Disconnected-Betrieb und Registry-Vertrauen

In abgeschotteten Umgebungen kommen Images aus einer **internen Registry** (oft **Harbor**). Üblich sind:

- **Mirroring** der Plattform-Images und Operator-Kataloge mit **`oc-mirror`** in die interne Registry.
- **ImageDigestMirrorSet / ImageTagMirrorSet** (Nachfolger von `ImageContentSourcePolicy`), die dem Cluster sagen, von wo er Images wirklich zieht.
- Vertrauen in die **interne CA**: ConfigMap im Namespace `openshift-config` und Verweis darauf:

```bash
oc create configmap registry-cas -n openshift-config \
    --from-file=harbor.example.com=/path/to/harbor-ca.crt
oc patch image.config.openshift.io/cluster --type=merge \
    -p '{"spec":{"additionalTrustedCA":{"name":"registry-cas"}}}'
```

### 3.10 OpenShift lernen: realistische Übungsumgebungen

| Umgebung | Hinweis |
|---|---|
| **Red Hat Developer Sandbox** | Kostenlos, **30 Tage**, nur ein Red-Hat-Konto und eine Telefonnummer-Bestätigung, **keine Kreditkarte**. Geteilter Cluster, du hast ein vorbereitetes Projekt. Pods werden nach **12 Stunden** am Stück gelöscht (Anwendungen starten neu). Kein Cluster-Admin |
| **OpenShift Local** (früher CodeReady Containers, CRC) | Ein-Knoten-Cluster auf dem eigenen Rechner. Braucht viel RAM (grob 16 GB oder mehr) und ein Red-Hat-Pull-Secret |

Für das Interview reicht die **Sandbox**, um `oc login`, `oc new-app`, Routes, SCC-Fehler und Logs einmal selbst gesehen zu haben.

---

## 4. Helm

### 4.1 Grundlagen

**Helm** ist der **Paketmanager für Kubernetes**. Er verpackt Kubernetes-Manifeste als **Chart** und installiert sie mit Konfigurationswerten als **Release**.

| Begriff | Bedeutung |
|---|---|
| **Chart** | Paket mit Templates und Standardwerten |
| **Release** | Eine installierte Instanz eines Charts im Cluster (mit Namen und Revisionen) |
| **Values** | Konfigurationswerte (`values.yaml`, `-f datei.yaml`, `--set`) |
| **Repository** | Ablage für Charts (HTTP-Repo oder **OCI-Registry**) |
| **Revision** | Jede Installation und jedes Upgrade erzeugt eine neue Revision (wichtig für Rollbacks) |

**Helm 3** braucht **keinen Tiller** mehr. Der Zustand eines Releases wird als **Secret im Namespace** gespeichert (Standard). Helm nutzt deine **kubeconfig** und damit auch den Kontext nach `oc login`.

Struktur eines Charts:

```text
myapp/
├── Chart.yaml          # Name, Version, appVersion, Abhängigkeiten
├── values.yaml         # Standardwerte
├── charts/             # Abhängigkeiten (Subcharts)
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl    # wiederverwendbare Template-Funktionen
│   ├── NOTES.txt       # Hinweise nach der Installation
│   └── tests/
└── .helmignore
```

`Chart.yaml`:

```yaml
apiVersion: v2
name: myapp
description: Beispiel-Chart
type: application
version: 0.1.0          # Version des Charts
appVersion: "1.0.0"     # Version der Anwendung
```

`values.yaml`:

```yaml
replicaCount: 2
image:
  repository: harbor.example.com/myproject/myapp
  tag: ""                       # leer = appVersion aus Chart.yaml
  pullPolicy: IfNotPresent
imagePullSecrets:
  - name: harbor-pull
service:
  type: ClusterIP
  port: 8080
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { memory: 256Mi }
ingress:
  enabled: false
```

`templates/deployment.yaml` (Auszug):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
  labels:
    {{- include "myapp.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "myapp.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "myapp.selectorLabels" . | nindent 8 }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          ports:
            - containerPort: {{ .Values.service.port }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

Wichtige Template-Objekte: `.Values`, `.Release.Name`, `.Release.Namespace`, `.Chart.Name`, `.Chart.AppVersion`. Nützliche Funktionen: `include`, `toYaml`, `nindent`, `default`, `quote`, `required`, `if/else`, `range`, `with`.

### 4.2 Die wichtigsten Befehle

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus
helm show values prometheus-community/kube-prometheus-stack > values-default.yaml

helm create myapp                       # Grundgerüst eines Charts
helm lint myapp                         # Syntax und Best Practices prüfen
helm template myrel ./myapp -f values-prod.yaml          # Manifeste lokal rendern (ohne Cluster)
helm install myrel ./myapp -n myns --create-namespace -f values-prod.yaml
helm upgrade --install myrel ./myapp -n myns -f values-prod.yaml --atomic --wait --timeout 5m
helm list -A
helm status myrel -n myns
helm get values myrel -n myns            # verwendete Werte
helm get manifest myrel -n myns          # tatsächlich angewendete Manifeste
helm history myrel -n myns
helm rollback myrel 2 -n myns            # zu Revision 2 zurück
helm uninstall myrel -n myns
helm dependency update myapp             # Subcharts holen
helm package myapp                       # myapp-0.1.0.tgz
helm test myrel -n myns
```

- `--dry-run --debug` zeigt, was passieren würde, ohne etwas zu ändern.
- `--atomic` macht bei einem Fehler **automatisch einen Rollback**, `--wait` wartet, bis die Ressourcen bereit sind.
- Das Plugin **`helm diff upgrade`** zeigt Unterschiede vor einem Upgrade.

**Reihenfolge der Werte** (spätere gewinnen): Standardwerte im Chart → `-f datei.yaml` (mehrere Dateien, von links nach rechts) → `--set`.

### 4.3 Hooks, Tests und OCI

- **Hooks** führen Jobs zu bestimmten Zeitpunkten aus (`pre-install`, `post-install`, `pre-upgrade`, `post-delete` und mehr), gesetzt per Annotation `helm.sh/hook`. Typisch: Datenbank-Migration vor einem Upgrade.
- **`helm test`** führt Test-Pods aus `templates/tests/` aus.
- **OCI-Registry:** Charts können wie Images in einer Registry (zum Beispiel **Harbor**) liegen:

```bash
helm registry login harbor.example.com
helm push myapp-0.1.0.tgz oci://harbor.example.com/charts
helm install myrel oci://harbor.example.com/charts/myapp --version 0.1.0
```

### 4.4 Helm und Geheimnisse

**Keine Passwörter in `values.yaml` im Git-Repository.** Üblich sind **SOPS** oder das Plugin **helm-secrets**, **Sealed Secrets**, der **External Secrets Operator** oder **HashiCorp Vault**. In einem Chart werden Secrets idealerweise nur **referenziert** (`existingSecret`).

### 4.5 Helm im Vergleich

| Werkzeug | Idee | Stärke |
|---|---|---|
| **Helm** | Templates mit Werten, Releases mit Verlauf | Verteilen und Konfigurieren von **Drittanbieter-Software**, einfache Rollbacks |
| **Kustomize** | Patches über einer Basis (ohne Templates), in `kubectl apply -k` und `oc` eingebaut | Einfache Varianten pro Umgebung für **eigene** Manifeste |
| **Operator** | Controller, der Betriebswissen kennt | Komplexe, zustandsbehaftete Software (Datenbanken) |

Oft kombiniert: **Helm-Chart** als Basis, **Werte pro Umgebung** in Git, ausgerollt durch **Argo CD**.

### 4.6 Typische Helm-Fehler

| Meldung / Problem | Ursache und Lösung |
|---|---|
| `UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress` | Ein vorheriger Lauf ist hängen geblieben. `helm history`, ein `pending-*`-Release prüfen und zurückrollen oder den Release-Secret bereinigen |
| `rendered manifests contain a resource that already exists` | Das Objekt existiert schon ohne Helm-Besitz. Löschen oder mit Labels und Annotationen (`app.kubernetes.io/managed-by: Helm`, `meta.helm.sh/release-name`, `meta.helm.sh/release-namespace`) übernehmen |
| `YAML parse error` oder `error converting YAML to JSON` | Einrückung im Template, meist `nindent`/`indent` falsch. `helm template --debug` zeigt die Stelle |
| `field is immutable` | Unveränderliches Feld (zum Beispiel `selector` eines Deployments). Ressource neu erstellen |
| `nil pointer evaluating interface` | Ein Wert in `values.yaml` fehlt. `default` oder `required` verwenden |
| Pod startet auf OpenShift nicht | Chart setzt feste `runAsUser`-Werte: Sicherheitskontext im Chart auf SCC-kompatible Werte stellen (oder leeren) |
| Chart nicht gefunden | `helm repo update`, richtige Repo-URL, OCI-Anmeldung |

---

## 5. Prometheus und Grafana

### 5.1 Prometheus: Grundlagen

**Prometheus** ist das Standardwerkzeug für **Metrik-Monitoring** in Kubernetes (CNCF-Projekt). Es arbeitet nach dem **Pull-Prinzip**: Der Server **ruft** Metriken regelmäßig per HTTP von **Targets** ab (`/metrics`) und speichert sie in einer **Zeitreihen-Datenbank**.

| Komponente | Aufgabe |
|---|---|
| **Prometheus Server** | Scrapen, Speichern (Retention standardmäßig 15 Tage), Abfragen mit **PromQL**, Auswerten von Regeln |
| **Exporter** | Liefern Metriken von Systemen, die selbst keine liefern: **node_exporter** (Linux-Hosts), **kube-state-metrics** (Zustand von Kubernetes-Objekten), **cAdvisor/kubelet** (Container), **blackbox_exporter** (Erreichbarkeit) |
| **Service Discovery** | Findet Targets automatisch (zum Beispiel über die Kubernetes-API) |
| **Alertmanager** | Nimmt Alarme vom Server an, **gruppiert, dedupliziert, unterdrückt (Inhibition, Silences)** und leitet sie an **Empfänger** (E-Mail, Slack, PagerDuty, Webhook) |
| **Pushgateway** | Für kurzlebige Batch-Jobs, die nicht gescrapt werden können |
| **Grafana** | Visualisierung mit Dashboards. Prometheus ist dort eine Datenquelle |

**Metriktypen:** **Counter** (steigt nur, zum Beispiel Anfragen insgesamt), **Gauge** (geht rauf und runter, zum Beispiel Speicher), **Histogram** (Verteilung in Buckets, für Latenz-Perzentile), **Summary**. Jede Metrik hat **Labels** (zum Beispiel `pod`, `namespace`, `status`). **Zu viele verschiedene Label-Werte** ("High Cardinality") machen Prometheus langsam und teuer.

### 5.2 PromQL: wichtige Beispiele

```promql
up == 0                                                    # Targets, die nicht erreichbar sind
sum(rate(http_requests_total[5m])) by (status)             # Anfragen pro Sekunde je Statuscode
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))   # 95. Perzentil der Latenz

# Hosts
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)         # CPU-Auslastung in %
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes                             # freier Speicher als Anteil
node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}

# Kubernetes
increase(kube_pod_container_status_restarts_total[1h]) > 3                              # häufige Neustarts
sum(rate(container_cpu_usage_seconds_total{namespace="myapp"}[5m])) by (pod)            # CPU je Pod
sum(container_memory_working_set_bytes{namespace="myapp"}) by (pod)                     # Speicher je Pod
kube_deployment_status_replicas_available / kube_deployment_spec_replicas < 1           # nicht alle Replikate verfügbar
```

`rate()` berechnet die Änderungsrate eines **Counters** über ein Zeitfenster. `sum ... by (label)` fasst nach Labels zusammen.

### 5.3 Prometheus Operator und kube-prometheus-stack

Der **Prometheus Operator** verwaltet Prometheus, Alertmanager und die Konfiguration über **Custom Resources**:

| Custom Resource | Bedeutung |
|---|---|
| `Prometheus`, `Alertmanager` | Die Instanzen selbst |
| **`ServiceMonitor`** | Sagt Prometheus, welche **Services** gescrapt werden sollen |
| **`PodMonitor`** | Wie `ServiceMonitor`, aber direkt für Pods |
| **`PrometheusRule`** | Alarm- und Recording-Regeln |
| `Probe` | Blackbox-Prüfungen |

Das Helm-Chart **`kube-prometheus-stack`** (Repository `prometheus-community`) installiert Operator, Prometheus, Alertmanager, **Grafana**, **node-exporter**, **kube-state-metrics** sowie **vorgefertigte Dashboards und Alarme**.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl -n monitoring get pods
kubectl -n monitoring port-forward svc/kps-grafana 3000:80
kubectl -n monitoring get secret kps-grafana -o jsonpath="{.data.admin-password}" | base64 -d    # Grafana-Passwort
kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 9090:9090
```

Beispiel eines **ServiceMonitor** für eine eigene Anwendung:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: myapp
  namespace: myapp
  labels:
    release: kps                 # muss zum serviceMonitorSelector der Prometheus-Instanz passen
spec:
  selector:
    matchLabels:
      app: myapp                 # Labels des Service
  endpoints:
    - port: metrics              # NAME des Service-Ports
      path: /metrics
      interval: 30s
```

Beispiel einer **Alarmregel**:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: myapp-alerts
  namespace: myapp
  labels:
    release: kps
spec:
  groups:
    - name: myapp.rules
      rules:
        - alert: PodCrashLooping
          expr: increase(kube_pod_container_status_restarts_total{namespace="myapp"}[15m]) > 3
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} startet immer wieder neu"
```

### 5.4 Monitoring in OpenShift

OpenShift bringt einen **integrierten Monitoring-Stack** im Namespace **`openshift-monitoring`** mit (Prometheus, Alertmanager, Thanos Querier, kube-state-metrics, node-exporter). Metriken und Alarme siehst du in der Konsole unter **Observe**.

Für **eigene Anwendungen** (User Workload Monitoring) wird das Monitoring für Benutzer-Projekte aktiviert:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
```

Danach legst du in deinem Projekt **`ServiceMonitor`** und **`PrometheusRule`** an. Die Plattform-Instanz bleibt Sache der Betreiber, deine Regeln gehören ins eigene Projekt.

### 5.5 Grafana

**Grafana** zeigt Daten aus vielen **Datenquellen** (Prometheus, Loki für Logs, Tempo für Traces, Datenbanken und mehr) in **Dashboards** an.

- **Dashboards als Code:** JSON in **ConfigMaps**. Mit dem Sidecar des `kube-prometheus-stack`-Charts werden ConfigMaps mit dem Label `grafana_dashboard: "1"` automatisch geladen.
- **Datenquellen per Provisioning** (YAML) statt von Hand im UI.
- **Variablen** (zum Beispiel `namespace`, `pod`) machen Dashboards wiederverwendbar.
- **Zugriff:** Benutzer, Teams und Rollen, Anmeldung per **LDAP oder OIDC**.
- **Alerting** ist auch in Grafana möglich. Im Kubernetes-Betrieb wird meist **Prometheus plus Alertmanager** verwendet.

### 5.6 Typische Probleme

| Problem | Ursache und Lösung |
|---|---|
| Target erscheint nicht | `ServiceMonitor`-Labels passen nicht zum `serviceMonitorSelector`. Namespace-Selektor beachten. **Portname** im Service muss dem `port` im `ServiceMonitor` entsprechen |
| Target ist `DOWN` | Pod nicht erreichbar, falscher Pfad oder Port, NetworkPolicy blockiert, Timeout. Auf der Prometheus-Seite **Status → Targets** prüfen |
| Regel wird nicht geladen | `PrometheusRule` ohne passendes Label oder PromQL-Fehler. In der Oberfläche **Status → Rules** prüfen |
| Alarm feuert, aber keine Nachricht | Alertmanager-Routing und Empfänger prüfen, **Silences** und **Inhibition** kontrollieren |
| Prometheus läuft voll oder ist langsam | Zu hohe **Kardinalität**, zu lange Retention, zu wenig Speicher. Label-Werte reduzieren, Retention anpassen, Remote Write oder Thanos erwägen |
| Dashboards leer | Falsche Datenquelle, falsches Zeitfenster, Label-Namen passen nicht |

---

## 6. Harbor

### 6.1 Was ist Harbor?

**Harbor** ist eine **Open-Source-Container-Registry** (CNCF-Projekt, "graduated") für Unternehmen. Sie speichert, **signiert und scannt** Container-Images und andere **OCI-Artefakte** (auch **Helm-Charts**) und bringt Rechteverwaltung mit.

| Funktion | Bedeutung |
|---|---|
| **Projekte** | Logische Trennung der Repositories, öffentlich oder privat. Rechte werden pro Projekt vergeben |
| **RBAC** | Rollen pro Projekt (Project Admin, Maintainer, Developer, Guest, Limited Guest), Anbindung an **LDAP/OIDC** |
| **Robot Accounts** | Technische Zugänge für CI/CD und Cluster, mit begrenzten Rechten und Ablaufdatum |
| **Schwachstellen-Scan** | Integrierter Scanner (standardmäßig **Trivy**), Richtlinie "Pull von Images mit kritischen Schwachstellen verhindern" |
| **Signaturen** | Prüfung von Image-Signaturen (zum Beispiel Cosign oder Notation) |
| **Replikation** | Images zwischen Harbor-Instanzen oder anderen Registries replizieren (push oder pull) |
| **Proxy Cache** | Projekt als **Zwischenspeicher** für eine externe Registry (zum Beispiel Docker Hub) gegen Rate-Limits und für kontrollierte Quellen |
| **Retention und Immutability** | Alte Tags automatisch löschen, Tags unveränderlich machen |
| **Quotas, Audit-Logs, Webhooks** | Speicherlimits pro Projekt, Nachvollziehbarkeit, Automatisierung |
| **Garbage Collection** | Gibt Speicher frei, wenn Images gelöscht wurden |

**Architektur (Überblick):** Core-Dienste und Portal, **Registry** (Distribution), **Jobservice**, **PostgreSQL** und **Redis**, Scanner-Adapter (Trivy). Speicher auf Dateisystem oder **S3-kompatibel**. Für Hochverfügbarkeit: externe Datenbank, externes Redis und gemeinsamer Speicher.

### 6.2 Installation mit Helm (Überblick)

```bash
helm repo add harbor https://helm.goharbor.io
helm repo update
helm show values harbor/harbor > harbor-values.yaml
helm install harbor harbor/harbor -n harbor --create-namespace -f harbor-values.yaml
```

Wichtige Werte (Auszug, Namen können je nach Chart-Version abweichen):

```yaml
expose:
  type: ingress                  # oder loadBalancer / nodePort
  tls:
    enabled: true
    certSource: secret
    secret:
      secretName: harbor-tls
  ingress:
    hosts:
      core: harbor.example.com
externalURL: https://harbor.example.com
persistence:
  persistentVolumeClaim:
    registry:
      size: 100Gi
# Admin-Passwort nicht im Klartext in Git ablegen: Secret verwenden
```

Auf **OpenShift** wird statt Ingress oft eine **Route** verwendet, und die Pod-Sicherheit (SCC, beliebige UID) muss zum Chart passen.

### 6.3 Nutzung

```bash
docker login harbor.example.com
docker tag myapp:1.0 harbor.example.com/myproject/myapp:1.0
docker push harbor.example.com/myproject/myapp:1.0
docker pull harbor.example.com/myproject/myapp:1.0

# Pull-Secret für Kubernetes (Robot-Account, Passwort in einfache Anführungszeichen)
kubectl create secret docker-registry harbor-pull \
    --docker-server=harbor.example.com \
    --docker-username='robot$myproject+ci' --docker-password='<token>' -n myns
```

Im Pod: `imagePullSecrets: [{name: harbor-pull}]` (oder das Secret an den ServiceAccount hängen, in OpenShift `oc secrets link default harbor-pull --for=pull`).

### 6.4 Typische Probleme

| Problem | Ursache und Lösung |
|---|---|
| `x509: certificate signed by unknown authority` | Die **CA** der Registry ist auf dem Client oder den Nodes nicht bekannt. CA im Container-Runtime-Vertrauen hinterlegen (bei OpenShift über `additionalTrustedCA`, siehe Abschnitt 3.9) |
| `unauthorized` oder `denied: requested access to the resource is denied` | Falsche Zugangsdaten, Robot-Account abgelaufen oder ohne Rechte, Projekt ist privat, falscher Projektname im Image-Pfad |
| Push scheitert mit `413 Request Entity Too Large` | Ingress oder Proxy begrenzt die Body-Größe (zum Beispiel `proxy-body-size` anheben) |
| Speicher läuft voll | **Retention-Regeln** und **Garbage Collection** einrichten, Quotas setzen |
| Scan startet nicht oder ist veraltet | Trivy kann die Schwachstellendatenbank nicht laden (kein Internet): Offline-Update oder internen Spiegel einrichten |
| `ImagePullBackOff` im Cluster | Pull-Secret fehlt oder ist im falschen Namespace, Image-Tag existiert nicht |

---

## 7. GitOps mit Argo CD und Flux

### 7.1 Die Idee

**GitOps** bedeutet: Der **gewünschte Zustand** von Infrastruktur und Anwendungen steht **deklarativ in Git**. Ein Agent im Cluster **zieht** (pull) diesen Zustand und gleicht den Cluster **laufend** damit ab. Änderungen laufen über **Commits und Pull Requests**, nicht über manuelle Eingriffe.

Die vier Prinzipien (OpenGitOps): **deklarativ**, **versioniert und unveränderlich**, **automatisch gezogen**, **laufend abgeglichen**.

| | Klassisches CI/CD (Push) | GitOps (Pull) |
|---|---|---|
| Wer wendet an? | Die Pipeline schreibt mit Zugangsdaten in den Cluster | Ein Agent **im** Cluster liest Git |
| Zugangsdaten | Pipeline braucht Cluster-Rechte | Cluster braucht nur Lesezugriff auf Git |
| Drift (Abweichung) | Bleibt unbemerkt | Wird erkannt und optional **automatisch korrigiert** |
| Rollback | Pipeline erneut starten | `git revert` |
| Audit | Pipeline-Logs | **Git-Historie** |

Typischer Ablauf: **CI** baut das Image, pusht es nach **Harbor** und aktualisiert die **Image-Version in Git** (per Commit oder Pull Request). **Argo CD** oder **Flux** erkennt die Änderung und rollt sie aus.

### 7.2 Argo CD

| Begriff | Bedeutung |
|---|---|
| **Application** | Verknüpft eine **Quelle** (Git-Pfad, Helm-Chart, Kustomize) mit einem **Ziel** (Cluster und Namespace) |
| **AppProject** | Begrenzt Repositories, Ziele und erlaubte Ressourcen (Mandantentrennung) |
| **ApplicationSet** | Erzeugt viele Applications aus einer Vorlage (mehrere Cluster, Umgebungen) |
| **Sync-Status** | `Synced` oder `OutOfSync` |
| **Health-Status** | `Healthy`, `Progressing`, `Degraded`, `Missing` |
| **Sync-Policy** | `automated` mit `prune` (nicht mehr in Git vorhandene Objekte löschen) und `selfHeal` (manuelle Änderungen zurücksetzen) |
| **Sync Waves / Hooks** | Reihenfolge und Jobs vor oder nach dem Sync |
| **App of Apps** | Eine übergeordnete Application, die weitere Applications verwaltet |

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://git.example.com/platform/gitops.git
    targetRevision: main
    path: apps/myapp/overlays/prod        # Kustomize-Overlay oder Helm-Chart-Verzeichnis
  destination:
    server: https://kubernetes.default.svc
    namespace: myapp
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Mit einem **Helm-Chart** als Quelle: `source.path` auf das Chart-Verzeichnis und `source.helm.valueFiles: [values-prod.yaml]`, oder `source.chart` mit `repoURL` auf ein Chart-Repository.

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8080:443

argocd login localhost:8080
argocd app list
argocd app get myapp
argocd app sync myapp
argocd app diff myapp
argocd app history myapp
argocd app rollback myapp <id>
```

### 7.3 Flux im Vergleich

| | **Argo CD** | **Flux** |
|---|---|---|
| Oberfläche | Web-Oberfläche und CLI | Hauptsächlich CLI und Kubernetes-Objekte (Web-UIs von Drittanbietern) |
| Modell | Application-Objekte | Mehrere Controller (`GitRepository`, `Kustomization`, `HelmRelease`) |
| Multi-Mandant | AppProjects | Über Namespaces und RBAC |
| Typisch | Gute Sichtbarkeit für Teams | "Kubernetes-nativ", modular |

Auf **OpenShift** gibt es den **Red Hat OpenShift GitOps Operator**. Er installiert **Argo CD** (Standard-Instanz im Namespace `openshift-gitops`) mit Anmeldung über OpenShift. Die `Application`-Objekte sind dieselben.

### 7.4 Repository-Struktur und Praxis

```text
gitops/
├── apps/
│   └── myapp/
│       ├── base/                 # gemeinsame Manifeste oder Helm-Chart
│       └── overlays/
│           ├── dev/
│           ├── test/
│           └── prod/             # umgebungsspezifische Werte und Patches
├── platform/                     # Plattformkomponenten (Prometheus, Harbor, Operatoren)
└── clusters/                     # welche Cluster bekommen was (ApplicationSets)
```

- **Umgebungen** über Kustomize-Overlays oder Helm-Werte pro Umgebung. **Promotion** per Pull Request von `dev` nach `prod`.
- **Branch-Schutz**, Reviews, optional **signierte Commits**.
- **Geheimnisse nie im Klartext in Git:** Sealed Secrets, SOPS, External Secrets Operator oder Vault.
- **Application-Code** und **Konfiguration** oft in getrennten Repositories.

### 7.5 Typische GitOps-Probleme

| Problem | Ursache und Lösung |
|---|---|
| Application dauerhaft `OutOfSync` | Cluster ergänzt Standardwerte oder Controller ändern Felder. `ignoreDifferences` setzen |
| Sync scheitert: `CRD not found` | Reihenfolge: CRD vor dem Objekt. **Sync Waves** oder getrennte Applications nutzen |
| `ComparisonError` oder Repository nicht lesbar | Zugangsdaten oder Deploy-Key für Git fehlen, falsche URL oder Revision |
| Änderung kommt spät an | Argo CD prüft standardmäßig regelmäßig (etwa alle 3 Minuten). **Webhook** vom Git-Server beschleunigt das |
| Manuelle Änderung verschwindet | Das ist **`selfHeal`**. Änderungen gehören nach Git |
| Löschung ungewollt | `prune: true` entfernt Objekte, die nicht mehr in Git stehen. Mit Bedacht aktivieren |

---

## 8. Kubernetes im Betrieb: Auffrischung und Troubleshooting

### 8.1 Architektur in 60 Sekunden

| Teil | Komponenten |
|---|---|
| **Control Plane** | `kube-apiserver` (einzige API, alle reden damit), **`etcd`** (verteilter Schlüssel-Wert-Speicher mit dem **gesamten Clusterzustand**), `kube-scheduler` (weist Pods Nodes zu), `kube-controller-manager` (Regelkreise: Deployments, Nodes, ...), optional `cloud-controller-manager` |
| **Worker Node** | `kubelet` (startet und überwacht Pods), Container-Runtime (containerd oder CRI-O), `kube-proxy` (Service-Weiterleitung) |
| **Add-ons** | **CNI-Plugin** (Pod-Netzwerk), **CoreDNS** (Namensauflösung), Ingress-Controller, Metrics Server |

### 8.2 Betriebsaufgaben

**etcd-Backup** (bei kubeadm-Clustern, Zertifikatspfade je nach Installation):

```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-$(date +%F).db \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key
etcdutl snapshot status /backup/etcd-2026-12-01.db
```

In **OpenShift** läuft das Backup über das Skript auf einem Control-Plane-Node (nach `oc debug node/<master>` und `chroot /host`): `/usr/local/bin/cluster-backup.sh /home/core/assets/backup`. Bewahre Backups **außerhalb des Clusters** auf und **teste die Wiederherstellung**.

**Updates:** Eine Minor-Version nach der anderen. Reihenfolge bei kubeadm: Control Plane, dann Worker (`kubeadm upgrade plan/apply`, Node **drainen**, `kubelet` aktualisieren, `uncordon`). Vorher **Backups**, **Deprecation-Hinweise** und **PodDisruptionBudgets** prüfen. In OpenShift steuert der **CVO** das Update, Nodes folgen über **MachineConfigPools**.

**Zertifikate:** laufen ab (bei kubeadm im Standard nach einem Jahr): `kubeadm certs check-expiration`, `kubeadm certs renew all`. In OpenShift werden Plattform-Zertifikate weitgehend automatisch rotiert.

**Rechte (RBAC):**

```bash
kubectl auth can-i create deployments -n myns --as alice
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n myns
kubectl create rolebinding alice-read --role=pod-reader --user=alice -n myns
kubectl get clusterrolebinding -o wide | grep cluster-admin
```

**NetworkPolicy** (Standard-Verweigerung, danach gezielt erlauben):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: myapp
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
```

**Scheduling und Verfügbarkeit:** `requests/limits` (QoS-Klassen), **Probes** (liveness, readiness, startup), **PodDisruptionBudget**, **HPA** (Horizontal Pod Autoscaler, braucht Metrics Server), **Taints/Tolerations**, **Affinity** und **topologySpreadConstraints** (Verteilung über Zonen/Nodes), **PriorityClass**.

**Speicher:** `StorageClass` (CSI), `PersistentVolumeClaim`, `volumeBindingMode: WaitForFirstConsumer`, `reclaimPolicy` (`Delete` oder `Retain`), Volume-Erweiterung nur mit `allowVolumeExpansion`.

### 8.3 Systematisches Troubleshooting

**Von außen nach innen:** Benutzer → Route/Ingress → Service → Endpoints → Pod → Container → Anwendung. Danach Node, Netzwerk, Speicher, Control Plane.

```bash
kubectl get pods -A | grep -v -E 'Running|Completed'     # alles Auffällige
kubectl describe pod <pod> -n <ns>                        # Abschnitt "Events" zuerst lesen
kubectl logs <pod> -n <ns> [-c <container>] [--previous]
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl get svc,endpoints,ingress -n <ns>
kubectl exec -it <pod> -n <ns> -- sh
kubectl debug -it <pod> --image=busybox --target=<container> -n <ns>    # Debug-Container
kubectl top pods -n <ns>; kubectl top nodes
kubectl describe node <node>                              # Conditions, Ressourcen, Taints
```

| Status / Problem | Typische Ursachen | Erste Schritte |
|---|---|---|
| **Pending** | Zu wenig CPU/RAM, Taints, Affinity, PVC nicht gebunden, Quota | `describe pod` → Events (`FailedScheduling`), `describe node`, `get pvc` |
| **ImagePullBackOff** | Falscher Name oder Tag, Registry nicht erreichbar, Pull-Secret, Zertifikat | `describe pod`, Secret und CA prüfen |
| **CrashLoopBackOff** | Anwendungsfehler, falsche Konfiguration, fehlende Abhängigkeit, Probe zu streng | `logs --previous`, Exit-Code, ConfigMap und Secret, Probes |
| **OOMKilled** (Exit 137) | Speicher-Limit zu niedrig | `describe pod` (Last State), Limit oder Speicherbedarf anpassen |
| **Evicted** | Node unter Speicher- oder Platten-Druck | `describe node`, Requests/Limits und Platz prüfen |
| **Running, aber nicht Ready** | Readiness-Probe schlägt fehl | Probe-Pfad und Port, Logs, Abhängigkeiten |
| **Service ohne Endpoints** | Selector passt nicht, Pods nicht Ready | `get endpoints`, Labels vergleichen |
| **Name wird nicht aufgelöst** | CoreDNS, NetworkPolicy, `ndots`/Suchdomain | CoreDNS-Pods und Logs, `nslookup` aus einem Test-Pod |
| **Ingress 502/503/504** | Backend nicht bereit, falscher Port, Timeout | Controller-Logs, Service, Endpoints |
| **Node NotReady** | kubelet, Runtime, Netzwerk, Platte voll, Speicherdruck | `describe node`, `journalctl -u kubelet`, `crictl ps`, `df -h`, `dmesg` |
| **PVC Pending** | Keine passende StorageClass, kein Provisioner, falsche Zugriffsart | `describe pvc`, `get sc`, CSI-Pods |
| **API langsam oder nicht erreichbar** | etcd-Probleme, Überlast, Zertifikate | `kubectl get --raw /readyz?verbose`, etcd-Gesundheit, Control-Plane-Logs |

### 8.4 Linux-Wissen, das im Gespräch vorkommt

```bash
systemctl status kubelet; journalctl -u kubelet -f; journalctl -p err -b
ss -tulpn; ip a; ip r; dig <name>; curl -vk https://<host>
df -h; df -i; free -h; top; vmstat 1 5; iostat -xz 1
dmesg -T | grep -i -E 'oom|killed'
getenforce; ausearch -m avc -ts recent       # SELinux (RHEL und RHCOS)
firewall-cmd --list-all; sysctl -a | grep ip_forward
crictl ps; crictl logs <id>; crictl images   # Container direkt auf dem Node
```

Wichtige Themen: **systemd und Logs**, **Netzwerk-Fehlersuche**, **Speicher- und Inode-Probleme**, **OOM-Killer**, **SELinux** (RHEL-Welt), **Patching und Kernel-Updates** mit geplanten Wartungsfenstern.

---

## 9. Interviewfragen mit Musterantworten

**So nutzt du diesen Abschnitt:** Die Antworten sind **fachlich korrekte Gerüste**. Ersetze Platzhalter in `[Klammern]` durch **deine echten Erfahrungen**, und sprich in **eigenen Worten**. Wenn du etwas nicht aus der Praxis kennst, sage das (siehe Abschnitt 2.3).

### 9.1 Einstieg und Rahmen

**F1: Stellen Sie sich bitte kurz vor.**
Nutze dein 60-Sekunden-Profil aus Abschnitt 2.1: Rolle und Erfahrung, Schwerpunkte (Linux, Container, Kubernetes, Automatisierung, Git), ein konkretes Projekt, und warum diese Stelle.

**F2: Warum interessiert Sie diese Position?**
"Die Stelle passt zu meinem Profil in Linux, Containern und Automatisierung, und sie bietet [Plattformverantwortung / den Einstieg in OpenShift-Betrieb / eine langfristige Aufgabe im öffentlichen Sektor]. Ich arbeite gern in Teams, in denen Betriebsstabilität und saubere Dokumentation zählen."

**F3: Die Stelle übernimmt Aufgaben eines ausscheidenden Kollegen. Wie gehen Sie damit um?**
"Ich plane die Übergabe aktiv: Ich lasse mir den **Umfang** erklären (Cluster, Umgebungen, Zugänge, Repositories, Pipelines, Monitoring, geplante Änderungen), begleite den Kollegen bei Routineaufgaben (**Shadowing**), halte **offene Risiken** fest (ablaufende Zertifikate, Backups, anstehende Updates) und **dokumentiere** alles, was nur im Kopf des Vorgängers steht. Ziel ist, dass der Betrieb ohne Unterbrechung weiterläuft."

**F4: Wann könnten Sie starten, und wie ist Ihre Kündigungsfrist?**
Nenne **deine tatsächliche** Frist und den frühesten Starttermin. Erwähne, dass die **Sicherheitsüberprüfung** den Start beeinflussen kann, und frage nach dem erwarteten Ablauf.

**F5: Wie sieht Ihre Gehaltsvorstellung aus?**
Die Ausschreibung nennt einen **befristeten Arbeitsvertrag (1 Jahr plus Verlängerung)**, also ein **Jahresbruttogehalt**. Informiere dich vorher über übliche Spannen für vergleichbare Rollen in der Region und nenne eine **begründete Spanne**. Frag, ob es ein festes Band gibt, falls du unsicher bist.

**F6: Sind Sie bereit für eine Sicherheitsüberprüfung?**
Wenn es stimmt: "Ja, dazu bin ich bereit." Frage, wie lange das Verfahren dauert, welche Unterlagen nötig sind und ob eine Tätigkeit schon vor dem Abschluss möglich ist.

**F7: Sind 1-2 Tage Präsenz im Monat und Deutsch als Arbeitssprache in Ordnung?**
Bestätige, wenn es passt, und nenne dein **Deutschniveau** ehrlich (zum Beispiel "verhandlungssicher" oder "B2/C1"). Frage nach dem Standort.

### 9.2 Kubernetes

**F8: Erklären Sie die Architektur eines Kubernetes-Clusters.**
"Die **Control Plane** besteht aus dem `kube-apiserver` (zentrale API), `etcd` (speichert den gesamten Clusterzustand), dem `kube-scheduler` (weist Pods Nodes zu) und dem `kube-controller-manager` (Regelkreise). Auf den **Worker Nodes** laufen `kubelet`, die **Container-Runtime** (containerd oder CRI-O) und `kube-proxy`. Dazu kommen ein **CNI-Plugin** für das Netzwerk und **CoreDNS** für Namensauflösung."

**F9: Was ist der Unterschied zwischen Deployment, StatefulSet und DaemonSet?**
"Ein **Deployment** verwaltet **zustandslose** Pods mit Rolling Updates. Ein **StatefulSet** gibt Pods **stabile Namen** (`db-0`, `db-1`) und **eigenen, dauerhaften Speicher** über `volumeClaimTemplates`, geordnet gestartet und beendet, geeignet für Datenbanken. Ein **DaemonSet** startet **einen Pod pro Node**, zum Beispiel für Log-Agenten oder den node-exporter."

**F10: Welche Service-Typen gibt es?**
"`ClusterIP` (nur intern, Standard), `NodePort` (Port auf jedem Node), `LoadBalancer` (externer Load Balancer, in der Cloud oder mit MetalLB), `ExternalName` (DNS-Alias) und **Headless** (`clusterIP: None`, für direkte Pod-IPs, zum Beispiel bei StatefulSets). Für HTTP von außen nutzt man **Ingress** (in OpenShift **Routes**)."

**F11: Wie funktionieren Requests und Limits?**
"**Requests** nutzt der Scheduler für die Platzierung und sind die Mindestzusage. **Limits** sind die Obergrenze. Überschreitet ein Container das **CPU-Limit**, wird er **gedrosselt**, beim **Speicher-Limit** wird er mit **OOMKilled** beendet. Daraus ergeben sich die **QoS-Klassen**: Guaranteed (Requests gleich Limits), Burstable und BestEffort. Bei Speicherdruck werden BestEffort-Pods zuerst entfernt."

**F12: Wozu dienen Liveness-, Readiness- und Startup-Probes?**
"**Readiness** entscheidet, ob ein Pod Datenverkehr bekommt (er wird sonst aus den Endpoints genommen). **Liveness** startet einen hängenden Container neu. **Startup** gibt langsam startenden Anwendungen Zeit, bevor Liveness beginnt. Zu strenge Liveness-Probes verursachen unnötige Neustarts."

**F13: Wie führen Sie ein Update ohne Ausfall durch, und wie rollen Sie zurück?**
"Ein **Rolling Update** ersetzt Pods schrittweise (`maxSurge`, `maxUnavailable`). Mit **Readiness-Probes** und **PodDisruptionBudgets** bleibt der Dienst verfügbar. Rollback mit `kubectl rollout undo deployment/<name>` oder `helm rollback`. In einer GitOps-Umgebung mit `git revert`."

**F14: Wie sichern Sie einen Cluster ab (RBAC, Netzwerk, Secrets)?**
"**RBAC** nach dem Prinzip der minimalen Rechte (Roles statt ClusterRoles, ServiceAccounts pro Anwendung), **NetworkPolicies** mit Standard-Verweigerung, **Pod-Sicherheitsvorgaben** (nicht als Root, keine privilegierten Container; in OpenShift **SCC**), **Secrets** nicht im Klartext in Git, **Verschlüsselung im Ruhezustand** für etcd, Images aus einer **vertrauenswürdigen Registry** mit **Schwachstellen-Scan**, und **Audit-Logs**."

**F15: Sind Kubernetes-Secrets sicher?**
"Standardmäßig sind sie nur **Base64-kodiert**, nicht verschlüsselt. Man begrenzt den Zugriff mit RBAC, aktiviert **Verschlüsselung im Ruhezustand** und nutzt externe Lösungen wie **Vault, External Secrets Operator, Sealed Secrets oder SOPS**."

**F16: Wie sichern und stellen Sie einen Cluster wieder her?**
"Das Wichtigste ist **etcd** (Snapshot mit `etcdctl snapshot save`, regelmäßig und **außerhalb des Clusters** gespeichert). Zusätzlich liegen Manifeste in **Git**, und Daten in **PersistentVolumes** werden mit CSI-Snapshots oder Werkzeugen wie **Velero** gesichert. Wichtig ist, die **Wiederherstellung regelmäßig zu testen**. In OpenShift gibt es dafür das Backup-Skript `cluster-backup.sh` auf einem Control-Plane-Node."

**F17: Ein Pod bleibt im Status Pending. Was tun Sie?**
"`kubectl describe pod` und die **Events** lesen. Meist steht dort `FailedScheduling` mit dem Grund: **zu wenig CPU oder RAM**, **Taints** ohne passende Toleration, **Affinity oder nodeSelector** passen nicht, **PVC nicht gebunden** oder **ResourceQuota** erreicht. Danach `kubectl describe node`, `kubectl get pvc`, `kubectl describe quota`."

**F18: Ein Pod steht in CrashLoopBackOff. Wie gehen Sie vor?**
"`kubectl logs <pod> --previous` für die Ausgabe des abgestürzten Containers, `kubectl describe pod` für **Exit-Code** und Events (zum Beispiel 137 = OOMKilled, 1 = Anwendungsfehler). Dann Konfiguration prüfen (ConfigMap, Secret, Umgebungsvariablen), Abhängigkeiten (Datenbank erreichbar?), die **Probes** und die Ressourcen-Limits."

**F19: Ein Node ist NotReady. Was prüfen Sie?**
"`kubectl describe node` (Conditions wie MemoryPressure, DiskPressure, NetworkUnavailable). Dann **auf dem Node**: `systemctl status kubelet`, `journalctl -u kubelet`, Zustand der **Container-Runtime** (`crictl ps`), **Plattenplatz** (`df -h`, `df -i`), Speicher (`free -h`, `dmesg` auf OOM) und Netzwerk zum API-Server. Bei Bedarf Node **cordon und drain**, beheben, `uncordon`."

**F20: Wie führen Sie ein Kubernetes-Update durch?**
"Planung: **Release Notes und Deprecations** lesen, **etcd-Backup**, Kompatibilität der Add-ons prüfen. Minor-Versionen **nacheinander**. Zuerst Control Plane, dann Worker **node-weise**: `cordon`/`drain`, aktualisieren, `uncordon`. **PodDisruptionBudgets** beachten, Monitoring beobachten, Rückfallplan haben. In OpenShift steuert der **Cluster Version Operator** das über Update-Kanäle."

### 9.3 OpenShift

**F21: Was unterscheidet OpenShift von Kubernetes?**
"OpenShift ist eine **Kubernetes-Distribution mit Support von Red Hat** und vielen integrierten Funktionen: **Operatoren** für Plattform und Updates, **RHCOS** als verwaltetes Betriebssystem, **Routes**, **SCC** statt der reinen Pod-Security-Vorgaben, **integrierte Registry und ImageStreams**, **Builds (S2I)**, eingebaute **Authentifizierung**, **Monitoring** und eine **Web-Konsole**. CLI ist `oc`."

**F22: Was sind Security Context Constraints und wann stoßen Sie darauf?**
"SCCs bestimmen, **was ein Pod darf**: UID, Privilegien, Capabilities, Volumes, Host-Zugriffe. Der Standard **`restricted-v2`** verbietet Root und vergibt eine **zufällige UID** aus dem Projektbereich. Images, die als Root laufen oder feste Dateirechte brauchen, scheitern daran. Die Lösung ist, das **Image anzupassen** (beliebige UID, Gruppe `0` mit Schreibrechten, Port über 1024). Nur wenn nötig, gebe ich einem **eigenen ServiceAccount** eine passende SCC, nie pauschal `privileged`."

**F23: Route oder Ingress, was ist der Unterschied?**
"Eine **Route** ist das OpenShift-eigene Objekt und wird vom **HAProxy-Router** bedient. Sie unterstützt **edge, passthrough und re-encrypt**. **Ingress**-Objekte werden von OpenShift ebenfalls unterstützt und intern in Routes umgesetzt. Bei einem 503 prüfe ich zuerst **Service-Endpoints** und die **Readiness** der Pods."

**F24: Was ist ein Operator?**
"Ein Controller mit **Betriebswissen** für eine Anwendung. Er verwaltet sie über **Custom Resources** (Installation, Konfiguration, Update, Backup). In OpenShift installiert und aktualisiert der **OLM** Operatoren über **Subscriptions** und Kanäle. Die Plattform selbst besteht aus **Cluster Operators**, deren Zustand ich mit `oc get co` prüfe."

**F25: Was ist mit DeploymentConfig?**
"`DeploymentConfig` ist seit **OpenShift 4.14 veraltet (deprecated)**. Red Hat empfiehlt das Kubernetes-**`Deployment`**. Bestehende DeploymentConfigs laufen weiter, neue Anwendungen sollten `Deployment` nutzen."

**F26: Wie debuggen Sie ein Problem auf einem OpenShift-Node?**
"`oc get nodes`, `oc describe node`. Mit **`oc debug node/<node>`** und **`chroot /host`** komme ich auf den Node und prüfe `systemctl status kubelet`, `journalctl -u kubelet`, `crictl ps`. Da RHCOS **unveränderlich** ist, ändere ich Einstellungen nicht von Hand, sondern über **MachineConfig**. Für den Support sammle ich Daten mit **`oc adm must-gather`**."

### 9.4 Helm

**F27: Was ist Helm und wozu setzen Sie es ein?**
"Helm ist der **Paketmanager** für Kubernetes. Ein **Chart** bündelt **Templates** und **Standardwerte**, ein **Release** ist eine Installation mit einer **Revisionshistorie**. Ich nutze es, um Software (zum Beispiel Prometheus, Harbor) **reproduzierbar** mit **umgebungsspezifischen Werten** zu installieren und per **Rollback** zurückzugehen."

**F28: Wie funktionieren Updates und Rollbacks in Helm?**
"`helm upgrade --install <release> <chart> -f values.yaml` erzeugt eine neue Revision. Mit `--atomic --wait` wird bei Fehlern automatisch zurückgerollt. `helm history` zeigt die Revisionen, `helm rollback <release> <revision>` stellt eine frühere her."

**F29: Wie gehen Sie mit Werten und Geheimnissen um?**
"Standardwerte im Chart, **umgebungsspezifische Dateien** (`values-prod.yaml`) per `-f`, einzelne Überschreibungen mit `--set`. Die **Reihenfolge** ist Chart-Standard, dann `-f`-Dateien, dann `--set`. **Passwörter nie im Klartext in Git**: SOPS oder helm-secrets, Sealed Secrets, External Secrets oder Vault."

**F30: Ein `helm upgrade` schlägt fehl mit "another operation is in progress". Was tun Sie?**
"Ein früherer Lauf ist hängen geblieben. Ich prüfe `helm history` auf einen Eintrag mit `pending-install`, `pending-upgrade` oder `pending-rollback`, rolle zur letzten guten Revision zurück oder bereinige den hängenden Release-Secret, und starte das Upgrade erneut, mit `--atomic`."

### 9.5 Monitoring und Logging

**F31: Wie funktioniert Prometheus?**
"Prometheus **zieht** (pull) Metriken von **Targets** (`/metrics`) in einem festen Intervall und speichert sie als **Zeitreihen**. Targets werden über **Service Discovery** oder in Kubernetes über **ServiceMonitor** und **PodMonitor** gefunden. Abfragen laufen mit **PromQL**, Regeln erzeugen Alarme, die der **Alertmanager** gruppiert und an Empfänger schickt. **Grafana** visualisiert die Daten."

**F32: Ein neues Target erscheint nicht in Prometheus. Woran kann das liegen?**
"Meist passen **Labels** nicht: Der `ServiceMonitor` erfüllt nicht den `serviceMonitorSelector` der Prometheus-Instanz oder der Namespace wird nicht überwacht, oder der **Portname** im Service stimmt nicht mit dem `port` im ServiceMonitor überein. Ich prüfe **Status → Targets** und **Service Discovery** in der Oberfläche, die Endpoints des Service und NetworkPolicies."

**F33: Was macht einen guten Alarm aus?**
"Er ist **actionable**: Er meldet ein **Problem mit Auswirkung** (Symptom, zum Beispiel Fehlerrate oder Latenz) statt jeder Ursache, hat eine **`for`-Dauer** gegen Flapping, eine **Schwere (severity)**, eine **verständliche Beschreibung** und einen **Verweis auf ein Runbook**. Zu viele Alarme führen zu Alarmmüdigkeit."

### 9.6 Harbor

**F34: Wozu brauchen Sie eine Registry wie Harbor?**
"Harbor ist eine **interne, kontrollierte Registry**: **Zugriffskontrolle (RBAC, LDAP/OIDC)**, **Schwachstellen-Scans** (Trivy), **Signaturprüfung**, **Replikation**, **Retention-Regeln**, **Proxy-Cache** gegen Rate-Limits und als einzige Quelle in **abgeschotteten Netzen**. Es speichert auch **Helm-Charts** als OCI-Artefakte."

**F35: Ein Pod kann ein Image aus Harbor nicht ziehen. Wie gehen Sie vor?**
"`kubectl describe pod` zeigt den Fehler. Bei **`x509: unknown authority`** fehlt das Vertrauen in die CA (in OpenShift `additionalTrustedCA`). Bei **`unauthorized`** ist das **Pull-Secret** falsch, fehlt im Namespace oder der Robot-Account ist abgelaufen oder hat keine Rechte. Bei **`not found`** stimmt Projekt, Name oder Tag nicht."

### 9.7 GitOps

**F36: Was ist GitOps, und warum nutzen Sie es?**
"Der **gewünschte Zustand steht in Git**, ein Agent im Cluster (**Argo CD** oder **Flux**) **zieht** ihn und gleicht **laufend ab**. Vorteile: **Nachvollziehbarkeit** (Git-Historie), **Review** über Pull Requests, **Drift-Erkennung** und **Selbstheilung**, einfacher **Rollback** (`git revert`) und weniger Cluster-Zugangsdaten in Pipelines."

**F37: Wie rollen Sie eine neue Version mit GitOps aus?**
"Die **CI-Pipeline** baut und scannt das Image und pusht es nach **Harbor**. Dann wird die **Version in Git** angepasst (Commit oder Pull Request). Argo CD erkennt die Änderung, zeigt `OutOfSync` und synchronisiert (automatisch oder nach Freigabe). Für Produktion gibt es oft eine **Freigabe** über einen **Pull Request**."

**F38: Eine Application in Argo CD ist dauerhaft OutOfSync. Was tun Sie?**
"Ich schaue mit `argocd app diff` oder in der Oberfläche, **welches Feld** abweicht. Häufig ergänzen Controller oder der API-Server **Standardwerte**. Dann setze ich **`ignoreDifferences`**. Weitere Ursachen: nicht vorhandene **CRDs** (Sync Waves nutzen), fehlende **Rechte im AppProject**, oder jemand ändert Ressourcen von Hand (bei `selfHeal` wird das zurückgesetzt)."

### 9.8 Ansible und Terraform

**F39: Was bedeutet Idempotenz, und warum ist sie wichtig?**
"Ein Lauf mehrfach ausgeführt führt zum **gleichen Ergebnis** und ändert nichts, wenn der Zustand schon stimmt. Bei Ansible nutze ich dafür **Module** statt `command/shell`. Beim zweiten Lauf zeigt der Recap `changed=0`. Das macht Automatisierung sicher wiederholbar."

**F40: Wie strukturieren Sie Ansible-Projekte?**
"**Inventory** (Gruppen, `group_vars`, `host_vars`), **Rollen** für wiederverwendbare Bausteine, **Playbooks** für den Ablauf, **Handler** für Neustarts nur bei Änderungen, **Ansible Vault** für Geheimnisse, **`--check --diff`** vor dem Lauf und **`ansible-lint`**. Für Kubernetes und OpenShift gibt es Collections wie `kubernetes.core` und `redhat.openshift`."

**F41: Terraform oder Ansible, wann nutzen Sie was?**
"**Terraform** beschreibt und **provisioniert Infrastruktur** deklarativ (Netzwerke, VMs, Load Balancer) mit **State**. **Ansible** **konfiguriert** Systeme und Anwendungen (Pakete, Dateien, Dienste). Oft kombiniert: Terraform erstellt die Server, Ansible konfiguriert sie."

**F42: Was ist der Terraform-State, und wie gehen Sie damit um?**
"Der State bildet ab, welche realen Objekte Terraform verwaltet. Er enthält teils **sensible Daten**, gehört nicht ins Git, und liegt bei Teams in einem **Remote-Backend mit Locking** (zum Beispiel S3 mit DynamoDB). Ablauf: `init`, `plan` **immer lesen**, `apply`. Bestehende Objekte übernimmt man mit `terraform import`."

### 9.9 Linux und Git

**F43: Ein Linux-Server ist langsam. Wie analysieren Sie das?**
"Ich prüfe **Load und CPU** (`uptime`, `top`), **Speicher und Swap** (`free -h`, `vmstat`), **Platte** (`df -h`, `df -i`, `iostat -xz`), **Netzwerk** (`ss -s`) und die **Logs** (`journalctl -p err -b`, `dmesg -T`). Dann nehme ich den auffälligen **Prozess** mit `strace` oder `lsof` genauer unter die Lupe. Hoher Load bei geringer CPU deutet auf **I/O-Wait**."

**F44: Wie geben Sie Ihre Git-Arbeitsweise wieder?**
"Feature-Branches, kleine Commits mit klaren Nachrichten, **Pull Requests mit Review**, `main` geschützt. **Merge** für gemeinsame Branches, **Rebase** nur lokal und auf eigenen, nicht geteilten Commits. Fehler bei veröffentlichten Commits behebe ich mit **`git revert`**, bei lokalen Fehlern helfen `git reset` und **`git reflog`**."

### 9.10 Szenariofragen

**F45: Eine Anwendung ist plötzlich nicht erreichbar. Wie gehen Sie vor?**
"Von außen nach innen: 1) Ist der **Fehler reproduzierbar**, wer ist betroffen? 2) **Route/Ingress** und DNS. 3) **Service und Endpoints** (`get endpoints`). 4) **Pods** (`get pods`, `describe`, `logs`). 5) **Anwendung** und Abhängigkeiten (Datenbank, externe Dienste). 6) **Node, Netzwerk, Speicher**. 7) **Änderungen** der letzten Zeit (Deployments, Git-Commits, Zertifikate). Parallel **kommunizieren**, nach dem Vorfall **Ursache und Maßnahmen dokumentieren**."

**F46: Wie planen Sie ein Cluster-Update in einer Produktionsumgebung?**
"Anforderungen und Fenster abstimmen, **Release Notes und Deprecations** prüfen, **Test in einer nicht-produktiven Umgebung**, **Backups** (etcd, Manifeste, Daten), Zustand vorher prüfen (`oc get co`, alle Nodes `Ready`, keine Degraded-Operatoren), schrittweise aktualisieren, **Monitoring** beobachten, **Rückfallplan** und Kommunikation an die Anwender."

**F47: Was tun Sie in den ersten 30 Tagen nach der Übernahme?**
"**Woche 1:** Zugänge, Überblick über Cluster, Umgebungen, Repositories, Pipelines, Monitoring und **bestehende Dokumentation**. **Woche 2:** Routineaufgaben mit dem Vorgänger gemeinsam durchführen, **Risikoliste** (ablaufende Zertifikate, Backups, offene Updates, Kapazität). **Woche 3-4:** eigenständig Tickets bearbeiten, **Dokumentationslücken schließen**, Runbooks ergänzen, mit Schnittstellen (Netzwerk, Sicherheit, Entwicklung) abstimmen."

**F48: Wie dokumentieren Sie?**
"Nah am Code: **README und Runbooks im Git**, **Architekturübersicht**, **Schritt-für-Schritt-Anleitungen** für Routineaufgaben und Notfälle, **Entscheidungsprotokolle**. Dokumentation gehört zur Definition von "fertig", und ich halte sie mit jeder Änderung aktuell."

### 9.11 Zusammenarbeit

**F49: Wie arbeiten Sie mit anderen Teams und Schnittstellen zusammen?**
"Ich kläre **Zuständigkeiten** früh, kommuniziere **transparent** (Tickets, Chat, regelmäßige Abstimmungen) und halte **Absprachen schriftlich** fest. Bei Störungen informiere ich **proaktiv** statt erst auf Nachfrage."

**F50: Wie gehen Sie mit eigenen Fehlern um?**
"Ich melde sie **früh**, stelle zuerst den **Betrieb** wieder her, analysiere die **Ursache ohne Schuldzuweisung** und sorge mit **Automatisierung, Tests oder Dokumentation** dafür, dass es nicht wieder passiert."

---

## 10. Eigene Fragen an das Unternehmen

Gute Fragen zeigen Interesse und klären Wichtiges:

**Rolle und Übergabe**
1. Wie ist die **Übergabe** mit dem ausscheidenden Kollegen geplant, und gibt es eine **Überlappungszeit**?
2. Wie ist der Stand der **Dokumentation** (Runbooks, Architektur)?
3. Welche Aufgaben haben in den **ersten drei Monaten Vorrang**?

**Technik**
4. Welche **OpenShift-/Kubernetes-Version** läuft, und wie viele Cluster und Umgebungen gibt es?
5. **Wo läuft der Cluster** (Bare Metal, VMware, Cloud) und ist er **abgeschottet (air-gapped)** mit interner Registry?
6. Setzen Sie **Argo CD oder Flux** ein, und wo liegen die Repositories?
7. Wie sind **Monitoring und Alarmierung** aufgebaut, und gibt es **Bereitschaftsdienst**?
8. Wie laufen **Updates und Changes** (Change-Prozess, Wartungsfenster)?

**Organisation**
9. Wie groß ist das **Team**, und mit welchen **Schnittstellen** arbeite ich zusammen?
10. Wie läuft die **Sicherheitsüberprüfung** ab, und **ab wann** ist ein Einsatz möglich?
11. Wie sehen die **nächsten Schritte im Bewerbungsprozess** aus (L2, Entscheidungszeitraum)?

---

## 11. Plan bis Donnerstag und Übungen

### 11.1 Wenn du nur zwei Stunden hast: die zehn wichtigsten Punkte

1. **Dein 60-Sekunden-Profil** und zwei **STAR-Beispiele** aus deiner Praxis (Problemlösung, Zusammenarbeit)
2. Unterschiede **OpenShift gegenüber Kubernetes** (Abschnitt 3.2)
3. **SCC** und der typische "läuft als Root"-Fehler (3.3)
4. **Route, Operator, `oc`-Grundbefehle** (3.4, 3.5, 12)
5. **Helm**: Chart, Release, Values, `upgrade --install`, Rollback (4)
6. **Prometheus**: Pull-Modell, ServiceMonitor, Alertmanager (5)
7. **Harbor**: Projekte, Robot-Accounts, Scan, Mirror im abgeschotteten Netz (6)
8. **GitOps**: Prinzip und Ablauf mit Argo CD (7)
9. **Troubleshooting-Reihenfolge** für Pods, Nodes und Services (8.3)
10. **Rahmenfragen**: Sicherheitsüberprüfung, Verfügbarkeit, Gehalt, Deutsch

### 11.2 Zeitplan

| Zeitpunkt | Inhalt | Dauer |
|---|---|---|
| **Heute** | Abschnitte 1 und 2 lesen, Profil und Beispiele schreiben. Abschnitt 3 (OpenShift) und 4 (Helm) durcharbeiten. Übungen A und B | etwa 3-4 Stunden |
| **Morgen** | Abschnitte 5 bis 7 (Prometheus, Harbor, GitOps). Übung C. Fragen aus Abschnitt 9 **laut beantworten** | etwa 3-4 Stunden |
| **Interviewtag** | 30 Minuten: Profil, Zahlen und Rahmenfragen wiederholen. Checkliste (Abschnitt 13). Nichts Neues lernen | etwa 1 Stunde |

### 11.3 Übungen (praktisch, damit du "gemacht" statt "gelesen" sagen kannst)

**Übung A: Helm lokal mit `kind`** (braucht Docker, `kind`, `kubectl`, `helm`):

```bash
kind create cluster --name lab
helm create demo
helm lint demo
helm template demo ./demo | head -50           # gerenderte Manifeste ansehen
helm install demo ./demo
kubectl get all
helm upgrade demo ./demo --set replicaCount=3
helm history demo
helm rollback demo 1
helm uninstall demo
```

**Übung B: OpenShift im Developer Sandbox** (kostenlos, 30 Tage, Red-Hat-Konto):

```bash
# "Copy login command" in der Web-Konsole nutzen, dann:
oc login --token=<token> --server=https://api.<cluster>:6443
oc whoami; oc project
oc create deployment hello --image=docker.io/openshift/hello-openshift     # Beispiel-Image
oc expose deployment hello --port=8080
oc expose service hello
oc get route
oc get pods; oc logs deploy/hello; oc describe pod <pod>
oc get pod <pod> -o yaml | grep openshift.io/scc          # welche SCC wurde verwendet?
oc rollout status deployment/hello; oc rollout undo deployment/hello
```

Der Sandbox-Cluster ist geteilt, du bist kein Cluster-Admin, und Pods werden nach etwa 12 Stunden zurückgesetzt. Zum Kennenlernen von `oc`, Routes, SCC-Verhalten und Logs reicht er.

**Übung C: Monitoring und GitOps auf `kind`**

```bash
# Prometheus und Grafana
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl -n monitoring get pods -w
kubectl -n monitoring port-forward svc/kps-grafana 3000:80
kubectl -n monitoring get secret kps-grafana -o jsonpath="{.data.admin-password}" | base64 -d

# Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Erstelle danach eine `Application` (Abschnitt 7.2) für ein kleines Git-Repository mit einem Deployment, ändere dort die Replikazahl und beobachte, wie Argo CD synchronisiert. Danach ändere sie von Hand im Cluster und beobachte `selfHeal`.

---

## 12. Spickzettel mit Befehlen

| Aufgabe | `kubectl` | `oc` (OpenShift) |
|---|---|---|
| Anmelden | (kubeconfig) | `oc login <api-url> --token=...` |
| Wer bin ich? | `kubectl auth whoami` oder `kubectl config view --minify` | `oc whoami` |
| Namespace/Projekt wechseln | `kubectl config set-context --current --namespace=<ns>` | `oc project <name>` |
| Namespace/Projekt anlegen | `kubectl create namespace <ns>` | `oc new-project <name>` |
| Ressourcen anzeigen | `kubectl get pods -o wide` | `oc get pods -o wide` |
| Details und Events | `kubectl describe pod <pod>` | `oc describe pod <pod>` |
| Logs | `kubectl logs <pod> [-c <container>] [--previous] -f` | `oc logs ...` |
| Shell im Pod | `kubectl exec -it <pod> -- sh` | `oc rsh <pod>` |
| Debug-Pod | `kubectl debug -it <pod> --image=busybox` | `oc debug deploy/<name>` |
| Node-Debug | `kubectl debug node/<node> -it --image=busybox` | `oc debug node/<node>` (dann `chroot /host`) |
| Anwendung von außen erreichbar machen | Ingress | `oc expose service/<name>` (Route) |
| Rollout | `kubectl rollout status/undo deployment/<name>` | `oc rollout status/undo deployment/<name>` |
| Ressourcenverbrauch | `kubectl top pods/nodes` | `oc adm top pods/nodes` |
| Node sperren und leeren | `kubectl cordon/drain/uncordon <node>` | `oc adm cordon/drain/uncordon <node>` |
| Zertifikatsanfragen | `kubectl get csr` / `kubectl certificate approve` | `oc get csr` / `oc adm certificate approve` |
| Plattformzustand | n/a | `oc get co`, `oc get clusterversion`, `oc get mcp` |
| SCC prüfen | n/a | `oc get scc`, `oc describe scc restricted-v2` |
| Diagnosepaket | n/a | `oc adm must-gather` |

**Helm:** `helm repo add|update|search`, `helm show values`, `helm lint`, `helm template`, `helm upgrade --install --atomic --wait`, `helm list -A`, `helm history|rollback|uninstall`, `helm get values|manifest`.

**Argo CD:** `argocd app list|get|diff|sync|history|rollback`.

**Linux:** `systemctl status|restart`, `journalctl -u <dienst> -f`, `ss -tulpn`, `df -h`, `free -h`, `dmesg -T`, `crictl ps|logs`, `getenforce`.

**Zahlen und Begriffe zum Merken**

| Thema | Merksatz |
|---|---|
| SCC | Standard `restricted-v2`: kein Root, zufällige UID |
| DeploymentConfig | Seit OpenShift 4.14 veraltet, `Deployment` nutzen |
| Monitoring | Prometheus **zieht** Metriken (Pull) |
| ServiceMonitor | Labels und Portname müssen passen |
| Helm | Reihenfolge der Werte: Chart, `-f`, `--set` |
| Harbor | Projekte, Robot-Accounts, Trivy-Scan, Replikation, Proxy-Cache |
| GitOps | Git ist die Quelle der Wahrheit, Agent im Cluster zieht |
| Rollback | Helm: `helm rollback`. Kubernetes: `rollout undo`. GitOps: `git revert` |

---

## 13. Checkliste für den Interviewtag

**Vorher**
- [ ] Ausschreibung **nochmal lesen**, Pflichtanforderungen mit deinen Beispielen abgleichen
- [ ] **60-Sekunden-Profil** und **zwei STAR-Beispiele** laut geübt
- [ ] **Gehaltsspanne**, **Kündigungsfrist** und **frühesten Starttermin** parat
- [ ] Klar, was du zu **OpenShift, Helm, Harbor, GitOps** ehrlich sagst (Abschnitt 2.3)
- [ ] **Fragen an das Unternehmen** (Abschnitt 10) ausgewählt, drei bis fünf
- [ ] Technik: Kamera, Mikrofon, Internet, Link zum Gespräch getestet, ruhiger Ort, Wasser
- [ ] Stift und Papier für Notizen
- [ ] Lebenslauf und Ausschreibung griffbereit

**Im Gespräch**
- [ ] **Ruhig und strukturiert** antworten: erst die Kernaussage, dann Details
- [ ] Bei Fachfragen **laut denken** (Vorgehen erklären), das zählt oft mehr als die perfekte Antwort
- [ ] **Ehrlich** bei Lücken, mit Lernplan (Abschnitt 2.3)
- [ ] Rückfragen stellen, wenn eine Frage unklar ist
- [ ] **Notizen** machen (Namen, Ablauf, nächste Schritte)
- [ ] Am Ende **Nächste Schritte und Zeitplan** erfragen

**Nachher**
- [ ] Kurze **Dankes-E-Mail** am selben Tag
- [ ] Offene Themen, bei denen du dich unsicher gefühlt hast, **nacharbeiten** (gut für L2)

Du musst nicht alles wissen. Ein L1-Gespräch prüft vor allem, ob **dein Profil grundsätzlich passt**, ob du **klar kommunizieren** kannst und ob du **ehrlich und lernbereit** bist. Viel Erfolg am Donnerstag!
{% endraw %}
