---
title: "Top 180 DevOps Interview-Fragen & Antworten: Docker, Kubernetes, Terraform, Ansible, Jenkins & GitHub Actions"
date: 2026-12-13 10:00:00 +0100
lang: de
categories: [DevOps, Interview-Vorbereitung]
tags: [devops, interview, docker, kubernetes, terraform, ansible, jenkins, github-actions, architektur]
mermaid: true
---
{% raw %}

> **TL;DR:** Die ultimative Interview-Vorbereitung für **DevOps Engineers & DevOps Architects**: **180 fokussierte Fragen und praxisnahe Antworten** aufgeteilt auf die sechs wichtigsten Kerntechnologien – **Docker (1–30)**, **Kubernetes (31–60)**, **Terraform (61–90)**, **Ansible (91–120)**, **Jenkins (121–150)** und **GitHub Actions (151–180)**.
{: .prompt-info }

## Übersicht der 6 Themenblöcke

```mermaid
flowchart LR
    IQ["180 DevOps Interview<br/>Questions & Answers"]
    IQ --> D["1. Docker<br/>(Fragen 1–30)"]
    IQ --> K["2. Kubernetes<br/>(Fragen 31–60)"]
    IQ --> T["3. Terraform<br/>(Fragen 61–90)"]
    IQ --> A["4. Ansible<br/>(Fragen 91–120)"]
    IQ --> J["5. Jenkins<br/>(Fragen 121–150)"]
    IQ --> G["6. GitHub Actions<br/>(Fragen 151–180)"]
```

---

## 1. Docker – Top 30 Interview-Fragen (Fragen 1–30)

1. **Was ist der Unterschied zwischen einem Docker-Image und einem Container?**
   Ein **Image** ist eine unveränderliche (*read-only*) Vorlage aus Schichten (*Layers*), die Code, Laufzeitumgebung und Abhängigkeiten enthält. Ein **Container** ist eine laufende Instanz eines Images mit einer zusätzlichen beschreibbaren oberen Schicht (*Read-Write Layer*).
2. **Wie unterscheidet sich ein Container von einer virtuellen Maschine (VM)?**
   VMs virtualisieren die Hardware und führen jeweils ein vollständiges Gast-Betriebssystem samt eigenem Kernel aus. Container teilen sich den **Kernel des Host-Betriebssystems** und isolieren Prozesse über Linux-Namespaces und cgroups – dadurch starten sie in Millisekunden und verbrauchen deutlich weniger Ressourcen.
3. **Welche Linux-Kernel-Features ermöglichen Container-Isolation?**
   **Namespaces** (isolieren Sichtbarkeit: `pid`, `net`, `mnt`, `uts`, `ipc`, `user`) und **Control Groups (`cgroups`)** (begrenzen und messen Ressourcen wie CPU, RAM und I/O).
4. **Was bewirken Multi-Stage Builds im `Dockerfile` und warum sind sie Best Practice?**
   Sie trennen Build-Umgebung (Compiler, SDKs, Dev-Dependencies) von der schlanken Produktions-Runtime über mehrere `FROM`-Anweisungen und `COPY --from=builder`. Das reduziert die Image-Größe drastisch und verkleinert die Angriffsfläche (*Attack Surface*).
5. **Was ist der Unterschied zwischen `COPY` und `ADD` im `Dockerfile`?**
   `COPY` kopiert einfach lokale Dateien/Verzeichnisse in das Image. `ADD` kann zusätzlich lokale `.tar`-Archive automatisch entpacken und Remote-URLs laden – daher sollte aus Sicherheits- und Transparenzgründen fast immer `COPY` bevorzugt werden.
6. **Worin unterscheiden sich `CMD` und `ENTRYPOINT`?**
   `ENTRYPOINT` definiert den festen Hauptbefehl, der beim Container-Start immer ausgeführt wird. `CMD` liefert Standardargumente für `ENTRYPOINT` (oder einen Standardbefehl, falls kein `ENTRYPOINT` gesetzt ist) und lässt sich beim `docker run` leicht überschreiben.
7. **Was passiert beim Unterschied zwischen Shell-Form (`CMD app`) und Exec-Form (`CMD ["app"]`)?**
   Die **Exec-Form** startet den Prozess direkt als `PID 1`, sodass OS-Signale wie `SIGTERM` sauber an die Anwendung zugestellt werden (*Graceful Shutdown*). Die **Shell-Form** startet `/bin/sh -c`, was Signale oft verschluckt.
8. **Wie funktioniert der Layer-Cache bei `docker build` und wie optimiert man ihn?**
   Jede Instruktion erzeugt einen Cache-Layer; ändert sich eine Schicht, werden alle nachfolgenden Schichten neu gebaut. Deshalb kopiert man zuerst Paketdateien (`package.json`, `requirements.txt`), installiert Abhängigkeiten und kopiert erst danach den sich häufig ändernden Quellcode.
9. **Wozu dient eine `.dockerignore`-Datei?**
   Sie schließt unnötige oder sensible Dateien (`.git`, `node_modules`, `.env`, Build-Artefakte) vom Build-Kontext aus, beschleunigt den Build und verhindert versehentliches Einbacken von Secrets.
10. **Warum sollte man Container niemals als `root` betreiben?**
    Bei einem Container-Escape hätte ein Prozess als `root` (UID `0`) potenziell Root-Rechte auf dem Host-System. Über `USER 1001` im `Dockerfile` erzwingt man das *Least-Privilege-Prinzip*.
11. **Welche Speicheroptionen gibt es in Docker und wann nutzt man welche?**
    **Volumes** (von Docker unter `/var/lib/docker/volumes` verwaltet – Standard für persistente Datenbanken), **Bind Mounts** (bindet einen konkreten Host-Pfad ein – ideal für lokale Entwicklung) und **`tmpfs` Mounts** (liegen rein im Arbeitsspeicher – gut für flüchtige sensitive Daten).
12. **Welche Standard-Netzwerktreiber bietet Docker?**
    `bridge` (Standard für isolierte Container auf einem Host), `host` (Container nutzt direkt den Host-Netzwerk-Stack ohne NAT), `none` (komplett ohne Netzwerk), `overlay` (Multi-Host-Netzwerk für Docker Swarm) und `macvlan` (weist Containern eigene MAC-Adressen im physischen Netz zu).
13. **Was ist der Unterschied zwischen dem Default-`bridge`-Netzwerk und einem User-Defined `bridge`-Netzwerk?**
    Ein **User-Defined Bridge-Netzwerk** bietet automatische **DNS-Namensauflösung** zwischen Containern über deren Containernamen sowie bessere Isolation, während das Default-`bridge`-Netzwerk nur über IP-Adressen kommuniziert.
14. **Worin liegt der Unterschied zwischen `EXPOSE` im `Dockerfile` und `-p` (`--publish`) bei `docker run`?**
    `EXPOSE` ist primär Dokumentation (und Metadaten für Tools) darüber, auf welchem Port der Container lauscht. Erst `-p 8080:80` veröffentlicht den Port tatsächlich nach außen auf dem Host.
15. **Was ist der Unterschied zwischen `docker stop` und `docker kill`?**
    `docker stop` sendet zuerst `SIGTERM` (für sauberes Beenden) und nach einer Grace Period (Standard: 10 Sekunden) `SIGKILL`. `docker kill` sendet sofort `SIGKILL`.
16. **Was sind Dangling Images und wie räumt man ungenutzte Ressourcen auf?**
    Dangling Images sind ungetaggte (`<none>:<none>`) Zwischen- oder Vorgänger-Layer. Mit `docker image prune` löscht man diese; mit `docker system prune -a --volumes` entfernt man alle ungenutzten Container, Netzwerke, Images und Volumes.
17. **Wie analysiert man einen Container, der sofort nach dem Start abstürzt?**
    Zuerst `docker ps -a` (Exit-Code prüfen, z. B. `137` für OOMKilled, `1` für App-Fehler), dann `docker logs <container>` und `docker inspect <container>` für Konfiguration und State-Details.
18. **Was bedeutet Exit Code `137` vs. Exit Code `143`?**
    `137` ($128 + 9$) bedeutet Beendigung durch `SIGKILL` (häufig der Linux OOM-Killer bei Speichermangel). `143` ($128 + 15$) bedeutet geordnetes Beenden durch `SIGTERM`.
