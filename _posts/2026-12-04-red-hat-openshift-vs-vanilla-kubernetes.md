---
title: "Red Hat OpenShift vs. Vanilla Kubernetes: Architektur, Betrieb & Interview-Spickzettel"
date: 2026-12-04 10:00:00 +0100
categories: [DevOps, Kubernetes & OpenShift]
tags: [openshift, kubernetes, devops, platform-engineering, troubleshooting, interview-prep]
---

Wer von Vanilla Kubernetes (oder Managed Services wie AWS EKS) auf **Red Hat OpenShift** wechselt, kennt zwar die Kernkonzepte, stößt im Alltag aber schnell auf wichtige Unterschiede bei Security, Networking, Deployment-Workflows und Cluster-Management. Dieser Artikel fasst die wichtigsten Architektur- und Betriebspunkte als kompaktes Nachschlagewerk zusammen.

---

## 1. Kernunterschiede auf einen Blick

OpenShift ist eine **Enterprise-Kubernetes-Distribution**, die den Upstream-Kubernetes-Kern um integrierte Komponenten für Security, Registry, CI/CD, Monitoring und Cluster-Lifecycle erweitert.

| Bereich | Vanilla Kubernetes | Red Hat OpenShift | Praxis-Relevanz im Betrieb |
| :--- | :--- | :--- | :--- |
| **CLI-Tool** | `kubectl` | `oc` (abwärtskompatibel zu `kubectl`) | `oc` bietet Zusatzbefehle wie `oc new-app`, `oc expose`, `oc adm`, `oc debug`. |
| **Mandantentrennung** | `Namespace` | `Project` (Wrapper um `Namespace`) | Enthält zusätzliche Metadaten, Annotations und Default-Policies pro Projekt. |
| **Security / Pod-Rechte** | Pod Security Admission (PSA) | **Security Context Constraints (SCCs)** | Standardmäßig deutlich restriktiver (`restricted-v2`); Root-Container schlagen ohne Anpassung fehl. |
| **Externes Routing** | `Ingress` + separater Controller | **`Route`** (HAProxy-basiert, nativ) & `Ingress` | `Route` unterstützt nativ Edge-, Passthrough- und Re-encrypt-TLS-Terminierung. |
| **Cluster-Betrieb** | Node-OS frei wählbar | **Red Hat Enterprise Linux CoreOS (RHCOS)** | Immutable OS; Node-Konfiguration läuft deklarativ über den **Machine Config Operator (MCO)**. |
| **Erweiterungen & Updates** | Manuell / Helm / eigene Operatoren | **Operator Lifecycle Manager (OLM)** & **Cluster Version Operator (CVO)** | Over-the-Air-Upgrades des gesamten Clusters inklusive OS und Kernkomponenten. |
| **Container Registry** | Extern (Harbor, ECR, Docker Hub) | Integrierte **OpenShift Image Registry** + externe Registries (z. B. Harbor) | `ImageStreams` abstrahieren Image-Tags und können Deployments automatisch triggern. |

> **Merksatz:** Kubernetes liefert die Orchestrierungs-Engine – OpenShift liefert eine meinungsstarke, sicherheitsgehärtete Komplettplattform inklusive Betriebssystem-Integration und Operator-Framework.
{: .prompt-info }

---

## 2. Die häufigsten Stolpersteine für Admins

### Security Context Constraints (SCCs)
Der mit Abstand häufigste Grund, warum ein bestehendes Helm Chart oder Docker-Image auf OpenShift nicht startet, sind **SCCs**.

* OpenShift weist Pods beim Start automatisch eine **zufällige, nicht-privilegierte UID** aus einem definierten Bereich des Projekts zu.
* Images, die zwingend `USER root` oder feste UIDs/GIDs (z. B. `1000` mit schreibendem Zugriff auf `/app`) erwarten, laufen in `CrashLoopBackOff` oder `Permission denied`.

**Wichtige Prüf- und Diagnosebefehle:**

```bash
# Prüfen, welche SCC ein Pod tatsächlich erhalten hat
oc get pod <pod-name> -o yaml | grep -i scc

# Alle verfügbaren SCCs im Cluster anzeigen
oc get scc

# Prüfen, welcher ServiceAccount welche SCC nutzen darf
oc adm policy who-can use scc anyuid
```

> **Best Practice:** Statt pauschal `anyuid` oder `privileged` zu vergeben, sollten Container-Images nach Möglichkeit so gebaut werden, dass sie mit beliebigen UIDs und der Root-Gruppe (`GID 0`) funktionieren. Falls doch nötig, wird eine spezifische SCC gezielt einem dedizierten `ServiceAccount` zugewiesen – niemals dem `default`-ServiceAccount.
{: .prompt-warning }

---

### Networking: Routes vs. Ingress
Während in Kubernetes erst ein Ingress-Controller (z. B. NGINX oder Traefik) installiert werden muss, bringt OpenShift einen integrierten Router (standardmäßig HAProxy) mit.

