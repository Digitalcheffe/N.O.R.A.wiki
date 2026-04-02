# Alert Rules

Alert rules let NORA notify you when something specific happens — a monitor check goes down, a webhook event matches a condition, or an infrastructure component reports a critical resource level. Rules evaluate in real time on every ingested event.

---

## How Rules Work

Each rule defines:

1. **Conditions** — what must be true for the rule to fire (field value, severity, app, source type)
2. **Condition logic** — whether ALL conditions must match (AND) or ANY condition (OR)
3. **Delivery channels** — where to send the notification (email, web push, webhook, or any combination)
4. **Notification template** — the title and body of the notification

When an event is ingested or a check transitions status, NORA evaluates all enabled rules against it. Matching rules immediately dispatch notifications on their configured channels.

---

## Creating a Rule

Go to **Settings → Notify Rules → + New Rule**.

### Step 1: Scope (Optional)

Optionally narrow the rule to a specific source:

| Field | Description |
|---|---|
| App | Only evaluate this rule for events from a specific app |
| Source type | Filter by `webhook`, `monitor`, `infrastructure`, etc. |
| Severity | Only fire when the event matches a specific severity level |

Leave scope fields empty to create a global rule that applies to all events.

---

### Step 2: Conditions

Add one or more field conditions:

| Field | Operator | Value |
|---|---|---|
| `event_type` | equals | `download_failed` |
| `severity` | equals | `error` |
| `status` | equals | `DOWN` |

**Operators:** `equals`, `not_equals`, `contains`, `not_contains`

**Condition logic:**
- **AND** — all conditions must match (default)
- **OR** — any condition triggers the rule

---

### Step 3: Delivery Channels

Choose where notifications go. At least one channel is required.

#### Email

Sends a notification email via your configured SMTP server. See [Notifications](wiki-notifications) for SMTP setup.

#### Web Push

Sends a browser push notification to all subscribed sessions. Works on desktop and mobile without an app. See [Notifications](wiki-notifications) for push setup.

#### Webhook

Posts a JSON payload to an external URL — useful for forwarding NORA alerts to Slack, Discord, Gotify, or any other service with a webhook receiver.

| Field | Description |
|---|---|
| URL | The destination webhook URL |
| Method | `POST` (default) |
| Headers | Optional custom headers (e.g., `Authorization: Bearer token`) |

---

### Step 4: Notification Template

Define the title and body of the notification using field references:

```
Title:  {app_name} — {event_type}
Body:   {display} at {timestamp}
```

Available variables include all extracted event fields plus `{app_name}`, `{severity}`, `{timestamp}`, and `{display}`.

---

## Managing Rules

Rules appear in a list at **Settings → Notify Rules**. From the list you can:

- **Enable / Disable** — toggle rules without deleting them
- **Edit** — update conditions, channels, or templates
- **Delete** — remove a rule permanently

---

## Example Rules

**Notify on any monitor check going DOWN:**
- Scope: source type = `monitor`
- Condition: `status` equals `DOWN`
- Channel: Web Push

**Alert on download failures:**
- Scope: app = Sonarr
- Condition: `event_type` equals `download_failed`
- Channel: Email + Web Push

**Forward critical events to Discord:**
- Scope: severity = `critical`
- Channel: Webhook → your Discord webhook URL

**Catch any error or critical across all apps:**
- No scope
- Conditions (OR): `severity` equals `error` OR `severity` equals `critical`
- Channel: Web Push