19. **Wie begrenzt man CPU- und Speicherverbrauch eines Containers?**
    Über Flags wie `--memory="512m" --memory-swap="512m" --cpus="1.5"` beim `docker run` oder unter `deploy.resources.limits` in Docker Compose.
20. **Was ist ein `HEALTHCHECK` im `Dockerfile`?**
    Eine periodische Prüfung (z. B. `curl -f http://localhost:8080/health || exit 1`), mit der Docker den Container-Zustand als `healthy` oder `unhealthy` markiert.
21. **Was sind Distroless- oder Scratch-Images und welche Vor- und Nachteile haben sie?**
    Sie enthalten weder Shell (`/bin/sh`), Paketmanager noch OS-Tools – nur die Anwendung und ihre minimalen Laufzeitbibliotheken. Vorteil: minimale Größe und kaum CVEs. Nachteil: Debugging im Container per `docker exec -it ... sh` ist nicht direkt möglich (man nutzt stattdessen Ephemeral Debug Container).
22. **Wie verhindert man, dass Secrets beim `docker build` in Image-Layern hängen bleiben?**
    Niemals `ARG` oder `ENV` für Passwörter nutzen (sichtbar über `docker history`). Stattdessen **BuildKit Secret Mounts** (`RUN --mount=type=secret,id=npmrc ...`) verwenden.
23. **Was ist Docker Buildx?**
    Ein erweitertes Build-CLI-Plugin auf Basis von BuildKit, das unter anderem Multi-Architektur-Images (`linux/amd64`, `linux/arm64`) in einem Durchlauf baut.
24. **Wofür steht Content Trust / Image-Signierung in Docker?**
    Mit Docker Content Trust (DCT) oder modernen Werkzeugen wie **Cosign (Sigstore)** werden Images kryptografisch signiert, sodass nur verifizierte Images aus vertrauenswürdigen Pipelines deployt werden.
25. **Was ist der Unterschied zwischen `docker compose up` und `docker compose run`?**
    `up` startet und orchestriert den gesamten definierten Multi-Container-Stack inklusive Netzwerken und Volumes. `run` startet einen einzelnen One-Off-Befehl (z. B. Datenbank-Migrationen) in einem neuen Container.
26. **Wie funktioniert `depends_on` mit `condition: service_healthy` in Docker Compose?**
    Es sorgt dafür, dass ein abhängiger Service (z. B. Backend) erst dann gestartet wird, wenn der `HEALTHCHECK` des Ziel-Services (z. B. Datenbank) erfolgreich `healthy` meldet.
27. **Welche Logging-Treiber nutzt Docker standardmäßig und wie vermeidet man volle Festplatten?**
    Standard ist `json-file` ohne Größenlimit. In Produktion konfiguriert man Log-Rotation (`max-size: "10m"`, `max-file: "3"`) oder leitet Logs direkt an Fluentd, Loki oder CloudWatch weiter.
28. **Was macht das Flag `--init` bei `docker run`?**
    Es startet einen schlanken Init-Prozess (`tini`) als `PID 1`, der Zombie-Prozesse aufräumt und Signale zuverlässig an Kindprozesse weiterleitet.
29. **Was ist ein Read-Only Root Filesystem (`--read-only`) in Docker?**
    Es mountet das Container-Dateisystem schreibgeschützt, sodass Angreifer keine Schadsoftware nachladen oder Binaries manipulieren können; benötigte Schreibpfade werden gezielt über `tmpfs` eingebunden.
30. **Architektur-Frage: Wie verkleinerst du ein 1,2 GB großes Node.js- oder Java-Image auf unter 150 MB?**
    1. Multi-Stage Build nutzen, 2. auf ein schlankes Base-Image (`alpine`, `slim` oder `distroless`) wechseln, 3. Dev-Dependencies und Paket-Caches (`npm cache clean`, `--no-cache-dir`) im selben `RUN`-Layer entfernen und 4. `.dockerignore` sauber pflegen.

---

## 2. Kubernetes – Top 30 Interview-Fragen (Fragen 31–60)

31. **Welche Komponenten gehören zur Kubernetes Control Plane und welche zu den Worker Nodes?**
    **Control Plane:** `kube-apiserver` (zentrale Schnittstelle), `etcd` (verteilter Key-Value-Store für den Cluster-Zustand), `kube-scheduler` (weist Pods Nodes zu) und `kube-controller-manager` (Reconciliation Loops). **Worker Nodes:** `kubelet` (Agent auf jedem Node), `kube-proxy` (Netzwerkregeln/Service-Routing) und die Container Runtime (`containerd`).
32. **Beschreibe Schritt für Schritt, was passiert, wenn du `kubectl apply -f deployment.yaml` ausführst.**
    `kubectl` sendet das Manifest an den `kube-apiserver` → Authentifizierung, Autorisierung (RBAC) und Admission Controllers prüfen die Anfrage → Zustand wird in `etcd` gespeichert → Deployment-Controller erstellt ein `ReplicaSet` → ReplicaSet-Controller erstellt die `Pod`-Objekte → `kube-scheduler` weist den Pods geeignete Worker Nodes zu → `kubelet` auf dem Ziel-Node zieht das Image über `containerd` und startet den Container.
33. **Was ist der Unterschied zwischen einem Pod, einem ReplicaSet und einem Deployment?**
    Ein **Pod** ist die kleinste deploybare Einheit (ein oder mehrere eng gekoppelte Container). Ein **ReplicaSet** stellt sicher, dass stets eine definierte Anzahl identischer Pod-Replicas läuft. Ein **Deployment** verwaltet ReplicaSets deklarativ und ermöglicht Rolling Updates sowie Rollbacks.
34. **Wann nutzt man ein `StatefulSet` statt eines `Deployments`?**
    Bei zustandsbehafteten Anwendungen (z. B. Datenbanken, Kafka, ZooKeeper), die **stabile Netzwerk-Identitäten** (`pod-0`, `pod-1`), **dedizierten persistenten Speicher pro Pod** (`volumeClaimTemplates`) und eine geordnete Start-/Stopp-Reihenfolge benötigen.
35. **Wofür wird ein `DaemonSet` eingesetzt?**
    Es stellt sicher, dass auf jedem (oder jedem ausgewählten) Worker Node genau eine Instanz eines Pods läuft – typisch für Log-Collectoren (Fluent Bit), Monitoring-Agenten (Node Exporter) oder CNI-Netzwerk-Plugins.
36. **Wie unterscheiden sich `ClusterIP`, `NodePort`, `LoadBalancer` und `Ingress`?**
    `ClusterIP` macht einen Service nur cluster-intern erreichbar. `NodePort` öffnet einen statischen Port (`30000–32767`) auf jedem Node. `LoadBalancer` provisioniert einen externen Cloud-Load-Balancer. **Ingress** ist kein Service-Typ, sondern eine Layer-7-Routing-Schicht (HTTP/HTTPS), die Pfad-/Host-basiertes Routing und TLS-Terminierung über einen einzigen Load Balancer bündelt.
37. **Erkläre den Unterschied zwischen `startupProbe`, `readinessProbe` und `livenessProbe`.**
    `startupProbe` schützt langsam startende Container während der Initialisierung. `readinessProbe` entscheidet, ob ein Pod Traffic vom Service erhält. `livenessProbe` prüft, ob der Container intern noch lebt – bei Fehlschlag wird der Container neu gestartet.
38. **Was sind `requests` und `limits` bei Ressourcen und welche QoS-Klassen entstehen daraus?**
    `requests` sind garantierte Mindestressourcen für das Scheduling; `limits` sind die harte Obergrenze. Daraus ergeben sich die Quality-of-Service-Klassen **`Guaranteed`** (`requests == limits`), **`Burstable`** (`requests < limits`) und **`BestEffort`** (keine Angaben – wird bei Node-Speicherdruck zuerst verdrängt).
39. **Wie funktioniert das Troubleshooting bei einem Pod im Status `CrashLoopBackOff`?**
    `kubectl describe pod <name>` für Events und Exit-Codes prüfen, anschließend `kubectl logs <name> --previous` für die Logs des abgestürzten Containers aufrufen und auf fehlende Umgebungsvariablen, falsche Startbefehle oder fehlgeschlagene Probes prüfen.
