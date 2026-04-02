# Jobs

NORA's background jobs handle all scheduled work — polling infrastructure, running monitor checks, purging old events, sending digests. The Jobs page gives you visibility into what's running and lets you trigger any job on demand.

---

## Viewing Jobs

Navigate to **Settings → Jobs** to see all registered background jobs with:

- Job name and description
- Last run time
- Last run status (success / error)
- Next scheduled run

---

## Triggering a Job Manually

Every job has a **Run Now** button. Clicking it fires the job immediately regardless of its schedule, with a 60-second timeout.

This is useful when:
- You've just added a new infrastructure component and want to see metrics now rather than waiting for the next poll
- You want to verify a check is working without waiting for the interval
- You need to send the digest immediately

---

## Job Reference

### Monitor Jobs

| Job | What it does | Default schedule |
|---|---|---|
| `ping_checks` | Runs all ping checks | Per-check interval |
| `url_checks` | Runs all URL checks | Per-check interval |
| `ssl_checks` | Evaluates SSL certificate expiry | Per-check interval |
| `dns_checks` | Runs all DNS checks | Per-check interval |

---

### Infrastructure Polling

| Job | What it does | Default schedule |
|---|---|---|
| `traefik_sync` | Polls all Traefik integrations (routes, certs, health) | 5 minutes |
| `traefik_pollers` | Polls Traefik component routes and service health | 5 minutes |
| `proxmox_pollers` | Polls Proxmox nodes, VMs, LXC, storage | 5 minutes |
| `synology_pollers` | Polls Synology status and metrics | 5 minutes |
| `snmp_pollers` | Polls SNMP targets for metrics | 5 minutes |
| `scan_discovery` | Full infrastructure discovery scan | 1 hour |
| `scan_metrics` | Fast metrics scan (CPU, memory, disk) | 2 minutes |
| `scan_snapshots` | Condition snapshot (generates events on state changes) | 30 minutes |

---

### Docker & Container Jobs

| Job | What it does | Default schedule |
|---|---|---|
| `docker_image_scan` | Checks container registries for newer image versions | Daily at 02:00 UTC |
| `portainer_enrichment` | Matches Portainer containers to NORA app records, updates image status | 15 minutes |

---

### Data Retention & Aggregation

| Job | What it does | Default schedule |
|---|---|---|
| `resource_rollup` | Aggregates raw resource readings into hourly rollups | Hourly |
| `event_retention` | Purges expired events per severity policy | Daily |
| `monthly_rollup` | Collapses prior month's events into summary counts | Monthly |
| `metrics_collection` | Recalculates per-app event throughput metrics | Hourly |

**Event retention by severity:**

| Severity | Retention |
|---|---|
| critical / error | 90 days |
| warn | 30 days |
| info | 7 days |
| debug | 24 hours |

Monthly rollup counts are kept indefinitely.

---

### Notification Jobs

| Job | What it does | Default schedule |
|---|---|---|
| `monthly_digest` | Sends the digest email | Configured in Settings → Digest |

---

## API

Jobs can also be managed via the API:

```bash
# List all jobs with status
GET /api/v1/jobs

# Trigger a specific job immediately
POST /api/v1/jobs/{job-id}/run
```
