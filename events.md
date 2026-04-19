# Events

The Events page is the full event log — every webhook payload NORA received, every monitor-check transition, every infrastructure condition change. Everything is searchable, filterable, and graphed.

Find it in the sidebar under **Events**.

---

## Layout

1. **Chart range tabs** — Day / Week / Month / 3 Months. Controls the x-axis of the chart and the default time window for the table.
2. **Event volume chart** — SVG line chart of event count per hour (Day) or per day (longer windows). Axes auto-scale and self-label.
3. **Filter pills** — Debug / Info / Warn / Error / Critical. Multi-select; click to toggle.
4. **Sort dropdown** — Newest first (default), Oldest first, Severity descending, Severity ascending.
5. **Page size dropdown** — 25, 50, 100, 500.
6. **Advanced filters row**:
   - Source type (All, Apps, Infrastructure, Checks)
   - Source ID (populated dynamically based on source type)
   - From / To date pickers
   - Search box — matches event title. Enter to apply, Escape to clear.
7. **Event table** — Time, severity, source, title, level. Rows are clickable for app-sourced events; they take you to the App Detail for that app.

---

## Filtering

Filters compound (AND). To reset: clear all severity pills, set source type back to All, clear the date inputs.

**Common queries:**

| Goal | Filter |
|---|---|
| Everything wrong right now | Error + Critical pills, Day range, Newest first |
| Noise from one app | Source type = Apps, pick the app, Week range |
| One monitor check's history | Source type = Checks, pick the check, Month range, Oldest first |
| Find an event by title | Leave filters default, type in the search box |

---

## Pagination

Page size is independent of the chart range. A Month range with 500 per page is fine — the chart aggregates, the table paginates.

---

## Linking back

Clicking an app-sourced event row navigates to that app's App Detail page. From there you can see the app's live metrics, linked monitor checks, and infrastructure chain.

Clicking a Dashboard severity tile or Monitor Check tile lands here with filters pre-applied.

---

## What counts as an event

- Every webhook payload ingested by an app (may be zero or one event per request depending on the profile).
- Every monitor-check status transition (UP → DOWN, DOWN → UP, etc.).
- Infrastructure condition changes picked up by the Snapshot Scan job (e.g., a Proxmox VM stopped unexpectedly).

Events are retained by severity (critical/error longest, debug shortest). The Event Retention Purge job enforces retention daily — see [Jobs](jobs).

---

## See also

- [Dashboard](dashboard) — severity + monitor-check tiles jump here pre-filtered
- [Alert Rules](alert-rules) — rules evaluate against every event
- [Jobs](jobs) — Event Retention Purge
