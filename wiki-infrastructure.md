# Infrastructure Components

Infrastructure components are the physical and virtual machines, container engines, and network appliances that run your homelab. They're first-class entities in NORA — not just parents for apps, but independently monitored and displayed.

---

## Component Types

| Type | What it is | Collection method |
|---|---|---|
| **Proxmox Node** | Proxmox VE hypervisor | Proxmox REST API |
| **Synology DSM** | Synology NAS | Synology DSM API |
| **OPNsense** | OPNsense firewall/router | OPNsense API |
| **SNMP Host** | Generic Linux/Windows/network device | SNMP v2c or v3 |
| **Docker Engine** | Local or remote Docker daemon | Docker socket or socket proxy |
| **Portainer** | Portainer CE/BE instance | Portainer API |
| **Traefik** | Traefik reverse proxy | Traefik API |

Infrastructure components are standalone. You don't need a full topology chain. Add a Synology NAS on its own — NORA will monitor it without needing to know what's running on it.

---

## Adding Infrastructure

Navigate to **Infrastructure** in the sidebar, then click **+ Add Component**.

---

## Proxmox

Requires a Proxmox API token.

**Setup:**
1. In Proxmox, go to **Datacenter → Permissions → API Tokens**
2. Create a token for `root@pam` or a dedicated monitoring user
3. Copy the token ID and secret
4. In NORA, enter the Proxmox base URL (e.g., `https://192.168.1.10:8006`) and paste the token

**What NORA collects (polled every 5 minutes):**
- Node CPU, memory, and disk usage
- VM and LXC container running state
- Storage pool health
- Recent task failures
- Per-node, per-VM, and per-LXC status

**Note:** Proxmox uses a self-signed certificate by default. NORA skips TLS verification for Proxmox API connections — this is expected behavior, not a bug.

**Snapshot polling:** Every 30 minutes, NORA snapshots Proxmox state and generates events when conditions change (e.g., a VM stops unexpectedly).

---

## Synology DSM

Uses session-based authentication against the Synology DSM API.

**Setup:**
1. In NORA, enter the Synology DSM base URL (e.g., `http://192.168.1.20:5000`)
2. Enter your DSM admin username and password
3. NORA establishes a session and polls on the configured interval

**What NORA collects (polled every 5 minutes):**
- CPU and memory usage
- Volume health and used/free space
- S.M.A.R.T. status
- DSM version and system info

**Note:** NORA stores DSM credentials encrypted in the local database. Credentials never leave your network.

**Snapshot polling:** Every 30 minutes, NORA snapshots Synology state and generates events when conditions change (e.g., volume degraded).

---

## OPNsense

Requires an OPNsense API key.

**Setup:**
1. In OPNsense, go to **System → Access → Users** and create an API user
2. Generate an API key and secret
3. In NORA, enter the OPNsense base URL (e.g., `https://192.168.1.1`) and paste the key/secret

**What NORA collects:**
- Firewall status and interface metrics
- CPU, memory, and disk usage
- Firmware version

**Snapshot polling:** Every 30 minutes, NORA checks for condition changes (e.g., an interface going down) and generates events accordingly.

---

## SNMP

Used for generic Linux, Windows, and network devices. Supports SNMP v2c and v3.

**Linux (Ubuntu/Debian) setup:**
```bash
sudo apt install snmpd
sudo nano /etc/snmp/snmpd.conf
# Change: agentaddress udp:161
# Add:    rocommunity public 192.168.1.0/24
sudo systemctl restart snmpd
```

**Linux (RHEL/Rocky) setup:**
```bash
sudo dnf install net-snmp net-snmp-utils
sudo systemctl enable --now snmpd
# Edit /etc/snmp/snmpd.conf similarly
```

**Windows setup:**
1. Open **Windows Features** → enable **Simple Network Management Protocol (SNMP)**
2. Open **Services** → SNMP Service → Properties → Security tab
3. Add an accepted community name (e.g., `public`) with Read Only access

**In NORA (v2c):**

| Field | Description |
|---|---|
| Community | SNMP community string (default: `public`) |
| Port | UDP port (default: `161`) |
| Version | v2c |

**In NORA (v3):**

| Field | Description |
|---|---|
| Username | SNMPv3 security username |
| Auth Protocol | MD5 or SHA |
| Auth Password | Authentication passphrase |
| Privacy Protocol | DES or AES |
| Privacy Password | Encryption passphrase |

**What NORA collects via SNMP (polled every 5 minutes):**
- CPU load (1-minute average)
- Memory used/total
- Disk used/total per mount point
- System uptime and OS description

---

## Docker Engine

Connects to a Docker daemon for container discovery, resource metrics, and image update tracking.

| Field | Description |
|---|---|
| Socket Type | Local (`/var/run/docker.sock`) or Remote Proxy URL |
| Socket Path / URL | Path for local; URL for remote (e.g., `http://192.168.1.10:2375`) |
| Parent Host | The host this engine runs on (optional, for topology) |

**What NORA does with a Docker engine:**
- Discovers running containers and links them to app profiles
- Tracks container start/stop/restart/crash events
- Polls CPU and memory per container
- Scans for image updates daily (02:00 UTC)

For local Docker access, mount the socket into the NORA container:
```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock:ro
```

---

## Portainer

Connects to a Portainer CE or BE instance via its API.

**Setup:**
1. In Portainer, generate an API token (**User Settings → Access Tokens**)
2. In NORA, enter the Portainer base URL and paste the token

**What NORA does with Portainer:**
- Discovers all endpoints (Docker environments) managed by Portainer
- Lists containers, stacks, volumes, and networks per endpoint
- Enriches container records with image update status
- Runs an enrichment pass every 15 minutes to keep container/image status current

**Note:** If you use both a Docker socket connection and Portainer for the same host, NORA deduplicates container records — the Portainer enrichment layer adds data to existing container entries rather than creating duplicates.

---

## Traefik

Connects to the Traefik API for route discovery, service health, and SSL certificate tracking.

**Setup:**
1. Ensure the Traefik API is enabled (add `--api.insecure=true` or configure `api.yml`)
2. In NORA, enter the Traefik API URL (e.g., `http://traefik:8080`)

**What NORA collects (polled every 5 minutes):**
- All HTTP routers and their states
- Service backend health
- TLS certificates and expiry dates
- Overview stats (router/service error counts)

SSL certificates discovered via the Traefik component populate the SSL Certificates panel on the dashboard — see [SSL Certificate Monitoring](wiki-ssl-checks) for details.

---

## Resource Metrics on the Dashboard

Once a component is configured and polling, resource bars appear in the Infrastructure section:

```
proxmox-node1  ● Online
CPU  ████░░░░░░  34%
MEM  ██████░░░░  62%
DSK  ███░░░░░░░  28%
```

**Color thresholds:**

| Threshold | Color |
|---|---|
| < 70% | Blue (normal) |
| 70–90% | Yellow (warning) |
| > 90% | Red (critical) |

**Retention:**
- Raw readings: 7 days
- Hourly rollups: 90 days
- Daily rollups: indefinitely

---

## Network Map / Topology

The Topology page renders a visual map of relationships between infrastructure components, Docker engines, containers, apps, and Traefik routes. Relationships are built automatically from parent/child assignments and discovery data.

See [Dashboard Behavior](wiki-dashboard) → Topology View for details.
