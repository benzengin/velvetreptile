---
title: "Projekt-Blueprint: DevSecOps & GitOps Pipeline auf AWS EKS (Jenkins, Trivy, SonarQube & Argo CD)"
date: 2026-12-07 10:45:00 +0100
lang: de
categories: [DevOps, Kurs-Notizen]
tags: [devops, devsecops, gitops, jenkins, argocd, kubernetes, eks, sonarqube, trivy, aws]
mermaid: true
---

> **TL;DR:** Ein kompletter End-to-End-Blueprint für ein Full-Stack-Projekt (**Frontend, Backend, MongoDB & Redis**) auf **AWS EKS** – mit einer automatisierten **DevSecOps-CI-Pipeline in Jenkins** (*Trivy*, *OWASP Dependency-Check*, *SonarQube Quality Gate*, *Docker Build*) und **deklarativem GitOps-CD über Argo CD**, inklusive echter Troubleshooting-Playbooks für `Pending`-Pods, PVC/EBS-CSI-Fehler und `OutOfSync`-States.
{: .prompt-info }

## 1. Architektur & End-to-End-Pipeline im Überblick

Dieses Projekt verbindet **Shift-Left-Security** in der CI-Pipeline mit **Pull-basiertem GitOps** im Kubernetes-Cluster. Jenkins baut und prüft die Anwendung, aktualisiert ausschließlich den Image-Tag im Manifest-Repository, und **Argo CD** synchronisiert den Zielzustand zuverlässig in **AWS EKS**:

```mermaid
flowchart LR
    DEV["1. Git Push<br/>(App Repository)"] --> JENKINS["2. Jenkins CI Pipeline"]
    subgraph SEC["DevSecOps Quality & Security Gates"]
        TRIVY["Trivy FS & Image Scan"]
        OWASP["OWASP Dependency-Check"]
        SONAR["SonarQube Quality Gate"]
    end
    JENKINS --> SEC
    SEC --> HUB["3. Container Registry<br/>(Docker Hub / AWS ECR)"]
    JENKINS -->|"4. Update Image Tag<br/>& Git Commit"| GITOPS_REPO["5. GitOps Manifest Repo<br/>(Single Source of Truth)"]
    ARGOCD["6. Argo CD Controller<br/>(in AWS EKS)"] <-->|"Pull & Drift Sync"| GITOPS_REPO
    ARGOCD --> EKS["7. AWS EKS Workloads<br/>(Frontend, Backend, MongoDB, Redis)"]
```

## 2. Tech-Stack & Komponenten

| Schicht | Werkzeug / Technologie | Aufgabe im Projekt |
| :--- | :--- | :--- |
| **Cloud & Orchestrierung** | AWS EC2 & AWS EKS | EC2 für Jenkins/SonarQube-Build-Server; EKS für produktive Full-Stack-Workloads. |
| **CI-Automatisierung** | Jenkins | Orchestriert Checkout, Security-Scans, Code-Analyse, Image-Build und Manifest-Update. |
| **Security & Qualität** | Trivy, OWASP, SonarQube | Erkennt CVEs im Dateisystem/Image, unsichere Libraries und Code-Smells vor dem Build. |
| **GitOps & CD** | GitHub + Argo CD | Überwacht Kubernetes-Manifeste in Git und synchronisiert Änderungen deklarativ in EKS. |
| **Daten & Caching** | MongoDB & Redis | Persistente Datenhaltung und In-Memory-Caching für das Backend. |

## 3. CI-Pipeline (`Jenkinsfile`) mit DevSecOps-Gates

Im `Jenkinsfile` sind die Security- und Qualitätsprüfungen als feste **Quality Gates** vor dem Docker-Push verankert. Schlägt ein Scan oder das SonarQube-Gate fehl, bricht die Pipeline sofort ab:

```groovy
pipeline {
    agent any

    environment {
        DOCKER_REPO_FE = "myorg/wanderlust-frontend"
        DOCKER_REPO_BE = "myorg/wanderlust-backend"
        IMAGE_TAG      = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        GITOPS_REPO    = "github.com/myorg/wanderlust-gitops-manifests.git"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Trivy Filesystem Vulnerability Scan') {
            steps {
                sh '''
                    trivy fs --exit-code 1 --severity CRITICAL,HIGH --no-progress .
                '''
            }
        }

        stage('3. OWASP Dependency-Check') {
            steps {
                dependencyCheck additionalArguments: '--scan ./backend --format HTML --format XML',
                                odcInstallation: 'OWASP-DC'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }

        stage('4. SonarQube Code Analysis & Quality Gate') {
            steps {
                withSonarQubeEnv('SonarQube-Server') {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey=wanderlust-fullstack \
                          -Dsonar.sources=.
                    '''
                }
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('5. Build & Push Docker Images') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker build -t $DOCKER_REPO_FE:$IMAGE_TAG ./frontend
                        docker build -t $DOCKER_REPO_BE:$IMAGE_TAG ./backend
                        docker push $DOCKER_REPO_FE:$IMAGE_TAG
                        docker push $DOCKER_REPO_BE:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('6. Update GitOps Manifests (CD Trigger)') {
            steps {
                withCredentials([string(credentialsId: 'github-pat', variable: 'GIT_TOKEN')]) {
                    sh '''
                        git clone https://${GIT_TOKEN}@${GITOPS_REPO} gitops-repo
                        cd gitops-repo
                        sed -i "s|image: ${DOCKER_REPO_FE}:.*|image: ${DOCKER_REPO_FE}:${IMAGE_TAG}|g" k8s/frontend-deployment.yaml
                        sed -i "s|image: ${DOCKER_REPO_BE}:.*|image: ${DOCKER_REPO_BE}:${IMAGE_TAG}|g" k8s/backend-deployment.yaml
                        git config user.email "jenkins-ci@example.com"
                        git config user.name "Jenkins CI"
                        git add k8s/
                        git commit -m "chore(cd): bump image tags to ${IMAGE_TAG}"
                        git push origin main
                    '''
                }
            }
        }
    }

    post {
        always {
            emailext(
                subject: "Jenkins Build #${env.BUILD_NUMBER}: ${currentBuild.currentResult}",
                body: "Build-Status: ${currentBuild.currentResult}\nCommit: ${env.GIT_COMMIT}\nLogs: ${env.BUILD_URL}",
                to: "devops-team@example.com"
            )
        }
    }
}
```

