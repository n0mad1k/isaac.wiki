# Installation Guide

## Requirements

- Raspberry Pi 4 (2GB+ RAM recommended) or any Debian/Ubuntu host
- Python 3.11+
- Node.js 18+
- ~1GB disk space

## 1. Clone the Repository

```bash
git clone https://github.com/n0mad1k/isaac.git /opt/isaac
cd /opt/isaac
```

## 2. Configure Environment

```bash
cp backend/.env.example backend/.env
nano backend/.env
```

Minimum required settings:

```
# Location (for sunrise/sunset and weather alerts)
LATITUDE=35.0000
LONGITUDE=-90.0000

# Weather (Ambient Weather Network)
AWN_API_KEY=your_api_key
AWN_APP_KEY=your_app_key
```

Get weather API keys at [ambientweather.net/account](https://ambientweather.net/account).

## 3. Run the Installer

```bash
cd /opt/isaac/deploy
sudo ./install.sh
```

The installer:
- Creates a Python virtual environment and installs dependencies
- Builds the React frontend
- Installs and starts the `isaac-backend` systemd service
- Optionally sets up Nginx reverse proxy

## 4. SSL Certificates (Recommended)

```bash
sudo ./install.sh --with-ssl
```

Generates a self-signed certificate for `https://isaac.local`. Browsers will show a warning on first visit — add an exception.

## 5. Verify

```bash
sudo systemctl status isaac-backend
```

Access at: `http://isaac.local:8000` (or `https://isaac.local` with SSL + Nginx)

## Kiosk Mode

To run a dedicated display (e.g., a wall-mounted tablet):

```bash
sudo ./install.sh --with-kiosk
```

This installs the `isaac-kiosk` service which launches Chromium in fullscreen on boot.

## Docker (Alternative)

See [docker/README.md](https://github.com/n0mad1k/isaac/blob/main/docker/README.md) for the Docker Compose setup.

## Service Management

```bash
sudo systemctl start|stop|restart isaac-backend
journalctl -u isaac-backend -f
```

## Directory Structure

```
/opt/isaac/
├── backend/      Python FastAPI backend
│   ├── venv/     Python virtual environment
│   ├── data/     SQLite database (levi.db)
│   └── .env      Configuration
├── frontend/     React frontend
│   └── dist/     Built static files
└── deploy/       Installer scripts
```
