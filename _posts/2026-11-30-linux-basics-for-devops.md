---
title: "Linux Basics for DevOps: Users, SSH, Cron & SELinux"
date: 2026-11-30 10:00:00 +0100
categories: [Tech, Linux]
---

As a DevOps or Cloud Engineer, you can't escape Linux. Whether you are managing EC2 instances on AWS, troubleshooting a Kubernetes node, or writing automation scripts, a solid understanding of the Linux operating system is mandatory.

I recently went through the first week of a comprehensive DevOps course, focusing on Linux fundamentals. Here is a summary of the core concepts I revisited – a quick reference guide for daily operations.

## 1. User Setup & Management

Automation is key, and that includes user creation. Instead of interactive prompts, we can create users non-interactively using the `useradd` command.

*   **Non-Interactive User Setup:** 
    `sudo useradd -m -s /bin/bash devuser`
    *(The `-m` creates the home directory, `-s` sets the default shell).*
*   **Temporary Users:** If you need a user for a short period, you can set an expiry date using `chage`.
    `sudo chage -E 2026-12-31 devuser` (The account expires on Dec 31, 2026).

## 2. Secure SSH Access

Security is paramount. Allowing root login via SSH is a massive security risk.

*   **Disable Root SSH:** Edit `/etc/ssh/sshd_config` and set `PermitRootLogin no`. Then restart the SSH service (`sudo systemctl restart sshd`).
*   **SSH Key Authentication:** Passwords can be brute-forced. Always use SSH keys. 
    Generate a key pair (`ssh-keygen -t ed25519`), copy the public key to the server (`ssh-copy-id user@server`), and disable password authentication in the SSH config (`PasswordAuthentication no`).

## 3. Script Execution Permissions

If you write a shell script, you need to make it executable before you can run it.

*   **Make it executable:** `chmod +x my_script.sh`
*   **Run it:** `./my_script.sh` (The `./` tells the shell to look in the current directory).

## 4. Automating with Cron Jobs

Cron is the standard scheduler in Linux. It's perfect for backups, log rotation, or running regular maintenance scripts.

*   **Edit Crontab:** `crontab -e`
*   **Cron Syntax:** `* * * * * command`
    *(Minute, Hour, Day of Month, Month, Day of Week)*
*   **Example (Run every day at 2:30 AM):** 
    `30 2 * * * /path/to/backup_script.sh`

## 5. SELinux (Security-Enhanced Linux)

SELinux is a mandatory access control (MAC) security mechanism built into the Linux kernel. It's notoriously complex but powerful. Most modern RHEL/CentOS systems have it enabled by default.

*   **Check Status:** `getenforce` (Returns Enforcing, Permissive, or Disabled).
*   **Fixing Context Issues:** If an application can't access a file (e.g., Nginx can't read a web directory), it's often an SELinux context issue. 
*   **Troubleshooting:** Use `ausearch` or `grep` in `/var/log/audit/audit.log` to find the denial.
*   **Temporary Fix (for testing):** `setenforce 0` (Switches to Permissive mode).
*   **Permanent Fix:** `semanage fcontext -a -t httpd_sys_content_t "/var/www/html(/.*)?"` (Sets the correct context for web content).

## My Key Learning

Linux is not just a tool – it's the foundation of the cloud. Mastering user permissions, SSH security, and cron jobs makes you a more efficient and secure DevOps engineer. It’s much easier to debug a Kubernetes pod when you understand what’s happening at the OS level underneath.

What is your go-to Linux command for troubleshooting? Let me know in the comments!
