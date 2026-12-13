# Ergon Automation Labs — Public View

This repo is a live window into the build progress of [Bot Army](https://github.com/ergon-automation-labs), a personal operating system for attention management built on Elixir/BEAM, NATS, SaltStack, and a push/pull surface philosophy.

It exists because the work is worth showing, and because shipping in public is more honest than a polished portfolio page.

---

## Current Status

### 🤖 Bots

| Bot | Version | Status |
|---|---|---|
| [Sre Tui](./surfaces/sre-tui.md) | Go TUI (tview) | unknown |
| [Advocacy](./bots/bot_army_advocacy.md) | `0.1.2` | ✅ |
| [Terrain Tui](./surfaces/terrain-tui.md) | Go TUI (tview) | unknown |
| [Chore](./bots/bot_army_chore.md) | `0.1.4` | ✅ |
| [The Hearth Tui](./surfaces/the-hearth-tui.md) | Go TUI (tview) | unknown |
| [Context Broker](./bots/bot_army_context_broker.md) | `0.1.0` | ✅ |
| [Wrong Turns Tui](./surfaces/wrong-turns-tui.md) | Go TUI (tview) | unknown |

---

## The System at a Glance

Bot Army is a 45+ repo distributed system organized around one idea:

> *Attention is finite. Information shouldn't have to be.*

Information is routed to the right surface at the right moment:

| Surface | Mode | Examples |
|---|---|---|
| Apple Watch · AR Glasses | Push / interrupt | P0 alerts, urgent nudges |
| LiveView dashboard · Terminal TUI | Pull / consult | GTD, SRE status, job tracking |

Every bot communicates via NATS. Every service boundary is a JSON Schema contract. The deployment chain runs Salt → Jenkins → NATS → surface.

---

## Structure

- **bots/** — Individual progress reports for each bot service
- **surfaces/** — Progress reports for terminal TUI and web surfaces
- **[Main Repository](https://github.com/ergon-automation-labs/elixir_bots)** — Source code and detailed session notes

---

## More

- **Org home:** [github.com/ergon-automation-labs](https://github.com/ergon-automation-labs)
- **Builder:** [github.com/the-great-abby](https://github.com/the-great-abby)
- **LinkedIn:** [linkedin.com/in/abbymalson](https://www.linkedin.com/in/abbymalson/)

---

<sub>Ergon Automation Labs · Denver, CO</sub>
| [Email Triage](./bots/bot_army_email_triage.md) | `0.1.0` | ✅ |
