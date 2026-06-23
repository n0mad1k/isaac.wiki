# Isaac — Farm & Homestead Assistant

Isaac is a self-hosted dashboard for managing farms, homesteads, and rural properties. It runs on a Raspberry Pi on your local network.

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Complete setup from scratch (Pi, Nginx, SSL, kiosk mode) |
| [Remote Access](Remote-Access) | Tailscale VPN and Cloudflare Tunnel |
| [Integrations](Integrations) | Weather, calendar sync, email, AI assistant |
| [Features Overview](Features-Overview) | Everything Isaac can do |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |

## Quick Start

```bash
git clone https://github.com/n0mad1k/isaac.git /opt/isaac
cd /opt/isaac/deploy
sudo ./install.sh
```

See the [Installation guide](Installation) for the full walkthrough.

## Screenshots

![Dashboard](images/dashboard.png)

![Garden](images/garden-plants.png)

![Animals](images/animals-all.png)

![Budget](images/budget-overview.png)

![Team](images/team-overview.png)

## Requirements

- Raspberry Pi 4 (2GB+ RAM) or any Linux host
- Python 3.11+
- Node.js 18+ (for building the frontend)
- ~1GB disk space
