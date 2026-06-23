# Troubleshooting

## Backend Won't Start

```bash
# Check recent logs
journalctl -u isaac-backend -n 50

# Test manually
cd /opt/isaac/backend
source venv/bin/activate
python -c "import main"
```

Common causes:
- Missing `.env` file — copy from `backend/.env.example`
- Bad `SECRET_KEY` — delete the value from `.env` and restart (will auto-generate)
- Port 8000 already in use — `sudo lsof -i :8000`

---

## Frontend Not Loading

```bash
# Rebuild the frontend
cd /opt/isaac/frontend
npm install
npm run build
sudo systemctl restart isaac-backend
```

---

## Database Issues

```bash
# List tables
python3 -c "import sqlite3; c=sqlite3.connect('/opt/isaac/backend/data/levi.db'); print([r[0] for r in c.execute(\"SELECT name FROM sqlite_master WHERE type='table'\")])"

# Backup before any changes
cp /opt/isaac/backend/data/levi.db /opt/isaac/backend/data/levi.db.backup
```

---

## Permission Issues

```bash
sudo chown -R your_user:your_user /opt/isaac
```

---

## Weather Not Updating

1. Verify API keys in `.env` (`AWN_API_KEY`, `AWN_APP_KEY`)
2. Check that your station is active at [ambientweather.net](https://ambientweather.net)
3. Check logs: `journalctl -u isaac-backend -f | grep weather`

---

## Email Not Sending

1. For Gmail: use an [App Password](https://support.google.com/accounts/answer/185833), not your account password
2. For Proton Mail: generate an SMTP token at Account Settings > IMAP/SMTP
3. Test: Settings > Notifications > Send Test Email

---

## SSL Certificate Warning

Self-signed certificates always show a browser warning. This is expected — click "Advanced" and "Proceed" to add a permanent exception. The connection is still encrypted.

---

## CalDAV Not Syncing

1. Verify `CALDAV_URL` is reachable from the Pi
2. Test: `curl -u user:password https://your-caldav-server/dav`
3. Check logs: `journalctl -u isaac-backend -f | grep caldav`

---

## Reset Admin Password

```bash
cd /opt/isaac/backend
source venv/bin/activate
python3 -c "
from models.database import get_db
# Use the Settings > Users page to reset passwords
"
```

The easiest method is to use **Settings > Users** in the Isaac web interface while logged in as any admin.
