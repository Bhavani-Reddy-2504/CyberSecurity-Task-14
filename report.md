# Linux Server Hardening Report
**Task 14 – Security Configuration Implementation**

---

## Introduction
Linux server hardening is a critical process to reduce vulnerabilities and minimize attack surfaces. This task focused on applying essential security configurations to a Kali Linux virtual machine.

---

## Methodology

### 1. System Enumeration
Initial review of:
- Current logged-in user
- Running services
- Open network ports

This provided a baseline understanding of the system state.

---

### 2. User and Privilege Review
System accounts were reviewed using `/etc/passwd`.  
The sudo group was verified to ensure only authorized users have administrative privileges.

---

### 3. SSH Security Hardening
The SSH configuration file `/etc/ssh/sshd_config` was modified to:

PermitRootLogin no

The SSH service was restarted and verified to ensure secure configuration.

---

### 4. System Updates
The system was updated using:

- apt update
- apt upgrade

Unattended upgrades were enabled to maintain security automatically.

---

### 5. Firewall Configuration
UFW (Uncomplicated Firewall) was installed and configured:

- Default incoming traffic: Denied
- Default outgoing traffic: Allowed
- SSH explicitly allowed
- Firewall enabled and verified

---

### 6. Service Control
Active services were reviewed.  
Unnecessary services were stopped to reduce attack surface.

---

### 7. File Permission Security
Sensitive file `/etc/shadow` was verified to have permission:

640 (rw-r-----)

This ensures:
- Root has full control
- Group has read access
- Others have no access

---

### 8. Log Monitoring
System logs were reviewed using:
- journalctl
- last command

This ensures login attempts and authentication activities are monitored.

---

## Results
The Linux environment was successfully hardened through:
- Access restriction
- Service management
- Firewall configuration
- Log monitoring
- Secure file permissions

---

## Conclusion
This task demonstrated practical Linux hardening techniques that significantly reduce security risks. Proper configuration, regular updates, and monitoring are essential components of system security.
