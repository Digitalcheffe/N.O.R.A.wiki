# Custom App Profiles

A **profile** (also called a "template") is a YAML file that tells NORA how to interpret a specific app's webhooks and API responses. Profiles are how NORA knows that Sonarr's `Download` event with `isUpgrade=false` is different from the same event with `isUpgrade=true`, or that Uptime Kuma's `heartbeat.status=0` is error-severity.

If the built-in library doesn't cover an app, author your own profile.

---

## When to use a custom profile

- Your app isn't in the built-in library.
- You want different field mapping, display formatting, or severity rules for a library app.
- You've built an internal tool that fires webhooks and want NORA to understand them.

---

## Where profiles live on disk

| Kind | Path | Persistence |
|---|---|---|
| **Built-in** | `/data/templates/builtin/` | Exported from the binary at startup — **edits are overwritten on container restart**. Don't edit these in place. |
| **Custom** | `/data/templates/custom/` | Persist across restarts. Take precedence over built-in profiles with the same ID. |

Mount `/data` as a Docker volume if you want custom profiles to survive recreating the container.

---

## Authoring a profile in the UI

1. **Settings → Apps → + Add Custom App**
2. Paste or edit YAML in the editor. Validation runs inline — errors show in red.
3. Save. The profile is written to `/data/templates/custom/<id>.yaml` and loaded into the registry immediately.
4. Attach an app to the new profile from the App Settings modal on any app card.

---

## Authoring a profile on disk

If you'd rather write YAML in your editor of choice:

1. Drop the file in `/data/templates/custom/<id>.yaml` (the filename becomes the profile ID).
2. Go to **Settings → Jobs → Profiles** and click **Reload App Templates**.
3. Click **Reload Digest Registry** to sync dashboard/app-page cards to the new profile.

No container restart required.

---

## Profile structure

```yaml
meta:
  name: Sonarr
  category: Media
  icon: sonarr                    # icon slug (built-in set)
  description: TV series management
  homepage: https://sonarr.tv

webhook:
  setup_instructions: |
    In Sonarr → Settings → Connect → Add → Webhook
    POST URL: {base_url}/ingest/{token}
  recommended_events:             # shown in the app settings modal
    - On File Import
    - On File Upgrade
  not_recommended:
    - On Grab
  field_mappings:                 # map incoming JSON to tags we can query
    event_type:  "$.eventType"
    series_title: "$.series.title"
    is_upgrade:  "$.isUpgrade"
  severity_field: event_type      # which mapped field drives severity
  severity_compound_field: level  # optional second field for compound severity
  severity_mapping:
    Download: info
    Health:warn: warn
    Health:error: error
  display_template: "{event_type} — {series_title}"
  display_templates:              # per-event-type override
    Download: "Imported — {series_title} S{season}E{episode}"

api_polling:
  auth_type: apikey_header        # apikey_header, apikey_query, bearer, basic, none
  auth_header: X-Api-Key
  endpoints:
    - name: total_series
      label: Series Tracked
      path: /api/v3/series
      target: length              # "length" counts the returned array
      value_type: count

digest:
  categories:                     # render as category tiles on summary bar + app page
    - source: webhook
      label: Downloads
      match_field: event_type
      match_value: Download
      and_field: is_upgrade       # optional compound match
      and_value: "false"
  widgets:                        # render on app page only (not summary bar)
    - source: webhook
      label: Grabs
      match_field: event_type
      match_value: Grab
```

---

## How fields are extracted

Field mappings use JSONPath-style expressions against the incoming webhook body. Examples:

| Payload | Path | Extracted value |
|---|---|---|
| `{"title": "Breaking Bad"}` | `$.title` | `Breaking Bad` |
| `{"media": {"quality": "1080p"}}` | `$.media.quality` | `1080p` |
| `{"events": [{"type": "download"}]}` | `$.events[0].type` | `download` |

Each mapping result is stored on a lightweight `event_tags` row and used for severity, display templating, and digest matching.

### Synthesized event types

Some apps (Ghost, for example) send the same JSON shape for different events with no discriminator field. An `event_type_keys` block lets you synthesize a value by checking which keys exist in the payload. See `ghost.yaml` in `/data/templates/builtin/` for a worked example.

---

## Severity

NORA supports five levels:

| Severity | Meaning | Dot color |
|---|---|---|
| `debug` | Verbose noise — usually filtered out | grey |
| `info` | Normal operations | blue |
| `warn` | Something worth noting | yellow |
| `error` | Something broke | red |
| `critical` | Immediate attention | red (persistent) |

Severity is resolved in this order per event:

1. Look up `severity_mapping` by the value of `severity_field` (and optionally `severity_compound_field`, joined with `:`).
2. If no match, severity defaults to `info`.

---

## Display templates

The `display_template` renders the event's one-line summary in feeds and tiles. Use `{field_name}` to reference any mapped field.

`display_templates:` lets you override per event type — pick a more specific format only when the event needs it.

Fallback if no template is set: the raw payload's first string field.

---

## Digest: categories vs widgets

Both match events to labels, both count occurrences, both render as tiles.

- **Categories** render on the Dashboard summary bar *and* the app detail page.
- **Widgets** render on the app detail page only.

Use categories for anything you want to see at a glance across every app. Use widgets for app-specific metrics that don't belong on the global summary.

Every category and widget must have a matching row in the digest registry (Settings → Digest Registry) to render. New rows are created automatically on profile load and default to Active; you can deactivate rows without deleting them.

---

## Capability inference

NORA computes a profile's capability from its YAML content:

| Content | Capability |
|---|---|
| webhook + api_polling | **Webhook + API** |
| webhook only | **Webhook** |
| api_polling only | **API** |
| Just `meta:` | **Monitor** (attach for name + icon + monitor checks only) |

---

## Copy a built-in profile as a starting point

The fastest way to write a new profile is to copy a similar one from `/data/templates/builtin/`, give it a new `meta.name` and file ID, and adjust the mappings.

---

## See also

- [App Examples](App-Examples) — source-side webhook configuration for Sonarr, Tautulli, n8n, DIUN, and others
- [Adding Apps](Adding-Apps) — attaching apps to profiles in the UI
- [Jobs](Jobs) — Reload App Templates and Reload Digest Registry