## 4. Deklaratives GitOps-Deployment mit Argo CD

Statt dass Jenkins direkten Cluster-Admin-Zugriff auf AWS EKS benötigt, zieht **Argo CD** die aktualisierten Manifeste selbstständig aus dem GitOps-Repository:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: wanderlust-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/wanderlust-gitops-manifests.git
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: wanderlust
  syncPolicy:
    automated:
      prune: true       # Entfernt verwaiste Ressourcen, die in Git gelöscht wurden
      selfHeal: true    # Korrigiert manuelle Änderungen am Cluster automatisch zurück
    syncOptions:
      - CreateNamespace=true
```

## 5. Echte Praxis-Herausforderungen & Troubleshooting-Playbook

Gerade beim Aufbau kompletter EKS-Projekte treten typische Stolpersteine auf, aus denen man am meisten lernt:

### Problem 1: MongoDB- & Redis-Pods hängen in `Pending` (PVC- / Storage-Fehler)

* **Symptom:** `kubectl get pods` zeigt `Pending` für Datenbank-Pods; `kubectl describe pod` meldet `0/2 nodes are available: pod has unbound immediate PersistentVolumeClaims`.
* **Ursache:** Auf einem neuen AWS EKS-Cluster ist der **Amazon EBS CSI Driver** nicht automatisch als Add-on installiert – daher kann Kubernetes keine dynamischen EBS-Volumes für `PersistentVolumeClaims` (PVC) erstellen.
* **Quick-Workaround (nur für Demos):** Austausch des `persistentVolumeClaim` gegen ein flüchtiges `emptyDir`-Volume (Achtung: Daten gehen bei Pod-Neustarts verloren!).
* **Produktions-Lösung (empfohlen):** Den **AWS EBS CSI Driver** inklusive IAM-Rolle (IRSA / Pod Identity) aktivieren und eine `StorageClass` (`gp3`) hinterlegen:

```bash
# AWS EBS CSI Driver Add-on auf EKS installieren
aws eks create-addon \
  --cluster-name wanderlust-eks \
  --addon-name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::<AWS_ACCOUNT_ID>:role/AmazonEKS_EBS_CSI_DriverRole \
  --region eu-central-1
```

### Problem 2: Argo CD meldet `OutOfSync` oder `Degraded`

* **Diagnose:**

```bash
kubectl get applications -n argocd
argocd app diff wanderlust-prod
kubectl get events -n wanderlust --sort-by='.lastTimestamp'
```

* **Ursache & Lösung:** Häufig stimmen Selektoren (`spec.selector.matchLabels`) nicht mit den Pod-Labels überein, oder ein `Deployment` referenziert ein noch nicht vorhandenes `Secret` / `ConfigMap`. Sobald das Manifest in Git korrigiert ist, synchronisiert Argo CD die Ressourcen sauber nach.

### Problem 3: Zugriff auf die Anwendung im Browser

* **Schneller Test während der Entwicklung:**

```bash
kubectl port-forward svc/wanderlust-frontend-svc 8080:80 -n wanderlust --address 0.0.0.0
```

* **Produktions-Lösung:** Den **AWS Load Balancer Controller** im EKS-Cluster installieren und einen `Ingress` (`ingressClassName: alb`) definieren, sodass AWS automatisch einen externen Application Load Balancer samt HTTPS-Zertifikat (ACM) bereitstellt.

> **Wichtige Erkenntnis für Produktion:** Verwende `emptyDir` niemals für echte Datenbanken wie MongoDB in Produktion – sobald ein Worker Node skaliert oder neu gestartet wird, sind alle Datenbankinhalte unwiederbringlich gelöscht. Nutze dafür persistente EBS-Volumes (via EBS CSI Driver) oder einen Managed Service wie Amazon DocumentDB / RDS.
{: .prompt-warning }

> **Verwandte Artikel:** *GitOps mit Kubernetes, Argo CD & Flux*, *DevSecOps & Container Security*, *End-to-End Kubernetes Project Blueprint auf AWS EKS* sowie *Top 7 Kubernetes Real-World Use Cases*.
{: .prompt-tip }
