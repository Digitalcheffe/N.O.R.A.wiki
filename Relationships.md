# Relationships

The Relationships page is the cross-cutting view of every link between things NORA tracks — apps to containers, monitor checks to apps, infrastructure parent/child. Four tabs.

Find it in the sidebar under **Relationships**.

---

## Apps tab

One row per registered app: icon + name, profile, linked container (if any), linked Traefik routes (if any), status.

Click the gear to open a slide-panel where you can:

- Link or unlink a discovered container to this app.
- Add or remove Traefik routes pointing at this app.

Linking enables the **infrastructure chain** that renders on the App Detail page and the cascade coloring on the Dashboard.

---

## Containers tab

Read-only list of every discovered container across every Docker engine and Portainer endpoint. Use it to see the whole fleet at a glance — for actual linking, go through an app (Apps tab above) or the container's own detail page (via Infrastructure → Containers).

---

## Monitors tab

One row per monitor check: check, type, target, current status, linked app.

Click the gear to link the check to an app, or to unlink it. Linking makes the check render on that app's App Detail page in the Monitor Checks section, and the check's status contributes to the app's overall health dot.

Traefik-managed checks (auto-created from Traefik routes) are linkable here the same way.

---

## Infrastructure tab

One row per component: component, type, status, parent (if set), container count.

Click the gear to pick a parent from the list of **valid** parent types. NORA enforces the topology matrix — illegal combinations are hidden from the dropdown:

| Child type | Valid parents |
|---|---|
| `vm_linux` / `vm_windows` / `vm_other` | `proxmox_node` |
| `docker_engine` | `vm_linux`, `vm_windows`, `vm_other`, `linux_host`, `windows_host`, `synology` |
| `traefik` | `vm_linux`, `vm_windows`, `vm_other`, `linux_host`, `windows_host` |
| `portainer` | `vm_linux`, `vm_windows`, `vm_other`, `linux_host`, `windows_host`, `synology` |

Other component types (Proxmox nodes, hosts, Synology) are roots — they don't take parents.

---

## Why link things?

- **App → container**: the App Detail page can show live container resource usage and the correct Docker engine behind it.
- **App → Traefik route**: SSL + URL checks auto-created for that route attach to the app, plus the app appears in the route's "affected services" when the route goes degraded.
- **Check → app**: the check becomes part of the app's health dot and shows in the app's Monitor Checks section.
- **Parent/child for infrastructure**: the infrastructure chain renders top-down on the App Detail page; cascading impact (a Proxmox node going down) can be surfaced for downstream apps.

All links are optional. Unlinked apps, checks, and components still work — they just show as standalone.

---

## See also

- [Infrastructure Components](Infrastructure) — component types and the Container Detail page
- [Adding Apps](Adding-Apps) — App Detail's infrastructure chain column
- [Monitor Checks](Monitor-Checks) — Traefik-managed auto-created checks
