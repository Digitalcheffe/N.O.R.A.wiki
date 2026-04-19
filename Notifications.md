# Notifications

NORA has three notification surfaces, all configured under **Settings → Notifications**:

1. **SMTP** — outbound email transport for alert-rule emails and the digest.
2. **Digest email** — scheduled HTML summary.
3. **Web Push** — browser-native push to desktop and mobile.

Alert rules decide *what* fires where. See [Alert Rules](Alert-Rules) for the routing layer.

---

## SMTP

**Settings → Notifications → SMTP**

| Field | Description |
|---|---|
| Host | SMTP server hostname |
| Port | `587` (STARTTLS) or `465` (implicit TLS) |
| Username | SMTP auth username |
| Password | SMTP auth password |
| From address | Appears as `From:` on outgoing mail |

Click **Test** to send a verification email. SMTP credentials are stored encrypted in the database.

### Common providers

| Provider | Host | Port |
|---|---|---|
| Gmail (with App Password) | `smtp.gmail.com` | `587` |
| Fastmail | `smtp.fastmail.com` | `587` |
| Mailgun | `smtp.mailgun.org` | `587` |
| Self-hosted Postfix | your server | `587` |

---

## Digest email

**Settings → Notifications → Digest email**

| Field | Description |
|---|---|
| Frequency | daily / weekly / monthly |
| Schedule | Day of week (weekly), day of month (monthly), and send hour |
| Timezone | IANA tz (affects when the cron fires) |
| Recipient | Email address to send to |

Click **Send Digest Now** to send the current period's digest immediately for testing.

### What's in the digest

- Event counts by app and digest category over the period
- Monitor check status (up / warn / down) per check
- Infrastructure resource trends
- SSL certificate days-remaining

Which events land in the digest is controlled by [Alert Rules](Alert-Rules) — any rule with digest inclusion contributes its matched events. Digest inclusion is *additive* across all matching rules (not first-match-wins like notifications).

---

## Web Push

**Settings → Notifications → Web Push**

Browser-native push notifications using the Web Push protocol (VAPID). No third-party service — everything flows between your browser and your NORA instance.

### Subscribe a browser

1. Open NORA in a modern browser (Chrome / Firefox / Edge / Safari on iOS 16.4+).
2. **Settings → Notifications → Web Push → Enable Push Notifications**.
3. Approve the browser permission prompt.

That browser is now in the subscriber list. Repeat per device/browser — subscriptions are per-browser. Each subscribed endpoint has an Unsubscribe button in the list.

### VAPID keys

Generated automatically on first run and persisted under `/data` (or accepted via `NORA_VAPID_PUBLIC` / `NORA_VAPID_PRIVATE` env vars). Keys survive container restarts. To rotate keys after a suspected compromise: clear the saved keys and restart — every subscription is invalidated and users must re-subscribe.

### When push fires

Web Push is driven by [Alert Rules](Alert-Rules). When a rule matches, every push subscriber receives the notification as part of the same dispatch.

### Troubleshooting

- Browser permission must be "granted", not "default".
- On mobile, aggressive battery optimization can block background delivery — allow the browser to run in the background for the NORA install.
- If subscription silently stops working, unsubscribe and re-enable.

---

## Environment variables

| Variable | Description |
|---|---|
| `NORA_SMTP_HOST` / `_PORT` / `_USER` / `_PASS` / `_FROM` | Overrides the in-UI SMTP config at boot |
| `NORA_TIMEZONE` | IANA tz used for digest scheduling when nothing set in UI |
| `NORA_VAPID_PUBLIC` / `NORA_VAPID_PRIVATE` | Pre-seed VAPID keys |

These are optional — everything is configurable from **Settings → Notifications** in the UI.

---

## See also

- [Alert Rules](Alert-Rules) — routing events to these channels
- [Jobs](Jobs) — the Digest job that sends scheduled emails
