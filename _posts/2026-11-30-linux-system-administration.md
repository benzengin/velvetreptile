---
title: "Linux System Administration: Ansible, Databases & Troubleshooting"
date: 2026-11-30 12:00:00 +0100
categories: [Tech, Linux]
---

After covering the basics (users, SSH, cron), the next step in the DevOps journey is system administration. Day 8 to 14 of my course focused on configuration management, database administration, network services, and deep-dive troubleshooting.

Here is my summary of these essential system administration skills.

## 1. Configuration Management with Ansible (Day 8)

Ansible is a cornerstone of modern Infrastructure as Code (IaC) and automation. It's agentless (uses SSH) and declarative. 

*   **Installation:** `sudo apt install ansible` (or via `pip`).
*   **Inventory:** Define your servers in `/etc/ansible/hosts`.
*   **Ad-Hoc Commands:** `ansible all -m ping` (Test connectivity to all hosts).
*   **Playbooks:** The real power lies in YAML playbooks. A simple playbook to install a package looks like this:
    ```yaml
    - name: Install Nginx
      hosts: webservers
      become: yes
      tasks:
        - name: Ensure Nginx is installed
          apt:
            name: nginx
            state: present

2. MariaDB Troubleshooting (Day 9)
Databases are the heart of most applications. When MariaDB (MySQL) fails, you need to know where to look.

Check the Service: systemctl status mariadb

Log Files: The most important file is /var/log/mysql/error.log. Always check here first.

Access Denied? If you get "Access denied for user", check the user privileges in the database: SELECT user, host FROM mysql.user;

Locked Tables: If a transaction is hanging, use SHOW PROCESSLIST; to see what's running and kill a blocking thread with KILL <thread_id>;.

3. Network Services (Day 12)
Understanding how DNS, DHCP, and web services interact is crucial for any infrastructure.

DNS (Bind9): Check configuration with named-checkconf and zones with named-checkzone. Use dig or nslookup to test resolution from the client side.

DHCP: Ensure the subnet mask and gateway in /etc/dhcp/dhcpd.conf are correct.

Web Server: If a site isn't loading, check the Nginx/Apache error logs (/var/log/nginx/error.log) and ensure the service is listening on the correct ports (ss -tulpn | grep 80).

4. Firewall Management with IPTables (Day 13)
While modern systems use firewalld or ufw, understanding iptables is still essential for low-level network security.

List Rules: sudo iptables -L -v -n (The -n prevents DNS resolution, making it faster).

Allow SSH (Port 22): sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

Block an IP: sudo iptables -A INPUT -s 192.168.1.100 -j DROP

Save Rules: Depending on the distro, use iptables-save or netfilter-persistent save to make rules persistent across reboots.

5. Linux Process Troubleshooting (Day 14)
When a server is slow or a service crashes, it's time to play detective.

Top / Htop: The first stop. Look for high CPU or Memory usage (Load Average).

I/O Wait: If the CPU is idle but the system is slow, check disk I/O with iostat -x 1.

Memory Leaks: Use free -m to check available memory. If swap is heavily used, something is wrong.

Strace: If a process is hanging, strace -p <PID> shows you exactly which system call it's stuck on (e.g., waiting for a network response or a file lock).

LSOF: To see which process is using a specific file or port: lsof -i :8080.

My Key Learning
System administration is about knowing the layers. When an app fails, check the app logs, then the database, then the network, and finally the OS. Tools like strace and lsof are your best friends when standard logs don't tell the whole story.

What is your favorite Linux troubleshooting tool? Let me know!
