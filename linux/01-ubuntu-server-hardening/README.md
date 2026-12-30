# 🛡️ Lab 01: Ubuntu Server 26.04 Baseline Security Hardening

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu%2026.04.1%20LTS-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Linux%20Hardening-success?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-SSH%20%7C%20UFW%20%7C%20Fail2ban-blue?style=flat-square)

## 📌 Objective
Perform baseline security hardening on a fresh **Ubuntu Server 26.04.1 LTS** instance by auditing the initial network state, enforcing least-privilege access with a dedicated administrative account, securing SSH, enabling the UFW firewall, and deploying Fail2ban for automated brute-force mitigation.

## 🖥️ Lab Environment
| Component | Specification |
| :--- | :--- |
| **Operating System** | Ubuntu Server 26.04.1 LTS (`7.0.0-56-generic x86_64`) |
| **Network Interface** | `ens33` — `172.21.141.22/20` (Gateway: `172.21.128.1`) |
| **Management Client** | Windows PowerShell OpenSSH Client |
| **Virtualization** | VMware Workstation / Homelab |

---

## 🛠️ Implementation Steps

### 1️⃣ Create a Dedicated Administrative User (`sudo`)
To avoid using the `root` account for day-to-day administration, a dedicated user (`Helpdesk`) was created and added to the `sudo` group.

```bash
sudo adduser Helpdesk
sudo usermod -aG sudo Helpdesk
id Helpdesk
```
![Helpdesk User and Sudo Privileges](screenshots/01_helpdesk_sudo.png)

---

### 2️⃣ Network & Port Baseline Audit
Before applying any firewall or service restrictions, the current IP configuration, routing table, and listening TCP/UDP sockets were audited.

```bash
ip a
ip r
ss -tulpn
```
- **Active TCP Listening Port:** `22` (`0.0.0.0:22` and `[::]:22`) for SSH.
- **Local DNS/NTP Listeners:** Port `53` (`systemd-resolved`) and Port `323` (`chrony`) bound to loopback.

![Network Baseline](screenshots/02_network_baseline.png)

---

### 3️⃣ SSH Service Hardening
Direct root login over SSH was disabled in `/etc/ssh/sshd_config` (`PermitRootLogin no`). The configuration syntax was validated before restarting the service.

```bash
sudo nano /etc/ssh/sshd_config
# Set: PermitRootLogin no

sudo sshd -t
sudo systemctl restart sshd
sudo systemctl status sshd
```
![SSH Config Hardening](screenshots/03_ssh_config.png)
![SSH Service Status](screenshots/04_ssh_service_status.png)

---

### 4️⃣ Host Firewall Configuration (UFW)
Enabled the Uncomplicated Firewall (UFW) with a **default-deny incoming** policy and explicitly allowed SSH (`22/tcp`) to preserve remote management access.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw enable
sudo ufw status verbose
```
![UFW Firewall Status](screenshots/05_ufw_status.png)

---

### 5️⃣ Brute-Force Protection (Fail2ban)
Installed and enabled **Fail2ban** to actively monitor `ssh.service` via the `systemd` journal and automatically ban IP addresses with repeated failed login attempts.

```bash
sudo apt update && sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```
![Fail2ban Status](screenshots/06_fail2ban_status.png)

---

## ✅ Verification
Remote SSH connectivity was tested from Windows PowerShell using the newly created `Helpdesk` account to confirm access remained intact after hardening.

```powershell
ssh Helpdesk@172.21.141.22
```
Once authenticated, the user context (`whoami`) and kernel version (`uname -a`) were verified.

![SSH Remote Login Verification](screenshots/07_ssh_remote_login_test.png)