40. **Wie behebst du `OOMKilled` (Exit Code `137`) in Kubernetes?**
    Speicherbedarf per `kubectl top pod` analysieren, `resources.limits.memory` erhöhen und bei Laufzeitumgebungen wie der JVM (`-XX:MaxRAMPercentage=75.0`) das Heap-Limit an das Container-Limit anpassen.
41. **Was sind die häufigsten Ursachen für `ImagePullBackOff`?**
    Tippfehler im Image-Namen oder Tag, fehlendes `imagePullSecret` für private Registries, fehlende IAM-Berechtigung auf den Worker Nodes (z. B. AWS ECR) oder blockierter Egress-Netzwerkzugriff.
42. **Worin unterscheiden sich `ConfigMap` und `Secret`?**
    Beide trennen Konfiguration vom Container-Image. `ConfigMaps` speichern unkritische Daten im Klartext; `Secrets` sind für sensible Daten gedacht, werden standardmäßig nur Base64-kodiert gespeichert und sollten über **Encryption at Rest in `etcd`** sowie externe Secret-Manager (ESO, Vault) abgesichert werden.
43. **Wie funktionieren `PersistentVolume` (PV), `PersistentVolumeClaim` (PVC) und `StorageClass` zusammen?**
    Ein **PVC** ist die Speicheranforderung eines Pods; ein **PV** ist die konkrete Speicherressource. Über eine **`StorageClass`** provisioniert Kubernetes das passende Cloud-Volume (z. B. AWS EBS) automatisch und dynamisch (*Dynamic Provisioning*).
44. **Was sind `Taints` und `Tolerations` sowie `Node Affinity`?**
    `Taints` auf Nodes stoßen Pods ab, sofern diese keine passende `Toleration` besitzen (z. B. für dedizierte GPU- oder System-Nodes). `Node Affinity` zieht Pods hingegen gezielt auf Nodes mit bestimmten Labels.
45. **Wie arbeitest du mit `PodDisruptionBudgets` (PDB)?**
    Ein PDB definiert die Mindestanzahl (`minAvailable`) oder maximal erlaubte Anzahl nicht verfügbarer Pods (`maxUnavailable`) während freiwilliger Wartungsarbeiten wie Node-Drains (`kubectl drain`) oder Cluster-Upgrades.
46. **Wie skaliert Kubernetes auf Pod- und Node-Ebene gleichzeitig?**
    Der **Horizontal Pod Autoscaler (HPA)** erhöht die Anzahl der Pod-Replicas anhand von Metriken. Reicht die Node-Kapazität für neue Pods nicht mehr aus (`Pending`), provisioniert der **Cluster Autoscaler** (oder **Karpenter**) neue Worker Nodes.
47. **Was passiert bei einem Zero-Downtime-Rolling-Update in Kubernetes?**
    Mit `maxUnavailable: 0`, `maxSurge: 1`, einer sauberen `readinessProbe` und einem `preStop`-Hook (z. B. `sleep 5`, damit laufende Requests vor `SIGTERM` abgeschlossen werden) wird kein aktiver Client-Request unterbrochen.
48. **Wie funktioniert RBAC in Kubernetes?**
    Über **Subjects** (User, Group, `ServiceAccount`), **Roles / ClusterRoles** (erlaubte Verben wie `get`, `list`, `create` auf Ressourcen) und **RoleBindings / ClusterRoleBindings** (Verknüpfung zwischen Subject und Rolle).
49. **Was bewirkt eine `NetworkPolicy` in Kubernetes?**
    Sie wirkt wie eine Firewall auf Pod-Ebene (Layer 3/4) und steuert Ingress- und Egress-Traffic anhand von Pod- und Namespace-Labels (vorausgesetzt, das CNI-Plugin wie Calico oder Cilium unterstützt NetworkPolicies).
50. **Was sind Init Containers und Sidecar Containers?**
    **Init Containers** laufen vor dem Hauptcontainer nacheinander ab (z. B. Warten auf eine Datenbank oder Schema-Migration). **Sidecar Containers** laufen parallel im selben Pod und erweitern den Hauptcontainer (z. B. Envoy-Proxy im Service Mesh oder Log-Forwarder).
51. **Was ist der Unterschied zwischen `kubectl drain`, `kubectl cordon` und `kubectl uncordon`?**
    `cordon` markiert einen Node als unschedulable (keine neuen Pods). `drain` markiert den Node als unschedulable **und** evakuiert bestehende Pods geordnet auf andere Nodes. `uncordon` gibt den Node wieder für Scheduling frei.
52. **Wie funktioniert DNS-Auflösung innerhalb eines Kubernetes-Clusters?**
    **CoreDNS** vergibt für jeden Service automatisch einen DNS-Eintrag nach dem Schema `<service-name>.<namespace>.svc.cluster.local`.
53. **Was sind Custom Resource Definitions (CRDs) und Operators?**
    CRDs erweitern die Kubernetes-API um eigene Ressourcentypen (z. B. `Application` bei Argo CD). Ein **Operator** kombiniert CRDs mit einem Custom Controller, der domänenspezifisches Betriebswissen (Backups, Failover, Upgrades) automatisiert.
54. **Wie funktioniert `etcd` und warum ist ein Backup so kritisch?**
    `etcd` speichert den gesamten deklarativen Zustand des Clusters über den Raft-Konsens-Algorithmus (daher immer ungerade Node-Anzahl wie 3 oder 5). Ohne `etcd`-Snapshot sind bei einem Totalausfall der Control Plane alle Cluster-Konfigurationen verloren.
55. **Was ist der Unterschied zwischen Helm und Kustomize?**
    **Helm** ist ein Paketmanager mit Go-Templates, Versionierung und Chart-Releases. **Kustomize** ist nativ in `kubectl` integriert und passt YAML-Manifeste template-frei über `base` und `overlays` (Patches) an.
56. **Wie funktioniert GitOps mit Argo CD oder Flux?**
    Ein Git-Repository bildet die *Single Source of Truth*. Ein Agent im Cluster vergleicht kontinuierlich den Soll-Zustand in Git mit dem Ist-Zustand im Cluster und gleicht Abweichungen (*Drift*) automatisch aus (*Self-Healing*).
57. **Wofür steht IRSA (IAM Roles for Service Accounts) bzw. EKS Pod Identity auf AWS?**
    Es verknüpft einen Kubernetes-`ServiceAccount` über OIDC mit einer dedizierten AWS IAM-Rolle, sodass einzelne Pods feingranulare AWS-Rechte erhalten, ohne den gesamten Worker Node mit breiten Rechten auszustatten.
58. **Was sind Pod Security Standards (PSS)?**
    Die integrierte Nachfolgelösung für PodSecurityPolicies mit drei Stufen (`privileged`, `baseline`, `restricted`), die auf Namespace-Ebene privilegierte Container oder Root-User blockieren kann.
59. **Was ist ein Service Mesh (z. B. Istio, Linkerd) und wann lohnt es sich?**
    Eine dedizierte Infrastrukturschicht für Service-zu-Service-Kommunikation mit automatischem **mTLS**, feingranularem Traffic-Splitting (Canary) und tiefen Observability-Metriken – sinnvoll ab einer größeren Anzahl an Microservices.
60. **Architektur-Frage: Wie gestaltest du ein hochverfügbares Produktions-Deployment in Kubernetes?**
    Mindestens 2–3 Replicas verteilt über verschiedene Availability Zones (`topologySpreadConstraints`), `PodDisruptionBudget`, `readinessProbe` + `livenessProbe`, HPA, definierte `requests`/`limits`, `NetworkPolicies` und deklaratives GitOps-Deployment.

---

## 3. Terraform – Top 30 Interview-Fragen (Fragen 61–90)

61. **Was ist Infrastructure as Code (IaC) und wie unterscheidet sich deklaratives von imperativem IaC?**
    IaC verwaltet Infrastruktur über versionierte Code-Dateien. **Deklaratives IaC** (Terraform) beschreibt den gewünschten Zielzustand, während **imperatives IaC** (Skripte) die einzelnen Ausführungsschritte vorgibt.
