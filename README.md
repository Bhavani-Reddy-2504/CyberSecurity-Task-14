# Task 14 – Linux Server Hardening

## Overview
This task demonstrates Linux server hardening techniques implemented in a Kali Linux environment. The objective was to improve system security by reviewing configurations, restricting access, enabling firewall protection, securing file permissions, and monitoring system logs.

All steps were performed in a controlled virtual machine environment for educational and cybersecurity learning purposes.

---

## Environment Details
- Operating System: Kali Linux
- Platform: VMware Virtual Machine
- User: kali
- Scope: Local hardening and configuration review

---

## Objectives
- Review system users and services
- Restrict root SSH access
- Enable and configure firewall
- Update and secure the system
- Secure sensitive files
- Monitor authentication and system logs

---

## Steps Performed

### 1. System Review
- Reviewed current user
- Checked open ports
- Listed active services

### 2. User and Sudo Review
- Verified system users
- Checked sudo group membership
- Removed unused accounts (if any)

### 3. SSH Hardening
- Disabled root login via SSH
- Restarted SSH service
- Verified SSH status

### 4. System Updates
- Updated package repositories
- Upgraded system packages
- Enabled unattended upgrades

### 5. Firewall Configuration
- Installed UFW
- Set default deny for incoming traffic
- Allowed SSH service
- Enabled firewall

### 6. Service Management
- Reviewed running services
- Stopped unnecessary services
- Verified service status

### 7. File Permission Hardening
- Checked `/etc/shadow` permissions
- Ensured permission mode 640

### 8. Log Monitoring
- Reviewed system logs using journalctl
- Checked login history using `last`
- Verified SSH authentication logs

---

## Final Outcome
The Linux system was hardened by:
- Disabling root SSH login
- Securing firewall rules
- Updating packages
- Restricting sensitive file access
- Monitoring authentication activity

This task successfully improved the security posture of the Linux environment.
