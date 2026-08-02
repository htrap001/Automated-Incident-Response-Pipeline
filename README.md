# Snort 2 IDS/IPS Lab on Ubuntu

A lightweight, practical guide and setup for running **Snort 2** as a Network Intrusion Detection System (IDS) / Intrusion Prevention System (IPS) on Ubuntu Linux.

## 🚀 Overview

This repository contains the configuration, custom rules, and verification scripts used to deploy Snort 2 on Ubuntu to detect and alert on malicious network traffic.

### Lab Topology
```text
[ Attacker / Client ] ---> ( Network Interface ) ---> [ Snort 2 IDS / Web Server ]
                                                            │
                                                     [ Alert Logs ]
```

---

## 🛠️ Installation & Setup

### 1. Install Dependencies & Snort 2
```bash
sudo apt update
sudo apt install -y snort ethtool curl
<img width="1920" height="1080" alt="Screenshot (563)" src="https://github.com/user-attachments/assets/cdf646dc-d06d-4a79-9551-00fc1972baae" />

```
*(During installation, set your HOME_NET IP range, e.g., `192.168.1.0/24` or `10.0.2.0/24`)*
---

## ⚙️ Configuration (`snort.conf`)

Edit `/etc/snort/snort.conf` and ensure your `HOME_NET` variable is set correctly:

```text
# Correct syntax for HOME_NET
var HOME_NET 10.0.2.15/24 (your vm's private ip)
var EXTERNAL_NET !$HOME_NET
```

### Validate Configuration
```bash
sudo snort -T -c /etc/snort/snort.conf
<img width="1919" height="1020" alt="Screenshot 2026-08-02 201344" src="https://github.com/user-attachments/assets/4f944774-20ca-4dc3-85db-e02218dea536" />

```
*Look for `Snort successfully validated the configuration!`*

---

## 🛡️ Custom Rules (`local.rules`)

Add your custom detection rules to `/etc/snort/rules/local.rules`:

```snort
# Detect ICMP Ping
alert icmp any any -> $HOME_NET any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)
# ==========================================
# Custom Snort 2 Rules
# ==========================================
<img width="1920" height="1080" alt="Screenshot (565)" src="https://github.com/user-attachments/assets/e854d51a-bfa3-436e-b9a3-8f3deebe477f" />

# 1. FTP traffic
drop tcp any any <> any 21 ( msg:" ftp traffic dropped";  sid:100001; rev:1; )

# 2. ICMP Ping Detection
alert icmp any any -> $HOME_NET any (msg:"[ALERT] ICMP Ping Detected"; sid:1000002; rev:1;)

# 3. HTTP Suspicious Command Injection
alert tcp any any -> $HOME_NET any (msg:"[ALERT] HTTP Command Injection Attempt"; content:"/bin/bash"; sid:1000003; rev:1;)

# 4. SSH Brute Force
drop tcp any any <> any 22 (msg:"CRITICAL: Unauthorized Internal SSH Sweep"; flags:S; threshold: type threshold, track by_src, count 5, seconds 10; sid:1000004; rev:1;)

# 5. SMB Lateral Movement Attempt
drop tcp any any <> any 445 (msg:"CRITICAL: SMB Lateral Movement Attempt"; flow:to_server,established; content:"|ff|SMB"; sid:1000002; rev:1;)
```
---

## 🧪 Running & Testing Snort

### 1. Run Inline Intrusion Prevention System (IPS) mode
```bash
sudo snort -q -A console -i enp0s3:enp0s8 -c /etc/snort/snort.conf --daq afpacket -Q

```

### 2. Generate Test Traffic 
```bash
ftp test.rebex.net
<img width="1920" height="1080" alt="Screenshot (567)" src="https://github.com/user-attachments/assets/cfe14cd9-11c7-488f-933f-6aa63086988d" />
as we can see that snort has dropped the ftp packet therefore ftp connection failed. This means rule is working properly.
```

---
## 3. Without Snort IPS
---
As IPS is not running request ran successfully.
<img width="1920" height="1080" alt="Screenshot (568)" src="https://github.com/user-attachments/assets/9042cfa5-4755-43d2-9c86-e7fb415ddad7" />

---
