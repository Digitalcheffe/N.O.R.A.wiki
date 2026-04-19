# Jobs

The Jobs page is where every background task NORA can run has a **Run Now** button, a last-run time, and a result. Same jobs that fire on schedule — you're just triggering them manually.

Find it at **Settings → Jobs**.

---

## How the page is organized

Jobs are grouped by category:

### Monitor

| Job | What it does |
|---|---|
| **Run All Monitors** | Fires every enabled monitor check (ping / URL / SSL / DNS) immediately. |

### Scan Engine

| Job | What it does |
|---|---|
| **Metrics Scan** | Fast resource poll (CPU / memory / disk) across every polled component. |
| **Snapshot Scan** | Condition snapshot — detects state changes (e.g., a VM stopped) and emits events. |
| **Discovery Scan** | Full infrastructure discovery — re-enumerates containers, Proxmox guests, Traefik routes, etc. |

### Data

| Job | What it does |
|---|---|
| **Daily Resource Rollup** | Aggregates raw resource readings into daily buckets. |
| **Event Retention Purge** | Removes events past the per-severity retention threshold. |
| **Monthly Rollup** | Collapses the prior month's events into summary counts. |
| **Digest** | Builds and sends the scheduled digest email (same job the schedule runs). |

### Profiles

| Job | What it does |
|---|---|
| **Reload App Templates** | Re-reads every profile YAML from disk (`/data/templates/builtin/` + `/data/templates/custom/`). Run this after editing a custom profile on disk. |
| **Reload Digest Registry** | Re-syncs the digest registry (categories + widgets) to match what's in the loaded profiles. Run after **Reload App Templates**. |

### Cleanup

These are **destructive** — clicking Run Now opens a preview modal that lists the exact rows that will be deleted, then asks for confirmation.

| Job | What it does |
|---|---|
| **Clean Stale Registry Entries** | Removes digest registry rows with no matching profile definition. |
| **Clean Stopped Containers** | Removes discovered-container records whose container is no longer present on its engine. |

---

## Per-job controls

Each job row has:

- **Run Now** button
- Last run time + result (success / error)
- Short description of what the job does

---

## Common recipes

**"I changed a profile YAML on disk — changes aren't showing"**
Run **Reload App Templates**, then **Reload Digest Registry**. No restart needed.

**"I just renamed a container and there's a ghost record"**
Run **Clean Stopped Containers** (review the preview modal first), or open the container detail page and click Delete.

**"I added a new infrastructure component and don't want to wait"**
Open the component's detail page and click **Discover Now** (per-component), or run **Discovery Scan** to re-scan everything.

**"I want to test the digest email right now"**
Use **Send Digest Now** on **Settings → Notifications → Digest email** rather than the Jobs page — it targets the current period cleanly.

---

## See also

- [Custom App Profiles](Custom-Profiles) — when to run Reload App Templates
- [Infrastructure Components](Infrastructure) — per-component Discover Now
- [Notifications](Notifications) — Digest scheduling and Send Digest Now