* **Edge Termination:** TLS endet am OpenShift-Router; intern wird per HTTP zum Pod weitergeleitet.
* **Passthrough:** Verschlüsselter Traffic geht unverändert bis zum Pod durch (Terminierung in der App).
* **Re-encrypt:** TLS endet am Router und wird mit einem internen Zertifikat neu verschlüsselt zum Pod gesendet (häufige Anforderung im regulierten / öffentlichen Umfeld).

```bash
# Service schnell als Route veröffentlichen
oc expose service/<service-name>

# Bestehende Routes und TLS-Modus prüfen
oc get routes -o wide
```

---

### Immutable Infrastructure mit RHCOS & Machine Config Operator
Auf OpenShift-Worker- und Control-Plane-Nodes wird **nicht** manuell per SSH Paketinstallation oder Konfigurationsänderung vorgenommen.

* Änderungen an Kernel-Parametern, `crio`, `kubelet`, Registries (`registries.conf`) oder SSH-Keys erfolgen deklarativ über **`MachineConfig`**-Objekte.
* Der **Machine Config Operator (MCO)** rollt diese Änderungen kontrolliert (`Node` für `Node` mit `cordon` & `drain`) aus und startet den Host bei Bedarf neu.

```bash
# Status der MachineConfigPools (master / worker) prüfen
oc get mcp

# Node-Debugging ohne direktes SSH auf den Host
oc debug node/<node-name>
```

---

## 3. Troubleshooting-Spickzettel: OpenShift & Kubernetes

| Symptom | Typische Ursache in OpenShift/K8s | Diagnose-Befehl | Lösungsansatz |
| :--- | :--- | :--- | :--- |
| **`CreateContainerConfigError` / `Permission denied`** | SCC blockiert UID/Capabilities oder Schreibrechte fehlen | `oc describe pod <pod>`<br>`oc get pod <pod> -o yaml \| grep scc` | Dockerfile/Permissions anpassen oder dediziertem `ServiceAccount` passende SCC zuweisen. |
| **`ImagePullBackOff`** | Pull Secret fehlt, Mirroring/Registry-Zertifikat nicht vertraut | `oc describe pod <pod>`<br>`oc get secrets` | Pull Secret mit SA verknüpfen (`oc secrets link`) oder CA-Zertifikat der Registry (z. B. Harbor) im Cluster hinterlegen. |
| **Route liefert `503 Service Unavailable`** | Kein aktiver Endpoint hinter dem Service oder falscher `targetPort` | `oc get endpoints <svc>`<br>`oc get route <route> -o yaml` | Pod-Labels vs. Service-Selector sowie `targetPort` prüfen. |
| **Node `NotReady` / `SchedulingDisabled`** | MCO-Rollout läuft noch, DiskPressure oder Kubelet-Problem | `oc get mcp`<br>`oc describe node <node>` | MCO-Status prüfen; falls hängen geblieben, Logs im `openshift-machine-config-operator`-Namespace sichten. |
| **`OOMKilled` (Exit Code 137)** | Memory-Limit des Containers überschritten | `oc describe pod <pod>`<br>`oc adm top pods` | Memory `requests`/`limits` realistisch anpassen oder Speicherverbrauch der Anwendung analysieren. |

---

## 4. Praxisbeispiel für das Interview (STAR-Struktur)

Wenn im Gespräch nach einem konkreten OpenShift-/Kubernetes-Problem gefragt wird, hilft diese klare Struktur:

* **Situation:** Migration einer bestehenden Container-Anwendung von einer klassischen Docker-/Kubernetes-Umgebung auf ein gehärtetes OpenShift-Cluster im regulierten Umfeld.
* **Task:** Sicherstellen, dass die Anwendung ohne Sicherheitsausnahmen stabil startet, über TLS erreichbar ist und reproduzierbar per CI/CD ausgerollt werden kann.
* **Action:** Image-Berechtigungen für beliebige UIDs angepasst, dedizierten `ServiceAccount` konfiguriert, TLS-Route auf `Re-encrypt` umgestellt und das Deployment über ein parametrisiertes Helm Chart versioniert.
* **Result:** Reibungsloses Go-Live ohne Lockerung der Cluster-SCCs und vollständig nachvollziehbare, Git-versionierte Konfiguration für das Betriebsteam.

---

## 5. 60-Sekunden-Interview-Antwort

> **Frage:** *„Worin liegen für Sie aus Betriebssicht die wichtigsten Unterschiede zwischen Kubernetes und Red Hat OpenShift?“*
>
> **Antwort-Leitfaden:**
> 1. **Security by Default:** OpenShift erzwingt über **Security Context Constraints (SCCs)** strikte Non-Root- und Least-Privilege-Regeln – bestehende Workloads oder Helm Charts müssen oft darauf geprüft werden.
> 2. **Plattform-Integration:** Networking über **Routes** (inkl. Re-encrypt-TLS), **ImageStreams**, integriertes Monitoring und ein eingebauter Operator-Hub reduzieren den Integrationsaufwand im Vergleich zu einem „nackten“ Kubernetes-Cluster.
> 3. **Deklarativer OS-Betrieb:** Durch **RHCOS** und den **Machine Config Operator** werden selbst OS-nahe Anpassungen wie Registry-Zertifikate oder Kernel-Settings konsistent und reproduzierbar über Cluster-Ressourcen ausgerollt.
{: .prompt-tip }