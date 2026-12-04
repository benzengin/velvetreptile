---
title: "Interaktives L1-Interview-Quiz: DevOps, Kubernetes, OpenShift & Public Sector"
date: 2026-12-04 10:00:00 +0100
categories: [DevOps, Interview-Vorbereitung]
tags: [interview-prep, quiz, openshift, kubernetes, helm, gitops, prometheus, harbor, public-sector]
---

Ein gutes L1-Interview testet nicht auswendig gelernte Schlagworte, sondern ob du Zusammenhänge klar erklären, Fehler systematisch eingrenzen und verlässlich im Team arbeiten kannst. Dieses **interaktive Frage-und-Antwort-Spiel** kannst du direkt hier im Browser zum Üben nutzen – erst selbst laut oder in Gedanken antworten, dann die Musterlösung aufklappen und deine Selbstbewertung eintragen.

> **So spielst du:** Lies jede Frage, formuliere deine Antwort in **60–90 Sekunden** (gern mit einem kurzen Praxisbeispiel), klappe danach die **Musterlösung & Coaching-Tipps** auf und wähle deine Selbsteinschätzung aus. Unten berechnet sich automatisch dein aktueller Trainingsstand.
{: .prompt-info }

<div id="l1-quiz-app" style="margin: 1.5rem 0;">
  <div style="display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 0.75rem; padding: 1rem 1.25rem; border: 1px solid rgba(128,128,128,0.25); border-radius: 10px; margin-bottom: 1.25rem;">
    <div>
      <strong>Trainings-Score:</strong>
      <span id="quiz-score-text">0 / 0 Punkte (0 Fragen bewertet)</span>
    </div>
    <div style="display: flex; gap: 0.5rem; flex-wrap: wrap;">
      <button type="button" id="quiz-filter-all" style="padding: 0.35rem 0.75rem; border-radius: 6px; border: 1px solid rgba(128,128,128,0.35); cursor: pointer;">Alle Fragen</button>
      <button type="button" id="quiz-filter-open" style="padding: 0.35rem 0.75rem; border-radius: 6px; border: 1px solid rgba(128,128,128,0.35); cursor: pointer;">Noch offen</button>
      <button type="button" id="quiz-reset" style="padding: 0.35rem 0.75rem; border-radius: 6px; border: 1px solid rgba(128,128,128,0.35); cursor: pointer;">Zurücksetzen</button>
    </div>
  </div>

  <div id="quiz-summary-banner" style="padding: 0.9rem 1.2rem; border-radius: 8px; border-left: 4px solid #2b6cb0; background: rgba(43, 108, 176, 0.08); margin-bottom: 1.5rem;">
    <strong>Status:</strong> Starte mit Frage 1 und bewerte deine Antwort ehrlich – „Sitzt sicher“ (2 Pkt.), „Teilweise / Nachschlagen“ (1 Pkt.) oder „Noch unsicher“ (0 Pkt.).
  </div>

  <div id="quiz-questions-container"></div>
</div>

