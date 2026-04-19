# SSL Certificate Monitoring

SSL certificate expiry is a silent killer. Everything's fine until a cert expires — then Vaultwarden is unreachable, Authelia refuses auth, and every browser is showing scary warnings. NORA watches expiry for you.

Two paths to SSL visibility: **Traefik-sourced** (reads certs from the Traefik API, no outbound TLS) and **standalone SSL checks** (direct TLS handshake to the target).

---

## Path 1: Traefik-sourced (recommended for proxied services)

If Traefik is your reverse proxy, register it as an infrastructure component (**Infrastructure → + Add Component → Traefik**). NORA then:

- Discovers every router and the domains attached to it
- Reads the TLS certificate for each route directly from Traefik's cert store (ACME memory)
- **Auto-creates a URL check and an SSL check** for every discovered route

These auto-created checks live on the Monitor Checks page like any other, except the UI blocks Delete — they come and go with Traefik's own discovery. See [Monitor Checks → Traefik-managed checks](monitor-checks) for details.

Why this is the preferred path for same-host services: no network connection to the service is required. NORA reads cert metadata from Traefik's API, not from the TLS handshake.

---

## Path 2: Standalone SSL check

For services **not** behind Traefik, or for external domains you want to verify independently, create a standalone check at **Monitor Checks → + Add Check → SSL**.

| Field | Description |
|---|---|
| Name | Display name |
| Target URL | HTTPS URL — e.g., `https://vault.example.com` |
| Warn threshold | Days before expiry to go WARN. Default: 30. |
| Critical threshold | Days before expiry to go DOWN/critical. Default: 7. |
| Interval | How often to check. `1h` is plenty for certificates. |

### Status

| Status | Meaning |
|---|---|
| `UP` (green) | More than the warn threshold days remaining |
| `WARN` (yellow) | Within the warn threshold |
| `DOWN` (red) | Inside critical threshold, expired, invalid, or unreachable |

---

## The same-host trap

Standalone SSL checks make a real outbound TLS connection. When NORA and the target service both run on the same Docker host *and* the target domain resolves back to that host, Docker networking (hairpin NAT) is inconsistent — the check may fail silently or hit Docker's internal networking instead of the real cert.

**Symptoms:** the check reports DOWN or a cert mismatch while browsers load the site fine.

**Fix:** use Path 1 (Traefik-sourced) instead. It doesn't require a network round trip.

**Exceptions:** standalone checks are exactly right when NORA is on a different host than the service, or when you're monitoring an external/third-party domain.

---

## Dashboard panel

The **SSL Certificates** section on the Dashboard aggregates certificates from every source (Traefik-discovered + standalone checks), sorted by days remaining. The section only appears when at least one source contributes a certificate.

Tiles are color-coded by days remaining — red (< critical threshold), yellow (< warn threshold), green otherwise.

---

## Certificates NORA won't renew

NORA monitors, it doesn't renew. Renewal is your ACME client's job — Traefik's built-in ACME, Certbot, Caddy, Sewer, whatever. NORA's value is telling you when renewal *didn't happen* early enough to still fix it calmly.

If you see a cert in the warning zone and the renewal should have run automatically, the signal is "your ACME client has a problem" — not "I need to renew manually."

---

## Priority services to monitor

Services that break completely the moment their cert expires:

| Service | Why it matters |
|---|---|
| Traefik / Nginx Proxy Manager | Every app behind the proxy goes dark |
| Authelia / Authentik | Auth fails → every downstream app is locked out |
| Vaultwarden | Password manager with an expired cert is a terrible day |
| Matrix (Synapse) | Federation breaks instantly on cert expiry |
| OPNsense admin UI | Locked out of router config when you least want it |
| Anything public-facing | Browser refuses to connect, user sees warnings |

---

## See also

- [Monitor Checks](monitor-checks) — SSL is one of four check types
- [Infrastructure Components](infrastructure) — Traefik setup
