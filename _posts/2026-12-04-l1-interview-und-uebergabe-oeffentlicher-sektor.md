---
title: "L1-Interview & Übergabe im öffentlichen Sektor: Checkliste, STAR-Antworten & Fragen"
date: 2026-12-04 10:00:00 +0100
categories: [Karriere, Interview-Vorbereitung]
tags: [interview-prep, public-sector, devops, kubernetes, openshift, handover, sue2]
---

Ein L1-Interview für eine **System-Admin-L2- / DevOps- & Kubernetes-/OpenShift-Rolle im öffentlichen Sektor** prüft neben den technischen Grundlagen vor allem **Zuverlässigkeit, strukturierte Übergabe, Dokumentation sowie Passung zu den Rahmenbedingungen** (Laufzeit, Präsenz, Sicherheitsüberprüfung). Dieser Artikel hilft dabei, die wichtigsten Punkte bis zum Gespräch sauber zu sortieren.

---

## 1. Rahmenbedingungen vorab sauber klären

In Ausschreibungen für den öffentlichen Sektor sind formale und organisatorische Punkte oft genauso entscheidend wie die reine Technik:

* **Vertragsmodell & Laufzeit:** Befristung (z. B. 1 Jahr mit Option auf Verlängerung) – eigene Verfügbarkeit und Perspektive klar abstimmen.
* **Arbeitsort & Präsenz:** Überwiegend remote mit punktuellen Vor-Ort-Terminen (z. B. 1–2 Tage pro Monat) – Reisebereitschaft und Erreichbarkeit bestätigen.
* **Sicherheitsüberprüfung (SÜ2 / ZÜ):** Bereitschaft zur Mitwirkung und Verständnis dafür, dass Prüfprozesse im öffentlichen Umfeld Zeit beanspruchen können.
* **Kommunikation & Sprache:** Saubere, präzise Kommunikation auf Deutsch – sowohl im Team als auch in der technischen Dokumentation.

> **Wichtiger Punkt bei der Übergabe:** Wenn eine Stelle die Kontinuität nach dem Ausscheiden eines erfahrenen Teammitglieds sichern soll, zählen **strukturiertes Nachfragen, saubere Runbooks/Dokumentation und verlässliche Priorisierung** besonders stark.
> {: .prompt-info }

---

## 2. Eigene STAR-Bausteine für typische L1-Fragen

Statt abstrakt zu antworten, hilft es, für jede Situation ein kurzes, konkretes Beispiel parat zu haben (**S**ituation, **T**ask, **A**ction, **R**esult):

### Beispiel A: Komplexes Troubleshooting in Container-/Plattform-Umgebungen
* **Situation:** Ein Service oder Deployment lief nach einer Änderung oder im laufenden Betrieb instabil (z. B. `CrashLoopBackOff`, `OOMKilled`, Netzwerk-/Routing- oder Berechtigungsproblem).
* **Task:** Ursache systematisch eingrenzen und den Betrieb ohne unnötige Risiken wiederherstellen.
* **Action:** Events, Pod-/Container-Logs, Ressourcenlimits, Netzwerk/Endpoints und aktuelle Konfigurationsänderungen schrittweise geprüft, den Engpass isoliert und die Ursache nachhaltig behoben.
* **Result:** Störung behoben, Ursache dokumentiert und Maßnahmen abgeleitet, damit der Fehler nicht erneut auftritt.

### Beispiel B: Automatisierung, IaC oder GitOps
* **Situation:** Wiederkehrende Setup- oder Konfigurationsschritte waren manuell oder fehleranfällig über mehrere Umgebungen verteilt.
* **Task:** Bereitstellung und Konfiguration reproduzierbar, versioniert und nachvollziehbar machen.
* **Action:** Konfiguration/Infrastruktur über Git, Automatisierung (z. B. Ansible/Terraform/Helm bzw. CI/CD/GitOps) standardisiert und umgebungsspezifische Werte sauber getrennt.
* **Result:** Weniger manuelle Eingriffe, schnellere Rollouts und klare Nachvollziehbarkeit bei Änderungen.

### Beispiel C: Einarbeitung, Übergabe & Dokumentation
* **Situation:** Übernahme bestehender Systeme, Skripte oder Abläufe in einem laufenden Team.
* **Task:** Schnell arbeitsfähig werden, bestehendes Wissen sichern und Lücken in der Dokumentation schließen.
* **Action:** Bestehende Architekturen, Runbooks und Git-Historien gesichtet, gezielt Rückfragen gestellt und offene Betriebsprozesse klar dokumentiert.
* **Result:** Reibungsloser Übergang ohne Wissensverlust und verlässliche Grundlage für das Team.

---

## 3. Kurz-Checkliste: Was im Gespräch immer gut ankommt

* **Systematik vor Aktionismus:** Erst messen, Logs/Events/Metriken prüfen und Hypothesen bilden – dann gezielt ändern.
* **Sauberkeit & Nachvollziehbarkeit:** Nichts „mal eben quick & dirty“ im Produktivsystem lassen, ohne es in Git oder der Dokumentation festzuhalten.
* **Realistische Selbsteinschätzung:** Bei Spezialthemen ehrlich sagen, wo die eigene Stärke liegt und wie man sich fehlende Details schnell erschließt.
* **Verbindlichkeit:** Klare Aussagen zu Startzeitraum, Präsenztagen und Mitwirkung bei SÜ2/ZÜ.

---

## 4. Smarthafte Rückfragen ans Gesprächsteam

Am Ende eines L1-Interviews 2–3 gezielte Fragen zu stellen zeigt echtes Interesse an Rolle und Projekt:

1. *„Wie sieht aktuell der Stand der Übergabe und Dokumentation aus – welche Themen stehen in den ersten Wochen ganz oben?“*
2. *„Auf welchen Versionen und Setups läuft die Plattform aktuell (z. B. OpenShift/Kubernetes, Helm/GitOps, Monitoring, Registry)?“*
3. *„Wie ist die Zusammenarbeit im Team organisiert und wie sehen die nächsten Schritte nach dem L1-Gespräch aus?“*
4. *„Gibt es beim Thema SÜ2 / ZÜ oder beim Starttermin bereits einen konkreten Zeitplan, den ich beachten sollte?“*

> **Tipp für den Tag vor dem Interview:** Noch einmal kurz die eigenen STAR-Punkte laut durchsprechen, Lebenslauf und Stellenprofil nebeneinanderlegen und die wichtigsten Befehle/Konzepte aus den Artikeln 1 bis 3 als schnellen Spickzettel bereithalten.
> {: .prompt-tip }
