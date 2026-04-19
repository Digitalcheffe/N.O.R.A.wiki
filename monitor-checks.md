# Monitor Checks

Monitor Checks are NORA's lightweight availability probes. They run on a schedule and emit an event when status changes. No agent on the target — NORA reaches out.

---

## Check types

| Type | What it does | Required fields |
|---|---|---|
| **URL** | HTTP GET on a URL, asserts a 2xx response | target URL, interval |
| **SSL** | Reads TLS certificate days-remaining from an HTTPS URL | target URL, interval, warn threshold days, critical threshold days |
| **DNS** | Resolves a domain, compares result to a saved **baseline** | target domain, interval, baseline record type |
| **Ping** | ICMP ping | target host, interval, loss %, response-ms threshold |

DNS checks work on a baseline, not an expected value: they record the first successful resolution and flag any later divergence. Legitimate changes are handled by **Reset Baseline** (see below).

---

## Checks list page

- **Stats header** — total / up / down / paused counts and a per-type breakdown.
- **Search + filter bar** — text search over name and target; status pills (All / Up / Down / Paused); type pills (URL / SSL / DNS / Ping).
- **Table** — status indicator, name (with a PAUSED badge if disabled), target, type badge, interval, last-checked timestamp, **Run** button, **Pause / Resume** toggle.

---

## Check detail page

- **Header** — name, type icon, status, last-checked time, and key-data-point badges (Type, Target, Interval, Status).
- **Actions** (top right) — Run Now (with spinner), Pause / Resume, Reset Baseline (DNS only), Settings gear.
- **Last Result** — varies by type:
  - **URL** — status code + response time
  - **SSL** — days remaining
  - **DNS** — resolved record
  - **Ping** — response time + packet loss
- **Settings slide-panel** — same form as Add Check, with a Delete button at the bottom.

---

## What you can do

- **Create** a check via **Add Check** on the Checks page, or from an App Detail page (pre-links the check to that app).
- **Run on demand** — doesn't affect the schedule.
- **Pause** — stays in the list but stops firing until resumed.
- **Delete** — removes it (unless it's Traefik-managed, see below).
- **Reset Baseline** (DNS only) — when a legitimate DNS change happened, the check will keep firing "baseline mismatch" events until you reset. Clicking this snapshots the current resolved value as the new baseline.

---

## Traefik-managed checks

When you register a Traefik infrastructure component, NORA auto-creates a URL check and an SSL check for every discovered route. These checks have a `source_component_id` set, and the UI **disables the Delete button** on them — they come and go with Traefik's own service discovery.

To remove a Traefik-managed check, remove the underlying service in Traefik (or remove the Traefik component from NORA).

---

## Events from checks

When a check transitions status (UP → DOWN, DOWN → UP, etc.), NORA emits an event. It shows up in the Events feed and counts toward dashboard tiles. Use [Alert Rules](alert-rules) to fire a notification when a transition happens.

---

## See also

- [SSL Certificate Monitoring](ssl-checks) — dedicated SSL guidance (including Traefik-sourced vs. standalone)
- [Infrastructure Components](infrastructure) — Traefik setup for auto-created checks
- [Alert Rules](alert-rules) — notify on status transitions
