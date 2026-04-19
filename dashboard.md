# Dashboard

The Dashboard is NORA's landing page. It shows at-a-glance what's happening across every app, monitor, and piece of infrastructure you've configured — nothing else. Empty installs show a setup prompt, not empty widgets.

---

## Layout

From top to bottom:

1. **Topbar** — global status indicator, time filter (Day / Week / Month), and an **Add** button that jumps to the Apps page.
2. **Summary bar** — one tile per digest category defined across all active app profiles. Each tile shows the event count for the selected time window. Tiles only render when their digest registry row is Active.
3. **Events tile group** — four severity tiles (Info, Warnings, Errors, Critical) with counts for the selected window. Click any to jump to Events, pre-filtered.
4. **Monitor Checks tile group** — four type tiles (URL, SSL, DNS, Ping). Each shows the average uptime percentage and the count of currently-down checks, color-coded:

    | Uptime | Color |
    |---|---|
    | ≥ 95% | Green |
    | ≥ 75% | Yellow |
    | < 75% | Red |

5. **Apps grid** — one card per registered app: icon, name, profile, date added, current status dot.
6. **Infrastructure section** — one card per infrastructure component: name, type, IP, status dot. *CPU/MEM/DSK bars are on the component detail page, not the dashboard card.*
7. **SSL certificates section** — lists expiring certificates, pulled from any SSL monitor checks across apps and components.

---

## Time filter

The **Day / Week / Month** toggle in the topbar controls every count and tile on the page. Switching refreshes the summary bar, events tiles, and monitor check uptime averages for the selected window.

---

## Click targets

| Click | Goes to |
|---|---|
| An **Events tile** | Events page, filtered to that severity and window |
| A **Monitor Check tile** | Checks page, filtered to that type |
| An **app card** | App Detail for that app |
| An **infrastructure card** | Component detail for that component |
| A **summary bar tile** | Events, filtered to the category's match conditions |

---

## Common workflows

**"What went wrong overnight?"** — Day filter. Scan the Errors and Critical tiles, click either to land on Events pre-filtered.

**"Is everything healthy right now?"** — Scan status dots on every app and component card. The Monitor Checks tiles tell you which *types* of checks are failing.

**"Which apps are noisy?"** — Week filter. Look at summary-bar category counts, and at per-app event counts on the cards.

---

## Why a tile isn't showing up

- **Summary bar tile missing** — the digest registry row is deactivated. Check **Settings → Digest Registry**.
- **Monitor Checks tile shows 0%** — no checks of that type are enabled. Add one from the Checks page.
- **No apps grid** — no apps registered yet. Use the topbar **Add** button.
- **No infrastructure section** — no components registered. Add one from the Infrastructure page.
- **No SSL section** — you have no SSL monitor checks. They're also auto-created per Traefik-discovered route, so adding a Traefik component will populate this.
