## 📚 **PÁGINA 4: Advanced-Configuration**

```markdown
# Advanced Configuration

## Changing the API Token
Edit `src/api.rs` and modify the constant:
```rust
const API_TOKEN: &str = "YOUR_NEW_TOKEN";
Then recompile:

bash
cargo build --release
Changing Honeypot Ports
Edit main.rs (in the web interface section) and modify:

rust
if let Err(e) = nemesis.advanced_honeypot_start(8081, 21, 445) {
The parameters are http_port, ftp_port, smb_port.

Forcing a Specific AI Model
Edit scripts/defensa/ia_cerebro.py and change:

python
DEFAULT_MODEL = "dolphin-phi"
Recommended models: dolphin-phi, hermes3:3b, wizard-vicuna.

Adding Threat Intelligence Feeds
Edit scripts/defensa/threat_intel.py. Look for the SOURCES list and add your own URLs.

Example:

python
SOURCES = [
    ("https://example.com/feeds/malicious_ips.txt", "MySource", "Custom"),
]
Then update the database:

bash
python3 scripts/defensa/threat_intel.py --update
Adjusting Malware Detection Sensitivity
Edit scripts/defensa/zombie.py. Find suspicious_patterns and modify the weights or add new patterns.

Example: increasing eval() weight:

python
(r'eval\s*\(', 'eval()', 0.45),  # default is 0.35
Running Without sudo
Some modules require sudo (nmap, iptables, packet capture). If you trust the system, you can run Atlantis as root, but this is not recommended.

Alternatively, you can configure sudo to allow specific commands without password:

bash
sudo visudo
Add:

text
youruser ALL=(ALL) NOPASSWD: /usr/bin/nmap, /sbin/iptables, /usr/bin/tcpdump, /usr/bin/arp-scan
Persistent Daemons (Zombie, Honeypots)
If you want daemons to start automatically on boot, you can create systemd units.

Example for Zombie watcher:

bash
sudo nano /etc/systemd/system/atlantis-zombie.service
text
[Unit]
Description=Atlantis Zombie Watcher
After=network.target

[Service]
Type=forking
ExecStart=/home/youruser/atlantis-core/scripts/defensa/zombie.py --daemon
ExecStop=/home/youruser/atlantis-core/scripts/defensa/zombie.py --stop
User=youruser

[Install]
WantedBy=multi-user.target
Then:

bash
sudo systemctl enable atlantis-zombie
sudo systemctl start atlantis-zombie