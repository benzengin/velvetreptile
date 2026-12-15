---
title: "High Availability vs. Auto Scaling auf AWS: Warum beides nicht dasselbe ist (EC2, ALB, ASG & CloudWatch)"
date: 2026-12-15 08:10:00 +0100
lang: de
categories: [DevOps, Cloud-Architektur]
tags: [aws, high-availability, auto-scaling, ec2, alb, cloudwatch, multi-az, terraform, system-design, devops]
mermaid: true
---

> **TL;DR:** **High Availability (Hochverfügbarkeit)** und **Auto Scaling** werden im Cloud-Alltag und in Interviews oft verwechselt – lösen aber zwei völlig unterschiedliche Probleme: **High Availability bedeutet, Ausfälle zu überstehen** (*Multi-AZ Redundanz & automatisches Failover*), während **Auto Scaling bedeutet, sich dynamisch an Nachfrage anzupassen** (*Elastizität & Kostenkontrolle*). Erst das Zusammenspiel aus **Application Load Balancer (ALB)**, **Auto Scaling Groups (ASG)** über mehrere Availability Zones und **Amazon CloudWatch** macht eine AWS-Architektur sowohl ausfallsicher als auch kosteneffizient.
{: .prompt-info }

## 1. Der Kernunterschied auf einen Blick

Ein klassischer Denkfehler in der Cloud-Architektur lautet: *„Wir nutzen eine Auto Scaling Group – also ist unsere Anwendung hochverfügbar.“* Das stimmt nur dann, wenn die ASG auch über **mehrere Availability Zones (Multi-AZ)** verteilt und mit mindestens zwei laufenden Instanzen konfiguriert ist.

| Dimension | High Availability (Hochverfügbarkeit) | Auto Scaling (Elastizität) |
| :--- | :--- | :--- |
| **Zentrales Ziel** | **Ausfälle überstehen** (Hardware-, Instanz- oder AZ-Ausfall ohne spürbare Downtime) | **Sich an Nachfrage anpassen** (Kapazität bei Lastspitzen erhöhen, bei Ruhe senken) |
| **Auslöser (Trigger)** | Health-Check-Fehler, Instanz-Crash oder Ausfall einer Availability Zone | Performance-Metriken wie CPU-Auslastung, ALB Request Count oder Queue-Tiefe |
| **AWS-Kernmechanismus** | Multi-AZ Deployment, ALB Health Checks, ASG Self-Healing (`min_size >= 2`) | CloudWatch Alarme, Target Tracking / Step Scaling Policies, Warmup & Cooldown |
| **Hauptnutzen** | Zuverlässigkeit, SLA-Erfüllung, Vermeidung von Single Points of Failure | Kostenoptimierung (*Pay-as-you-go*) und konstante Antwortzeiten bei Traffic-Bursts |

## 2. Referenzarchitektur: Multi-AZ ALB, Auto Scaling Group & CloudWatch

In einer gut konstruierten AWS-Architektur arbeiten vier Komponenten nahtlos zusammen:

```mermaid
flowchart TB
    USER["Nutzer / Clients"] --> ALB["Application Load Balancer (ALB)<br/>Multi-AZ Entrypoint + Health Checks"]
    
    subgraph AZ1["Availability Zone A (eu-central-1a)"]
        EC2_1["EC2 Instanz 1 (Healthy ✅)"]
        EC2_2["EC2 Instanz 2 (Scale-Out ➕)"]
    end
    
    subgraph AZ2["Availability Zone B (eu-central-1b)"]
        EC2_3["EC2 Instanz 3 (Healthy ✅)"]
        EC2_4["EC2 Instanz 4 (Unhealthy ❌ → ASG ersetzt)"]
    end

    ALB -->|"Traffic nur an gesunde Targets"| EC2_1 & EC2_2 & EC2_3
    ALB -.->|"Kein Traffic bei fehlgeschlagenem Health Check"| EC2_4
    CW["Amazon CloudWatch<br/>(CPU / RequestCountPerTarget)"] -->|"Trigger Scale-Out / Scale-In"| ASG["Auto Scaling Group (ASG)<br/>Min: 2 | Desired: 3 | Max: 8"]
    ASG -.->|"Steuert Kapazität & Self-Healing"| AZ1 & AZ2
```

### Wie die Bausteine zusammenspielen

1. **Multi-AZ Deployment (High Availability):**
   Die EC2-Instanzen laufen verteilt über mindestens zwei getrennte Rechenzentrums-Standorte (*Availability Zones*). Fällt eine komplette AZ aus, übernimmt die verbleibende AZ sofort den gesamten Traffic.
