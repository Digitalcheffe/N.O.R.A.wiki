# Webhooks

Webhooks are how apps push events to NORA in real time. The source app makes a `POST` with a JSON body; NORA applies the app's profile, extracts fields, computes severity, stores the event, and evaluates alert rules.

---

## Ingest endpoint

Each app has a unique token-authenticated ingest URL:

```
POST http://your-nora-host:8081/api/v1/ingest/{token}
```

The token is shown in the app's Settings slide-panel (copy button in the Webhook URL row). **The token is the credential** — no additional auth header is required. Restrict access at the network level (firewall, reverse-proxy ACL, internal-only network).

A `202 Accepted` response means NORA received the payload and queued it for processing.

---

## Regenerating a token

If a token leaks, open the app's Settings slide-panel and click **Regenerate Token**. The old URL stops working immediately — update the source app's webhook configuration with the new URL right away.

---

## Payload format

NORA accepts any JSON body. Profile field mappings (JSONPath-style expressions) pull values out and attach them to the event. If no mappings apply, the raw payload is still stored and the event appears in the feed with a generic display.

### What gets stored per event

- The full raw JSON body (never modified)
- Extracted field tags, per the profile's `field_mappings`
- A computed display string (from `display_template` or `display_templates`)
- A severity (from `severity_mapping`, defaulting to `info`)
- Timestamps

### Minimum useful payload

```json
{
  "event": "download_complete",
  "title": "Breaking Bad S03E04",
  "quality": "1080p"
}
```

---

## Rate limiting

Each app has a configurable rate limit (events per minute) set in its Settings slide-panel. `0` means unlimited. Events over the limit are dropped — this is the guard against a runaway Home Assistant automation firing 1000× a minute and filling the events table.

---

## Testing

Quickest smoke test is `curl`:

```bash
curl -X POST "http://your-nora-host:8081/api/v1/ingest/<token>" \
  -H "Content-Type: application/json" \
  -d '{"event":"test","message":"hello from curl"}'
```

Then open the Events page — the event should appear immediately under the app's name. If it doesn't, check the rate limit (Settings slide-panel) and watch for a 202 vs 429 in the curl response.

---

## App-specific setup

For step-by-step configuration of the **source side** (Sonarr, Tautulli, n8n, DIUN, WUD, NZBGet, etc.) see [App Examples](App-Examples). Each entry links to the reference doc in the N.O.R.A repo and summarizes the setup pattern.

For the **NORA side** (profile authoring, JSONPath mappings, severity, display templates) see [Custom App Profiles](Custom-Profiles).

---

## See also

- [Adding Apps](Adding-Apps) — attaching the token to a profile
- [App Examples](App-Examples) — per-app source-side configuration
- [Custom App Profiles](Custom-Profiles) — profile YAML structure
