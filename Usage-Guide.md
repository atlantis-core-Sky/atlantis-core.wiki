---

## 📚 **PÁGINA 3: Usage-Guide**

```markdown
# Usage Guide

## Starting Atlantis
```bash
source atlantis-venv/bin/activate
cargo run
Type y when asked to start the web interface.

Accessing the Dashboard
Open your browser and go to http://localhost:5173

The dashboard provides real-time control over all modules.

Main Features
🔍 Scan Network (Vigía)
Performs an active network scan using nmap. Discovers devices and updates the memory database.

📡 Run Radar (Radar)
Passively monitors the network via ARP table. Updates device information without sending extra traffic.

🕵️ ARP Scan (ARP Detective)
Detects ARP spoofing attacks. If Auto-Block is enabled, malicious IPs are automatically blocked.

🍯 SSH Honeypot
Simulates SSH on ports 2222, 2223, 2224. Captures login attempts and records them.

🍯 Advanced Honeypots
HTTP: Port 8081 – simulates WordPress, phpMyAdmin, etc.

FTP: Port 21 – captures credentials

SMB: Port 445 – detects ransomware attempts

After 3 failed attempts, the attacker's IP is automatically blocked.

🧟 Zombie (Malware Detection)
Scan files or directories for malware. Detects:

Obfuscated scripts (eval, exec, base64, etc.)

Malicious PowerShell commands

Macros in Office documents

High‑entropy images

📡 Traffic Analyzer
Monitors outgoing connections. Detects:

Data exfiltration

Communication with C2 servers

Connections to known malicious IPs

Unusual port usage

🛡️ Threat Intelligence
Database of known malicious IPs (1300+). Automatically checks connections and can block them.

🧠 AI Cerebro
Uncensored local AI assistant.

Safe Mode: free security chat (ask about hacking techniques, vulnerabilities, etc.)

Active Mode: answers only with data from your Atlantis instance (attacks, devices, threats)

Module Status Indicators
✅ Active / Running – module is operational

⏸️ Stopped / Inactive – module is not running

⏳ Pending – waiting for action

Stopping Atlantis
Press Ctrl+C in the terminal where cargo run is running.

