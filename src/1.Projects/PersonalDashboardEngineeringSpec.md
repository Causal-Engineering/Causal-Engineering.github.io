# Personal Dashboard — Engineering Specification Backgrounder

*Sparse on purpose. The UI, data-visualization and agent-harness specification for one man's dashboard, built to run inside [herdr](https://herdr.dev) 0.9.5 and [pi.dev](https://pi.dev) — keyboard-first, terminal-native, agent-operated, evidence-linked.*

Related: [Personal Dashboards — Backgrounder](./PersonalDashboardsBackgrounder.md) · [TRIZ Implementation Strategy](./TRIZ%20Strategy.md) · [RSI Architecture Roadmap — 2027+](./TRIZ%20RSI%20Architecture%20Roadmap.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The dashboard serves the man; the man does not serve the dashboard. |

Thresholds, habit trades, project kills and anything irreversible belong to the human. Agents collect, compute, draw and challenge; they never own Step 0.

## 1. Purpose and non-goals

**Purpose.** One terminal-native personal dashboard that makes the next right action obvious in under five seconds, keeps evidence for every number, and turns weekly failures into root-cause fixes and habit trades.

**Is:** a glance strip, a one-page overview, domain drill-downs, a defect ledger, a habit board, a review wizard, and an agent-readable ledger. Implementation target: `herdr` workspaces/tabs/panes + `pi` TUI extension + a small renderer script reading one canonical JSON snapshot.

**Is not:** a web app, a phone app, a cloud SaaS, a life score, a pretty chart gallery, a second note-taking system, or an agent free-for-all writing into the same file.

**Design stance.** General about problem-solving, concrete about troubleshooting: every metric has a definition, source, window, threshold and action; every defect has a code, witness and re-score; every alert has a budget.

## 2. What the research actually supports (design constraints, not decoration)

| Claim | Constraint in this build | Evidence |
|---|---|---|
| Dashboards can raise cognitive load and anxiety even while improving knowledge | Hard cap on visible numbers; no default full-history view; separate "glance" from "study" | Chen et al. 2025 (2506.19364); Sadallah 2025 (2505.12064) |
| Overview → drill-down beats everything-at-once | 3-level hierarchy: glance strip → domain card → drill; details on demand | Detail-on-demand dashboard design (2601.11524); visual grounding two-stage retrieval (2611.27355) |
| Calm/ambient/incidental presentation reduces disruption | Default screen is quiet; alerts are exceptions; no animation; peripheral status strip | Hubenschmid et al. 2026 (2602.19809); Heitor et al. 2026 (2608.07271) |
| Progressive disclosure keeps large libraries usable | Show 5–9 items; full lists only on request; agent skill docs use the same pattern | Skill++ 2026 (2611.00544); Zep Agent Skills 2026 (2611.01386); SkinMind 2026 (2611.08935) |
| Alert fatigue is a measurable design failure | Severity tiers, cooldowns, rate limits, acknowledgement log, false-positive audit | Uetz et al. 2026 (2609.02465); Gomasta et al. 2026 (2609.00440); Helwig 2026 (2609.05510) |
| Explanation style changes trust, accuracy and load | Show provenance + uncertainty + "what would change this"; never a naked LLM verdict | Rajhans 2026 (2601.22653); Wang et al. 2025 (2505.03364) |
| LLM judges collapse human subjectivity | Agents propose and summarize; humans set thresholds and preferences | Bakshi et al. 2026 (2611.06272) |
| Dynamic displays can overload; staging/tracing helps | No auto-animating charts; change is a text diff + arrow; if motion, staged and traceable | Hu et al. 2024 (2408.04799) |
| One home per fact prevents latent contradictions | Every metric is one typed node; derived values regenerate from one definition | Park et al. 2026 (2612.19310) |
| Missing data is information, not zero | Stale/missing badge; freshness and confidence shown on every panel | Sahdra et al. 2026 (2610.41226); Kayongo 2026 (quality-aware calendar) |
| Agent-mediated dashboards need a bounded decision space | Human defines views, metrics, thresholds; agent chooses only within that space | Lee et al. 2026 (2611.16245); Bian et al. 2025 (2505.03364) |

**Heuristics, not laws.** Contrast, hierarchy, alignment, consistent encoding direction (time left→right, good→up unless "lower is better" is labeled), and redundant encoding (text + glyph + color) are engineering rules that must pass the golden-render and no-color tests. Where a visual convention conflicts with the evidence above, the table wins.

## 3. herdr architecture — what we can use (and what we cannot)

Version in use: **herdr 0.9.5**, config at `~/.config/herdr/config.toml`, prefix `ctrl+space` (default is `ctrl+b`; his config overrides it). The agent skill requires `HERDR_ENV=1` before controlling panes; this dashboard lives inside herdr, so that holds.

| Capability | What it gives the dashboard | Limit / rule |
|---|---|---|
| Workspaces / tabs / panes | One "Dashboard" workspace; separate tabs for Overview, Body, Work, Ventures, Defects, Habits, Agents/Logs, Dev | Smallest topology that works; wide pane splits right, tall pane splits down; preserve caller cwd; never steal focus by default (`--no-focus`) |
| Socket API + CLI (`herdr api snapshot`, `herdr pane ...`, `herdr agent ...`) | Long-lived external dashboard process can read live session state and control agents | Use CLI wrappers first; raw socket only for subscriptions; `events_lost` means resync from snapshot |
| `herdr pane report-metadata` tokens | Sidebar glance strip: `$holy`, `$blocks`, `$ship`, `$defects`, `$money` rendered on pane rows | Pane/workspace tokens: max 16 keys per report, 32 key slots, 80-char values, TTL 1 ms–24 h, not restored after server restart; reporting only, not lifecycle state |
| `herdr workspace report-metadata` tokens | Workspace-row summary (e.g., `$state=RED`) | Same token contract; metadata update events do not invoke plugin hooks |
| `herdr agent view` (`agent.view.set`) | Narrow the Agents view to dashboard agents needing attention; sort by attention/status/metadata token | Temporary projection owned by source; persist via plugin startup hook if wanted |
| Plugin manifest (`herdr-plugin.toml`) | Ship `[[panes]]` for the dashboard TUI, `[[actions]]` (log defect, open review), `[[events]]`, `[[link_handlers]]`, keybinding `type = "plugin_action"` | No native non-terminal UI in plugin v1; plugin panes are terminal programs; popup is singleton/modal with no pane id; no Herdr-managed storage — own `HERDR_PLUGIN_STATE_DIR` |
| Custom key commands (`[[keys.command]]`) | `prefix+alt+d` → `type="popup"` running `dash tui`; `type="shell"` for a quick log | Popup closes when command exits; session-modal |
| `herdr notification show` | High-severity defect nudge | Title 80 chars, body 240 chars; toast delivery/rate-limited; support `disabled`, `rate_limited`, `no_foreground_client`, `busy`; do not sound on every event |
| `pane.read` sources | Agents read terminal evidence (`visible`, `recent`, `recent-unwrapped`, `detection`) | Alternate-screen rows do not enter scrollback; prefer `recent-unwrapped` for logs |
| `layout.export` / `layout.apply` | Version the dashboard workspace layout as JSON | Restores structure/labels/cwd/env/argv, not live PTYs or scrollback |
| Theme + UI config | Terminal-native theme tokens; sidebar width 18–36; mobile threshold 64; `mouse_capture`; clipboard via `wl-copy`/`xclip` | No hardcoded colors; respect theme and `NO_COLOR`; keyboard path for every action even with mouse |
| Agent lifecycle helpers (`agent start/prompt/wait/read/send-keys`) | Spawn collector/falsifier/verifier agents in sibling panes; wait for `idle/done/blocked` | Don't retry a timed-out prompt blindly; inspect `agent get`/`agent read`; blocked dialog is the human's to answer |

**Sidebar glance strip.** Each live dashboard pane reports a compact token patch with `--ttl-ms 600000` or similar: `$holy=6/7`, `$blocks=31/40`, `$ship=1`, `$defects=2!`, `$money=$9.80`. Tokens are display-only, never the source of truth. The canonical values live in the ledger. If a token expires or the reporter dies, the sidebar shows nothing rather than a false green.

**Plugin pane.** The full dashboard is a terminal program (`dash tui --width "$COLUMNS" --theme hex`) launched via a plugin pane (overlay or popup) or a `keys.command` popup. It reads the snapshot file; it never writes. Closing it loses nothing.

## 4. pi.dev architecture — what we can use (and what we cannot)

Pi version in use: **pi 1.7.0**, extensions are TypeScript modules loaded in-process with full OS permissions; auto-discovered from `~/.pi/agent/extensions/` and trusted project `.pi/extensions/`; `/reload` hot reloads.

| Capability | Use in this dashboard | Constraint / rule |
|---|---|---|
| `ctx.ui.setWidget(id, lines/component, {placement})` | Persistent glance strip above or below the editor in every pi pane: five numbers + ASCII/Unicode sparklines | Must fit width; use `truncateToWidth`/`visibleWidth`/`wrapTextWithAnsi`; cache by width; invalidate + `tui.requestRender()` |
| `ctx.ui.setStatus(id, text)` / `setFooter` / `setHeader` | Footer one-liner: `dash RED 2! stale 3h`; optional custom footer carrying review state | `setFooter` replaces built-in footer entirely — keep git branch and extension statuses visible if replaced |
| `ctx.ui.custom()` | Full-screen `/dash` overlay: one-page dashboard, domain drill, defect review, habit board | TUI only (`ctx.mode === "tui"`); overlay needs a complete component lifecycle; keyboard path; pass `blocked` kind for questions; unavailable in RPC mode |
| `pi-tui` components | `Container`, `VStack`, `HStack`, `Box`, `Text`, `Markdown`, `ScrollView`, `SelectList`, `SettingsList`, `MouseRegion` | Don't build a second renderer; don't mutate render arrays; themes via injected `theme`, not hardcoded ANSI |
| `pi.registerCommand` / `pi.registerShortcut` | `/dash`, `/dash review`, `/dash defect <code>`, `/dash habit`, `/dash render --ascii`; shortcut `ctrl+shift+d` opens overlay | Extension shortcuts must not collide with terminal/herdr keys; document layer (`herdr` → `pi`) |
| `pi.registerTool` | `dashboard_query`, `dashboard_record`, `dashboard_review`, `dashboard_render_text` callable by agents | Tools validate schema and append to ledger; they never compute thresholds silently |
| `tool_call` event | Block direct edits to ledger from bash; require typed dashboard tools; require human confirmation for threshold changes/destructive ops | Extensions run full permissions; guardrails are code, not vibes |
| Session JSONL (`type`, `usage`, `message`, `model_change`) | Agent cost/token/time evidence for the Agent/Logs screen; append-only provenance | Sessions are tree-structured JSONL; `pi.appendEntry` for extension state; don't parse stdout for protocol data |
| RPC / JSON / print modes | `pi --mode json` for collectors/batch jobs; `pi --mode rpc` JSONL for an external control client; `--print` for cron-like runs | RPC has strict JSONL framing, `extension_ui_request` dialogs, and `custom()` is unavailable; TUI-specific methods are no-ops in RPC |
| Skills | On-demand SOPs for collectors, weekly review, defect scoring, habit trade; progressive disclosure | Skill descriptions route; full body loads on demand; `/skill:name` forces |
| MCP | Optional read-only tools for calendar/bank/health if no local file is available | Network and credentials are risk; default local-only; MCP handoff state must be carried explicitly (see 2612.18401) |

**Pi extension screen contract.** `/dash` opens `ctx.ui.custom()` returning a component that renders at the supplied width, handles keys through `keybindings.matches()`, supports `esc` back, `tab` next panel, `enter` drill, `?` help, `q` close; caches render lines by width+snapshot version; redraws only when the snapshot version changes or `requestRender()` is called. The widget is a 1–2 line persistent strip. Nothing animates unless a value changed, and then it changes once with a marker (`▲`, `▼`, `•`).

**Pi event flow.** `session_start` starts the snapshot watcher; `session_shutdown` closes it. On ledger change, re-read snapshot (debounced), invalidate widget/footer caches, `tui.requestRender()`. In RPC mode the same data goes through `extension_ui_request` notifications and `setStatus`.

## 5. Multi-terminal topology

| Surface | Where | Purpose | Update path |
|---|---|---|---|
| Sidebar glance tokens | herdr Agent sidebar / Space rows via `pane.report_metadata` | Always-visible 5-number strip while working | Reporter script/agent patches tokens with TTL |
| Pi widget | Every pi pane above editor | Five numbers + sparkline for the active domain | Extension reads snapshot file / event |
| `/dash` overlay | Any pi pane, full screen or overlay | Overview, drill-down, defect review, habit board | `ctx.ui.custom()` component |
| Dashboard popup pane | herdr popup/split/zoomed via plugin or keybinding | Dedicated large view; can stay open beside agent | `dash tui` reading snapshot |
| Evidence/log pane | herdr pane in Dashboard workspace | Tail event log, agent runs, review notes | `pane.read`; `tail -f` or renderer follow mode |
| Code/dev tab | herdr tab in dashboard repo | Pi coding agent + shell + tests (`make check`) | Normal pi code editing; git commits |
| Verifier pane | Sibling herdr pane, cold context, `--no-focus` | Re-derive claims from raw ledger; never shares builder context | `herdr agent prompt ... --wait`, read output, log verdict |

**Topology rule.** One primary dashboard workspace; inside it no more than 3 panes visible at once (glance + agent + evidence). More panes go in other tabs. On narrow terminals (herdr mobile single-column threshold 64), show only the pi widget or `dash tui --compact` one-column.

**Layout recipe (herdr `layout.apply`-compatible shape, sketch):**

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

## 6. Data architecture — one home per fact

All data lives in one canonical repo (`~/Work/dashboard` suggested; this mdBook doc only specifies it). Plain text, JSONL, git. No database required at first; SQLite (WAL) only if queries outgrow a day's JSONL.

```text
dashboard/
  config.toml            # metric definitions, thresholds, defect codes, domains
  data/events.jsonl      # append-only raw records (observation/claim/action/defect/habit/review)
  data/snapshot.json     # derived, regenerated, hashed; the ONLY file renderers read
  schemas/*.json         # JSON Schema for event types and snapshot
  bin/dash               # CLI: record, query, derive, render, check, export-text
  tui/                   # dashboard TUI renderer (Rust or Python textual/rich-free; ANSI deterministic)
  plugin/dist/           # herdr plugin manifest + entrypoints
  pi-extension/          # pi TUI extension (widget, /dash, tools)
  tests/                 # schema, golden renders, mutation, seeded data
  Makefile               # make check / make snapshot / make render
```

**Event record contract.** Every append has `id` (ULID/UUID), `ts` (ISO 8601), `kind`, `domain`, `metric` or `defect_code`, `value`, `unit`, `source` (file/agent/human), `provenance` (path, line, hash), `confidence` (observed/derived/reported), `window`, `schema_version`. Append via `dash record`; one writer at a time (file lock + idempotency key); never rewrite history — correcting a record appends a `supersedes` event.

**Metric definition contract.** One `Metric` record per KPI/lead/defect: `id`, `domain`, `type` (kpi | lead | defect | efficiency), `definition`, `formula`, `window`, `thresholds` (`green`, `yellow`, `red`), `missing_policy`, `owner`, `reviewed_at`. Changing a threshold is a new versioned definition with human approval. No threshold lives in a presentation layer.

**Snapshot contract.** `snapshot.json` has `version`/hash, `generated_at`, `stale_after`, `last_event_ts`, per-domain cards (`current`, `trend[]`, `status`, `defects`, `missing[]`, `sources[]`), alert list, definitions hash. Renderers verify schema and display `stale` if `now - generated_at > stale_after` or if any source is stale. Derived numbers never skip provenance.

**Missing data.** `null` is never zero. Each cell carries `value | null`, `freshness`, `confidence`. Missingness rate is itself a visible panel. Backfill is a recorded event with `confidence: reported` and a witness.

**Validation gates (`make check`).**

1. JSON Schema validation for every event and snapshot.
2. Invariant checks: no duplicate id; monotonic timestamps; every defect cites a metric/cause; every metric has definition; snapshot hash matches events.
3. Recompute derived metrics from raw; fail on mismatch.
4. Golden renders at 40, 60, 80, 120 columns; `--ascii`; `NO_COLOR=1`; narrow mobile layout.
5. Mutation tests: remove one guardrail (schema check, stale check, color redundancy, alert cooldown) and require a visible test failure.
6. Cold reconstruction: rebuild snapshot from `events.jsonl` + `config.toml` only; compare byte-for-byte (except timestamps).

## 7. Screen specification — three levels

### Level 0 — glance strip (always visible, ≤5 numbers)

```text
SPIRIT 6/7 ●   BODY 4/6 ●   SHIP 1 ▲   DEFECTS 2 !   DOOM $9.8 ●
```

| Rule | Spec |
|---|---|
| Width | 1 line at 80 cols; collapses to 2 lines at 60; single letter codes at 40 |
| Encoding | Text label + number + glyph + color token; no color-only distinction |
| Trend | Optional 12-week sparkline `▁▂▃▄▅▆▇█` (or ASCII `. - = + * # @`) on overview cards, not the widget |
| Status glyphs | `●` on track / `◐` partial / `○` missing / `▲` high-severity alert / `!` action due / `·` quiet |
| Alert scope | Only `!`/`▲` for red thresholds; everything else stays quiet |
| Freshness | If snapshot older than threshold, append `stale 3h` and render dim |

### Level 1 — one-page overview (`/dash` or popup)

Fixed layout, one page, no scrolling by default:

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

Only eight domain cards (3×3 grid, one blank/summary slot) or five domain cards plus three action lines. Under 80 cols switch to a 2-column list; under 60 cols, one column with status lines only. The overview never shows raw tables, log tails, or full histories.

### Level 2 — domain drill and review views

| View | Contents | Controls |
|---|---|---|
| Domain drill | Definition, current + 12-week sparkline, lead measure, threshold, defects, active habit, sources/provenance, last review | `esc` back; `e` export text; `r` log review note; `d` defect detail |
| Defect board | Pareto by code, S/O/D/RPN, evidence link, action, kill condition, re-score | `n` new defect; `s` score; `a` assign action; `f` fix/re-score |
| Habit board | Old cue→routine→reward, new habit, anchor, minimum version, 30-day grid, recovery | `h` log rep; `m` miss; `t` trade |
| Review wizard | 7 prompts: numbers → defects → promises → habit → one dated change → cold check → close | `enter` next; `s` save; `q` abort |
| Agent ledger | Runs, models, tokens/cost, verdicts, stale claims, pending approvals | `enter` inspect run; `o` open evidence |
| Data quality | Sources, freshness, missing %, schema errors, last rebuild hash | read-only |

## 8. Visual encoding specification

| Element | Spec | Pass test |
|---|---|---|
| Grid | 8/16 columns; fixed card order (Spiritual, Health, Professional, Friendships, Ventures, Home, Money, Attention); no layout jitter | Golden render diff |
| Type scale | 1 terminal cell = 1 unit; headers uppercase + accent; values bold; labels dim; no italics if terminal lacks it | Theme snapshot |
| Color | Semantic tokens only: `accent`, `success`, `warning`, `error`, `muted`, `dim`; ≤4 semantic colors on a screen; paired with glyph/text; check contrast on dark and light | `NO_COLOR` and theme-switch tests |
| Numbers | Right-aligned, fixed decimals, units in header; deltas vs 4-week rolling baseline; direction arrow if lower-is-better | Unit test |
| Sparklines | 12-point window, fixed scale per metric, missing gap marker; ASCII fallback | Golden render |
| Progress | Text ratio `4/6`, not a bar wider than 12 cells; bar only as secondary | Width tests |
| Alerts | Severity glyph + code + one-line action; no flashing; no animation; stable sort (severity, due date, age) | Alert policy tests |
| Empty/missing | `○` or `n/a` + reason (`no source`, `stale 3h`, `not logged`); never blank | Missing-data test |
| Focus | One selected card with accent border/reverse video; cursor visible only when editing text | Keyboard-only walkthrough |

## 9. Alert policy — budgeted, graded, auditable

| Tier | Condition | Surface | Sound | Cooldown |
|---|---|---|---|---|
| 0 Quiet | Nothing red; stale/missing only on dashboard | Snapshot + freshness note | none | — |
| 1 Notice | Yellow threshold or new defect | Badge/status line only | none | none |
| 2 Action | Red lead measure or 1+ open defect action due | Dashboard action list + herdr toast at a quiet interval | optional request | 1 per defect per day; 1 toast/30 min |
| 3 High | Any S ≥ 7 or irreversible/harm event | herdr notification + persistent status + action list | request | 1 per day per code until acknowledged/re-scored |

Rules: no duplicate notifications without a state change; every notification is logged with acknowledgement; a weekly alert audit shows sent, acknowledged, false-positive; if alert count exceeds budget, thresholds or routing get fixed, not willpower. No badges/rewards, no infinite streaks; a missed day is a defect record and a restart, never shame.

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

If `agent prompt` times out or returns `blocked`, inspect `agent get`/`agent read` before resending. Never let the verifier share the builder's context. For batch collection use `pi --print` or `--mode json` with read-only tools; for an external controller speak JSONL RPC.

**Agent guardrails.** Typed tools only for ledger writes; direct file edits to `data/` blocked via `tool_call` hook unless human approves; thresholds and schema changes require a review event; every agent run records model, tokens, cost and verdict in `data/events.jsonl`; no network or credentials in dashboard data; extension/plugin code runs with full user permissions, so review manifests and pin git refs.

## 11. Code-dev and editing workflow

| Need | Surface | Rule |
|---|---|---|
| Edit renderer/extension/tests | herdr tab `dev`, pi coding agent + shell | Small repo; `make check` required before commit; one branch/worktree if concurrent |
| Schema/config edit | Pi agent + `dash check` | Human approves threshold or definition changes |
| Ad hoc inspection | `dash query`, `jq`, `herdr pane read` | Read-only; logs are evidence |
| Map/architecture work | This mdBook repo `src/1.Projects` | Spec lives here; code stays in its own repo |
| Version control | git, plain text, one writer | Commit locally; push only with approval |

## 12. Performance, reliability and testing

| Budget | Target | Test |
|---|---|---|
| Render | < 16 ms compositing / < 50 ms end-to-end on 80×24 | Golden benchmark |
| Snapshot rebuild | < 1 s for 100k events; otherwise incremental | Timed test |
| Event append | Append-only JSONL + fsync; lock; idempotency key | Crash/restart test |
| Staleness | Render `stale` after defined age; never show old as current | Clock-injection test |
| Terminal resize | 40/60/80/120 cols, 24/400-row terminals | Golden matrix |
| Theme/accessibility | `NO_COLOR`, ASCII, dark/light, screen-reader text export | Snapshot tests |
| Reliability | `make check`, mutation tests for guardrails, cold reconstruction 41 days later | CI-style local script |
| Privacy | No secrets; local-only; redacted source paths if shared | Secret scan |

## 13. Failure modes of the dashboard itself

| Failure mode | Symptom | Guardrail |
|---|---|---|
| Dashboard theater | Pretty page, no action | Every panel has an action; retire metric after 4 unused weeks |
| Cognitive overload | More numbers than decisions | ≤5 glance; ≤8 cards; progressive disclosure; one screen one job |
| Alert fatigue | Notifications ignored | Tiered budget, cooldowns, ack log, false-positive audit |
| Stale data shown green | Wrong confidence | Freshness + missing markers; snapshot stale flag |
| Multiple writers | Silent contradictions | Append-only log; one writer; idempotency; single-source metrics |
| LLM verdict drift | Agent opinion becomes "fact" | Agents read snapshot; evidence links; human thresholds |
| Color-only encoding | Unreadable on mono/no-color | Glyphs + text; NO_COLOR tests |
| Privacy leak | Credentials or private records in logs | Local-only, redact, no secrets in events |
| Metric becomes master | Man serves dashboard | Step 0; person wins; weekly honesty check |

## 14. Build roadmap — phases and done-when gates

| Phase | Deliverable | Done when |
|---|---|---|
| 0 Spec + schema | `schemas/`, `config.toml`, event/metric contracts | Schema validates examples; no metric without definition/source/threshold |
| 1 Ledger + CLI | `dash record`, `dash query`, `dash derive`, `dash check` | 7 days of real events appended; snapshot rebuild byte-stable |
| 2 Renderer | `dash tui` 40–120 cols, ASCII/NO_COLOR, 3 levels | Golden renders pass; <50 ms; no write path |
| 3 Pi UI | Widget, `/dash` overlay, footer status, `/dash defect|habit|review` | Works in TUI; RPC fallback emits status only |
| 4 herdr UI | Sidebar tokens, plugin pane/popup, layout, notification tiering | Tokens TTL correctly; popup opens/closes; alerts within budget |
| 5 Agents | Collector, builder, falsifier, scribe, cold verifier | Cold verifier finds 0 mismatches on first 2 reviews; blocks direct writes |
| 6 Habit + defect boards | Stacking table, 30-day grid, FMEA-lite re-score, weekly wizard | One habit traded, one S≥7 defect re-scored |
| 7 RSI tie-in | Export eval traces + skill/guardrail lessons to the [RSI roadmap](./TRIZ%20RSI%20Architecture%20Roadmap.md) | One week of data reused as a training/eval case |

## 15. Annotated bibliography — arXiv preprints

- **Lee, Kuo & Ma (2026-11-12), [arXiv:2611.16245](https://arxiv.org/abs/2611.16245)** — Envisions an agentic dashboard as a persistent visual-analytics workspace where an agent chooses methods, views and coordination inside a designer-defined decision space. Shifts the designer's job from engineering a fixed interface to defining which runtime decisions an agent may make. Proposes evaluation criteria and failure modes for agent-mediated dashboards. Direct basis for our bounded `/dash` decision space and for keeping the human at thresholds.
- **Rajhans (2026-01-30), [arXiv:2601.22653](https://arxiv.org/abs/2601.22653)** — Mixed-methods study of explanation styles in AI-driven security dashboards, comparing natural-language rationales, confidence visualizations, counterfactuals and hybrids with security practitioners. Explanation style significantly affected trust calibration, decision accuracy and cognitive load. Contributes design guidelines for surfacing explainability in high-stakes interfaces. Basis for showing provenance, confidence and "what would change this" instead of a bare status.
- **Chen et al. (2025-06-24), [arXiv:2506.19364](https://arxiv.org/abs/2506.19364)** — Quasi-experiment with 52 postgraduate students using a theory-driven learning-analytics dashboard in human-AI writing collaboration. The dashboard group gained more writing knowledge and self-regulated learning skills but also reported higher test anxiety and cognitive load, likely from heightened metacognitive awareness. Epistemic network analysis showed more reflective, evaluative dialogue with GenAI. The honest warning that adding a dashboard can add load even when it helps performance.
- **Sadallah (2025-05-17), [arXiv:2505.12064](https://arxiv.org/abs/2505.12064)** — Introduces the Adaptive Understanding Framework for learner-centered learning-analytics dashboards, integrating situational awareness, dynamic sensemaking strategies, adaptive mechanisms and metacognitive support. Argues dashboards often prioritize data presentation over the cognitive processes that turn data into action. Provides a conceptual structure for our three-level hierarchy and weekly sensemaking review.
- **Hubenschmid et al. (2026-02-23), [arXiv:2602.19809](https://arxiv.org/abs/2602.19809)** — Explores ambient analytics: embedding visualizations in the periphery so cognitive load is minimized rather than demanding focused engagement. Frames the progression from visual analytics to calm technology placed in attentional periphery. Supports the quiet glance strip and default “exceptions only” alert posture.
- **Heitor, Moreira & Gonçalves (2026-08-07), [arXiv:2608.07271](https://arxiv.org/abs/2608.07271)** — Controlled user studies on Sudoku and Connect 4 compare ambient, periodic and incidental visualization patterns in augmented reality for comprehension, performance and disruption. Incidental visualizations delivered information as effectively as ambient displays while minimizing disruption. Evidence that brief, context-relevant exposure can outperform always-on or well-timed interruptions.
- **Hu et al. (2024-08-09), [arXiv:2408.04799](https://arxiv.org/abs/2408.04799)** — User study on animated line charts for identifying highest mean and variance. Staging and tracing trajectory histories improved task performance and reduced cognitive load; participants preferred displays three times shorter with staging, and congruent motion-speed encoding improved accuracy. Rationale for no gratuitous animation and for staged, traceable change indicators.
- **Schilcher et al. (2025-11-11), [arXiv:2601.11524](https://arxiv.org/abs/2601.11524)** — “Clusters in Focus” is a detail-on-demand dashboard with three coordinated panels: a multi-perspective Data Panel, a Selection Panel showing 2D clustering, and a Cluster Similarity Panel with ranked list and reorderable similarity matrix. Supports both focused querying and broad exploration on patient data. Evidence for coordinated detail-on-demand views and stable navigation across levels.
- **Xiao et al. (2026-09-28), [arXiv:2609.36190](https://arxiv.org/abs/2609.36190)** — FigAct turns static scientific figures into question-conditioned visual presentations by acting on existing graphical elements: short narrations, grounding to visual evidence, and attention-guiding actions. Its hierarchical search cuts token use about 40x and improves clarity. Supports explicit attention direction in drill-down views instead of dumping charts.
- **Bakshi, Wang & Shahid (2026-11-04), [arXiv:2611.06272](https://arxiv.org/abs/2611.06272)** — Pilot experiment comparing LLM/vLM preference judgments of chart pairs with human annotators. Frontier models collapsed human subjectivity into near-deterministic verdicts and risked filtering out informative, compelling displays. Supports human-owned visual preferences and thresholds, with models proposing options rather than judging design.
- **Loza & Monadjemi (2026-11-03), [arXiv:2611.05671](https://arxiv.org/abs/2611.05671)** — Studies how vision-language agents perceive uncertainty in charts and make decisions from visual data across models and visualization types. GPT-4o was most accurate on pie and bar uncertainty, and decision alignment with rational theory was best for circle charts, icon arrays or text. Supports redundant, testable encodings rather than assuming one chart is universally readable.
- **Xia et al. (2026-08-19), [arXiv:2608.18721](https://arxiv.org/abs/2608.18721)** — Controlled study on model literacy in visual analytics: users' knowledge of the analysis model (PCA vs t-SNE) correlates with task accuracy, more strongly when model outputs are less readable from the visualization. Completion time did not show stable efficiency gains. Supports explaining the derivation behind a chart and keeping metric definitions visible.
- **Meulemans (2026-07-31), [arXiv:2607.29360](https://arxiv.org/abs/2607.29360)** — Argues information visualization entangles design choices with layout algorithms, leaving quality undefined and ad hoc. Complements Munzner's design model with a formal algorithmic perspective and separation of concerns for comparison and trustworthiness. Supports deterministic renderers, defined layout rules and measured output quality.
- **Dabiriaghdam et al. (2026-12-11), [arXiv:2612.17885](https://arxiv.org/abs/2612.17885)** — DashWorld benchmark of 188 real-world dashboards across six categories and 12 languages for predicting visual consequences of interactions. Vision-language and image-editing models find recognizing an interaction outcome much easier than predicting it. Justifies keeping interaction state deterministic and simple, and not letting an agent hallucinate what a filter or selection will do.
- **Zhang et al. (2026-11-20), [arXiv:2611.27355](https://arxiv.org/abs/2611.27355)** — VGD-Net decomposes natural-language visual grounding on dashboards into query-aware chart retrieval followed by fine-grained in-chart grounding; VGD-Bench evaluates chart retrieval, in-chart grounding and overall grounding. The two-stage design reaches mean IoU 57.06 and 66.82 success. Mirrors the two-stage human path—find the panel, then find the value—and justifies explicit panel IDs/labels for agent queries.
- **Park et al. (2026-12-11), [arXiv:2612.19310](https://arxiv.org/abs/2612.19310)** — Metric-centered knowledge graph with one typed Metric node per fact, one-hop guardrail context and deterministic derivation-cone arithmetic; governance fires before answers. Across 1,999 runs on three models it answered 82–90% within 0.5% tolerance vs 67–75% for prose, used 1–2 tool calls vs 11–15, and needed no human turn on 98–100%. One home per fact reduced semantic changes from a median of 16 and up to 96 edit sites to single-site edits and avoided up to 95 latent contradictions. The data model template for `snapshot.json`.
- **Helwig (2026-08-31), [arXiv:2609.05510](https://arxiv.org/abs/2609.05510)** — Operational report on persistent agent memory for months-long LLM-assisted development: local hybrid retrieval over SQLite, precision-gated context injection, anti-recurrence stores, conventions surviving compaction, and reliability engineering for memory (session-start health gate, heartbeat telemetry, alert-fatigue budgeting borrowed from SRE). 78,933 hook invocations and 85 recorded failures, none silent; three production incidents traced from instrument to structural fix. Direct evidence for health gates, telemetry and alert budgets in the dashboard and its collector agents.
- **Uetz et al. (2026-09-02), [arXiv:2609.02465](https://arxiv.org/abs/2609.02465)** — Systematic evaluation of risk-based alerting as continuous alert prioritization across eight datasets and five formalized risk hypotheses. Combinations achieved AUROC μ=0.92/σ=0.09 versus 0.72/0.21 for prioritization by severity alone. Demonstrates prioritized signals can substantially reduce alerts analysts must review. Supports ranking defects and alerts by risk factors rather than a single raw threshold.
- **Gomasta et al. (2026-08-31), [arXiv:2609.00440](https://arxiv.org/abs/2609.00440)** — ErgoAssist is a cognition-aware wearable that estimates task-induced cognitive load and times posture interventions. In a preliminary real-time deployment, cognition-aware alerting reduced alert frequency by 81% while improving perceived usability 43%, task performance 25% and posture correction 38%. Fewer but better-timed interventions beat suppression or constant nagging. Direct evidence for the alert cooldown and "do not interrupt deep focus unless S≥7" rule.
- **Aljumaily et al. (2026-09-22), [arXiv:2609.25921](https://arxiv.org/abs/2609.25921)** — Formalizes defense-in-depth, pattern recognition and human-AI triage as a capacity-constrained cascade with an explicit detection vs false-alarm (alert fatigue) trade-off. Monte Carlo/analytical simulation shows full human review of AI-flagged alerts is not optimal: moving toward 100% coverage cut false alarms ~20-fold but lowered system-level detection probability. Provides the math for setting an interior alert-review capacity ratio instead of all or nothing.
- **Senja et al. (2026-08-24), [arXiv:2608.23084](https://arxiv.org/abs/2608.23084)** — ARGUS connects an LLM to live Kubernetes observability via MCP servers and delivers structured diagnostic summaries in Slack. It named the correct root cause in 10/10 fault-injection scenarios with a 0.91 MCP success ratio, yet practitioners doubted the recommended fixes. The diagnostic/prescriptive asymmetry: reliable diagnosis, less trusted action. Keep diagnosis and action as separate fields with separate confidence/provenance.
- **Sun & Li (2026-12-11), [arXiv:2612.18401](https://arxiv.org/abs/2612.18401)** — Asks how much delegation state LLM agents must carry across CLI and MCP calls. Shows the minimum handoff state grows from 5 states with no steps after return to 41 with one step and 626 with four for a four-recipient quota policy; permanent retention of restrictions blocked schedules on 28 AgentDojo tasks while per-call limits preserved all 28. Supports explicit, minimal per-call state and capability limits in the dashboard's agent handoffs.
- **Zhang et al. (2026-10-31), [arXiv:2611.00544](https://arxiv.org/abs/2611.00544)** — Skill++ frames lifelong skill routing under progressive disclosure: routers see only name/description and load bodies on demand. As a library grows to 731 skills over ten sessions, original metadata selects required skills for 36.4% of queries while routing-aware rewritten descriptions reach 76.3% across three benchmarks and five routers. Evidence for the progressive-disclosure information architecture and for one-line descriptions that say what differs from neighbours.
- **Chalef et al. (2026-11-01), [arXiv:2611.01386](https://arxiv.org/abs/2611.01386)** — Zep Agent Skills compiles verified traces into versioned skills with separate Reflector and Curator roles, cites supporting events for every field, governs admission and distribution, and serves skills through lexical search with progressive disclosure. Skills compiled from teacher traces raised weaker executor pass rates by 4.5–18.8 points across benchmarks. Demonstrates the pattern of citing evidence for every field—the same rule for every dashboard number.
- **Srinivasan et al. (2026-11-15), [arXiv:2611.19843](https://arxiv.org/abs/2611.19843)** — Sangyadhi offers four analytical lenses for collective care contexts: contextual grounding, distributed responsibility, trust-mediated sharing and collaborative actionability, applied to a decade of self-tracking and clinical-AI literature. Surfaces omissions in authority, trust and AI escalation. Supports explicit ownership and escalation in the dashboard's alert and agent design.
- **Xie et al. (2026-10-30), [arXiv:2610.41226](https://arxiv.org/abs/2610.41226)** — Benchmarks six imputation methods across four missingness mechanisms (10–80% missing) on seven long-term self-tracking athlete datasets from 231 individuals. No method dominates: PAIN wins point accuracy while deep methods preserve temporal and multivariate structure under high missingness. Justifies marking missing data visibly and choosing an explicit imputation policy per metric rather than filling silently.
- **Weng et al. (2026-12-17), [arXiv:2612.27806](https://arxiv.org/abs/2612.27806)** — Loghub-3.0 links runtime telemetry to real defects across 40 vulnerabilities and 410 runs. Conventional telemetry omitted decision-plane events, 30 of 40 CVEs lacked a check to log, and 12 unmodified RCA methods showed zero lift. Logs only support troubleshooting when the needed evidence was designed into the schema. Direct justification for event fields for decision, source, provenance and witness.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore scores postmortem quality on 13 anchored dimensions under Facts, Analysis, Clarity and Transfer with a three-valued sufficiency gate; stable across three judge families (r ≥ 0.85) and 7/13 good agreement. A one-step quality composite rise at quarter q associated with 34% lower incident rate at quarter q+1 while field-completion proxies returned null. Supports grading the weekly review and defect notes for quality, not for being filled in.
- **Albagli et al. (2026-12-10), [arXiv:2612.17197](https://arxiv.org/abs/2612.17197)** — Heart QC evaluates candidate knowledge before active memory through precision validation, contradiction detection, entropy gating, interference analysis, governance scoring and spectral guard, with deterministic reasoning paths and explicit provenance. Reports hallucination dropping from 24% to 0% in the governance condition below 1 ms latency. Supports an admission gate for any agent-proposed dashboard claim before it joins `snapshot.json`.
- **Miao et al. (2026-12-17), [arXiv:2612.28290](https://arxiv.org/abs/2612.28290)** — Trains a 35B search agent to retain findings across long searches, judge when evidence supports an answer and fill gaps, using evidence graphs from hyperlinked sources for synthesis and verification-guided checks. Reaches 95.5% on fixed-corpus BrowseComp-Plus and 85.6% live. Supports evidence-graph-backed provenance and the collector→verifier evidence chains.
- **Xu et al. (2026-12-17), [arXiv:2612.29132](https://arxiv.org/abs/2612.29132)** — Recurva separates method-visible feedback (X) from sealed held-out evaluation (Y) with immutable snapshots, resource accounting and event logs; outer layers optimize the improvement mechanism and judge candidates by re-executing the inner loop. Harness² lifted CyberGym reproduction 28.47%→42.87% but gained nothing on Harvey LAB where online feedback was absent, and its threshold fell in measurement noise. The template for evaluating dashboard changes on sealed future weeks rather than on the weeks that inspired them.
- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — PinPatch learns from failure by outcome-supervised credit rather than verbalized self-diagnosis: hidden-state probes supervised only by episode outcomes block dooming actions and assign credit to responsible steps, and edits survive only when re-execution confirms them. Beats prompting baselines with far fewer LLM calls and even a model fine-tuned on 8.6k expert trajectories; LLM self-diagnosis ordering was no better than random. Supports outcome-verified habit and defect fixes over agent self-stories.
- **Liventsev et al. (2026-12-16), [arXiv:2612.26529](https://arxiv.org/abs/2612.26529)** — Critical review of 150 agent guardrail benchmarks across ten families and eight operational axes: rank agreement across suites is essentially zero (Kendall W=0.10, p=0.94) and 0/150 occupy the deployment-evidence corner. Traces failures to context blindness, horizon compression and measurement confounding and proposes a four-part reporting floor plus shared environments. Justifies testing the dashboard on a full week of real use, not on a benchmark snapshot.
- **Zeng (2026-12-15), [arXiv:2612.25607](https://arxiv.org/abs/2612.25607)** — Deployed geophysics agent where the LLM plans/calls/explains and every number comes from a tool, with immutable raw data, recorded provenance, schema-validated tool services and allowed “undetermined.” Verified by 583 unit/contract tests and 131 mutation tests each removing one guardrail, plus held-out validation against an independent model. The test harness standard for `make check` and the renderer/tool boundary.
- **Moghaddam & Worm (2026-12-15), [arXiv:2612.25272](https://arxiv.org/abs/2612.25272)** — Systematic review of 181 studies on human-LLM conversation in writing and reviewing code, contributing a dialogue anatomy, a taxonomy of 15 breakdowns in four macro-failures (intent, interpretation, common ground, control and trust), 13 mechanism classes and an evidence profile grading realism and turn regime. Few studies combine a mechanism with sycophancy, verification burden or fluent concealment of misunderstanding. Guides the `/dash` conversational review: explicit intent, verification burden and auditable turns.
- **Kovacevic (2026-06-16), [arXiv:2606.17767](https://arxiv.org/abs/2606.17767)** — Small within-subject simulated-self study comparing a conventional wearable health dashboard with an embodied dual-agent (Observer/Presenter) conversational reflection interface. The dashboard required significantly higher mental concentration (median 5.0 vs 2.0) while the agent produced more specific action plans (2.0 vs 1.25), though one participant warned offloading could erode signal-reading. Supports mixed mode: grounded visual dashboard plus a constrained conversational layer that ends in specific actions.
