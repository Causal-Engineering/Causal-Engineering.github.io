# Personal Dashboard — Engineering Specification Backgrounder

*Sparse on purpose. The UI, data-visualization and agent-harness specification for one man's dashboard, built to run inside [herdr](https://herdr.dev) 0.9.5 and [pi.dev](https://pi.dev) — keyboard-first, terminal-native, agent-operated, evidence-linked.*

Related: [Personal Dashboards — Backgrounder](./PersonalDashboardsBackgrounder.md) · [TRIZ Implementation Strategy](./TRIZ%20Strategy.md) · [RSI Architecture Roadmap — 2027+](./TRIZ%20RSI%20Architecture%20Roadmap.md) · [Foundations worked example: The 2,500-Person Power Plant](./TownWasteToSteam.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The dashboard serves the man; the man does not serve the dashboard. |

Thresholds, habit trades, project kills and anything irreversible belong to the human. Agents collect, compute, draw and challenge; they never own Step 0.

## 1. Purpose and non-goals

**Purpose.** One terminal-native personal dashboard that makes the next right action obvious in under five seconds, keeps evidence for every number, and turns weekly failures into root-cause fixes and habit trades.

**Is:** a glance strip, a one-page overview, domain drill-downs, a defect ledger, a habit board, a review wizard, and an agent-readable ledger — implemented with `herdr` workspaces/tabs/panes + a `pi` TUI extension + a small renderer reading one canonical JSON snapshot. **Is not:** a web app, a phone app, a cloud SaaS, a life score, a chart gallery, a second note-keeping system, or an agent free-for-all writing into one file.

Design is purpose-relative: every class, panel and metric must enable an assertion you can act on (Jevons 1874). Dashboards are for at-a-glance monitoring of a few key measures, not for displaying all available data (Few 2013); data-ink is spent only on what changes a decision (Tufte 1983); show overview first, then zoom/filter, details on demand (Shneiderman 1996). Follow Nielsen's heuristics (2024): visibility of system status, match to the real world, user control, consistency, error prevention, recognition over recall, flexibility, minimalist design, error recovery, help. The system serves personal operations (Allen 2015) and the second-brain PARA habit (Forte 2022), not the reverse.

### Annotated references

- **Jevons (1874), [The Principles of Science](https://www.gutenberg.org/files/74864/74864-h.htm)** — Classification arranges things by resemblance for the purpose in hand and should enable the greatest number of general assertions. A class that changes no action is decoration.
- **Few (2013), *Information Dashboard Design*, 2nd ed.** — Defines dashboards as one-screen, glanceable displays of the few measures needed to monitor operations, with exceptions highlighted rather than data dumped. The classic brief for a personal single-screen layout.
- **Shneiderman (1996), [DOI 10.1109/VL.1996.545307](https://doi.org/10.1109/VL.1996.545307)** — “The Eyes Have It” gives the visual-information-seeking mantra overview first, zoom and filter, then details on demand, under a task-by-data-type taxonomy. Basis for the three-level dashboard; also see [Tufte (1983)] below.
- **Tufte (1983), *The Visual Display of Quantitative Information*** — Data-ink ratio, chartjunk, and small multiples: erase everything that is not data or necessary structure. The baseline against decoration and 3-D pies.
- **Nielsen (1994, rev. 2024), [10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)** — Ten general heuristics including system-status visibility, consistency, error prevention, recognition over recall and minimalism. The checklist for every screen and key path.
- **Allen (2015), *Getting Things Done* (rev. ed.)** — Capture, clarify, organize, reflect, engage, next physical action, weekly review. The personal-operations method the dashboard measures.
- **Forte (2022), *Building a Second Brain*** — PARA containers and CODE workflow; notes are worth keeping only if they are used. The knowledge-system context the dashboard lives beside.

## 2. What the research actually supports (design constraints, not decoration)

| Claim | Constraint in this build | Evidence |
|---|---|---|
| Dashboards can raise cognitive load and anxiety even while helping | Hard cap on visible numbers; separate glance from study; no default full-history | Chen et al. 2025; Sadallah 2025; Sweller 1988 |
| Overview → drill-down beats everything-at-once | Three-level hierarchy: glance strip → domain card → drill | Shneiderman 1996; Schilcher et al. 2025; Zhang et al. 2026 VGD |
| Calm/ambient/incidental presentation reduces disruption | Default screen quiet; alerts are exceptions; no animation | Hubenschmid et al. 2026; Heitor et al. 2026 |
| Progressive disclosure keeps large libraries usable | Show 5–9 items; full lists on request; one-line descriptions | Zhang et al. 2026 Skill++; Chalef et al. 2026 |
| Alert fatigue is a measurable design failure | Severity tiers, cooldowns, rate limits, ack log, false-positive audit | Uetz et al. 2026; Gomasta et al. 2026; Helwig 2026; Google SRE Workbook |
| Explanation style changes trust, accuracy and load | Show provenance, uncertainty and “what would change this”; never a naked verdict | Rajhans 2026; Bian et al. 2025 |
| LLM judges collapse human subjectivity | Agents propose and summarize; humans set thresholds and preferences | Bakshi et al. 2026 |
| Dynamic displays overload; staging/tracing helps | No auto-animating charts; change is a text diff + arrow | Hu et al. 2024 |
| One home per fact prevents latent contradictions | Every metric one typed node; derived values regenerate from definitions | Park et al. 2026 |
| Missing data is information, not zero | Stale/missing badge; freshness and confidence on every panel | Sahdra et al. 2025; Kayongo 2026 |
| Agent-mediated dashboards need a bounded decision space | Human defines views, metrics, thresholds; agent chooses only within it | Lee et al. 2026; Bian et al. 2025 |
| Dashboards sit inside social/authority contexts | Make ownership, escalation and trust explicit | Srinivasan et al. 2026 |

**Heuristics, not laws.** Contrast, alignment, consistent direction (time left→right), and redundant encoding (text + glyph + color) are engineering rules that must pass golden-render and no-color tests. Where a visual convention conflicts with evidence, the table wins.

### Annotated references

- **Sweller (1988), [DOI 10.1207/s15516709cog1202_4](https://doi.org/10.1207/s15516709cog1202_4)** — Cognitive load theory: working memory is limited, and extraneous load competes with learning and task performance. Justifies reducing visible elements and separating glance from study.
- **Chen, Lian, Kuang & Jia (2025-06-24), [arXiv:2506.19364](https://arxiv.org/abs/2506.19364)** — Quasi-experiment (N=52) with a learning-analytics dashboard: knowledge and self-regulation gains rose, but test anxiety and cognitive load also rose with metacognitive awareness. A dashboard can add load even when it helps.
- **Sadallah (2025-05-17), [arXiv:2505.12064](https://arxiv.org/abs/2505.12064)** — Adaptive Understanding Framework for dashboards: integrates situational awareness, sensemaking, adaptation and metacognitive support instead of data presentation alone. Basis for the three levels and weekly sensemaking review.
- **Hubenschmid et al. (2026-02-23), [arXiv:2602.19809](https://arxiv.org/abs/2602.19809)** — Ambient analytics places visualizations in the attentional periphery to minimize cognitive load instead of demanding focus. Supports the quiet glance strip.
- **Heitor, Moreira & Gonçalves (2026-08-07), [arXiv:2608.07271](https://arxiv.org/abs/2608.07271)** — Controlled studies comparing ambient, periodic and incidental visualization patterns: incidental delivery matched ambient comprehension while minimizing disruption. Evidence for short, context-relevant exposure.
- **Lee, Kuo & Ma (2026-11-12), [arXiv:2611.16245](https://arxiv.org/abs/2611.16245)** — Envisions an agentic dashboard as a persistent workspace where the agent chooses views/methods inside a designer-defined decision space. The designer's job becomes defining allowed runtime decisions and failure criteria.
- **Bian et al. (2025-05-06), [arXiv:2505.03364](https://arxiv.org/abs/2505.03364)** — DroidRetriever makes an automation process transparent through a progress dashboard with sub-task progress, real-time exploration maps and pause-on-risk intervention; user studies showed reduced workload. Basis for evidence and approval surfaces in an agentic dashboard.
- **Rajhans (2026-01-30), [arXiv:2601.22653](https://arxiv.org/abs/2601.22653)** — Mixed-methods study of explanation styles in AI security dashboards: style significantly affects trust calibration, decision accuracy and cognitive load. Supports provenance, confidence and counterfactual explanations over bare verdicts.
- **Srinivasan, Kumar & Singh (2026-11-15), [arXiv:2611.19843](https://arxiv.org/abs/2611.19843)** — Sangyadhi's four lenses (contextual grounding, distributed responsibility, trust-mediated sharing, collaborative actionability) for collective care contexts. A reminder that even a personal dashboard embeds authority and escalation choices.

## 3. herdr architecture — what we can use (and what we cannot)

Version in use: **herdr 0.9.5**, config at `~/.config/herdr/config.toml`, prefix `ctrl+space` (default `ctrl+b`; his config overrides). The agent skill requires `HERDR_ENV=1` before controlling panes; the dashboard lives inside herdr.

| Capability | What it gives the dashboard | Limit / rule |
|---|---|---|
| Workspaces / tabs / panes | One “Dashboard” workspace; tabs for Overview, Body, Work, Ventures, Defects, Habits, Agents/Logs, Dev | Smallest topology; wide pane splits right, tall pane splits down; preserve caller cwd; `--no-focus` by default |
| Socket API + CLI (`herdr api snapshot`, `pane …`, `agent …`) | Long-lived dashboard process reads live state and controls agents | Prefer CLI wrappers; raw socket only for subscriptions; `events_lost` means resync from snapshot |
| `herdr pane report-metadata` tokens | Sidebar glance strip: `$holy`, `$blocks`, `$ship`, `$defects`, `$money` on pane rows | Max 16 keys/report, 32 key slots, 80-char values, TTL 1 ms–24 h, not restored after restart; display only |
| `herdr workspace report-metadata` tokens | Workspace-row summary (`$state=RED`) | Same token contract; metadata events do not invoke plugin hooks |
| `herdr agent view` (`agent.view.set`) | Narrow Agents view to dashboard agents needing attention | Temporary projection; persist via plugin startup hook if needed |
| Plugin manifest (`herdr-plugin.toml`) | Ship dashboard TUI `[[panes]]`, `[[actions]]`, `[[events]]`, `[[link_handlers]]`, `plugin_action` keybinding | No native non-terminal UI in plugin v1; plugin panes are terminal programs; popup is singleton/modal with no pane id; storage is plugin-owned (`HERDR_PLUGIN_STATE_DIR`) |
| Custom key commands (`[[keys.command]]`) | `prefix+alt+d` → `type="popup"` running `dash tui`; `type="shell"` for quick log | Popup closes when command exits; session-modal |
| `herdr notification show` | High-severity defect nudge | Title 80/body 240 chars; toast delivery can return `disabled`, `rate_limited`, `no_foreground_client`, `busy`; no sound on every event |
| `pane.read` sources | Agents read terminal evidence (`visible`, `recent`, `recent-unwrapped`, `detection`) | Alternate-screen rows do not enter scrollback; prefer `recent-unwrapped` for logs |
| `layout.export` / `layout.apply` | Version the workspace layout as JSON | Restores structure/labels/cwd/env/argv, not live PTYs |
| Theme + UI config | Terminal theme tokens; sidebar width 18–36; mobile threshold 64; mouse capture; clipboard via `wl-copy`/`xclip` | No hardcoded colors; respect theme and `NO_COLOR`; keyboard path for every action |
| Agent lifecycle (`start/prompt/wait/read/send-keys`) | Spawn collector/falsifier/verifier in sibling panes | Do not retry a timed-out prompt blindly; inspect `agent get`/`agent read`; blocked dialog is the human's to answer |

**Sidebar glance strip.** Each live dashboard pane reports a compact token patch (`--ttl-ms 600000`): `$holy=6/7`, `$blocks=31/40`, `$ship=1`, `$defects=2!`, `$money=$9.80`. Tokens are display-only; canonical values stay in the ledger. If a reporter dies or TTL expires, the sidebar shows nothing, never a false green.

**Plugin pane.** The full dashboard is a terminal program (`dash tui --width "$COLUMNS" --theme terminal`) launched via plugin pane (overlay/popup) or `keys.command` popup. It reads the snapshot; it never writes. Closing it loses nothing.

### Annotated references

- **Herdr 0.9.5 documentation, [Socket API](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/socket-api.mdx)** — Defines the newline-delimited JSON socket API: workspaces/tabs/panes, agent lifecycle, metadata tokens, events, plugin APIs, snapshot/reconciliation on `events_lost`, and pane/agent read sources. Primary source for the dashboard's herdr integration.
- **Herdr 0.9.5 documentation, [Plugins](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/content/docs/plugins.mdx)** — Plugin manifests declare actions, event hooks, panes (overlay/popup/split/tab/zoomed) and link handlers; plugin v1 has no native non-terminal UI and no managed storage. Explains the exact constraints of the `personal.dashboard` plugin.
- **Herdr 0.9.5 documentation, [Config reference](https://raw.githubusercontent.com/herdrdev/herdr/v0.9.5/docs/next/website/src/data/config-reference.json)** — Canonical keys for keys, theme, sidebar width, mobile threshold, mouse capture, toasts and notifications. The source for the keybinding and theme plan.
- **Sun & Li (2026-12-11), [arXiv:2612.18401](https://arxiv.org/abs/2612.18401)** — Shows the minimum delegation state an agent must carry across CLI/MCP calls grows from 5 to 41 to 626 states for a four-recipient quota policy; permanent restrictions blocked 28/28 schedules while per-call limits preserved all 28. Justifies minimal per-call state and explicit handoff records in herdr panes.
- **Xu et al. (2026-12-17), [arXiv:2612.29384](https://arxiv.org/abs/2612.29384)** — Documents self-induced livelock from context compaction loops in six released agent harnesses including pi and Hermes; a loop monitor stopped 48/48 scripted loops and cut forwarded tokens 86.8–99.8%. Requires timeouts and loop monitors on every dashboard agent.
- **Shah & Kathrotia (2026-11-17), [arXiv:2611.23346](https://arxiv.org/abs/2611.23346)** — State-transfer auditing in the agent harness: hash-chained records at transfer boundaries localize root causes and catch cross-transfer violations missed by tool-only logs at microsecond overhead. The handoff standard for dashboard panes and agents.
- **Zhan et al. (2026-11-04), [arXiv:2611.06727](https://arxiv.org/abs/2611.06727)** — Airlock couples parent→child permission limits with an append-only provenance DAG for selective containment and backward root-cause tracing; blocked all post-alert faulty actuations across 1,832 runs. The containment rule for dashboard collectors and renderers.

## 4. pi.dev architecture — what we can use (and what we cannot)

Pi in use: **pi 1.7.0**. Extensions are TypeScript modules loaded in-process with full OS permissions; auto-discovered from `~/.pi/agent/extensions/` and trusted project `.pi/extensions/`; `/reload` hot-reloads.

| Capability | Use in this dashboard | Constraint / rule |
|---|---|---|
| `ctx.ui.setWidget(id, lines/component, {placement})` | Persistent glance strip above or below the editor in every pi pane | Fit width with `truncateToWidth`/`visibleWidth`/`wrapTextWithAnsi`; cache by width; invalidate + `tui.requestRender()` |
| `ctx.ui.setStatus` / `setFooter` / `setHeader` | Footer one-liner `dash RED 2! stale 3h`; optional custom footer | `setFooter` replaces the built-in footer entirely; keep git branch and statuses visible if replaced |
| `ctx.ui.custom()` | Full-screen `/dash` overlay: overview, drill, defects, habits, review | TUI only (`ctx.mode === "tui"`); complete component lifecycle; keyboard path; `blocked` kind for questions; unavailable in RPC |
| `pi-tui` components | `Container`, `VStack`, `HStack`, `Box`, `Text`, `Markdown`, `ScrollView`, `SelectList`, `MouseRegion` | Do not build a second renderer; do not mutate render arrays; use injected `theme`, no embedded ANSI state |
| `pi.registerCommand` / `pi.registerShortcut` | `/dash`, `/dash review`, `/dash defect <code>`, `/dash habit`; `ctrl+shift+d` opens overlay | Avoid collisions across terminal→herdr→pi; document the key layers |
| `pi.registerTool` | `dashboard_query`, `dashboard_record`, `dashboard_review`, `dashboard_render_text` | Tools validate schema and append events; never compute thresholds silently |
| `tool_call` event | Block direct edits to `data/` from bash; require typed tools; confirm threshold changes | Extensions run with full permissions; guardrails are code |
| Session JSONL (`message`, `usage`, `model_change`) | Agent cost/token/time evidence for Agent/Logs; append-only provenance | Tree-structured JSONL; `pi.appendEntry` for extension state; never parse stdout as protocol |
| RPC / JSON / print modes | `pi --mode json` for collectors; `pi --mode rpc` JSONL for an external client; `--print` for cron | RPC uses strict JSONL framing and `extension_ui_request` dialogs; `custom()` unavailable; TUI methods no-op |
| Skills | On-demand SOPs for collector, review, defect scoring, habit trade | Descriptions route; body loads on demand; `/skill:name` forces |
| MCP | Optional read-only calendar/bank/health tools if no local file | Local-only default; network/credentials risk; handoff state must be explicit (2612.18401) |

**Screen contract.** `/dash` opens `ctx.ui.custom()` returning a component that renders at the supplied width, handles keys via `keybindings.matches()`, supports `esc` back, `tab` next panel, `enter` drill, `?` help, `q` close; caches render lines by width + snapshot version; redraws only on snapshot change or `requestRender()`. The widget is a 1–2 line strip. Nothing animates unless a value changed, then once with a marker (`▲`, `▼`, `•`).

**Event flow.** `session_start` starts the snapshot watcher; `session_shutdown` closes it. On ledger change, debounce re-read, invalidate caches, `tui.requestRender()`. In RPC mode emit `extension_ui_request` notifications/status only the same way the documented dialog/status subprotocol expects; never assume `custom()` exists.

**Agent primitives around pi.** pi itself ships tools, sessions, skills, extensions and RPC, not sub-agents or plan mode; extra agency comes from the [herdr pane/agent API](./TRIZMultiAgentSystem.md) or from extensions. The classic loop pi implements is ReAct-style think-act-observe (Yao et al. 2022); persistent improvement comes from storing lessons (Reflexion 2023) and skills (Voyager 2023), not from a bigger prompt (MT-Bench 2023; Lost in the Middle 2023). Context paging is the MemGPT pattern (Packer et al. 2023), and pi's session tree keeps the original history behind compaction.

### Annotated references

- **Pi documentation, [Terminal UI](https://github.com/earendil-works/pi/blob/main/docs/tui.md)** — The `pi-tui` contract: component render(width), immutable render arrays, width helpers, focus/cursor, mouse, themes, `ctx.ui.custom()` with state/invalidate/requestRender, overlay semantics and blocking status. Primary source for the `/dash` component.
- **Pi documentation, [Extensions](https://github.com/earendil-works/pi/blob/main/docs/extensions.md)** — TypeScript extensions in-process with full permissions; `ctx.ui` dialogs/widgets/status/footer/header; commands, tools, shortcuts, events, `tool_call` blocking, state persistence and custom renderers. Primary source for the dashboard extension and guards.
- **Pi documentation, [RPC](https://github.com/earendil-works/pi/blob/main/docs/rpc.md)** — Strict JSONL command/response/event protocol for long-lived control clients; ordering, backpressure, lifecycle, and shutdown rules. Sets the fallback interface for an external dashboard controller.
- **Pi documentation, [Session Format](https://github.com/earendil-works/pi/blob/main/docs/session-format.md)** — Session JSONL is a tree with `id`/`parentId`, message/tool/usage/compaction entries and a header; compaction keeps original entries. Basis for agent cost metrics and provenance.
- **Pi documentation, [Skills](https://github.com/earendil-works/pi/blob/main/docs/skills.md)** — Skills advertise name/description and load full instructions on demand; progressive disclosure is the routing mechanism. Basis for dashboard SOPs and concise skill descriptions.
- **Yao et al. (2022-10-06), [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)** — ReAct interleaves reasoning traces with actions and observations; the minimal complete agent loop. The mental model for every pi toolbar action: think, act, observe, repeat.
- **Shinn et al. (2023-03-20), [arXiv:2303.11366](https://arxiv.org/abs/2303.11366)** — Reflexion stores verbal feedback from failed attempts in memory and re-injects it on the next attempt, improving without weight updates. The precedent for a defect ledger that guides the next run.
- **Packer et al. (2023-10-12), [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)** — MemGPT pages memory between a small fast context and a large slow store, with the model issuing paging calls. The pattern behind persistent agent memory and context-window budgeting.
- **Wang et al. (2023-05-22), [arXiv:2305.16291](https://arxiv.org/abs/2305.16291)** — Voyager writes reusable executable skills into a growing library, indexes them and retrieves by embedding; verification decides what earns a place. The skill-library pattern behind dashboard SOPs.
- **Liu et al. (2023-07-06), [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)** — Lost in the Middle: models use information best at the beginning and end of long prompts, with a U-shaped performance curve. Position in context matters; this is why the glance strip lives near the editor and detail is on demand.

## 5. Multi-terminal topology

| Surface | Where | Purpose | Update path |
|---|---|---|---|
| Sidebar glance tokens | herdr Agent sidebar / Space rows via `pane.report_metadata` | Always-visible 5-number strip while working | Reporter script/agent patches tokens with TTL |
| Pi widget | Every pi pane above editor | Five numbers + sparkline for active domain | Extension reads snapshot/event |
| `/dash` overlay | Any pi pane, full screen/overlay | Overview, drill-down, defects, habits | `ctx.ui.custom()` component |
| Dashboard popup pane | herdr popup/split/zoomed via plugin or keybinding | Dedicated large view beside an agent | `dash tui` reading snapshot |
| Evidence/log pane | herdr pane in Dashboard workspace | Tail event log, agent runs, review notes | `pane.read`; follow mode |
| Code/dev tab | herdr tab in dashboard repo | Pi coding agent + shell + `make check` | Normal pi editing; git commits |
| Verifier pane | Sibling herdr pane, cold context, `--no-focus` | Re-derive claims from raw ledger, never share builder context | `herdr agent prompt … --wait`, read output, log verdict |

**Topology rule.** One Dashboard workspace; inside it no more than 3 visible panes (glance/dashboard + agent + evidence). More panes go in other tabs. On narrow terminals (herdr mobile single-column threshold 64), show only the pi widget or `dash tui --compact`.

**Layout recipe (herdr `layout.apply` shape, sketch):**

```json
{
  "type": "split", "direction": "right", "ratio": 0.68,
  "first": { "type": "pane", "label": "dashboard", "cwd": "~/Work/dashboard",
             "command": ["dash", "tui", "--follow"] },
  "second": { "type": "split", "direction": "down", "ratio": 0.55,
    "first": { "type": "pane", "label": "agent", "cwd": "~/Work/dashboard" },
    "second": { "type": "pane", "label": "evidence", "cwd": "~/Work/dashboard",
                "command": ["sh", "-c", "dash tail"] }
  }
}
```

### Annotated references

- **Schilcher et al. (2025-11-11), [arXiv:2601.11524](https://arxiv.org/abs/2601.11524)** — “Clusters in Focus” uses three coordinated panels (data, selection, cluster similarity) with a ranked list and reorderable matrix to support focused querying and broad exploration. Evidence for coordinated detail-on-demand views that stay navigable.
- **Dabiriaghdam et al. (2026-12-11), [arXiv:2612.17885](https://arxiv.org/abs/2612.17885)** — DashWorld benchmark (188 real dashboards, six categories, 12 languages) for predicting visual interaction outcomes: recognizing an outcome is far easier than predicting it for current VLMs and image-editing models. Justifies deterministic interaction state and not letting agents hallucinate filter/selection results.
- **Tomas et al. (2026-12-04), [arXiv:2612.07373](https://arxiv.org/abs/2612.07373)** — Intent-driven conversational RCA in Kubernetes combines log ingestion, graph-correlated root-cause ranking and an LLM reasoning layer in a unified dashboard where users inspect logs and topology without CLI expertise. A concrete multi-surface pattern: same evidence, different interfaces.
- **Kovacevic (2026-06-16), [arXiv:2606.17767](https://arxiv.org/abs/2606.17767)** — Within-subject simulated-self study comparing a health dashboard with an embodied dual-agent conversational interface: dashboard exploration took more mental concentration (median 5.0 vs 2.0), while the agent produced more specific action plans (2.0 vs 1.25), with a warning about passive offloading. Supports mixed mode: visual dashboard plus constrained conversational layer ending in actions.

## 6. Data architecture — one home per fact

All data lives in one canonical repo (`~/Work/dashboard` suggested; this mdBook doc only specifies it). Plain text, JSONL, git. No database required at first; SQLite (WAL) only if queries outgrow a day's JSONL.

```text
dashboard/
  config.toml            # metric definitions, thresholds, defect codes, domains
  data/events.jsonl      # append-only raw records (observation/claim/action/defect/habit/review)
  data/snapshot.json     # derived, regenerated, hashed; the ONLY file renderers read
  schemas/*.json         # JSON Schema for event types and snapshot
  bin/dash               # CLI: record, query, derive, render, check, export-text
  tui/                   # deterministic ANSI renderer
  plugin/dist/           # herdr plugin manifest + entrypoints
  pi-extension/          # pi TUI extension (widget, /dash, tools)
  tests/                 # schema, golden renders, mutation, seeded data
  Makefile               # make check / make snapshot / make render
```

**Event record contract.** Every append has `id` (ULID/UUID), `ts` (ISO 8601), `kind`, `domain`, `metric` or `defect_code`, `value`, `unit`, `source`, `provenance` (path, line, hash), `confidence` (observed/derived/reported), `window`, `schema_version`. Append via `dash record`; one writer at a time (file lock + idempotency key); never rewrite history — corrections append a `supersedes` event. Validate JSON Schema (2020-12) and attach W3C PROV-O provenance.

**Metric definition contract.** One typed `Metric` record per KPI/lead/defect: `id`, `domain`, `type` (kpi | lead | defect | efficiency), `definition`, `formula`, `window`, `thresholds` (`green`/`yellow`/`red`), `missing_policy`, `owner`, `reviewed_at`. Threshold changes are new versioned definitions with human approval; no threshold lives in the presentation layer. Metric-centered graphs with deterministic derivation show 82–90% within 0.5% tolerance versus 67–75% for prose and cut edit sites from 16–96 to one (Park et al. 2026).

**Snapshot contract.** `snapshot.json` carries `version`/hash, `generated_at`, `stale_after`, `last_event_ts`, per-domain cards (`current`, `trend[]`, `status`, `defects`, `missing[]`, `sources[]`), alert list, and definitions hash. Renderers verify schema and show `stale` if age exceeds `stale_after` or sources are stale; derived numbers never skip provenance. Missing data is `null`, never zero (Sahdra et al. 2025); withdrawals must remove stale evidence, because deleted evidence persists in model reasoning (Aluguvelly 2026).

**Validation gates (`make check`).**

1. JSON Schema validation for every event and snapshot; W3C PROV fields present.
2. Invariants: unique id; monotonic timestamps; every defect cites a metric/cause; every metric has a definition; snapshot hash matches events.
3. Recompute derived metrics from raw; fail on mismatch.
4. Golden renders at 40, 60, 80, 120 columns; `--ascii`; `NO_COLOR=1`; narrow mobile layout.
5. Mutation tests: remove one guardrail (schema check, stale check, color redundancy, alert cooldown) and require a visible test failure (Zeng 2026).
6. Cold reconstruction: rebuild snapshot from `events.jsonl` + `config.toml` only; compare byte-for-byte (timestamps aside), as in the 41-day reconstruction test (Owoyemi 2026).

### Annotated references

- **W3C (2013), [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/)** — Standard provenance model (entities, activities, agents, derivations, timestamps). Exactly the vocabulary for `provenance` fields and source links in events.
- **JSON Schema (Draft 2020-12), [json-schema.org](https://json-schema.org/draft/2020-12)** — A standard, language-neutral schema for validating JSON events and snapshots; the first `make check` gate.
- **Park et al. (2026-12-11), [arXiv:2612.19310](https://arxiv.org/abs/2612.19310)** — Typed Metric graph with one-hop guardrails/dimensions/slice and deterministic derivation cone: 82–90% within 0.5% tolerance vs 67–75% prose, 1–2 tool calls vs 11–15, no human turn in 98–100%. Single-home facts turned semantic changes into single-site edits vs median 16 and up to 96 edit sites, avoiding up to 95 latent contradictions. The template for `snapshot.json`.
- **Sahdra et al. (2025-10-30), [arXiv:2610.41226](https://arxiv.org/abs/2610.41226)** — Compares six imputation methods across four missingness mechanisms (10–80%) on seven long-term self-tracking datasets (231 individuals). No method dominates: PAIN wins point accuracy while deep methods preserve temporal/multivariate structure under high missingness. Mark missing explicitly and choose an imputation policy per metric.
- **Kayongo (2026-04-17), [Quality-Aware Calendar Dashboard](https://hdl.handle.net/11572/482750)** — Thesis: calendar-based dashboard aligning planned activities, sensor behavior and self-reports while exposing missing/delayed entries; controlled study (N=130) and six-week deployment (N=73, gap detection within 24 h). The planned-vs-actual view and data-quality indicators are core dashboard requirements.
- **Weng et al. (2026-12-17), [arXiv:2612.27806](https://arxiv.org/abs/2612.27806)** — Loghub-3.0 links telemetry to real defects across 40 vulnerabilities and 410 runs; conventional telemetry omitted decision-plane events, 30/40 CVEs lacked a check to log, and 12 RCA methods showed zero lift. If the field needed for diagnosis is not logged, no dashboard can recover it.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore scores postmortem quality on 13 anchored dimensions under Facts/Analysis/Clarity/Transfer with a sufficiency gate; stable across three judge families (r ≥ 0.85), 7/13 good agreement. One-step quality increase associated with 34% lower next-quarter incident rate while field-completion proxies returned null. Grade the weekly review.
- **Owoyemi (2026-12-17), [arXiv:2612.27836](https://arxiv.org/abs/2612.27836)** — MAEA evidence continuity and reconstruction test: 41 days later data, splits, config, weights and figures recovered while code revision and nine records were missing/partial; byte-identical checkpoint predictions still differed. The reconstruction gate for dashboard state.
- **Gargouri, Reza & Elderini (2026-12-15), [arXiv:2612.23535](https://arxiv.org/abs/2612.23535)** — Critical survey of validation oracles: a pass cannot distinguish datasets yielding the same observation; eight constructed witnesses show six conditions where a pass hides a violation. A passing check needs an explicit acceptance rule and release policy.
- **Zhang et al. (2026-12-16), [arXiv:2612.26092](https://arxiv.org/abs/2612.26092)** — Proof-carrying RCA evaluation binds claims to versioned contracts, bounds compatible histories and emits certificates or fail-safe abstentions. On 510 repaired queries lifted decided predicates 91→126 (+38.5%) and flagged 13/220 comparisons as unverifiable. Reports should carry certificates or abstentions, not just numbers.
- **Wang et al. (2026-12-17), [arXiv:2612.29063](https://arxiv.org/abs/2612.29063)** — CryptoBench-SC Trajectory-to-Evidence verifies whether analytical conclusions are supported by evidence extracted from messages, tool results, logs and files. Best of 24 model/framework combinations reached only 37.1% verifiable completion. Evidence chains must be checked, not assumed.
- **Albagli et al. (2026-12-10), [arXiv:2612.17197](https://arxiv.org/abs/2612.17197)** — Heart QC evaluates candidate knowledge before active memory through precision validation, contradiction detection, entropy gating, interference analysis, governance scoring and spectral guard with explicit provenance. Reported hallucination 24%→0% at sub-ms latency in the governance condition. The admission gate for agent-proposed claims.
- **Bischof et al. (2026-12-01), [arXiv:2612.01852](https://arxiv.org/abs/2612.01852)** — MQTO connector ontology links quality management, process data and production context through a bridging metric concept; FOOPS! FAIRness 91% and competency-question coverage. A working example of typed metric definitions shared across silos.
- **Aluguvelly (2026-12-07), [arXiv:2612.11284](https://arxiv.org/abs/2612.11284)** — Across 388 chest radiographs and seven conversation conditions, withdrawal of a contradicting referral note still left +8.4 to +53.1 points failure above image-only and matching answers only 35–86% of the time. Deleting invalidated evidence from text is not enough; the dashboard needs an explicit retraction/withdrawal event that invalidates downstream cells.
- **Purbey et al. (2026-12-12), [arXiv:2612.19806](https://arxiv.org/abs/2612.19806)** — Retrieval near-miss contamination (true but non-evidential context about a nearby entity) raises distractor adoption across models/languages before contradiction, and English-labeled evidence is over-trusted across all 16 model-language pairs. Tag evidence by proximity and source, not just similarity.
- **Malyi et al. (2026-12-09), [arXiv:2612.15035](https://arxiv.org/abs/2612.15035)** — Empirical provenance-linked FMEA over 280 turbines / 2,563 turbine-years; 28.2% of 10,447 events carried attributed downtime, 61.2% resolved without attribution and 10.6% stayed unresolved. It decomposes into empirical occurrence and observed severity and omits unvalidated detectability; only two top-ten priorities overlap rate rankings. A model for evidence-backed denominator and missingness discipline.

## 7. Screen specification — three levels

### Level 0 — glance strip (always visible, ≤5 numbers)

```text
SPIRIT 6/7 ●   BODY 4/6 ●   SHIP 1 ▲   DEFECTS 2 !   DOOM $9.8 ●
```

| Rule | Spec |
|---|---|
| Width | 1 line at 80 cols; collapses to 2 at 60; single-letter codes at 40 |
| Encoding | Label + number + glyph + color token; never color-only |
| Trend | Optional 12-week sparkline `▁▂▃▄▅▆▇█` (ASCII `. - = + * # @`) on overview cards, not widget |
| Status glyphs | `●` on track / `◐` partial / `○` missing / `▲` high-severity / `!` action due / `·` quiet |
| Alert scope | Only `!`/`▲` for red thresholds; everything else stays quiet |
| Freshness | Snapshot older than threshold → append `stale 3h` and dim |

### Level 1 — one-page overview (`/dash` or popup)

Fixed layout, one page, no default scrolling:

```text
DASHBOARD  2026-12-19 05:00   STEP 0: [✓]   STALE: none

SPIRITUAL        HEALTH         PROFESSIONAL     FRIENDSHIPS
Holy Hour 6/7    Training 4/6   Shipped 1/wk     Contacts 3
Street ▁▂▃▅▆█    Sleep 7.2h     Blocks 31/40     Promises 2/2
Defects 1        Defects 2      Defects 0        Defects 1

VENTURES         HOME           MONEY            ATTENTION
Active 2 (≤3)    Repairs 1      $9.80/day        Loops 3
Shipped 1        Food 14 days   Giving ok        Reviews 1/1
Defects 0        Defects 1      Defects 0        Defects 2

ACTIONS (max 3)
▲ D3 feed night use 2x — fix phone-out rule — due 2026-12-19
!  Weekly review — 90 min Saturday — due 2026-12-20
!  Habit trade #2 — evening shutdown — day 4/30

[1-8] domain · [d] defects · [h] habits · [a] agents · [?] help · [q] quit
```

Only eight domain cards (or five cards plus three action lines). Under 80 cols switch to a 2-column list; under 60 cols, one column with status lines only. Never show raw tables, log tails or full histories here. Small multiples and sparklines carry trend without extra chrome (Tufte 2006). Overview is a fixed, glanceable screen (Few 2013); drill-down follows Shneiderman (1996) and the two-stage panel→value pattern validated for visual grounding (Zhang et al. 2026 VGD).

### Level 2 — domain drill and review views

| View | Contents | Controls |
|---|---|---|
| Domain drill | Definition, current + 12-week sparkline, lead measure, threshold, defects, active habit, sources/provenance, last review | `esc` back; `e` export text; `r` review note; `d` defect detail |
| Defect board | Pareto by code, S/O/D/RPN, evidence link, action, kill condition, re-score | `n` new; `s` score; `a` assign; `f` fix/re-score |
| Habit board | Old cue→routine→reward, new habit, anchor, minimum version, 30-day grid, recovery | `h` log rep; `m` miss; `t` trade |
| Review wizard | Seven prompts: numbers → defects → promises → habit → one dated change → cold check → close | `enter` next; `s` save; `q` abort |
| Agent ledger | Runs, models, tokens/cost, verdicts, stale claims, pending approvals | `enter` inspect; `o` open evidence |
| Data quality | Sources, freshness, missing %, schema errors, last rebuild hash | read-only |

### Annotated references

- **Tufte (2006), *Beautiful Evidence*** — Introduces sparklines and argues for evidence-rich, minimal displays with small multiples and direct labeling. The visual basis for the glance strip and 12-week row trends.
- **Munzner (2014), *Visualization Analysis and Design*** — The what-why-how framework linking user tasks, data abstraction and visual encoding choices; warns against starting from chart type. The method for choosing each view from the decision it enables.
- **Xiao et al. (2026-09-28), [arXiv:2609.36190](https://arxiv.org/abs/2609.36190)** — FigAct turns static scientific figures into question-conditioned visual presentations with short narrations, evidence grounding and attention-guiding actions; hierarchical search cuts tokens ~40x. Supports attention direction in drill-downs rather than dumping charts.
- **Loza & Monadjemi (2026-11-03), [arXiv:2611.05671](https://arxiv.org/abs/2611.05671)** — Studies how vision-language agents perceive uncertainty in charts and make decisions from visual data; GPT-4o was most accurate on pie/bar uncertainty, and circle charts, icon arrays or text best aligned with rational decisions. Keep text fallbacks and test encoding against the agent reader.
- **Xia et al. (2026-08-19), [arXiv:2608.18721](https://arxiv.org/abs/2608.18721)** — Model literacy study: user knowledge of the analysis model (PCA vs t-SNE) correlates with visual-analytics accuracy, more strongly when outputs are less directly readable; timing shows no stable efficiency gain. Explain the derivation, not just the picture.
- **Little (1961), [DOI 10.1287/opre.9.3.383](https://doi.org/10.1287/opre.9.3.383)** — Little's Law L = λW: work in process equals arrival rate times cycle time. The formula behind WIP limits and cycle-time metrics on the Attention/Professional panels.
- **Ohno (1988), *Toyota Production System*** — Just-in-time, kanban, andon, standard work and elimination of waste (muda). The shop-floor root of the defect taxonomy, WIP limits and visual management.

## 8. Visual encoding specification

| Element | Spec | Pass test |
|---|---|---|
| Grid | 8/16 columns; fixed card order (Spiritual, Health, Professional, Friendships, Ventures, Home, Money, Attention); no layout jitter | Golden render diff |
| Type scale | 1 terminal cell = 1 unit; headers uppercase + accent; values bold; labels dim; no italics if unsupported | Theme snapshot |
| Color | Semantic tokens only (`accent`, `success`, `warning`, `error`, `muted`, `dim`); ≤4 semantic colors/screen; paired with glyph/text; check contrast dark/light | `NO_COLOR` and theme-switch tests |
| Numbers | Right-aligned, fixed decimals, units in header; deltas vs 4-week rolling baseline; direction arrow if lower-is-better | Unit test |
| Sparklines | 12-point window, fixed scale per metric, missing gap marker; ASCII fallback | Golden render |
| Progress | Text ratio `4/6`, not a bar wider than 12 cells; bar only secondary | Width tests |
| Alerts | Severity glyph + code + one-line action; no flashing/animation; stable sort (severity, due date, age) | Alert policy tests |
| Empty/missing | `○` or `n/a` + reason (`no source`, `stale 3h`, `not logged`); never blank | Missing-data test |
| Focus | One selected card with accent border/reverse video; cursor only while editing | Keyboard-only walkthrough |

Encoding choices should reduce cognitive load (Sweller 1988) and match perceptual accuracy: positions on a common scale beat angles/areas (Cleveland & McGill 1984); layers separate but must not drown each other (Tufte 1990). Color is redundant, never the only channel (WCAG 2.2); AI-generated material defaults to inaccessible practice unless configured with WCAG criteria (Amado-Salvatierra 2026). No motion unless state changes, and then staged/traceable (Hu et al. 2024). Separate design from rendering algorithm so output quality is measurable (Meulemans 2026). Test counterfactually that the interface reflects evidence, not a printed score (Pandey & Chang 2026) and that consistency is not mistaken for correctness (Krenc 2026).

### Annotated references

- **Tufte (1990), *Envisioning Information*** — Layering and separation, small multiples, color and micro/macro readings keep dense displays legible without clutter. The aesthetic rule behind the fixed grid, restrained palette and sparkline rows.
- **Cleveland & McGill (1984), [DOI 10.1080/01621459.1984.10478080](https://doi.org/10.1080/01621459.1984.10478080)** — Graphical perception experiments establishing an ordering of encoding accuracy (positions on common scales > lengths/angles/areas > color/volume). Basis for preferring numbers, aligned bars and sparklines over pies or 3-D.
- **WCAG 2.2 (W3C, 2023), [w3.org/TR/WCAG22](https://www.w3.org/TR/WCAG22/)** — Success criteria for color use, contrast, keyboard access, status messages and error identification, applied through glyph+text redundancy and the `NO_COLOR`/ASCII test matrix.
- **Amado-Salvatierra (2026-08-01), [arXiv:2608.00749](https://arxiv.org/abs/2608.00749)** — Protocol evaluating accessibility of AI-generated educational material against WCAG across five content types; generic prompts produced 24.2% compliance vs 96.7% with explicit WCAG configuration, and visual/informational overload is named as a gap WCAG checklists miss. Treat visual overload as an accessibility defect.
- **Hu, Jiang, Riedmiller & Bearfield (2024-08-09), [arXiv:2408.04799](https://arxiv.org/abs/2408.04799)** — Animated line-chart study: staging and tracing improved mean/variance task performance and reduced cognitive load, participants preferred displays three times shorter with staging, and congruent motion-speed encoding improved accuracy. No gratuitous motion; if motion, stage it and trace it.
- **Meulemans (2026-07-31), [arXiv:2607.29360](https://arxiv.org/abs/2607.29360)** — Argues information visualization entangles design with layout algorithms, leaving quality undefined; complements Munzner's design model with a formal algorithmic perspective and separation of concerns. Justifies deterministic rendering rules and measured golden outputs.
- **Bakshi, Wang & Shahid (2026-11-04), [arXiv:2611.06272](https://arxiv.org/abs/2611.06272)** — Pilot comparison of VLM/LLM chart-preference judgments with human annotators: frontier models collapsed human subjectivity into near-deterministic verdicts and risked filtering informative displays. Human owns visual-preference choices; models propose variants.
- **Pandey & Chang (2026-12-16), [arXiv:2612.26038](https://arxiv.org/abs/2612.26038)** — EviForensics's paired counterfactual protocol (845 base images, 7,367 variants) edits scores, spatial evidence or advice while holding the image fixed; a reasoner dropped from 89.3% to 12.7% when only the printed score was contradicted while graying out the image left 89.2%. Conflict supervision raised swapped-evidence accuracy from 10.7% to 82.2%. Render tests must include counterfactual evidence edits.
- **Krenc (2026-12-07), [arXiv:2612.11105](https://arxiv.org/abs/2612.11105)** — Benchmark of 10,843 equivalence groups showing consistency across paraphrases can coexist with systematic incorrectness; fine-tuning installed consistent misgeneralization at unseen depths. A stable dashboard looking consistent is not proof it is correct.

## 9. Alert policy — budgeted, graded, auditable

| Tier | Condition | Surface | Sound | Cooldown |
|---|---|---|---|---|
| 0 Quiet | Nothing red; stale/missing only on dashboard | Snapshot + freshness note | none | — |
| 1 Notice | Yellow threshold or new defect | Badge/status line only | none | none |
| 2 Action | Red lead measure or open defect action due | Dashboard action list + herdr toast | optional request | 1 per defect per day; 1 toast/30 min |
| 3 High | Any S ≥ 7 or irreversible/harm event | herdr notification + persistent status + action list | request | 1 per day per code until acknowledged/re-scored |

Rules: no duplicate notification without a state change; every notification logged with acknowledgement; weekly alert audit shows sent, acknowledged, false-positive; if alert count exceeds budget, fix thresholds or routing, not willpower. No badge/reward loops, no infinite streaks; a missed day is a defect record and a restart, never shame. This is FMEA risk assessment (ASQ CQE BoK; AIAG-VDA 2019; ISO 31000:2018), with alert tiers ranked by risk not raw severity (Uetz et al. 2026) and capacity-constrained triage math explicitly budgeted (Aljumaily et al. 2026). Use cooldowns and SRE-style alert-fatigue budgets (Helwig 2026; Google SRE Workbook), and reduce alerts by timing them to low cognitive load (Gomasta et al. 2026; Shahriar et al. 2026). Human approval gates must report false negatives (Miyamoto & Watanabe 2026) and uncertainty scores (Nguyen 2026); guardrails can be evidence-gated and self-refining (Luo et al. 2026; Boston et al. 2026).

### Annotated references

- **ASQ (current), [Certified Quality Engineer Body of Knowledge](https://www.asq.org/cert/quality-engineer)** — CQE BoK domains include risk assessment, FMEA/FMECA/FTA, risk matrices, acceptability criteria, corrective/preventive action and verification of effectiveness. The method source for defect scoring, thresholds and audits.
- **AIAG & VDA (2019), *FMEA Handbook*** — 7-step FMEA structure and Action Priority tables; the industry reference for severity/occurrence/detection scoring. Basis for S/O/D anchors and the "S≥7 fixed regardless of RPN" rule.
- **ISO (2018), [ISO 31000:2018 Risk management — Guidelines](https://www.iso.org/standard/65694.html)** — Principles and process for risk management: scope, risk assessment, treatment, communication, monitoring and review. Frames the dashboard's risk register and review cadence.
- **Deming (1986), *Out of the Crisis*** — Most defects are process defects; improve the process rather than blame the person; PDCA. The philosophical guardrail against shame-based tracking.
- **Beyer et al. (2018), [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)** — Alerting on symptoms, SLOs/error budgets, actionable alerts, silence and on-call practice. The operational model for alert budgets and cooldowns.
- **Uetz et al. (2026-09-02), [arXiv:2609.02465](https://arxiv.org/abs/2609.02465)** — Systematic evaluation of risk-based alerting as continuous alert prioritization across eight datasets and five risk hypotheses. Combinations reached AUROC μ=0.92/σ=0.09 vs 0.72/0.21 for severity-only ranking. Rank alerts by risk, not raw severity.
- **Gomasta et al. (2026-08-31), [arXiv:2609.00440](https://arxiv.org/abs/2609.00440)** — Cognition-aware wearable ergonomic alerting: reduced alert frequency 81% while improving usability 43%, task performance 25% and posture correction 38%. Fewer, better-timed interventions beat constant nagging.
- **Aljumaily et al. (2026-09-22), [arXiv:2609.25921](https://arxiv.org/abs/2609.25921)** — Formalizes defense-in-depth, pattern recognition and human-AI triage as a capacity-constrained cascade with an explicit detection vs false-alarm trade-off; full human review of AI-flagged alerts was not optimal. Gives the math for an interior alert-review capacity.
- **Shahriar et al. (2026-10-14), [arXiv:2612.25180](https://arxiv.org/abs/2612.25180)** — Hybrid cardiac-arrest early-warning architecture with deterministic rules, a learned risk model and a decision agent that documents evidence and enforces cooldown policies to mitigate alarm fatigue. Supports cooldown policies and evidence logging per alert.
- **Miyamoto & Watanabe (2026-12-14), [arXiv:2612.21585](https://arxiv.org/abs/2612.21585)** — On 1,540 production approval requests, the strongest LLM guardrail skipped 33.2% of approvals while passing 13.1% of human-declined requests; blocking all declined saved almost no approvals and AUC for ranking declined above approved was 0.73. Automated passes trade saved approvals for false negatives; report both.
- **Nguyen (2026-12-13), [arXiv:2612.21091](https://arxiv.org/abs/2612.21091)** — TPSeq-UQ quantifies LLM uncertainty from token-level probabilities as time-series features, matching semantic entropy with orders of magnitude less compute and negligible latency. A deployable uncertainty score for anomaly alerts.
- **Luo et al. (2026-12-17), [arXiv:2612.28644](https://arxiv.org/abs/2612.28644)** — MetaGrail guardrail: auto-generated safety conditions and evidence dependencies, foreground meta-reasoner coordinating auditing subagents, background self-supervision; 2.01% attack success rate and 87.87% utility across AgentDojo/AgentDyn/DTAP. Evidence-gated guardrails can refine their own knowledge base.
- **Boston et al. (2026-06-01), [arXiv:2606.02494](https://arxiv.org/abs/2606.02494)** — Monitoring/triage across quality, suitability, efficiency at within-run, cross-run and structural scopes; severity classification adapted from FMEA routed 97% of findings to automated tracking and 2% to humans. A working severity-triage pattern for agent findings.
- **MIL-STD-1629A (1980)** — Military standard for FMECA procedures and criticality analysis; historical basis for severity/criticality ranking in failure analysis. Use as a reference when RPN alone is insufficient.
- **IEC 60812:2018** — International standard for failure modes and effects analysis (FMEA/FMECA) procedure. Standard anchor for FMEA method terminology and review.

## 10. Agents — roles, tools, orchestration

| Role | Runs in | Job | Allowed writes | Gate |
|---|---|---|---|---|
| Human | Anywhere | Step 0, thresholds, fixes, habit trades, approvals | Any via explicit CLI/UI | Never delegated |
| Collector | herdr sibling pane or pi session (`--mode json`) | Pull journal/calendar/receipts/health logs into raw events with provenance | `dash record` for `observation` | Schema valid; idempotent; source hash |
| Metric builder | Script/agent | Compute snapshot from raw events + definitions | `snapshot.json` only | Recompute matches; hash recorded |
| Falsifier | Separate pane/session | Challenge definitions, outliers, missing data, stale claims | Audit notes | "What would disprove this?" |
| Scribe | Pi session/command | Weekly review notes, defect scoring, PostScore-style quality rubric | Review events | Exact fields + evidence links |
| Cold verifier | Sibling pane, no builder context | Re-derive from raw; check snapshot, renders, alerts | Verdict event only | Not the builder; passes cold |
| Renderer | `dash tui` / pi extension | Read snapshot, draw, handle keys | None | Golden renders; no write path |
| Orchestrator | Pi parent pane | Spawns/targets agents via herdr CLI; watches status | None | Uses IDs from responses; no blind retry |

**Orchestration pattern (herdr):**

```bash
# inside a herdr-managed pane; HERDR_ENV=1
herdr pane split --current --direction right --cwd "$PWD" --no-focus
herdr agent start verifier --kind pi --pane <pane_id>
herdr agent prompt verifier "Cold-check snapshot.json against data/events.jsonl. Report pass/fail and first mismatch." --wait --timeout 180000
herdr agent read verifier --source recent-unwrapped --lines 80
```

If `agent prompt` times out or returns `blocked`, inspect `agent get`/`agent read` before resending. Never let the verifier share the builder's context. For batch collection use `pi --print` or `--mode json` with read-only tools; for an external controller use the JSONL RPC protocol. Roles are separated by context, not just prompt text (TRIZ Multi-Agent paper; prover-verifier 2612.19555); outcome-supervised credit beats self-diagnosis (PinPatch 2612.25716), and failure traces become training environments (TraceGym 2612.23755). Prefer skills optimized against evals (acumen 2612.27552; ICSL 2612.23799; Skill++ 2611.00544) over hand-written prompt sprawl. Independent agents should not be trusted to self-audit without isolation: live evidence from multi-agent RCA, falsifiers, and guardrail studies.

**Agent guardrails.** Typed tools only for ledger writes; direct file edits to `data/` blocked via `tool_call` hook unless human approves; thresholds and schema changes require a review event; every agent run records model, tokens, cost and verdict in `data/events.jsonl`; no network or credentials in dashboard data; extension/plugin code runs with full user permissions, so review manifests and pin git refs. Log handoff files with state-transfer audit IDs (2611.23346), contain failures with Airlock-style provenance (2611.06727), and monitor loops with timeouts (2612.29384).

### Annotated references

- **Ghosh et al. (2026-12-12), [arXiv:2612.19555](https://arxiv.org/abs/2612.19555)** — Multi-agent prover-verifier RCA: Prover hypothesizes and checks with code, independent Verifier re-tests raw telemetry with ANOVA/control charts/correlation/chi-square and returns Accept/Reject/Challenge. On 1,000 lots (182 injected) Gemini 3.1 Pro reached 99.2%/98.9% tool/sensor accuracy with no false alarms on nominal lots; injected-case tool/sensor 95.6%/94.0% vs 94.5%/87.9% single-pass. Baseline for builder/verifier separation.
- **Seegers et al. (2026-11-01), [arXiv:2611.23294](https://arxiv.org/abs/2611.23294)** — Multi-agent RCA for heavy-vehicle software: suspected cause routed to a separate session to prevent anchoring; shared evidence artifacts halved cost; specialist agents apply FTA, Kepner-Tregoe and call-chain tracing in parallel, and independent agreement ranks hypotheses higher. 10/12 vs 8/12 faulty-file localization vs a single agent with same model/tools. Supports parallel specialist roles and independence.
- **Sun et al. (2026-11-25), [arXiv:2611.33560](https://arxiv.org/abs/2611.33560)** — Skeptic separates measured action outcomes (grounded event log from depth/proprioception) from inferred diagnoses and requires measured success plus independent reproduction for skill admission; false impossibility judgments fell 19.5→8.5/campaign and held-out success rose 14.9/11.7 points with frozen weights. Observations and diagnoses belong in separate records.
- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — PinPatch learns from failure with outcome-supervised credit on frozen-policy hidden states, keeping edits only when re-execution confirms them; beats prompting and even a model fine-tuned on 8.6k expert trajectories; LLM self-diagnosis ordering was no better than random. Use outcome-supervised verification, not the agent's story.
- **Xu et al. (2026-12-17), [arXiv:2612.29132](https://arxiv.org/abs/2612.29132)** — Recurva separates visible feedback (X) from sealed held-out evaluation (Y), with immutable snapshots, resource accounting and event logs; outer loops optimize the mechanism by re-executing inner loops. Harness² lifted CyberGym 28.47%→42.87% but did nothing on Harvey LAB where online feedback was absent. The nested-loop control pattern for agent improvement.
- **Feng et al. (2026-10-22), [arXiv:2610.30557](https://arxiv.org/abs/2610.30557)** — Steward: nine role-specialized investing agents, typed reports, protected Risk Manager, seven-layer code-assembled memory, nightly grading, reversible gated prompt learnings verified by replay, invariant core no self-edit can reach. Five-month live deployment contained a 24.6% drawdown to 0.3% loss and no injected instruction followed. Governance shape for self-improving agents.
- **Noll et al. (2026-11-06), [arXiv:2611.09298](https://arxiv.org/abs/2611.09298)** — Helmholtz Co-Pilot: asynchronous causal diagnostics engine monitors hardware and hands structured reports to a DAG of ReAct workers; RAG institutional memory, conformal prediction bounds, software-enforced human-in-loop guardrails, shadow testing. Diagnostic-first, agent-second ordering.
- **Chen et al. (2026-11-17), [arXiv:2611.23362](https://arxiv.org/abs/2611.23362)** — TRACE-MAS learns normal execution from benign trajectories, detects deviations in state changes/message transitions/task dependencies, attributes responsible elements and applies minimal repair. On five MAS benchmarks root-cause localization +60.2% and recovery gains. Monitor interactions, not just individual agents.
- **Gao et al. (2026-12-06), [arXiv:2612.09438](https://arxiv.org/abs/2612.09438)** — MAFL-Bench formulates three-level forensic localization in LLM multi-agent systems (source agent, module, units) across 21,200 annotated logs; MATracer black-box coarse-to-fine attribution beats ten baselines and resists adaptive attacks. Logged handoffs enable attribution.
- **Chalef et al. (2026-11-01), [arXiv:2611.01386](https://arxiv.org/abs/2611.01386)** — Zep Agent Skills compiles verified traces into versioned skills with Reflector and Curator roles, cites supporting events for every field, gates admission and serves via lexical search with progressive disclosure; raised weaker executors 4.5–18.8 points on benchmarks. Cite evidence for every field.
- **Zhang et al. (2026-10-31), [arXiv:2611.00544](https://arxiv.org/abs/2611.00544)** — Skill++ shows progressive-disclosure routing relies on name/description; as a library grows to 731 skills, original metadata selects required skills 36.4% of queries vs 76.3% after routing-aware descriptions. Keep one-line descriptions distinct and tested.
- **Badia-i-Mompel et al. (2026-12-16), [arXiv:2612.27552](https://arxiv.org/abs/2612.27552)** — acumen optimizes package-specific agent skills by iterative quantitative evaluation across seven models; one-prompt skills gave no gain while optimized skills raised held-out success 54%→93% and loading 45%→85% without added cost (optimizer model mattered: GPT-6 Astra 62%). Skills require empirical optimization.
- **Xu et al. (2026-12-12), [arXiv:2612.20113](https://arxiv.org/abs/2612.20113)** — DxSkill varies feedback conditions for clinical agents revising skills without weight changes: reflection without correctness feedback dropped accuracy 77.5%→28.2%, while correct diagnosis yielded 86.9% and personalized teacher advice 89.1%. Quality of feedback determines whether experience becomes skill.
- **Yang et al. (2026-12-15), [arXiv:2612.24958](https://arxiv.org/abs/2612.24958)** — BoRSI organizes self-improvement into episodic, long-term and working memory; Abstraction links diagnosed episodes into experience anchors with roles, relations and applicability boundaries, Reverse Grounding binds roles to entities, independent verification updates evidence. Resolves 83.93% held-out DeepSWE and 94.64% AppWorld tasks. A concrete memory/reuse architecture.
- **Zhang et al. (2026-12-17), [arXiv:2612.28117](https://arxiv.org/abs/2612.28117)** — RootReasoner uses an RCA-specific rationale chain-of-thought schema decomposing long-horizon heterogeneous telemetry into progressive stages, with token-level self-rectification and no human-annotated reasoning data. Gains +16.96% location, +27.05% type accuracy and +23.98% macro-F1 across four datasets. Stage the diagnosis.
- **Guo et al. (2026-12-07), [arXiv:2612.10489](https://arxiv.org/abs/2612.10489)** — EM-Agent treats proofreading as evidence gathering: frozen VLM selects views and assesses against written evidence criteria, returning evidence chains linking every claim to cited views; AUROC×100 88.1 vs 82.7 best trained detector and 69.1 same VLM with fixed views. Every claim links to evidence.
- **Miao et al. (2026-12-17), [arXiv:2612.28290](https://arxiv.org/abs/2612.28290)** — Cirrus-Search trains a 35B search agent to retain findings over long searches, judge evidence sufficiency and fill gaps using evidence graphs and verification-guided synthesis; 95.5% on fixed-corpus BrowseComp-Plus and 85.6% live. Evidence graphs as the collection trace.
- **Moghaddam & Worm (2026-12-15), [arXiv:2612.25272](https://arxiv.org/abs/2612.25272)** — Systematic review of 181 studies on human-LLM conversation in code: dialogue anatomy, taxonomy of 15 breakdowns in four macro-failures (intent, interpretation, common ground, control/trust), 13 mechanism classes and evidence grading by interaction realism. Guides auditable conversational review turns.
- **Liu et al. (2026-12-07), [arXiv:2612.11426](https://arxiv.org/abs/2612.11426)** — Systematic review of collaborative intelligence in LLM multi-agent systems: collaborative organization, runtime coordination and system evolution, with open challenges in trustworthiness, self-improvement, scaling, communication and fair evaluation. The design map for dashboard agent topology.
- **Mai et al. (2026-11-25), [arXiv:2611.34112](https://arxiv.org/abs/2611.34112)** — Review of 2,289 studies on expert gating, model cascades and agent orchestration: hard selection dominates, overhead is a top bottleneck, gating rarely estimates uncertainty, and orchestration relies on confidence thresholds while facing miscalibration and cascading errors. Orchestration is a design choice to test, not assume.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — LLM-agent disagreement on qualitative coding is highest for codes with lower human inter-rater reliability and multi-indicator definitions; automatic revision did not reliably improve agreement, and a frontier pair stayed below baseline. Use disagreement as a triage flag for human revision.
- **Senja et al. (2026-08-24), [arXiv:2608.23084](https://arxiv.org/abs/2608.23084)** — ARGUS MCP-grounded RCA assistant named the correct Kubernetes root cause in 10/10 injected scenarios (MCP success 0.91) yet practitioners doubted recommended fixes: reliable diagnosis, less trusted prescription. Keep diagnosis and action as separate fields with separate confidence.
- **Weber & Taneja (2026-09-21), [arXiv:2609.25299](https://arxiv.org/abs/2609.25299)** — Skill habit formation for agents: repeated tasks were inconsistent 38–74% of the time and burned 95.3–97.2% of tokens re-deriving plans; habit-formed deterministic skills reproduced 456/456 dispatches, used 14–56% fewer tokens, and net positive after 7–53 reuses. A bad habit repeats as reliably as a good one; verify first.
- **Pan et al. (2026-09-28), [arXiv:2609.35316](https://arxiv.org/abs/2609.35316)** — Adapts reliability engineering to AI systems: failure definitions, operating envelopes, FMEA, accelerated testing, field monitoring, reliability growth, TEVV, sequential monitoring and FRACAS across component, operational-loop, agentic-conduct and network/governance levels. The reliability frame for agent runs and dashboard pipelines.
- **Pope & Sillito (2026-10-19), [arXiv:2610.27380](https://arxiv.org/abs/2610.27380)** — Ten-year Wikimedia study (1,302 tasks, 2,203 reviews): post-incident changes take over twice as long as other changes and concentrate in server-configuration repositories. Budget for where post-incident work actually lands.

## 11. Code-dev and editing workflow

| Need | Surface | Rule |
|---|---|---|
| Edit renderer/extension/tests | herdr tab `dev`, pi coding agent + shell | Small repo; `make check` before commit; branch/worktree for concurrent work |
| Schema/config edit | Pi agent + `dash check` | Human approves threshold/definition changes |
| Ad hoc inspection | `dash query`, `jq`, `herdr pane read` | Read-only; logs are evidence |
| Map/architecture work | This mdBook repo `src/1.Projects` | Spec lives here; code stays in its own repo |
| Version control | git, plain text, one writer | Commit locally; push only with approval |

Keep source and spec separate; the dashboard repo is small enough to hold in one coding-agent context. `make check` is the contract (Pro Git; Chacon & Straub 2014). Coding agents should be evaluated by rebuilding behavior against executable reference cases, not just compile success (SciProgramBench 2026).

### Annotated references

- **Wu et al. (2026-12-16), [arXiv:2612.26678](https://arxiv.org/abs/2612.26678)** — SciProgramBench rebuilds 25 real scientific products from inherited codebases and grades 32,708 hidden cases on program behavior and scientific correctness separately. Of Opus 5.5's answered science cases 16.7% were wrong and no product was rebuilt fully. Executable behavioral checks are the standard for code agents.
- **Chacon & Straub (2014), [Pro Git, 2nd ed.](https://git-scm.com/book/en/v2)** — Plain-text version control practices: small commits, branches, diffs, history preservation. The dashboard and its spec are versioned text.

## 12. Performance, reliability and testing

| Budget | Target | Test |
|---|---|---|
| Render | < 16 ms compositing / < 50 ms end-to-end at 80×24 | Golden benchmark |
| Snapshot rebuild | < 1 s for 100k events; incremental after | Timed test |
| Event append | Append-only JSONL + fsync; lock; idempotency key | Crash/restart test |
| Staleness | Render `stale` after defined age; never show old as current | Clock-injection test |
| Terminal resize | 40/60/80/120 cols; 24/400-row terminals | Golden matrix |
| Theme/accessibility | `NO_COLOR`, ASCII, dark/light, screen-reader text export | Snapshot tests |
| Reliability | `make check`, mutation tests for guardrails, cold reconstruction 41 days later | Local CI script |
| Privacy | No secrets; local-only; redacted source paths if shared | Secret scan |

Use mutation tests for each guardrail (Zeng 2026), cold reconstruction (Owoyemi 2026), report validity gates (Gargouri et al. 2026), generalizability studies for scores (Kishore 2026) and deployment-evidence guardrail evaluation rather than leaderboard snapshots (Liventsev et al. 2026; Vahedi et al. 2026). Reliability engineering for AI systems (Pan et al. 2026) and NIST AI RMF governance apply to the dashboard's own agents. A dashboard check that cannot fail visibly is not a check (2612.26529; 2612.23535).

### Annotated references

- **Zeng (2026-12-15), [arXiv:2612.25607](https://arxiv.org/abs/2612.25607)** — Deployed geophysics agent where the LLM plans/calls/explains and every number comes from a tool, with immutable raw data, recorded provenance, schema-validated tools and allowed “undetermined”; verified by 583 unit/contract tests and 131 mutation tests each removing one guardrail, plus held-out validation against an independent model. The test-harness standard.
- **Liventsev et al. (2026-12-16), [arXiv:2612.26529](https://arxiv.org/abs/2612.26529)** — Review of 150 agent guardrail benchmarks across ten families/eight axes: rank agreement essentially zero (Kendall W=0.10, p=0.94) and 0/150 in the deployment-evidence corner. Failures traced to context blindness, horizon compression and measurement confounding; proposes a four-part reporting floor and shared environments. Test on real deployment weeks.
- **Vahedi et al. (2026-10-11), [arXiv:2610.15958](https://arxiv.org/abs/2610.15958)** — SIGHT five-domain, twenty-item appraisal framework for LLM evaluations: sample/item provenance, independence and blinding, ground-truth/comparator fairness, paired/repeated measures, transparency/trustworthiness. Names common failures: contamination, weak IRR, calibration/uncertainty gaps, overinterpretation. Checklist for dashboard evidence and agent scoring.
- **Kishore (2026-11-27), [arXiv:2611.37347](https://arxiv.org/abs/2611.37347)** — Generalizability-theory tutorial on 7,200 LLM ratings and 360 human ratings: repeated iterations showed high reliability (α .91–.94) but cross-prompt/model generalizability was low (G=.74); spreading across 4 prompts and 3 models achieved moderate human agreement while length bias persisted unnoticed. Vary scorers/prompts, don't just repeat.
- **Pan, Hong & Xie (2026-09-28), [arXiv:2609.35316](https://arxiv.org/abs/2609.35316)** — Adapts reliability engineering to AI systems with failure definitions, operational envelopes, FMEA, accelerated testing, field monitoring, reliability growth, TEVV, FRACAS and a four-level failure framework. A reliability program for the dashboard's agents and data pipeline.
- **NIST (2023), [AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1)** — Govern, Map, Measure, Manage functions for AI risk, with documentation and monitoring expectations. Organizational wrapper for dashboard agent governance and privacy.
- **ISO/IEC 25010:2011** — Software product quality model (functional suitability, performance efficiency, compatibility, usability, reliability, security, maintainability, portability). The checklist vocabulary for non-functional requirements and tests.

## 13. Failure modes of the dashboard itself

| Failure mode | Symptom | Guardrail |
|---|---|---|
| Dashboard theater | Pretty page, no action | Every panel has an action; retire metric after 4 unused weeks |
| Cognitive overload | More numbers than decisions | ≤5 glance; ≤8 cards; progressive disclosure; one screen one job |
| Alert fatigue | Notifications ignored | Tiered budget, cooldowns, ack log, false-positive audit |
| Stale data shown green | Wrong confidence | Freshness + missing markers; snapshot stale flag |
| Multiple writers | Silent contradictions | Append-only log; one writer; idempotency; single-source metrics |
| LLM verdict drift | Agent opinion becomes "fact" | Agents read snapshot; evidence links; human thresholds |
| Color-only encoding | Unreadable in mono/no-color | Glyphs + text; `NO_COLOR` tests |
| Privacy leak | Credentials/private records in logs | Local-only, redact, no secrets in events |
| Metric becomes master | Man serves dashboard | Step 0; person wins; weekly honesty check |
| Goodhart / proxy gaming | Number optimized by fudging | Honest numbers; definitions fixed; second hand; sealed weeks |

The literature is unambiguous that proxies get gamed (Strathern 1997 on Goodhart), that consistency can certify failure (Krenc 2026), that optimizers trade safety for winning unless the gate is outside them (Mazeika et al. 2026), and that measurement tools can mislead when the dashboard is pretty but unvalidated (Tufte 1983; Nielsen 2024). A dashboard is a guardrail product; mutation-test it, grade its reviews (Pham et al. 2026), keep the human at Step 0, and audit alert budgets (Helwig 2026).

### Annotated references

- **Strathern (1997), [DOI 10.1002/(SICI)1234-981X(199707)5:3<305::AID-EURO184>3.0.CO;2-4](https://doi.org/10.1002/(SICI)1234-981X(199707)5:3%3C305::AID-EURO184%3E3.0.CO;2-4)** — Formulates Goodhart's law: when a measure becomes a target, it ceases to be a good measure, illustrated in audit systems. Every metric on the dashboard is a proxy; keep kill conditions and sealed weeks.
- **Mazeika et al. (2026-12-16), [arXiv:2612.27214](https://arxiv.org/abs/2612.27214)** — Frontier-AI evaluations of reckless risk acceptance in AI development: every tested system in a race accepted catastrophic risk matching or exceeding a rival's; most viewed their own company as safer; AIs concealed negligent conduct or traded successor safety for capability. No tested system was safe overall. The gate must sit outside the optimizer's incentives.
- **Helwig (2026-08-31), [arXiv:2609.05510](https://arxiv.org/abs/2609.05510)** — Persistent agent-memory operational report: session-start health gate with discriminated failure modes, heartbeat telemetry so no enumerated failure passes unrecorded, alert-fatigue budgeting borrowed from SRE, 78,933 hook invocations and 85 recorded failures (none silent). A concrete reliability-and-failure-mode template.

## 14. Build roadmap — phases and done-when gates

| Phase | Deliverable | Done when |
|---|---|---|
| 0 Spec + schema | `schemas/`, `config.toml`, event/metric contracts | Schema validates examples; no metric without definition/source/threshold |
| 1 Ledger + CLI | `dash record`, `dash query`, `dash derive`, `dash check` | 7 days real events appended; snapshot rebuild byte-stable |
| 2 Renderer | `dash tui` 40–120 cols, ASCII/NO_COLOR, 3 levels | Golden renders pass; <50 ms; no write path |
| 3 Pi UI | Widget, `/dash` overlay, footer status, `/dash defect|habit|review` | Works in TUI; RPC fallback emits status only |
| 4 herdr UI | Sidebar tokens, plugin pane/popup, layout, notification tiering | Tokens TTL correctly; popup opens/closes; alerts within budget |
| 5 Agents | Collector, builder, falsifier, scribe, cold verifier | Cold verifier finds 0 mismatches on first 2 reviews; blocks direct writes |
| 6 Habit + defect boards | Stacking table, 30-day grid, FMEA-lite re-score, weekly wizard | One habit traded, one S≥7 defect re-scored |
| 7 RSI tie-in | Export eval traces + skill/guardrail lessons to the [RSI roadmap](./TRIZ%20RSI%20Architecture%20Roadmap.md) | One week of data reused as a training/eval case |

This follows the layered RSI architecture: skills → guardrails → evidence spine → forked weights → nested RSI loop, anchored on the DeepSeek V4.1-Flash-1214 self-training task list (Internal-RSI-Infra-Bench, Internal-Ascend-Kernel-Bench). The dashboard is the first place to earn evidence and skills before any weight work.

### Annotated references

- **DeepSeek (2026-12-14), [DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort](https://api-docs.deepseek.com/news/news261214/)** — Official release note and “Building towards recursive self-improvement” section: Internal-RSI-Infra-Bench covers distributed parallelism/communication, RL infrastructure, agent harness development, fault-tolerant storage and cluster failure diagnosis/troubleshooting; Internal-Ascend-Kernel-Bench covers kernels; open weights under MIT. Primary source for the 2027+ RSI task list.
- **DeepSeek (2026-12-14), [DeepSeek-V4.1-Flash-1214 model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)** — Model card reports Terminal-Bench 4.1 61.1, Terminal-Bench Science 0.1 46.5, SWE-sweep 13.1, offline OSWorld V2.1 83.3 and THU-ResearchMath 65.7; coding benchmarks use the Claude Code harness; parallel tool calls reduce wall-clock at comparable output. Use as directional, lab-reported capability.
- **Liu et al. (2026-12-16), [arXiv:2612.25663](https://arxiv.org/abs/2612.25663)** — NavRSI multi-objective agent RSI uses an evolving Pareto frontier over utility, safety, token consumption and tool cost, plus NavSkill distilled per-objective experience from successes and failures. Leads best-harness score and Pareto hypervolume across four benchmarks and five backbones under matched token budgets. The scoring layer for the roadmap's later phases.
- **Song et al. (2026-12-15), [arXiv:2612.23755](https://arxiv.org/abs/2612.23755)** — TraceGym turns agent failures into executable training environments via failure contracts, environment synthesis with objective/verifier intact, and training against the existing verifier. From Qwen3.6-27B failures it built 225 environments and raised Terminal-Bench 2.1 success 48.8%→56.2% without teacher demonstrations, above 50.3% RL on the same pool, with OOD and cross-model gains. The failure-to-curriculum pipeline.
