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
```
*(During installation, set your HOME_NET IP range, e.g., `192.168.1.0/24` or `10.0.2.0/24`)*

### 2. Disable Hardware Offloading
To ensure Snort inspects all packets without kernel drops, disable NIC offloading on your sniffing interface (e.g., `eth0`):

```bash
sudo ethtool -K eth0 rx off tx off sg off tso off gso off gro off lro off
```

---

## ⚙️ Configuration (`snort.conf`)

Edit `/etc/snort/snort.conf` and ensure your `HOME_NET` variable is set correctly:

```text
# Correct syntax for HOME_NET
var HOME_NET 10.0.2.15/24
var EXTERNAL_NET !$HOME_NET
```

### Validate Configuration
```bash
sudo snort -T -c /etc/snort/snort.conf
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

# 1. ICMP Ping Detection
alert icmp any any -> $HOME_NET any (msg:"[ALERT] ICMP Ping Detected"; sid:1000001; rev:1;)

# 2. HTTP Suspicious Command Injection
alert tcp any any -> $HOME_NET any (msg:"[ALERT] HTTP Command Injection Attempt"; content:"/bin/bash"; sid:1000002; rev:1;)

# 3. Port Scan / TCP SYN Spike
alert tcp any any -> $HOME_NET any (msg:"[ALERT] TCP Connection Attempt"; flags:S; sid:1000003; rev:1;)
# Detect HTTP Basic Attack / Shell Attempt
alert tcp any any -> $HOME_NET 80 (msg:"HTTP Bash Command Attempt"; content:"/bin/bash"; sid:1000002; rev:1;)
```

---

## 🧪 Running & Testing Snort

### 1. Run Snort in NIDS Mode (Console Alerts)
```bash
sudo snort -A console -q -c /etc/snort/snort.conf -i eth0
```

### 2. Generate Test Traffic (From Client/Attacker)
```bash
# Test 1: ICMP Ping
ping -c 3 <SNORT_IP>

# Test 2: HTTP Rule Trigger
curl "http://<SNORT_IP>/?cmd=/bin/bash"
```

---

## 📄 Logs
Alert logs are written to `/var/log/snort/alert`. To monitor logs live in a separate terminal:
```bash
sudo tail -f /var/log/snort/alert
```