62. **Erkläre den Core-Workflow von Terraform (`init`, `plan`, `apply`, `destroy`).**
    `terraform init` lädt Provider-Plugins und initialisiert das Backend; `terraform plan` vergleicht Code, State und reale Cloud-API und zeigt Änderungen an; `terraform apply` setzt den Plan um; `terraform destroy` baut alle verwalteten Ressourcen kontrolliert ab.
63. **Wozu dient die `terraform.tfstate`-Datei?**
    Der State verknüpft die Ressourcen-IDs in der Code-Konfiguration mit den real existierenden Cloud-Ressourcen, speichert Metadaten sowie Abhängigkeiten und ermöglicht schnelle Diff-Berechnungen.
64. **Warum sollte der Terraform State niemals lokal im Git-Repository gespeichert werden?**
    Der State enthält oft sensible Werte (Passwörter, Keys) im Klartext und führt bei Teamarbeit ohne zentrales Locking sofort zu Race Conditions und korrupten Zuständen.
65. **Wie konfigurierst du Remote State und State Locking auf AWS?**
    Über das **`s3`-Backend** mit aktivierter Versionierung, Server-Side Encryption (`encrypt = true`) und State Locking (`use_lockfile = true` in modernen Terraform-Versionen oder über eine DynamoDB-Tabelle).
66. **Was passiert bei State Drift und wie behebst du ihn?**
    Drift entsteht, wenn Ressourcen manuell in der Cloud-Konsole geändert werden. Mit `terraform plan` (oder `-refresh-only`) erkennt man die Abweichung und entscheidet, ob man den manuellen Eingriff per `terraform apply` überschreibt oder den Code anpasst.
67. **Was ist der Unterschied zwischen `count` und `for_each` in Terraform?**
    `count` erzeugt Ressourcen anhand einer Ganzzahl und indiziert sie über Listenpositionen (`[0]`, `[1]`) – wird ein Element in der Mitte entfernt, werden nachfolgende Ressourcen neu erstellt. **`for_each`** nutzt eindeutige Map- oder Set-Keys (`["web"]`, `["api"]`) und ist deutlich stabiler.
68. **Worin unterscheiden sich `resource`- und `data`-Blöcke?**
    Ein `resource`-Block erstellt, aktualisiert und verwaltet neue Infrastruktur. Ein `data`-Block liest nur Informationen bereits bestehender Ressourcen aus (z. B. aktuelle AMI-ID oder bestehende VPC).
69. **Was ist der Unterschied zwischen `variables.tf`, `locals` und `outputs.tf`?**
    `variables` sind parametrisierbare Eingabewerte von außen; `locals` sind interne berechnete Hilfswerte zur Vermeidung von Wiederholungen; `outputs` exportieren Werte nach außen (z. B. für andere Module oder CI/CD).
70. **Wie funktionieren Terraform-Module und warum sind sie wichtig?**
    Module bündeln zusammengehörige Ressourcen (z. B. VPC, EKS, RDS) zu wiederverwendbaren, gekapselten Bausteinen mit klar definierten Inputs und Outputs.
71. **Wofür verwendet man `lifecycle`-Meta-Argumente (`create_before_destroy`, `prevent_destroy`, `ignore_changes`)?**
    `create_before_destroy` erstellt Ersatzressourcen vor dem Löschen (Zero-Downtime); `prevent_destroy` schützt kritische Datenbanken vor versehentlichem Löschen; `ignore_changes` ignoriert externe Änderungen bestimmter Attribute (z. B. durch Autoscaling geänderte Replicas).
72. **Wie funktioniert die Reihenfolge der Ressourcenerstellung in Terraform (`depends_on`)?**
    Terraform baut automatisch einen **Dependency Graph (DAG)** aus impliziten Referenzen auf; `depends_on` nutzt man nur für versteckte Abhängigkeiten ohne direkte Attribut-Referenz.
73. **Was ist die `.terraform.lock.hcl`-Datei und gehört sie ins Git-Repository?**
    Ja, sie fixiert die exakten Versionen und kryptografischen Hashes der verwendeten Provider-Plugins, sodass alle Teammitglieder und CI-Pipelines identische Provider nutzen.
74. **Wie trennst du Umgebungen (`dev`, `staging`, `prod`) sauber in Terraform?**
    Entweder über getrennte Verzeichnisse (`environments/dev`, `environments/prod`) mit eigenen State-Dateien und IAM-Rollen (geringster *Blast Radius*) oder über Terraform Workspaces für identische Umgebungsstrukturen.
75. **Was bewirkt `terraform import` (bzw. der deklarative `import`-Block)?**
    Er übernimmt bereits manuell erstellte Cloud-Ressourcen in den Terraform State, ohne sie neu zu erstellen.
76. **Wofür steht `terraform state mv` und `terraform state rm`?**
    `state mv` benennt Ressourcen im State um oder verschiebt sie in ein Modul, ohne sie in der Cloud neu zu bauen (alternativ über den `moved`-Block). `state rm` entfernt eine Ressource aus der Terraform-Verwaltung, ohne sie in der Cloud zu löschen.
77. **Wie ersetzt man eine einzelne fehlerhafte Ressource gezielt (`-replace`)?**
    Mit `terraform apply -replace="aws_instance.web"` (ersetzt das veraltete `terraform taint`) wird genau diese Ressource beim nächsten Apply neu erstellt.
78. **Wie geht man mit sensiblen Variablen in Terraform um?**
    Variablen und Outputs mit `sensitive = true` markieren (maskiert CLI-Ausgaben), Secrets niemals hardcoden, sondern zur Laufzeit über Environment-Variablen (`TF_VAR_...`) oder Secret-Manager (`aws_secretsmanager_secret_version`) beziehen.
79. **Was sind Dynamic Blocks (`dynamic`) in Terraform?**
    Sie generieren verschachtelte Konfigurationsblöcke (z. B. mehrere `ingress`-Regeln in einer Security Group) dynamisch aus einer Liste oder Map.
80. **Worin unterscheiden sich `provisioner` (`local-exec`, `remote-exec`) und Configuration Management?**
    Provisioner sind laut HashiCorp nur ein *Last Resort*, da sie nicht idempotent sind und nicht im State getrackt werden. Für Server-Konfiguration nutzt man besser **Ansible** oder vorgebaute Images (**Packer**).
81. **Was ist der Unterschied zwischen `null_resource` und `terraform_data`?**
    `terraform_data` ist die moderne, integrierte Nachfolgeressource für `null_resource` (ab Terraform 1.4), die keinen externen `null`-Provider benötigt und `triggers_replace` unterstützt.
82. **Wie testet und validiert man Terraform-Code vor dem Merge?**
    Mit `terraform fmt -check`, `terraform validate`, statischen Security-Scannern (**Trivy / tfsec**, **Checkov**), Policy-as-Code (**OPA / Sentinel**) und automatischem `terraform plan` im Pull Request.
83. **Was sind Provider-Aliase (`alias`) und wann braucht man sie?**
    Wenn man innerhalb derselben Konfiguration Ressourcen in mehreren AWS-Regionen (z. B. `eu-central-1` für die App und `us-east-1` für CloudFront-Zertifikate) oder mehreren AWS-Accounts ausrollt.
84. **Wie funktioniert Authentifizierung in Terraform CI/CD ohne statische Cloud-Keys?**
    Über **OpenID Connect (OIDC)** (z. B. GitHub Actions → AWS IAM Role), wodurch kurzlebige Session-Tokens ausgestellt werden.
