# NORA Wiki

> **Nexus Operations Recon & Alerts** — a self-hosted homelab visibility hub.
> One install. One UI. No agents. No cloud dependency.

---

## Contents

**Getting started**
- [Adding Your First App](Adding-Apps)
- [Custom App Profiles](Custom-Profiles)
- [App Examples](App-Examples)
- [Dashboard](Dashboard)

**Monitoring**
- [Monitor Checks](Monitor-Checks)
- [SSL Certificate Monitoring](SSL-Checks)
- [Webhooks](Webhooks)
- [Events](Events)

**Infrastructure**
- [Infrastructure Components](Infrastructure)
- [Relationships](Relationships)

**Notifications & Alerts**
- [Alert Rules](Alert-Rules)
- [Notifications](Notifications)

**Administration**
- [User Management](User-Management)
- [CLI Admin Tools](CLI-Admin)
- [Jobs](Jobs)

---

## Quick Start

1. Deploy NORA using Docker — see the [README](../README.md) for the compose snippet
2. Open the UI (default: `http://your-host:8081`)
3. Log in or complete the initial setup to create your admin account
4. Add an app from the library or create a custom profile
5. Add infrastructure components (Proxmox, Synology, Docker, etc.) as needed
6. Add monitor checks (ping, URL, SSL, DNS) for services you care about
7. Configure Web Push or SMTP for notifications and alert rules

NORA only shows what you've configured. An empty install shows setup prompts — not empty widgets.

---

## What's in the Box

| Feature | Description |
|---|---|
| **Webhook ingest** | Receive events from 29+ pre-built app profiles or any custom app |
| **Active monitoring** | Ping, URL, SSL, and DNS checks on configurable intervals |
| **Infrastructure polling** | Proxmox, Synology, Docker, Portainer, OPNsense, Traefik, SNMP |
| **Alert rules** | Condition-based rules that fire email, push, or webhook notifications |
| **Web Push** | Browser-native push notifications — no app store, no third-party service |
| **Email digest** | Scheduled HTML summary of events, check status, and resource trends |
| **Topology view** | Visual map of your infrastructure, containers, and apps |
| **Docker image scanning** | Daily check for newer images across all tracked containers |
| **User management** | Roles, TOTP/MFA, global MFA enforcement, password policy |
| **Jobs registry** | View and manually trigger all background jobs |
