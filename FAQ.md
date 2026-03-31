---

## 📚 **Page 5: FAQ**

```markdown
# Frequently Asked Questions (FAQ)

## General

### Why doesn't Atlantis run on Windows natively?
Atlantis uses Linux‑specific tools (`iptables`, `arp-scan`, etc.) and relies on the Linux networking stack. It runs perfectly on **WSL** (Windows Subsystem for Linux). A native Windows version may come in the future.

### Do I need an internet connection to use Atlantis?
No. Atlantis works entirely offline. The only optional online features are:
- Updating threat intelligence feeds (you can do it manually)
- Downloading AI models (once, then offline)

### Is my data sent to the cloud?
**Never.** All data stays on your machine. Atlantis has no telemetry, no cloud dependency, and no external servers.

## Installation

### I get "Port 8080 already in use"
```bash
sudo pkill -9 -f atlantis-core
sudo pkill -9 -f python3
sudo rm -f ~/atlantis-core/data/*.pid
Then restart.

npm install fails with permission errors
Make sure you own the atlantis-ui folder:

bash
sudo chown -R $USER:$USER ~/atlantis-core/atlantis-ui
Cargo build fails with "linking with cc failed"
Install the build tools:

bash
sudo apt install build-essential
Usage
How do I know if a module is running?
Check the "Module Status" section in the dashboard. You can also use the terminal:

bash
python3 scripts/defensa/zombie.py --status
Zombie watcher doesn't stop immediately
The watcher runs in the background. Use --stop or click "Stop Zombie" in the dashboard. Wait a few seconds.

The AI doesn't respond
Ensure Ollama is running:

bash
ollama serve &
Then check if models are available:

bash
ollama list
If none, download a model (e.g., ollama pull dolphin-phi).

Security
Are the honeypots safe?
Yes. They simulate vulnerable services but do not expose real data. They run on non‑standard ports (8081 for HTTP, 2222‑2224 for SSH). After 3 attempts, the attacker's IP is automatically blocked.

Can Atlantis be used offensively?
Atlantis is designed exclusively for defense. It does not include attack tools. Misuse is the user's responsibility (see [LICENSE](https://license/) for details).

Troubleshooting
ARP Detective doesn't detect spoofing
Make sure arp-scan is installed and you have root privileges. You can also increase the timeout with --timeout 20.

Traffic Analyzer shows no anomalies
The analyzer needs active connections to detect anomalies. Generate some traffic (e.g., browse the web) and wait a few minutes.

I accidentally blocked a legitimate IP
Use the "Unblock" button in the dashboard or run:

bash
python3 scripts/defensa/el_defensor.py --unblock <IP>