# Integrations

## Weather — Ambient Weather Network

Real-time data from your personal weather station with automatic alerts for frost, freeze, heat, and high winds.

```
AWN_API_KEY=your_api_key
AWN_APP_KEY=your_app_key
```

Get keys at [ambientweather.net/account](https://ambientweather.net/account).

![Weather Settings](images/settings-weather.png)

---

## No Weather Station

If you don't have a weather station, Isaac falls back to NOAA/NWS point forecasts using your configured latitude and longitude. No API key needed.

---

## Email Notifications

Daily digest, weather alerts, task reminders, and farm invoices via SMTP.

```
SMTP_HOST=smtp.protonmail.ch
SMTP_PORT=587
SMTP_USER=your_email@protonmail.com
SMTP_PASSWORD=your_smtp_token
SMTP_FROM=Isaac Farm Assistant <your_email@protonmail.com>
NOTIFICATION_EMAIL=your_email@protonmail.com
```

Works with any SMTP provider (Gmail, Proton Mail, Fastmail, etc.).

![Email Settings](images/settings-email-notifications.png)

---

## CalDAV Calendar Sync

Bi-directional sync with iPhone Calendar, Google Calendar, or any CalDAV server.

```
CALDAV_URL=https://caldav.example.com/dav
CALDAV_USERNAME=user
CALDAV_PASSWORD=password
```

For a self-hosted option, [Radicale](https://radicale.org) runs on the Pi alongside Isaac.

![Calendar Settings](images/settings-calendar.png)

---

## AI Assistant

Ask questions about your farm, get planting advice, and analyze production data using Claude, ChatGPT, or a local Ollama model.

```
# Anthropic Claude
ANTHROPIC_API_KEY=sk-ant-...

# OpenAI
OPENAI_API_KEY=sk-...

# Ollama (local, no API key needed)
OLLAMA_BASE_URL=http://localhost:11434
```

Configure the active provider in Settings > AI.

![AI Chat](images/ai-chat.png)

---

## Plant Data Import — PFAF / Permapeople

Import plant care data from Plants for a Future (PFAF) and Permapeople databases directly into your seed catalog and garden records.

---

## Translation — DeepL

Automatic translation for multi-language worker support. Useful when workers speak different languages than the primary user.

```
DEEPL_API_KEY=your_key:fx
```

Free tier: 500,000 characters/month. Get a key at [deepl.com/pro-api](https://www.deepl.com/pro-api).

Enable in Settings > Display > Translation.
