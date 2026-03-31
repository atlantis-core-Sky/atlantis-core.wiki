📚 PÁGINA 2: Installation-Guide
markdown
# Installation Guide

## Prerequisites
- **Operating System**: Linux (Ubuntu/Debian) or WSL (Windows Subsystem for Linux)
- **Python 3.8+** (with pip and venv)
- **Rust 1.70+** (will be installed automatically if missing)
- **npm** (for frontend)
- **Ollama** (optional – for AI features)

## Quick Install (Recommended)
```bash
git clone https://github.com/atlantis-core-Sky/atlantis-core.git
cd atlantis-core
chmod +x install.sh
./install.sh
The installer will:

Detect your OS (Linux/WSL)

Install system dependencies (nmap, tcpdump, arp-scan, iptables)

Install Rust if not present

Create a Python virtual environment and install Python dependencies

Compile the Rust backend

Install frontend dependencies (npm)

Create the necessary data folders

Manual Installation (if the script fails)
1. Install system dependencies
bash
sudo apt update
sudo apt install nmap tcpdump arp-scan iptables
2. Install Rust
bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
3. Create Python virtual environment
bash
python3 -m venv atlantis-venv
source atlantis-venv/bin/activate
4. Install Python dependencies
bash
pip install -r requirements.txt
5. Compile Rust backend
bash
cargo build --release
6. Install frontend dependencies
bash
cd atlantis-ui
npm install
cd ..
7. Create data directories
bash
mkdir -p data/memory data/defensa data/advanced_honeypot_logs data/zombie_logs data/traffic_logs data/threat_intel data/anomaly_data
Starting Atlantis
bash
source atlantis-venv/bin/activate
cargo run
When prompted, type y to start the web interface.

Open http://localhost:5173 in your browser.

Troubleshooting Installation
Port 8080 already in use
bash
sudo pkill -9 -f atlantis-core
sudo pkill -9 -f python3
sudo rm -f ~/atlantis-core/data/*.pid
Then restart.

npm install fails
Make sure you have Node.js 18+ installed:

bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs
Rust compilation errors
Make sure you have the latest Rust version:

bash
rustup update