2. **Application Load Balancer & Self-Healing:**
   Der ALB prüft kontinuierlich den Gesundheitszustand (`/health`) jeder Instanz. Reagiert eine Instanz nicht mehr, nimmt der ALB sie umgehend aus der Rotation, und die ASG startet automatisch eine frische Ersatzinstanz.
3. **Intelligente Skalierung mit CloudWatch, Warmup & Cooldown:**
   CloudWatch überwacht Metriken wie `ASGAverageCPUUtilization` oder `ALBRequestCountPerTarget`. Damit neu gestartete Instanzen nicht sofort weitere Scale-Out-Aktionen auslösen, während sie noch booten, sorgen **Instance Warmup** und **Cooldown-Perioden** für ruhige, stabile Skalierungsentscheidungen ohne *Flapping*.

## 3. Capacity Management: Min, Desired & Max richtig wählen

Jede Auto Scaling Group wird über drei Kapazitätsgrenzen gesteuert:

* **`Minimum Capacity` (Grundlast & HA-Basis):** Definiert die minimale Anzahl laufender Instanzen. Für echte Multi-AZ-Hochverfügbarkeit sollte `Min >= 2` (über mindestens zwei AZs) gesetzt sein, damit beim Ausfall einer Instanz keine Kapazitätslücke entsteht.
* **`Desired Capacity` (Aktueller Soll-Zustand):** Die Zielanzahl an Instanzen, die die ASG im aktuellen Moment aktiv hält – dieser Wert wird durch Scaling Policies dynamisch nach oben oder unten angepasst.
* **`Maximum Capacity` (Kostendeckel & Schutz vor Runaway-Scaling):** Begrenzt die maximale Instanzanzahl nach oben und schützt dein AWS-Budget bei unerwarteten Traffic-Spitzen oder DDoS-Ereignissen.

## 4. Infrastructure as Code: Terraform-Beispiel (ALB + ASG + Target Tracking)

So setzt du eine hochverfügbare und elastische Auto Scaling Group mit **Target Tracking Scaling** (Zielwert: 60 % durchschnittliche CPU-Auslastung) deklarativ in Terraform um:

```hcl
resource "aws_autoscaling_group" "web_asg" {
  name                      = "prod-web-asg"
  vpc_zone_identifier       = [aws_subnet.private_a.id, aws_subnet.private_b.id]
  target_group_arns         = [aws_lb_target_group.web_tg.arn]
  health_check_type         = "ELB"
  health_check_grace_period = 120

  min_size         = 2
  desired_capacity = 2
  max_size         = 8

  launch_template {
    id      = aws_launch_template.web_lt.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "prod-web-node"
    propagate_at_launch = true
  }
}

resource "aws_autoscaling_policy" "cpu_target_tracking" {
  name                   = "cpu-target-60-percent"
  autoscaling_group_name = aws_autoscaling_group.web_asg.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 60.0
  }
}
```

## 5. Drei häufige Konfigurationsfehler in der Praxis

1. **`health_check_type = "EC2"` statt `"ELB"`:**
   Bei `EC2` prüft AWS nur, ob die virtuelle Maschine läuft – nicht, ob dein Webserver (`Nginx`, `Tomcat`, `Node.js`) tatsächlich HTTP `200 OK` liefert. Nutze hinter einem ALB immer `health_check_type = "ELB"`.
2. **Zu kurze `health_check_grace_period`:**
   Wenn deine Anwendung 90 Sekunden zum Starten benötigt, die Grace Period aber auf 30 Sekunden steht, markiert die ASG neue Instanzen als *unhealthy* und löscht sie in einer Endlosschleife.
3. **Stateless-Prinzip verletzt:**
   Auto Scaling funktioniert nur zuverlässig, wenn Webserver **zustandslos (stateless)** sind – Sessions gehören in **Amazon ElastiCache (Redis)**, Dateien nach **Amazon S3** und persistente Daten in **Amazon RDS**.

> **Merksatz für Architektur-Reviews & Interviews:** *High Availability* schützt deine Anwendung vor **Ausfällen** (Multi-AZ + Load Balancer + Health Checks), während *Auto Scaling* deine Infrastruktur an **Nachfrage** anpasst (CloudWatch + Scaling Policies + Min/Desired/Max). Erst zusammen erfüllen sie die Säulen **Reliability** und **Cost Optimization** des AWS Well-Architected Frameworks.
{: .prompt-tip }

> **Verwandte Artikel:** *Sichere, hochverfügbare & skalierbare AWS-Infrastruktur (VPC, EC2, ALB, ASG, RDS & SSM)*, *AWS Three-Tier Web Application Deployment mit CloudFormation* sowie *MiniStack: Leichtgewichtiger Open-Source-AWS-Emulator für lokale Entwicklung & Terraform-CI/CD*.
{: .prompt-info }
