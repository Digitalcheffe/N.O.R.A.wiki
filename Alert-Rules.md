# Alert Rules

Alert rules (called **Notify Rules** in Settings) decide which events trigger which notifications. Rules are evaluated on every ingested event and on every monitor-check status transition.

Manage rules at **Settings → Notify Rules**.

---

## What a rule contains

| Part | Purpose |
|---|---|
| **Source filter** | Match events by source: all / apps / infra / checks. Optionally narrow to a specific source ID. |
| **Severity filter** | One or more of `info`, `warn`, `error`, `critical`. |
| **Field conditions** | Optional JSONPath conditions on the event payload (e.g. `$.event_type == "MEDIA_FAILED"`). |
| **Action** | Send an email notification, include the event in the digest email, or both. |

---

## Evaluation order

Rules fire in list order.

- **Notifications (email / push)** — *first match wins*. Once a rule matches and fires an immediate notification, later rules don't also fire for the same event.
- **Digest inclusion** — *additive*. Every rule whose action includes "digest" contributes its matched events; matches are unioned.

Reorder rules in the list to control which one wins for notifications.

---

## Creating a rule

**Settings → Notify Rules → + New Rule**

1. **Scope** — pick the source type, optionally narrow to a specific source ID.
2. **Severity** — check the severities you want this rule to apply to.
3. **Field conditions** — add zero or more JSONPath predicates. Each has a field path and a comparison value. All conditions on a rule must match (AND).
4. **Action** — toggle email notification and/or digest inclusion.

---

## JSONPath conditions

Conditions match against the stored event, including tags extracted by the app profile's `field_mappings` and the raw payload.

| Condition | Meaning |
|---|---|
| `$.event_type == "MEDIA_FAILED"` | Event's extracted `event_type` tag equals `MEDIA_FAILED` |
| `$.severity == "critical"` | Severity is critical (same as using the Severity filter) |
| `$.status == "DOWN"` | Status transition is DOWN (for monitor-check sourced events) |

Plain equality is the common case. For operators beyond `==`, check the rule editor's inline help for the current supported list.

---

## Web Push and rules

NORA's alert-rule evaluator also drives web push: when a rule with email action fires, any push subscriber on file is notified via the Web Push protocol as part of the same dispatch. Push itself is enabled per browser in **Settings → Notifications → Web Push** — see [Notifications](Notifications).

---

## Example rules

**"Tell me when any check goes DOWN"**
- Source: checks · Severity: warn + error + critical · No field conditions · Action: email

**"Download failures for Sonarr only"**
- Source: apps, narrowed to Sonarr · Severity: error · Condition: `$.event_type == "Download"` AND `$.is_upgrade == "false"` · Action: email

**"Everything critical, everywhere, in the weekly digest"**
- Source: all · Severity: critical · Action: digest

---

## Managing rules

From **Settings → Notify Rules** you can:

- **Reorder** rules (drag handle). Order determines first-match-wins for notifications.
- **Enable / Disable** without deleting.
- **Edit** scope, severity, conditions, or action.
- **Delete** permanently.

---

## See also

- [Notifications](Notifications) — SMTP, Web Push, and Digest setup
- [Events](Events) — test your rules against existing events
