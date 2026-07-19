# Automated-Incident-Response-Pipeline
Developed a SIEM-less active-response network architecture utilizing Snort 3 in Inline (IPS) mode with the Netfilter Queue (NFQ) DAQ module to achieve sub-second threat containment.
🛠️ Step-by-Step Architecture
You can run this entire project inside a single Virtual Machine or split it across tiny, lightweight Docker containers to keep RAM usage minimal.

Step 1: Run Snort 3 in Inline (IPS) Mode
Most people use Snort in IDS (Intrusion Detection) mode, where it just watches traffic copies. For this project, configure Snort 3 in IPS (Intrusion Prevention) mode using the DAQ (Data Acquisition) NFQ (Netfilter Queue) module.

This forces the Linux kernel to pass network packets directly through Snort before deciding whether to route them.

Configure your Linux firewall to route target traffic through Snort:

Bash
sudo iptables -A FORWARD -j NFQUEUE --queue-num 1
Run Snort to process that queue:

Bash
snort -Q --daq nfq --daq-var queue=1 -c /usr/local/etc/snort/snort.lua
Step 2: Write "Active Block" Signatures
Instead of using the standard alert action in your custom rules, use the drop action.

Write a custom signature targeting a specific L1 threat vector, such as an internal host attempting a malicious lateral movement technique (e.g., trying to exploit EternalBlue or brute-forcing a domain controller):

Plaintext
drop tcp $HOME_NET any -> $HONEYPOT_NET 445 (msg:"CRITICAL: Internal Lateral Movement Detected"; flow:to_server,established; content:"|ff|SMB"; sid:1000001; rev:1;)
When Snort matches this signature, it drops the packet mid-flight so it never reaches the victim machine.

Step 3: The Scripted Response (The "SIEM-less" Automation)
To make this project truly unique, configure Snort to pipe its raw, high-speed binary alert channel (alert_fast or unified2) directly into a lightweight background Python script running as a system service.

When your script detects that a local host has triggered a drop rule:

It immediately invokes a Linux command to completely quarantine the compromised internal machine's MAC/IP address via the local firewall:

Bash
sudo iptables -I INPUT -s [Compromised_Internal_IP] -j DROP
It sends a rich payload webhook notification directly to a Discord or Slack channel dedicated to L1 Alerts, containing the attacker IP, the rule triggered, and a confirmation message: “Host isolated successfully.”

📝 How to Frame This on Your Resume
Automated Incident Response Pipeline: Developed a SIEM-less active-response network architecture utilizing Snort 3 in Inline (IPS) mode with the Netfilter Queue (NFQ) DAQ module to achieve sub-second threat containment.
