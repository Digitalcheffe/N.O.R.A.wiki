# Notifications

NORA supports two notification delivery mechanisms: **Web Push** (real-time browser notifications) and **Email** (scheduled digest + alert rules). Configure one or both depending on your preferences.

---

## Web Push

Web Push uses the browser's native push API (VAPID). No app store, no third-party notification service, no Firebase — everything is handled between your browser and your NORA instance.

### How to Subscribe

1. Open NORA in any modern browser (Chrome, Firefox, Edge, Safari on iOS 16.4+)
2. Navigate to **Settings → Notifications → Web Push**
3. Click **Enable Push Notifications**
4. Approve the browser permission prompt

That browser session is now subscribed. Repeat on any device or browser you want notifications on — subscriptions are per-browser.

### VAPID Keys

NORA automatically generates VAPID keys on first run and persists them to disk. They survive container restarts. If you need to rotate the keys (e.g., a security incident), delete the keys from storage and restart NORA — all existing subscriptions will be invalidated and users will need to re-subscribe.

### Test Push

Send a test notification from **Settings → Notifications → Web Push → Send Test**. If the notification doesn't appear, check that:
- Browser permission is granted (not just "default" — must be "granted")
- The browser tab is not in a suspended state
- On mobile, battery optimization settings aren't blocking background delivery

### Alert Rules and Push

Web Push notifications are delivered when a matching [Alert Rule](wiki-alert-rules) fires. Configure rules at **Settings → Notify Rules** to control which events trigger a push.

---

## Email

NORA sends two types of email: **digest emails** (scheduled summaries) and **alert rule emails** (immediate notifications when a rule fires).

### SMTP Setup

Configure SMTP at **Settings → SMTP**.

| Field | Description |
|---|---|
| Host | Your SMTP server hostname |
| Port | Typically `587` (STARTTLS) or `465` (SSL) |
| Username | SMTP auth username |
| Password | SMTP auth password |
| From address | The `From:` address for outgoing mail |

After saving, use **Test SMTP** to send a verification email to your address.

**Common SMTP setups:**

| Provider | Host | Port |
|---|---|---|
| Gmail (App Password) | `smtp.gmail.com` | `587` |
| Fastmail | `smtp.fastmail.com` | `587` |
| Self-hosted Postfix | your server IP | `587` |
| Mailgun | `smtp.mailgun.org` | `587` |

---

### Digest Email

The digest email is a scheduled HTML summary covering:
- Event counts by app and category over the period
- Monitor check status (up/warn/down per check)
- Infrastructure resource trends
- SSL certificate status

**Default schedule:** Weekly, Friday at 17:00 in your configured timezone.

**To change the schedule:**
1. Go to **Settings → Digest**
2. Set the frequency (daily / weekly / monthly) and time
3. Save

**Timezone:** Set `NORA_TIMEZONE` in your environment (IANA timezone string, e.g., `America/New_York`, `Europe/London`). This affects when the digest cron fires. If not set, NORA defaults to UTC.

**On-demand digest:** Click **Send Now** in **Settings → Digest** to send the current period's digest immediately. You can also request a digest for a specific past period using `?period=YYYY-MM` via the API.

---

### Alert Rule Emails

When an [Alert Rule](wiki-alert-rules) includes email as a delivery channel, NORA sends an immediate email when the rule fires. These are separate from the digest — they're transactional, not summaries.

---

## Environment Variables Reference

| Variable | Description |
|---|---|
| `NORA_SMTP_HOST` | SMTP server hostname |
| `NORA_SMTP_PORT` | SMTP port |
| `NORA_SMTP_USER` | SMTP username |
| `NORA_SMTP_PASS` | SMTP password |
| `NORA_SMTP_FROM` | From address |
| `NORA_TIMEZONE` | IANA timezone for digest scheduling (e.g., `America/Chicago`) |
| `NORA_VAPID_PUBLIC` | VAPID public key (auto-generated if not set) |
| `NORA_VAPID_PRIVATE` | VAPID private key (auto-generated if not set) |

SMTP settings can also be configured entirely through the UI at **Settings → SMTP** — the environment variables are an alternative for container-level configuration.