85. **Was ist `Terragrunt` und welches Problem löst es?**
    Ein Thin-Wrapper um Terraform, der Konfigurationen über viele Umgebungen und Module hinweg **DRY** (*Don't Repeat Yourself*) hält und Abhängigkeiten zwischen mehreren State-Files orchestriert.
86. **Was passiert, wenn `terraform apply` mitten in der Ausführung abbricht?**
    Alle bis dahin erfolgreich erstellten Ressourcen sind bereits im State gespeichert; nach Behebung des Fehlers setzt ein erneutes `terraform apply` genau an den fehlenden Ressourcen an.
87. **Was bedeutet „Blast Radius“ in Terraform und wie minimiert man ihn?**
    Der maximale Schaden, den ein fehlerhaftes `apply` anrichten kann. Man minimiert ihn, indem man Basis-Infrastruktur (VPC, IAM, Datenbanken) in eigene State-Files trennt statt alles in einem riesigen Monolithen zu halten.
88. **Wie nutzt man `try()` und `coalesce()` in Terraform-Ausdrücken?**
    `try()` wertet Ausdrücke der Reihe nach aus und gibt den ersten Wert ohne Fehler zurück; `coalesce()` liefert den ersten nicht-null/nicht-leeren Wert – ideal für optionale Modul-Attribute.
89. **Was ist der Unterschied zwischen OpenTofu und Terraform?**
    OpenTofu ist ein Open-Source-Fork von Terraform unter der Linux Foundation (MPL-2.0-Lizenz), der kompatibel zu HCL-Konfigurationen ist und eigene Features wie native Client-Side State-Verschlüsselung bietet.
90. **Architektur-Frage: Wie baust du eine sichere, automatisierte Terraform-Pipeline für ein Team auf?**
    Remote S3 State + Locking, modulare Struktur, Pull-Request-Workflow mit `fmt`, `validate`, `trivy config` und `terraform plan` als PR-Kommentar, OIDC-Auth mit Least-Privilege-IAM-Rollen und manuelles Approval vor `apply` auf `prod`.

---

## 4. Ansible – Top 30 Interview-Fragen (Fragen 91–120)

91. **Was ist Ansible und wodurch unterscheidet es sich von Puppet oder Chef?**
    Ansible ist ein agentenloses Automatisierungs- und Configuration-Management-Werkzeug auf Python-Basis. Im Gegensatz zu Puppet/Chef benötigt es **keinen installierten Agenten** auf den Zielsystemen, sondern verbindet sich direkt per **SSH** (Linux) oder **WinRM** (Windows).
92. **Was bedeutet Idempotenz in Ansible und warum ist sie so entscheidend?**
    Idempotenz bedeutet, dass ein Playbook beliebig oft ausgeführt werden kann und das Zielsystem immer exakt in denselben Soll-Zustand bringt – ohne bei wiederholter Ausführung doppelte Einträge zu erzeugen oder unnötige Änderungen vorzunehmen.
93. **Was ist ein Inventory in Ansible und welche Arten gibt es?**
    Das Inventory definiert die verwalteten Ziel-Hosts und Host-Gruppen. Es gibt **statische Inventories** (INI- oder YAML-Dateien) und **dynamische Inventories** (Plugins, die aktive Server live aus AWS EC2, Azure oder VMware abfragen).
94. **Erkläre den Unterschied zwischen Ad-hoc-Befehlen, Playbooks und Roles.**
    **Ad-hoc-Befehle** (`ansible all -m ping`) sind einmalige Schnellbefehle; **Playbooks** sind deklarative YAML-Dateien mit strukturierten Tasks; **Roles** kapseln Tasks, Handlers, Templates, Variablen und Dateien in einer wiederverwendbaren Verzeichnisstruktur.
95. **Wie sieht die Standard-Verzeichnisstruktur einer Ansible Role aus?**
    `tasks/`, `handlers/`, `templates/`, `files/`, `vars/`, `defaults/`, `meta/` (jeweils mit einer `main.yml`).
96. **Worin liegt der Unterschied zwischen `defaults/main.yml` und `vars/main.yml` in einer Role?**
    `defaults` hat die **niedrigste Priorität** in Ansible und ist dafür gedacht, leicht durch Inventory- oder Playbook-Variablen überschrieben zu werden. `vars` hat eine sehr hohe Priorität für interne Rollen-Konstanten.
97. **Wozu dienen `handlers` in Ansible und wann werden sie ausgeführt?**
    Handlers sind spezielle Tasks (z. B. `Restart nginx`), die nur dann ausgeführt werden, wenn ein regulärer Task sie per `notify` auslöst – und zwar **nur wenn der Task tatsächlich eine Änderung (`changed`) durchgeführt hat**, gebündelt am Ende des Plays.
98. **Wie sicherst du Passwörter und API-Keys in Ansible ab (`Ansible Vault`)?**
    Mit `ansible-vault encrypt secrets.yml` oder `ansible-vault encrypt_string` werden sensible Variablen mit AES-256 verschlüsselt im Git-Repository gespeichert und zur Laufzeit über `--vault-password-file` entschlüsselt.
99. **Was ist der Unterschied zwischen `copy`, `template` und `lineinfile`?**
    `copy` überträgt unveränderte Dateien; `template` rendert **Jinja2-Templates** (`.j2`) mit dynamischen Variablen und Bedingungen; `lineinfile` fügt einzelne Zeilen in bestehenden Konfigurationsdateien hinzu oder ersetzt sie gezielt.
100. **Was sind Ansible Facts (`gather_facts`) und wie nutzt man sie?**
     Facts sind Systeminformationen (OS-Version, IP-Adressen, CPU-Kerne, RAM), die das `setup`-Modul zu Beginn eines Plays automatisch sammelt und als Variablen (`ansible_os_family`, `ansible_default_ipv4.address`) bereitstellt.
101. **Wie beschleunigst du die Ausführung großer Ansible-Playbooks?**
     SSH-Pipelining und ControlPersist aktivieren, `forks` in `ansible.cfg` erhöhen (z. B. `forks = 20`), Fact-Caching nutzen (oder `gather_facts: false` setzen, wenn Facts nicht gebraucht werden) und `free`-Strategie einsetzen.
102. **Was ist der Unterschied zwischen `import_tasks` (statisch) und `include_tasks` (dynamisch)?**
     `import_tasks` wird bereits beim Parsen des Playbooks vorab verarbeitet (Tags und `when` gelten für alle enthaltenen Tasks); `include_tasks` wird erst zur Laufzeit ausgewertet (ideal für Schleifen mit `loop`).
103. **Wie steuerst du Rollouts ohne Ausfallzeit in Ansible (`serial` und `max_fail_percentage`)?**
     Mit `serial: 2` (oder `serial: "25%"`) führt Ansible das Playbook schrittweise auf kleinen Teilmengen von Servern aus (Rolling Update), und `max_fail_percentage` stoppt den Rollout automatisch bei zu vielen Fehlern.
104. **Was bewirkt `delegate_to` in einem Task?**
     Der Task wird im Kontext des aktuellen Hosts ausgeführt, läuft aber physisch auf einem anderen Ziel (z. B. `delegate_to: localhost` für einen API-Call oder `delegate_to: loadbalancer` zum Ausbuchen eines Nodes vor Wartung).
105. **Worin unterscheiden sich `command`, `shell` und spezialisierte Module (`apt`, `service`, `user`)?**
     Spezialisierte Module sind nativ idempotent und sicher. `command` führt Befehle ohne Shell-Interpreter aus; `shell` nutzt `/bin/sh` (erlaubt Pipes `|` und Umleitungen `>`), sollte aber wegen mangelnder Idempotenz nur mit `creates`/`removes` oder `changed_when` eingesetzt werden.
106. **Wie steuerst du Fehlerbehandlung und Status-Erkennung in Tasks (`failed_when`, `changed_when`, `ignore_errors`, `block/rescue/always`)?**
     `changed_when` definiert exakt, wann ein Task als `changed` gilt; `failed_when` definiert eigene Fehlerbedingungen; `block / rescue / always` bietet strukturierte `try / catch / finally`-Fehlerbehandlung.
107. **Was sind `Tags` in Ansible und wie setzt man sie ein?**
     Mit `tags: [nginx, config]` lassen sich einzelne Abschnitte eines großen Playbooks gezielt per `--tags config` ausführen oder per `--skip-tags` überspringen.
108. **Wie testest du Ansible-Änderungen vorab, ohne das Zielsystem zu verändern?**
     Mit `--check` (Dry-Run) und `--diff` (zeigt genaue Dateiänderungen bei Templates/Config-Dateien an).
109. **Was ist `Molecule` im Ansible-Umfeld?**
     Ein Test-Framework für Ansible Roles, das Rollen automatisch in isolierten Docker-Containern oder VMs ausführt und mit Idempotenz-Checks sowie Testinfra/Ansible-Assertions verifiziert.
110. **Wofür steht `ansible-lint`?**
     Ein statisches Analyse-Tool, das Playbooks und Roles auf Best Practices, veraltete Syntax, fehlende Namen und potenzielle Sicherheitsrisiken prüft.
111. **Was ist der Unterschied zwischen `host_vars` und `group_vars`?**
     `group_vars/<gruppenname>.yml` definiert Variablen für alle Hosts einer Gruppe (z. B. `webservers`), während `host_vars/<hostname>.yml` spezifische Werte für einen einzelnen Server festlegt und höhere Priorität hat.
112. **Wie funktioniert Privilege Escalation (`become`) in Ansible?**
     Mit `become: true` und `become_user: root` führt Ansible Tasks über `sudo` (oder `su`) mit erhöhten Rechten aus, ohne dass ein direkter Root-SSH-Login erlaubt sein muss.
113. **Was sind Ansible Collections (`ansible-galaxy collection install`)?**
     Das Standard-Verteilungsformat für erweiterte Module, Plugins und Roles (z. B. `amazon.aws`, `kubernetes.core`, `community.general`).
114. **Wie funktioniert `register` in Ansible?**
     `register: result` speichert die vollständige Rückgabe eines Tasks (inklusive `stdout`, `rc`, `changed`) in einer Variable zur Weiterverarbeitung in nachfolgenden `when`-Bedingungen oder Loops.
115. **Wie kombiniert man Terraform und Ansible sinnvoll in der Praxis?**
     **Terraform** provisioniert die Cloud-Infrastruktur (VPC, EC2, Load Balancer, Security Groups) und exportiert die IP-Adressen; **Ansible** konfiguriert anschließend Betriebssystem, Pakete, Security-Hardening und Dienste auf diesen Instanzen.
116. **Was ist AWX bzw. Red Hat Ansible Automation Platform?**
     Eine zentrale Web-UI, REST-API und Execution Engine für Ansible im Unternehmen mit RBAC, Job-Scheduling, Audit-Logging und Credential-Management.
117. **Was bewirkt `run_once: true` bei einem Task?**
     Der Task wird selbst bei 50 Ziel-Hosts nur ein einziges Mal auf dem ersten Host ausgeführt – typisch für Datenbank-Migrationen.
118. **Wie schützt du SSH-Verbindungen in Ansible bei dynamischen Cloud-Instanzen?**
     Statt `host_key_checking = False` global zu deaktivieren, nutzt man einen Bastion/Jump-Host (`ProxyJump`) oder signierte SSH-Zertifikate.
119. **Was ist der Unterschied zwischen `loop` und dem älteren `with_items`?**
     `loop` ist die moderne Standardsyntax für Schleifen in Ansible (erwartet eine flache Liste), während `with_*` ältere Lookup-Plugins anspricht.
120. **Architektur-Frage: Wie baust du ein idempotentes Zero-Downtime-Deployment für 20 Webserver mit Ansible auf?**
     `serial: "25%"`, Pre-Task nimmt den aktuellen Batch aus dem Load Balancer (`delegate_to`), Tasks aktualisieren App-Artefakt und Konfiguration via Jinja2-Templates, `handlers` starten den Dienst neu, `wait_for` / `uri`-Healthcheck prüft Port/Endpoint, Post-Task bucht die Server wieder in den Load Balancer ein.

---

## 5. Jenkins – Top 30 Interview-Fragen (Fragen 121–150)

121. **Beschreibe die Architektur von Jenkins (Controller und Agents).**
     Der **Jenkins Controller** (früher Master) verwaltet Konfigurationen, Web-UI, Scheduling und Plugins. Die eigentlichen Build-Jobs laufen isoliert auf **Jenkins Agents** (statische VMs, Docker-Container oder dynamische Kubernetes-Pods).
122. **Warum sollten Builds niemals direkt auf dem Jenkins Controller ausgeführt werden?**
     Aus Sicherheits- und Stabilitätsgründen: Ein fehlerhafter oder kompromittierter Build hätte direkten Zugriff auf das `JENKINS_HOME`-Verzeichnis (inklusive Credentials) und könnte den Controller durch CPU/RAM-Auslastung lahmlegen (`Executors = 0` auf dem Controller setzen!).
123. **Was ist der Unterschied zwischen Declarative Pipeline und Scripted Pipeline?**
     **Declarative Pipeline** nutzt eine klar strukturierte, validierbare Syntax (`pipeline { agent ... stages { ... } }`) und ist der empfohlene Standard. **Scripted Pipeline** basiert auf freiem Groovy-Code (`node { ... }`) für hochkomplexe Spezialfälle.
124. **Was versteht man unter „Pipeline as Code“ (`Jenkinsfile`)?**
     Die gesamte CI/CD-Logik wird in einer versionierten Datei namens `Jenkinsfile` direkt im Quellcode-Repository gepflegt – inklusive Code-Reviews, Branch-Verfolgung und Reproduzierbarkeit.
125. **Was ist eine Multibranch Pipeline in Jenkins?**
     Ein Job-Typ, der ein Git-Repository automatisch nach Branches und Pull Requests durchsucht und für jeden Branch mit eigenem `Jenkinsfile` dynamisch eine eigene Sub-Pipeline anlegt.
126. **Wie funktioniert der `post`-Block in einer Declarative Pipeline?**
     Er definiert Aktionen am Ende eines Builds oder einer Stage abhängig vom Ergebnis: `always`, `success`, `failure`, `unstable`, `changed` und `cleanup` (z. B. Workspace löschen und Benachrichtigungen senden).
127. **Wie speicherst und nutzt du Passwörter oder Tokens sicher in Jenkins?**
     Im **Jenkins Credentials Store** (verschlüsselt gespeichert) und im `Jenkinsfile` über den `withCredentials`-Wrapper, der Werte sicher als maskierte Umgebungsvariablen injiziert und niemals im Console-Log im Klartext ausgibt.
128. **Wofür sind Jenkins Shared Libraries da und wie sind sie aufgebaut?**
     Shared Libraries lagern wiederkehrende Pipeline-Logik über Dutzende Repositories hinweg in ein zentrales Git-Repository (`vars/`, `src/`, `resources/`) aus, sodass Teams standardisierte Steps (z. B. `buildAndScanDocker()`) aufrufen können.
129. **Wie bindest du dynamische Docker- oder Kubernetes-Agents in Jenkins ein?**
     Über das **Docker-Plugin** oder das **Kubernetes-Plugin** (`agent { kubernetes { yaml ... } }`): Für jeden Build wird ein frischer, isolierter Container/Pod gestartet und nach Abschluss sofort wieder gelöscht.
130. **Worin unterscheiden sich Webhooks und SCM Polling?**
     Beim **SCM Polling** fragt Jenkins periodisch bei Git nach Änderungen (erzeugt unnötige Last und Verzögerung). **Webhooks** benachrichtigen Jenkins sofort per HTTP-POST bei jedem Push oder Pull Request (*Event-Driven*).
131. **Wie setzt du manuelle Freigaben (`Approval Gates`) vor einem Produktions-Deployment um?**
     Mit dem `input`-Step (`input message: 'Deploy auf Produktion?', submitter: 'release-managers'`) – idealerweise außerhalb eines belegten Agent-Executors (`agent none` auf Stage-Ebene), damit keine Build-Ressourcen blockiert werden.
132. **Wie führst du Stages parallel aus, um Build-Zeiten zu verkürzen?**
     Über den `parallel`-Block in einer Stage (z. B. Unit-Tests, Linting und Trivy-Security-Scan gleichzeitig auf verschiedenen Agents).
133. **Wie steuerst du die Ausführung einzelner Stages abhängig vom Branch oder Dateien (`when`)?**
     Mit `when { branch 'main' }`, `when { changeRequest() }` oder `when { changeset 'backend/**' }`.
134. **Was ist der Unterschied zwischen `stash`/`unstash` und `archiveArtifacts`?**
     `stash`/`unstash` überträgt temporäre Dateien während eines laufenden Builds zwischen verschiedenen Agents. `archiveArtifacts` speichert fertige Build-Ergebnisse dauerhaft am Build-Run auf dem Controller.
135. **Wie integrierst du SonarQube Quality Gates in Jenkins?**
     Mit `withSonarQubeEnv` den Scanner starten und anschließend mit `waitForQualityGate abortPipeline: true` auf das Webhook-Ergebnis von SonarQube warten – schlägt das Gate fehl, stoppt die Pipeline automatisch.
136. **Wie sicherst du Jenkins selbst ab (Security Hardening)?**
     Role-Based Authorization Strategy (RBAC), Agent-to-Controller Security aktivieren, CSRF-Protection, HTTPS erzwingen, Controller-Executors auf `0` setzen, Plugins regelmäßig patchen und Script-Approvals streng prüfen.
137. **Was ist Jenkins Configuration as Code (`JCasC`)?**
     Ein Plugin, mit dem die komplette Jenkins-Konfiguration (Agents, Credentials-Anbindung, Security, Tools) deklarativ in einer YAML-Datei (`jenkins.yaml`) definiert wird, sodass ein Jenkins-Server reproduzierbar neu aufgesetzt werden kann.
138. **Wie erstellst du ein Backup von Jenkins?**
     Durch Sicherung von `$JENKINS_HOME` (insbesondere `config.xml`, `jobs/`, `users/`, `secrets/` und `plugins/`) – in Kombination mit JCasC und externem Artifact-Storage bleibt der Backup-Umfang sehr klein.
139. **Was bedeutet der Build-Status `UNSTABLE` im Vergleich zu `FAILURE`?**
     `FAILURE` bedeutet, ein Step ist mit Exit-Code $\neq 0$ abgebrochen. `UNSTABLE` bedeutet, der Build lief durch, aber nicht-kritische Schwellenwerte (z. B. einzelne Test-Assertions oder Code-Coverage-Warnungen) wurden unterschritten.
140. **Wie verhinderst du parallele Ausführungen desselben Branches (`disableConcurrentBuilds`)?**
     Über `options { disableConcurrentBuilds(abortPrevious: true) }` – nützlich, damit laufende Deployments nicht gleichzeitig von zwei Commits überschrieben werden.
141. **Wie setzt du Timeouts und Retries gegen hängende Builds ein?**
     Mit `options { timeout(time: 20, unit: 'MINUTES') }` auf Pipeline- oder Stage-Ebene sowie `retry(3)` für instabile Netzwerk- oder Registry-Aufrufe.
142. **Was ist der Unterschied zwischen `env.VAR` und `params.VAR` in Jenkins?**
     `params` enthält die Eingabeparameter eines parametrisierten Builds (`parameters { string(...) }`); `env` enthält alle Umgebungsvariablen des Builds.
143. **Wie debuggst du einen Jenkins-Build, der auf einem Agent fehlschlägt, lokal aber funktioniert?**
     Umgebungsvariablen (`printenv`), Tool-Versionen, Benutzerrechte (`whoami`), Arbeitsverzeichnis (`pwd`) und Netzwerk-/Proxy-Zugriff im Agent-Container prüfen sowie `set -x` in `sh`-Blöcken aktivieren.
144. **Warum sollte man Groovy-Logik in `Jenkinsfile` möglichst klein halten?**
     Groovy-Code außerhalb von `sh`-Steps läuft auf dem **Jenkins Controller** (CPS-Transformation) und belastet bei vielen parallelen Pipelines dessen CPU und Speicher. Schwergewichtige Logik gehört in Container-Skripte oder CLI-Tools.
145. **Wie aktualisierst du Jenkins-Plugins sicher in Produktion?**
     Zuerst auf einer Staging-Instanz testen, Changelog auf Breaking Changes prüfen, Backup von `$JENKINS_HOME` ziehen und während eines Wartungsfensters aktualisieren.
146. **Wie bindest du GitHub Pull Requests mit Status-Checks in Jenkins ein?**
     Über die **GitHub Branch Source Plugin**-Integration (GitHub App Authentifizierung), die Build-Status (`pending`, `success`, `failure`) direkt an den Pull Request zurückmeldet.
147. **Wann zieht man Jenkins gegenüber GitHub Actions vor – und umgekehrt?**
     **Jenkins** punktet bei komplexen On-Premises-Anforderungen, voller Kontrolle über eigene Build-Hardware und hochgradig anpassbaren Shared Libraries. **GitHub Actions** punktet durch Zero-Maintenance (SaaS), tiefste GitHub-Integration, natives OIDC und ein riesiges Marketplace-Ökosystem.
148. **Wie räumst du alte Builds automatisch auf (`buildDiscarder`)?**
     Über `options { buildDiscarder(logRotator(numToKeepStr: '20', artifactNumToKeepStr: '5')) }`, um Festplattenplatz auf dem Controller zu schonen.
149. **Wie übergibst du Werte zwischen verschiedenen Stages?**
     Über `env.MEINE_VAR = "wert"` (für Strings) oder über `stash`/`unstash` von JSON/Properties-Dateien.
150. **Architektur-Frage: Wie entwirfst du eine skalierbare Jenkins-Plattform auf Kubernetes?**
     Jenkins Controller als StatefulSet mit PersistentVolume auf EKS + JCasC + GitHub App OIDC + dynamische Kubernetes-Pod-Agents (mit dedizierten Containern für Docker/Kaniko, Trivy, SonarScanner, Terraform) + Shared Libraries für einheitliche CI-Standards.

---

## 6. GitHub Actions – Top 30 Interview-Fragen (Fragen 151–180)

151. **Erkläre die Kernkomponenten von GitHub Actions (`Workflow`, `Event`, `Job`, `Step`, `Action`, `Runner`).**
     Ein **Workflow** (YAML unter `.github/workflows/`) wird durch ein **Event** (`push`, `pull_request`, `workflow_dispatch`) ausgelöst und besteht aus einem oder mehreren **Jobs**, die auf einem **Runner** laufen und einzelne **Steps** (Shell-Befehle oder wiederverwendbare **Actions**) ausführen.
152. **Worin unterscheiden sich GitHub-hosted Runners und Self-hosted Runners?**
     **GitHub-hosted Runners** sind frische, von GitHub verwaltete VMs, die nach jedem Job zerstört werden. **Self-hosted Runners** laufen auf eigener Infrastruktur (z. B. AWS EC2 oder Kubernetes ARC) – nötig für Zugriff auf interne Netzwerke, spezielle Hardware oder Kosteneinsparungen bei hohem Volumen.
153. **Warum sollte man Self-hosted Runners niemals für öffentliche Repositories einsetzen?**
     Jeder externe Nutzer könnte einen Pull Request öffnen und beliebigen Schadcode auf dem internen Runner ausführen (*Fork Pull Request Attack*).
154. **Wie funktioniert die Authentifizierung von GitHub Actions zu AWS/Azure/GCP ohne statische Secrets?**
     Über **OpenID Connect (OIDC)** (`permissions: id-token: write` + `aws-actions/configure-aws-credentials`): GitHub stellt ein signiertes JWT aus, das vom Cloud-IAM gegen temporäre Kurzzeit-Credentials getauscht wird.
155. **Was ist der Unterschied zwischen `secrets` und `vars` (Variables) in GitHub Actions?**
     `secrets` sind verschlüsselt, werden in Logs automatisch maskiert (`***`) und können nach dem Speichern nicht mehr ausgelesen werden. `vars` sind für unkritische Konfigurationswerte (z. B. AWS-Region, Cluster-Name) gedacht.
156. **Wie funktioniert das `GITHUB_TOKEN` und wie setzt man das Principle of Least Privilege um?**
     GitHub generiert für jeden Workflow-Run automatisch ein temporäres `GITHUB_TOKEN`. Über einen expliziten Top-Level-Block `permissions: contents: read` schränkt man die Rechte minimal ein und vergibt Schreibrechte nur gezielt pro Job.
157. **Wie nutzt du `environments` und Protection Rules für Produktions-Deployments?**
     Unter *Repository Settings → Environments* (z. B. `production`) lassen sich **Required Reviewers** (manuelle Freigabe), **Wait Timer**, **Branch-Restriktionen** (nur `main`) und umgebungsspezifische Secrets konfigurieren.
158. **Wie teilst du Daten zwischen verschiedenen Jobs eines Workflows (`artifacts` vs. `outputs`)?**
     Kleine Textwerte/Tags übergibt man über `jobs.<id>.outputs`; kompilierte Binaries, Test-Reports oder Build-Ordner über `actions/upload-artifact` und `actions/download-artifact`.
159. **Wie beschleunigst du Workflows durch Caching (`actions/cache`)?**
     Mit `actions/cache@v4` (oder integriertem `cache: 'npm'` / `cache: 'pip'` in `setup-*`-Actions) werden Abhängigkeiten anhand eines Lockfile-Hashes (`hashFiles('**/package-lock.json')`) zwischengespeichert.
160. **Wofür verwendet man eine Build-Matrix (`strategy.matrix`)?**
     Um einen Job automatisch über mehrere Kombinationen (z. B. Node.js `18`, `20`, `22` auf `ubuntu-latest` und `windows-latest`) parallel auszuführen – optional mit `fail-fast: false`.
161. **Was ist der Unterschied zwischen `pull_request` und `pull_request_target`?**
     `pull_request` läuft im Kontext des PR-Branches und hat bei Forks **keinen** Zugriff auf Repository-Secrets (sicher). `pull_request_target` läuft im Kontext des Base-Branches mit Zugriff auf Secrets – führt man darin ungeprüften PR-Code aus, entsteht eine kritische Sicherheitslücke.
162. **Wie verhinderst du überlappende Deployments auf demselben Branch (`concurrency`)?**
     Mit `concurrency: { group: deploy-${{ github.ref }}, cancel-in-progress: false }` stellt GitHub sicher, dass Deployments auf `main` geordnet nacheinander laufen und sich nicht gegenseitig überschreiben (bei PR-Builds setzt man `cancel-in-progress: true`).
163. **Welche drei Arten von Custom Actions gibt es?**
     **JavaScript/TypeScript Actions** (schnell, laufen direkt auf dem Runner), **Docker Container Actions** (volle Umgebungskontrolle, nur Linux-Runner) und **Composite Actions** (bündeln mehrere Shell-Steps und Actions in einer YAML-Datei).
164. **Was sind Reusable Workflows (`workflow_call`) und wann nutzt man sie?**
     Vollständige Workflows, die von anderen Workflows (auch über Repositories hinweg) aufgerufen werden können – ideal, um standardisierte CI/CD-Pipelines im Unternehmen zentral zu pflegen.
165. **Warum sollte man Third-Party-Actions immer auf einen vollständigen Commit-SHA pinnen?**
     Mutable Tags wie `@v4` können theoretisch verschoben werden (Supply-Chain-Angriff). Das Pinnen auf einen unveränderlichen 40-stelligen Commit-SHA (`uses: actions/checkout@<full-sha> # v4.2.2`) schützt zuverlässig davor.
166. **Wie vermeidest du Script-Injection-Schwachstellen in GitHub Actions?**
     Unvertrauenswürdige Event-Werte wie `${{ github.event.pull_request.title }}` niemals direkt in `run:`-Blöcke interpolieren, sondern zuerst einer Umgebungsvariablen (`env: PR_TITLE: ${{ ... }}`) zuweisen und diese in der Shell quoten (`"$PR_TITLE"`).
167. **Was bewirken `needs` und `if: always()` in einem Multi-Job-Workflow?**
     `needs: [build, security-scan]` definiert Job-Abhängigkeiten. Schlägt ein vorheriger Job fehl, werden nachfolgende Jobs übersprungen – es sei denn, man ergänzt `if: always()` (z. B. für Cleanup- oder Benachrichtigungs-Jobs).
168. **Wie startest du einen Workflow manuell mit Eingabeparametern?**
     Über den Trigger `workflow_dispatch` mit definierten `inputs` (Dropdowns, Strings, Booleans), die über `${{ inputs.<name> }}` abgefragt werden.
169. **Wie setzt du Scheduled Workflows (`cron`) ein und was ist dabei zu beachten?**
     Über `on: schedule: - cron: '0 2 * * *'` (immer in **UTC**!). Bei hoher GitHub-Last können Cron-Jobs um einige Minuten verzögert starten und laufen immer auf dem Default-Branch.
170. **Wie setzt man Output-Variablen innerhalb eines Steps (`$GITHUB_OUTPUT`)?**
     Mit `echo "image_tag=$TAG" >> "$GITHUB_OUTPUT"` (ersetzt das veraltete `::set-output`) und greift über `${{ steps.<step_id>.outputs.image_tag }}` darauf zu.
171. **Wie bindest du Services wie PostgreSQL oder Redis für Integrationstests in einen Job ein?**
     Über den `services:`-Block im Job: GitHub startet die definierten Docker-Container inklusive Healthchecks automatisch im selben Netzwerk wie der Job.
172. **Wie funktioniert GitHub Actions Runner Controller (ARC) auf Kubernetes?**
     ARC betreibt selbstskalierende Self-hosted Runners als ephemerale Pods in einem Kubernetes-Cluster (z. B. AWS EKS) und passt die Pod-Anzahl automatisch an die aktuelle Job-Warteschlange an.
173. **Wie debuggst du einen fehlschlagenden GitHub-Actions-Workflow?**
     Repository-Secrets `ACTIONS_STEP_DEBUG = true` und `ACTIONS_RUNNER_DEBUG = true` setzen (oder beim Re-Run *„Enable debug logging“* aktivieren), um detaillierte Runner- und Step-Logs zu erhalten.
174. **Wie beschränkst du Workflows auf bestimmte Dateipfade (`paths` / `paths-ignore`)?**
     Mit `paths: ['frontend/**']` unter `push` oder `pull_request` startet der Workflow nur, wenn sich tatsächlich Dateien im Frontend geändert haben (wichtig in Monorepos).
175. **Was ist der Unterschied zwischen `continue-on-error: true` auf Step- vs. Job-Ebene?**
     Auf Step-Ebene läuft der Job trotz Fehlschlag des Steps weiter; auf Job-Ebene markiert ein fehlgeschlagener Matrix-Eintrag nicht den gesamten Workflow als fehlgeschlagen.
176. **Wie integrierst du Container-Image-Builds und Vulnerability-Scans sauber in GitHub Actions?**
     Mit `docker/setup-buildx-action` + `docker/build-push-action` (inkl. GitHub Actions Cache `cache-from: type=gha`), gefolgt von `aquasecurity/trivy-action` vor dem Push in die Produktions-Registry.
177. **Was sind GitHub Dependabot Alerts & Version Updates für Actions?**
     Dependabot überwacht automatisch sowohl Anwendungsabhängigkeiten als auch die verwendeten GitHub Actions in `.github/workflows/` und erstellt Pull Requests für Sicherheits-Updates.
178. **Wie begrenzt du die maximale Laufzeit eines Jobs?**
     Mit `timeout-minutes: 15` auf Job-Ebene (Standard ist 360 Minuten), damit hängende Prozesse keine teuren Runner-Minuten verbrauchen.
179. **Wie liest du geänderte Dateien in einem Pull Request aus, um gezielt Tests auszuführen?**
     Entweder über Pfad-Filter (`paths:`) oder mit Actions wie `tj-actions/changed-files` bzw. `git diff` gegen `${{ github.event.pull_request.base.sha }}`.
180. **Architektur-Frage: Wie baust du eine sichere Enterprise-CI/CD-Pipeline mit GitHub Actions für ein Multi-Team-Setup auf?**
     Zentrale Reusable Workflows (`workflow_call`) für Build, Trivy/SonarQube-Scan und Deployment; alle Actions auf Commit-SHAs gepinnt; minimales `GITHUB_TOKEN`; OIDC-Authentifizierung zu AWS/Kubernetes; `environments` mit Required Reviewers für `prod` und GitOps-Manifest-Update statt direktem Cluster-Zugriff.

---

> **Tipp für dein Interview:** Beantworte offene Szenario-Fragen immer nach dem **4-Schritt-Muster**: **1. Kontext & Annahmen klären → 2. Architektur / Lösung skizzieren → 3. Trade-offs & Security benennen → 4. Monitoring & Troubleshooting ergänzen**.
{: .prompt-tip }
{% endraw %}
