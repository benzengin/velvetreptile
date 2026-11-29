---
title: "AWS SAA in Practice: EC2 – The Workhorse of the Cloud"
date: 2026-11-01 12:00:00 +0100
categories: [Tech, AWS]
---

If IAM is the foundation of AWS security, **EC2 (Elastic Compute Cloud)** is the workhorse. It’s the service that provides virtual servers in the cloud, and it’s the backbone of countless architectures.

For the SAA-C03 exam, you don’t just need to know *how* to launch an instance – you need to understand *which* instance type to choose, *how* to secure it, and *how* to pay for it efficiently.

Here is my practical breakdown of EC2 for the exam:

## 1. Instance Types – It’s All About the Ratio

AWS offers hundreds of instance types, but they are grouped into families based on their use case:
- **General Purpose (T, M):** Balanced CPU, memory, and networking. Good for web servers and small databases. (e.g., `t3.micro`, `m5.large`).
- **Compute Optimized (C):** High CPU. Good for batch processing, gaming servers, or high-performance web servers.
- **Memory Optimized (R, X):** High memory. Good for in-memory databases (Redis), big data processing, or real-time analytics.
- **Storage Optimized (I, D):** High disk throughput. Good for NoSQL databases (Cassandra) or data warehousing.

**Exam Tip:** If a question describes a workload that needs a lot of RAM (like an in-memory cache), look for the `R` family. If it needs raw CPU power, look for the `C` family.

## 2. Security Groups vs. Network ACLs

This is a classic exam trap.
- **Security Groups:** Act as a *virtual firewall for the instance*. They are **stateful** (if you allow inbound traffic, the outbound response is automatically allowed). By default, all inbound is denied and all outbound is allowed.
- **Network ACLs (NACL):** Act as a *firewall for the subnet*. They are **stateless** (you must explicitly allow both inbound and outbound rules). They are evaluated in order (lowest number first).

**Real-world example:** If an EC2 instance can’t reach the internet, check the Security Group outbound rules *and* the NACL outbound rules. I’ve seen many incidents where the Security Group was correct, but the NACL blocked the return traffic.

## 3. Purchasing Options – The Cost Optimization Play

The exam loves to test your knowledge of how to save money:
- **On-Demand:** Pay by the second. Most expensive, but flexible. Good for unpredictable workloads.
- **Reserved Instances (RI):** 1 or 3-year commitment. Huge discount (up to 72%). Good for steady-state applications (e.g., a database).
- **Savings Plans:** Similar to RIs, but more flexible (commit to a dollar amount per hour instead of a specific instance type).
- **Spot Instances:** Bid for unused capacity. Up to 90% discount, but AWS can terminate them with a 2-minute warning. Good for fault-tolerant workloads (e.g., batch jobs).
- **Dedicated Hosts:** A physical server dedicated to you. Used for compliance or licensing (e.g., Windows Server licenses).

## 4. User Data and Metadata

- **User Data:** A script that runs when the instance first boots. I use it to install packages or configure the application automatically.
- **Instance Metadata:** You can query `http://169.254.169.254/latest/meta-data/` from inside the instance to get information (e.g., the public IP, the IAM role attached). This is essential for automation.

**Exam Tip:** If you need an EC2 instance to have access to S3, don't put access keys in the User Data! Attach an **IAM Role** to the instance.

## My Key Learning

EC2 is simple to start but complex to master. For the SAA exam, focus on the **families (T, M, C, R)** to match the workload, and memorize the **purchasing options** (Spot vs. Reserved vs. On-Demand). In the real world, always use Security Groups with the principle of least privilege and automate the setup with User Data.

What’s your favorite EC2 instance family for web applications? Have you ever had an incident where a Security Group or NACL caused a connection issue?