<script>
(function () {
  const questions = [
    {
      id: "q1",
      category: "OpenShift vs. Kubernetes",
      prompt: "Welche praktischen Unterschiede fallen im Betrieb zwischen Vanilla Kubernetes und Red Hat OpenShift besonders ins Gewicht?",
      hint: "Denk an Security (SCCs), Routing (Routes), Node-OS/Updates (RHCOS, MCO, OLM) und Projekte.",
      keyPoints: [
        "Security Context Constraints (SCCs) sind standardmäßig restriktiv (Non-Root / zufällige UID pro Project) – Root-Images oder feste UIDs scheitern sonst.",
        "OpenShift bringt nativ Routes (inkl. Edge, Passthrough, Re-encrypt TLS) und ImageStreams/Operator-Lifecycle (OLM/CVO) mit.",
        "Nodes laufen typischerweise auf RHCOS und werden deklarativ über MachineConfigs / Machine Config Operator verwaltet statt per manuellem SSH-Patching."
      ],
      sampleAnswer: "Im Alltag merkt man vor allem drei Dinge: Erstens greifen SCCs viel strenger – Pods laufen standardmäßig nicht als Root und bekommen zugewiesene UIDs, was bei bestehenden Helm Charts oder Images schnell zu Permission- oder CrashLoop-Problemen führt. Zweitens hat man nativ Routes mit verschiedenen TLS-Modi sowie Operators/OLM für Lebenszyklus und Erweiterungen. Drittens werden Node-Anpassungen über RHCOS und MachineConfigs deklarativ ausgerollt, statt manuell auf einzelnen Hosts herumzuschrauben."
    },
    {
      id: "q2",
      category: "Troubleshooting",
      prompt: "Ein Deployment in OpenShift/Kubernetes startet nicht und zeigt entweder 'CrashLoopBackOff' oder 'Permission denied'. Wie gehen Sie systematisch vor?",
      hint: "Erst beobachten und eingrenzen (Events, Logs, SCC/SecurityContext), dann Ursache beheben und nachhaltig absichern.",
      keyPoints: [
        "Zuerst Zustand, Events und Logs prüfen (oc/kubectl describe pod, logs --previous).",
        "Auf OpenShift prüfen, welche SCC der Pod erhalten hat und ob Image/Volume-Rechte (UID/GID) passen.",
        "Ursache sauber lösen (Image/Permissions/Limits anpassen, ggf. dedizierten ServiceAccount statt default nutzen) und Änderung in Git/Dokumentation festhalten."
      ],
      sampleAnswer: "Ich gehe schrittweise vor: Zuerst schaue ich mit 'describe pod' auf Events und Exit-Codes sowie in die Container-Logs – bei CrashLoopBackOff oft mit '--previous'. Auf OpenShift prüfe ich zusätzlich die zugewiesene SCC und ob der Container versucht, als Root oder mit fester UID auf Verzeichnisse zu schreiben. Statt pauschal Privilegien auf dem default-ServiceAccount zu öffnen, passe ich nach Möglichkeit die Rechte/Konfiguration sauber an oder nutze einen dedizierten ServiceAccount."
    },
    {
      id: "q3",
      category: "Helm & GitOps",
      prompt: "Wie trennen Sie CI und CD bei einem GitOps-Workflow mit Helm über mehrere Umgebungen (z. B. Dev, Stage, Prod)?",
      hint: "Git als Single Source of Truth, ein Chart mit umgebungsspezifischen values-*.yaml, Pull-Prinzip (z. B. Argo CD).",
      keyPoints: [
        "Ein wiederverwendbares Helm Chart mit getrennten values-<env>.yaml-Dateien für umgebungsspezifische Parameter.",
        "CI baut, testet, scannt und pusht das Image und aktualisiert nur den neuen Image-Tag per Commit/PR im GitOps-Repo.",
        "GitOps-Controller im Cluster (z. B. Argo CD) zieht den gewünschten Zustand aus Git, erkennt Drift und erlaubt saubere Rollbacks über Git/Helm."
      ],
      sampleAnswer: "Wir nutzen ein gemeinsames Helm Chart und trennen Umgebungswerte wie Replicas, Ressourcenlimits oder Routes über eigene values-Dateien pro Umgebung. Die CI-Pipeline baut, prüft und pusht das Image in die Registry und trägt dann nur den neuen Image-Tag im GitOps-Repository ein. Ein GitOps-Controller im Cluster gleicht den Ist-Zustand mit Git ab – dadurch braucht die CI keinen direkten Cluster-Schreibzugriff und jede Änderung ist über Git nachvollziehbar."
    },
    {
      id: "q4",
      category: "Prometheus, Grafana & Harbor",
      prompt: "Welche Rolle spielen Prometheus, Grafana und Harbor im Zusammenspiel auf einer Container-Plattform?",
      hint: "Prometheus sammelt Metriken & löst Alerts aus, Grafana visualisiert, Harbor sichert & verteilt Images/Artefakte.",
      keyPoints: [
        "Prometheus erfasst Metriken (z. B. über ServiceMonitors/Exporter) und steuert über Alertmanager zielgerichtete Alarme.",
        "Grafana visualisiert Cluster-, Workload- und Service-Metriken für Betrieb und schnelle Fehleranalyse.",
        "Harbor fungiert als kontrollierte Registry mit Vulnerability Scanning, Zugangssteuerung, Retention/Garbage Collection und ggf. Mirroring."
      ],
      sampleAnswer: "Harbor sichert den Anfang der Lieferkette: Images werden dort geprüft, verwaltet und mit Retention und Garbage Collection sauber gehalten, damit nur verlässliche Artefakte in die Cluster kommen. Im Betrieb sammelt Prometheus Metriken und triggert bei echten Störungen oder Engpässen Alerts, während Grafana die Dashboards für den schnellen Überblick im Alltag liefert."
    },
    {
      id: "q5",
      category: "Übergabe & Public Sector",
      prompt: "Diese Rolle soll Kontinuität nach einem Teamwechsel sichern und läuft im öffentlichen Sektor (inkl. SÜ2/ZÜ und Dokumentation). Wie gestalten Sie die Einarbeitung und Übergabe?",
      hint: "Strukturiertes Sichten, gezielte Rückfragen, Runbooks/Dokumentation pflegen und verbindliche Abstimmung zu SÜ2/ZÜ & Präsenz.",
      keyPoints: [
        "Systematisch bestehenden Stand, Git-Repositories, Cluster-Setups und offene Aufgaben sichten statt blind einzugreifen.",
        "Wissen sichern, Lücken in Runbooks/Dokumentationen schließen und gezielt Rückfragen stellen.",
        "Klare Kommunikation und Verbindlichkeit bei Dokumentation, Übergabe-Meilensteinen sowie SÜ2/ZÜ-Prozess und Präsenzterminen."
      ],
      sampleAnswer: "Bei einer Übergabe starte ich damit, mir einen sauberen Überblick über bestehende Repositories, Cluster-Konfigurationen, offene Tickets und laufende Aufgaben zu verschaffen und gezielt offene Fragen mit dem Team zu klären. Alles, was ich dabei lerne oder anpasse, halte ich in klaren, nachvollziehbaren Dokumentationen und Runbooks fest, damit das Team verlässliche Kontinuität hat. Organisatorisch bringe ich die volle Bereitschaft für SÜ2/ZÜ, vereinbarte Präsenztermine und saubere Dokumentation mit."
    }
  ];

  const storageKey = "velvetreptile_l1_quiz_v1";
  let state = {};
  let filterMode = "all";

  try {
    state = JSON.parse(localStorage.getItem(storageKey) || "{}");
  } catch (e) {
    state = {};
  }

  function saveState() {
    try {
      localStorage.setItem(storageKey, JSON.stringify(state));
    } catch (e) {}
  }

  function updateSummary() {
    let totalPoints = 0;
    let ratedCount = 0;

    questions.forEach((q) => {
      const val = state[q.id];
      if (typeof val === "number") {
        totalPoints += val;
        ratedCount += 1;
      }
    });

    const maxRatedPoints = ratedCount * 2;
    const scoreText = document.getElementById("quiz-score-text");
    const banner = document.getElementById("quiz-summary-banner");

    scoreText.textContent = `${totalPoints} / ${maxRatedPoints} Punkte (${ratedCount} / ${questions.length} Fragen bewertet)`;

    if (ratedCount === 0) {
      banner.innerHTML = `<strong>Status:</strong> Noch keine Frage bewertet – starte mit der ersten Frage und prüfe deine Antwort in 60–90 Sekunden.`;
      return;
    }

    const ratio = totalPoints / maxRatedPoints;
    let levelText = "";
    if (ratio >= 0.85) {
      levelText = "Sehr starker Stand – deine Antworten wirken strukturiert und praxisnah. Konzentriere dich jetzt auf knappe Formulierungen und eigene Praxisbeispiele.";
    } else if (ratio >= 0.55) {
      levelText = "Gute Basis – die Kernideen sind da. Schnapp dir die mit '1 Punkt' oder '0 Punkte' markierten Fragen und übe sie noch einmal laut.";
    } else {
      levelText = "Guter Startpunkt für die Vorbereitung – nutze die Musterlösungen und deine Nachschlagewerk-Artikel, um die Kernpunkte gezielt zu festigen.";
    }

    banner.innerHTML = `<strong>Trainingsstand (${ratedCount}/${questions.length} bewertet):</strong> ${levelText}`;
  }

  function render() {
    const container = document.getElementById("quiz-questions-container");
    container.innerHTML = "";

    const visibleQuestions = questions.filter((q) => {
      if (filterMode === "open") {
        return typeof state[q.id] !== "number";
      }
      return true;
    });

    if (visibleQuestions.length === 0) {
      container.innerHTML = `<p>Alle Fragen sind aktuell bewertet! Klicke auf <strong>Alle Fragen</strong> oder <strong>Zurücksetzen</strong>, um noch eine Runde zu drehen.</p>`;
      updateSummary();
      return;
    }

    visibleQuestions.forEach((q, idx) => {
      const currentRating = state[q.id];
      const card = document.createElement("div");
      card.style.cssText = "border: 1px solid rgba(128,128,128,0.25); border-radius: 10px; padding: 1.25rem; margin-bottom: 1.25rem;";

      const keyPointsHtml = q.keyPoints.map((kp) => `<li>${kp}</li>`).join("");

      const ratingButtons = [
        { label: "Sitzt sicher (2 Pkt.)", value: 2 },
        { label: "Teilweise / Nachschlagen (1 Pkt.)", value: 1 },
        { label: "Noch unsicher (0 Pkt.)", value: 0 }
      ]
        .map((btn) => {
          const active = currentRating === btn.value;
          const activeStyle = active
            ? "background: #2b6cb0; color: #fff; border-color: #2b6cb0; font-weight: 600;"
            : "background: transparent; border-color: rgba(128,128,128,0.35);";
          return `<button type="button" data-qid="${q.id}" data-val="${btn.value}" class="quiz-rate-btn" style="padding: 0.35rem 0.7rem; border-radius: 6px; border: 1px solid; cursor: pointer; ${activeStyle}">${btn.label}</button>`;
        })
        .join("");

      card.innerHTML = `
        <div style="font-size: 0.85rem; opacity: 0.75; margin-bottom: 0.35rem;">
          Frage ${idx + 1} · <strong>${q.category}</strong>
        </div>
        <h3 style="margin-top: 0; margin-bottom: 0.75rem;">${q.prompt}</h3>
        <p style="font-size: 0.92rem; opacity: 0.85; margin-bottom: 0.9rem;">
          <strong>Denkanstoß:</strong> ${q.hint}
        </p>
        <details style="margin-bottom: 1rem;">
          <summary style="cursor: pointer; font-weight: 600;">Musterlösung &amp; Kernpunkte anzeigen</summary>
          <div style="margin-top: 0.75rem; padding: 0.9rem 1rem; border-radius: 8px; background: rgba(128,128,128,0.08);">
            <p style="margin-top: 0;"><strong>Wichtige Stichpunkte:</strong></p>
            <ul>${keyPointsHtml}</ul>
            <p style="margin-bottom: 0.25rem;"><strong>Beispiel-Formulierung:</strong></p>
            <p style="margin-top: 0; margin-bottom: 0;">„${q.sampleAnswer}“</p>
          </div>
        </details>
        <div style="display: flex; flex-wrap: wrap; gap: 0.5rem; align-items: center;">
          <span style="font-size: 0.9rem; margin-right: 0.25rem;"><strong>Selbstbewertung:</strong></span>
          ${ratingButtons}
        </div>
      `;

      container.appendChild(card);
    });

    container.querySelectorAll(".quiz-rate-btn").forEach((btn) => {
      btn.addEventListener("click", function () {
        const qid = this.getAttribute("data-qid");
        const val = Number(this.getAttribute("data-val"));
        state[qid] = val;
        saveState();
        render();
      });
    });

    updateSummary();
  }

  document.getElementById("quiz-filter-all").addEventListener("click", function () {
    filterMode = "all";
    render();
  });

  document.getElementById("quiz-filter-open").addEventListener("click", function () {
    filterMode = "open";
    render();
  });

  document.getElementById("quiz-reset").addEventListener("click", function () {
    state = {};
    saveState();
    filterMode = "all";
    render();
  });

  render();
})();
</script>

## Eigene Fragen ergänzen

Wenn du nach dem L1-Gespräch (oder schon vorher) eigene Fragen ergänzen möchtest, kannst du im Array `questions` einfach ein weiteres Objekt mit `id`, `category`, `prompt`, `hint`, `keyPoints` und `sampleAnswer` hinzufügen – der Punktestand und der Filter passen sich automatisch an.
