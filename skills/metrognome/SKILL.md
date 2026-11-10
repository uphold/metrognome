---
name: metrognome
description: Autonomous, scientific React Native & Expo performance optimization via a propose -> measure -> keep/revert loop. Use this WHENEVER an RN/Expo app is slow, laggy, janky, stuttering, freezing, or memory-hungry — slow cold start / TTI, dropped frames while scrolling a FlatList/SectionList/FlashList, rising RAM or a suspected memory leak, a bloated JS bundle, or wasted/excessive re-renders — even if the user never says "metrognome" or the word "performance". Also use it to build an interactive 3D Perf Map of an RN repo, profile a specific screen or component, or surface the worst perf offenders. It measures every change N times on a real device/simulator and keeps a fix only if the gain beats the measurement noise, committing each win with git-as-memory. Scope is React Native / Expo (Metro + Hermes) only — for web, Next.js, or Core Web Vitals work, use a web performance skill instead.
---

# metrognome

metrognome routes RN perf work through Callstack's tools with a strict measurement discipline: propose one fix → measure N times → keep only if the gain beats the noise, else revert. Git is the memory; per-iteration commits enable auto-revert, and the final shape is configurable (per-iteration · one commit · leave staged). It's the RN twin of `webapp-perf-playbook`: delegate measurement, own the catalog + loop, never record an unmeasured fix.

## Scope & Delegation (don't reinvent measurement)

This skill owns the menu, loop, gate, Ledger, Memory, and Perf Map. **Measurement is delegated** to two tools (install/verify via Doctor):

| Need | Tool | How |
|---|---|---|
| Drive the app / simulate a user (open, scroll, press, open↔close cycles) | **agent-device** (CLI) | `agent-device open|scroll|press|snapshot|screenshot …` |
| Per-component re-render causes, slow renders, commit timeline | **agent-device** (`react-devtools`) | `agent-device react-devtools profile start | profile stop | profile report <Component> | inspect @c1` |
| Hermes JS CPU/heap, JS eval, startup timing | **agent-device** (`cdp`) | `agent-device cdp target select <id>` once, then `cdp runtime eval | memory … | profile cpu …` |
| OS-level CPU/memory, console logs, bundle reload | **agent-device** (`perf`, `logs`, `metro reload`) | `agent-device perf cpu profile | logs | metro reload` |
| **JS-heap leak sampling** (`memory-leaks`) — cross-platform incl. iOS Simulator | **`scripts/heap_sample.mjs`** | `node heap_sample.mjs --cycles N` → CSV → `stats.mjs --direction lower --unit bytes` |
| Which fix to try (the hypothesis) | **react-native-best-practices** (Callstack skill, in the `building-react-native-apps` plugin) | read the guide mapped to the preset — Doctor prints the `guides:` dir; slug `<slug>` = `<guides>/<slug>.md` |

CPU/memory exist at two layers (JS via `cdp`, OS via `perf`); pick the one the preset gates on. **Visual/controlling actions — screenshot, tap, type, swipe, long-press, button press — always route through agent-device.** `references/tools.md` has the routing, matrices, and gotchas — **read it before invoking any tool**; commands come from each tool's own `--help`.

**Platform note — one blind spot:** **Displayed-frame FPS** is unavailable on the iOS Simulator (Apple platform constraint — no frame-timing exposed). Every other signal (JS heap, re-renders, longtask jank, startup, CPU/memory) is fully measurable on Simulator. For FPS: use **Flashlight** on Android or **Instruments/XCTest** on a real iOS device.

## The menu

**Rule:** if AskUserQuestion is available, use it; otherwise print a numbered Markdown menu and wait.

Bare invocation → present the **top menu**:

1. **Autoresearch** — pick a preset, run the autonomous optimization loop.
2. **Perf Map 3D** — static repo scan → interactive 3D map → Top-3 fixes ready to paste into Autoresearch.
3. **Doctor** — verify/install tools, establish a live app session, scope git to its own changes, bootstrap `.metrognome/`.
4. **Configurations** — view/edit `.metrognome/config.json` (commit mode, live report, N, k, budget).
5. **Senior Engineer Audit** — holistic senior-level scan that goes for the root (wrappers, navigators, shared base components), finds the architectural debt mechanical tools miss, then lets you pick findings for metrognome to fix and prove through the gate — grounded in Callstack guides.

Choosing **Autoresearch** → present the five presets:
`first-load` · `listing` · `memory-leaks` · `bundle-size` · `re-renders`.

**Run options** (asked once, pre-filled from `.metrognome/config.json`; one keystroke to accept defaults):

- **Commit mode** — `Commit each kept fix` (default: `per-iteration`) / `One commit at the end` / `Don't commit (leave staged for review)`.
- **Live report** — `Off` (default) / `On — write a live HTML dashboard to .metrognome/report.html`.

(N, k, and budget are only edited via **Configurations**.)

**Skip the menu when intent is explicit.** Accept direct args and natural language:
- `metrognome listing --target FeedScreen` → run that preset on that target.
- "fix jank on the feed list" → map to `listing`, infer the target, confirm, run.
- "the app takes forever to open" → `first-load`. "it leaks memory on the chat screen" → `memory-leaks`.
When inferring a preset/target from prose, state your interpretation in one line and proceed.

Preset details (metric, drive, measure, guide, candidate fixes) are in **`references/presets.md`**. Read the matching entry before running.

## The optimization loop

Run this for an Autoresearch preset. A port of the web playbook's Measure→Diagnose→Apply→Re-measure→Keep/Revert, hardened with N-run variance control and git gating.

1. **Preflight.** Run `doctor.mjs` (or inline checks). Then:
   - **Bootstrap:** ensure `.metrognome/` exists (auto-create; never prompt).
   - **Scoped-tracking init:** `preExistingDirty` = paths from `git status --porcelain` before any change. Never staged or reverted by metrognome.
   - **Consolidated run-start prompt** (see below) — one AskUserQuestion with three groups: setup items, commit mode, live report. Wait for response, then proceed.
   - **Session bring-up (always, silently, before baseline):** verify git state via `parseGitState` (see *Git must be usable* — if not `usable`, print remediation and wait). Then: start Metro if needed; boot/attach simulator or device; **establish a live app session** (sub-protocol below); for presets that use `agent-device cdp` (`first-load`, `listing`'s longtask path), select the live Hermes target (`agent-device cdp target list --url http://127.0.0.1:<port>` → `cdp target select <id>`; on New Arch the `Bridgeless` JS page, not `UI`). For `re-renders` / `listing`, probe `agent-device react-devtools tree --depth 1` once: an error (e.g. `tree-unavailable` from an open DevTools window) blocks the preset now, not mid-baseline. `memory-leaks` measures with `heap_sample.mjs` — run `agent-device cdp target clear` then `agent-device cdp stop` before it (RN < 0.85 has one debugger slot). Healthy session → **read the screen map (`screenMap` in `config.json`, default `.metrognome/screen-map.md`), run its `Auth` steps (resolving secrets from `secrets.local.json`), then navigate to the preset's target screen via the matching Route** — before Baseline. On a missing/stale route, escalate per `references/navigation.md`. Escalate only when blocked (see *When to ask*). **`bundle-size` is build-time — skip Metro/session bring-up and navigation.**
   - **Optional setup** (only when Doctor detected blockers): install missing or outdated CLIs/plugins (the Blockers group in the run-start prompt) — live-session bring-up is NOT conditional on the user's choice here.
   - **Setup commit** (if `commitMode != no-commit`): `git add <setup paths only — never preExistingDirty>` and commit as `chore(metrognome): setup workspace`. Record `baselineSha = git rev-parse HEAD` (after setup, so loop reverts never touch infra).
   - **Load memory and config:** read `.metrognome/perf-memory.md` for known hotspots; if `.metrognome/playbook.md` exists, read it for measured fix priors (proven wins + dead ends); load `.metrognome/config.json` (`commitMode`, `liveReport`, `runs`, `k`, `budget`, `screenMap`).
2. **Baseline.** Run the preset's measurement **N times** (default N=5; discard one warmup). Compute **mean ± stddev** with `scripts/stats.mjs`. Open a Ledger entry (`assets/ledger.template.md` → `.metrognome/ledger/<timestamp>-<preset>.md`).
3. **Diagnose.** Read the preset's `react-native-best-practices` guide (`<guides>/<slug>.md`, path from Doctor). Identify the **single dominant bottleneck** — **never stack fixes**.
4. **Propose + apply.** One atomic candidate fix from the preset's catalog.
5. **Re-measure.** Identical N-run protocol.
6. **Gate.** Decide with `scripts/stats.mjs` (see `references/measurement.md`):
   `keep ⇔ improvement > max(min_effect, k · pooled_stddev)` (k≈2; lower-is-better for startup/jank/RAM/bytes/render time; higher-is-better for FPS).

   Before applying: snapshot each file to be changed → add to `touched`; for files in both `touched` and `preExistingDirty`, capture the *user's* current version.

   - **KEEP** (and `commitMode != no-commit`):
     - No overlap (`touched ∩ preExistingDirty == ∅`): `git add <touched paths>` then `git commit` with a message stating the measured delta (e.g. `perf(listing): getItemLayout on FeedScreen — longtask totalMs 180→40 ms (-78%, n=5)`). **Never `git add -A`.**
     - Overlap (`touched ∩ preExistingDirty != ∅`): `git stash push -- <overlap file>`, `git add <overlap file>` + commit, then `git stash pop`. Scoped to the single conflicting file.
     This per-iteration commit is the revert isolation mechanism.
   - **REVERT** → restore each `touched` file from its pre-fix snapshot. `preExistingDirty` state is intact.
   Record KEPT/REVERTED in the Ledger with **both distributions**. If `liveReport` is on, write `.metrognome/run-state.json` (see schema below) and call `node build_run_report.mjs run-state.json --out .metrognome/report.html`.
7. **Loop.** Next hypothesis until budget is exhausted or no fix clears the gate.
8. **End-of-run commit transform.** Apply the chosen `commitMode`:
   - `per-iteration` (default) — leave per-iteration commits as-is.
   - `one-commit` — `git reset --soft <baseline-sha>` then `git commit -m "perf(<preset>): <net-summary> (<n> iterations)"`.
   - `no-commit` — `git reset --soft <baseline-sha>`. Kept changes are **staged but uncommitted** for the user to review and commit.
9. **Session teardown (always, silently, even on early exit/escalation — and in every mode that ran Session bring-up: Autoresearch, Doctor's live probe, Audit).** `agent-device cdp target clear` then `agent-device cdp stop` — the cdp helper daemon otherwise stays attached to the Hermes target (holding the single debugger slot on RN < 0.85) past the run. `agent-device react-devtools` has nothing to stop. **Do not run `agent-device close`** — it quits the app under test; the agent-device session, runner, and daemon self-idle after 5 minutes.
10. **Report.** Summarize the Ledger and commits. Distill each kept/reverted result into **one line** in `.metrognome/perf-memory.md`.

**Discipline rules:**
- *One variable at a time.* Stacked fixes make the gate meaningless.
- *Never record an unmeasured fix.* A change with no before/after distribution is folklore.
- *Scoped tracking — metrognome commits/reverts only its own files.* `git add <touched paths>` (never `git add -A`); REVERT restores from pre-fix snapshots; `preExistingDirty` paths are never staged or reverted. `commitMode` shapes the *final* history — per-iteration commits are preserved until end of run.
- *Git must be usable before any mutation.* `parseGitState` must return `state: 'usable'` before `baselineSha = git rev-parse HEAD` (step 1), before any `git commit` (step 6), and before any `git reset --soft` (step 8). In `no-repo`, `no-commits`, or `detached` states, print the matching Doctor remediation and wait — never run git mutations.

## Locating scripts

Resolve the metrognome runner once at session start (works in every harness):

```bash
if [ -n "$CLAUDE_PLUGIN_ROOT" ]; then
  MG="node $CLAUDE_PLUGIN_ROOT/bin/metrognome.mjs"   # bundled Claude Code plugin (offline, zero latency)
else
  MG="npx -y metrognome@latest"                       # Codex · Cursor · Gemini · Copilot
fi
# Subcommands: scan · map · report · playbook · stats · doctor · heap
#   e.g.  $MG scan <repo> --out graph.json   |   $MG map graph.json --out perf-map.html --open
```

**Claude Code users:** `$CLAUDE_PLUGIN_ROOT` is always set inside a plugin session — `$MG` resolves to the bundled copy and runs offline with no network round-trip. Behavior is identical to before.

**Dependencies:** `perf_scan.mjs` requires `@babel/parser` and `@babel/traverse`. Inside a Claude Code session the SessionStart hook installs them automatically. For by-hand / CI use inside the plugin dir, run `npm install` in `${CLAUDE_PLUGIN_ROOT}` first. When using `npx`, deps are fetched automatically with the package.

## Perf Map 3D (the diagnose→fix bridge)

A static scan — no device needed. Steps:

```bash
# 1. scan the target RN repo -> graph.json (Babel AST + perf-debt scoring)
$MG scan <repo-or-src-path> --out graph.json

# 2. merge into a single standalone HTML (vendored 3d-force-graph + data inlined)
$MG map graph.json --out perf-map.html --open
```

Then: open `perf-map.html` (`--open` does it; otherwise `open perf-map.html`). Node **size = perf debt**, **color = severity** (red CRITICAL / orange HIGH / yellow MEDIUM / grey below-gate). Renders nodes with **debt ≥ 2** by default (live-adjustable via `min debt` control). A **search box** in the same panel jumps to any module by name; clicking a node shows the flaw, `file:line`, and the matching Callstack guide. **Present `top3` (from graph.json or printed) as ready-to-paste Autoresearch commands** — that closes the diagnose→fix loop.

The scoring, the ten detectors, and the **signal-vs-noise gating** (why most nodes stay grey) are in **`references/perf-map.md`**. Tuning constants live in `scripts/perf_scan.mjs`'s `CONFIG` block. If a scan lights up too much, raise the gate there.

## Senior Engineer Audit (menu item 5)

A holistic, standalone scan — **no live device or session needed for the scan itself**. The audit reasons like a staff RN performance engineer to find the architectural debt that mechanical detectors miss. Fix handoff reuses the existing measure→gate loop.

**Core invariants:**
- **Hypotheses, never verdicts.** Every finding carries `file:line`, blast radius, expected cost, Callstack guide, and the gate command. Nothing enters `perf-memory.md` as proven until the gate runs.
- **Root-cause, not surface area.** Rank by blast radius (fan-in × architectural role). One root fix beats fifty leaf fixes.
- **It fixes — it doesn't just file.** The audit ends in an AskUserQuestion menu; the user picks which findings metrognome should fix and prove through the gate.

**Protocol:** read `references/senior-audit.md` before running (7-step: ground → substrate → reason → gate → emit → choose → fix & prove).

Full protocol + blast-radius formula + report schema: **`references/senior-audit.md`**.
Reasoning corpus (10 anti-pattern entries): **`references/architectural-perf-catalog.md`**.

## Doctor (auto-setup — zero homework)

Doctor detects what needs fixing; the agent **performs all setup automatically** and presents **one consolidated prompt** (see below).

**What Doctor detects:**
- **Tools present?** `agent-device` is `npx`-invocable; install globally with `npm i -g agent-device` for speed. Doctor **auto-installs** a missing `agent-device` (`npm i -g`) and Callstack's `building-react-native-apps` plugin (ships the `react-native-best-practices` skill; `claude plugin install … --scope user`), then prints the guides dir. A just-installed plugin's skill loads next session — read guides from the printed path meanwhile. If an auto-install fails, run the printed command for the user.
- **Live app session** — probes Metro (`localhost:${port}/json/list`) for a live Hermes target; see sub-protocol below.
- **agent-device** — installs or upgrades it to the minimum every live preset needs (`references/presets.md`).
- **Preset availability** — engine detected per platform (Android / iOS); each preset is printed available or unavailable with a one-line reason, split by platform when they differ. Run only available presets, on a platform where they're available.
- **New Arch** — detected from `app.json`/`app.config.*` `newArchEnabled` or RN ≥ 0.76 (ships New Arch by default); informational (picks the `Bridgeless` page at `cdp target select`).
- **Pre-existing dirty files** — listed informational; left untouched.
- **Bootstrap `.metrognome/`** on first run: create `perf-memory.md`, `screen-map.md`, `config.json` (defaults), `ledger/`, `archive/`, `secrets.local.json` (`{}`), `.gitignore` (excludes `report.html`/`run-state.json`/`secrets.local.json`). Memory + screen-map + config + ledger are committed with the app; `secrets.local.json` never is.

**Establish a live app session (run after git-state check, before baseline):**

1. **Probe** — `localhost:${port}/json/list`.
   - Metro reachable AND ≥1 live Hermes target → session OK, proceed. **Never relaunch a healthy session.**
2. **Metro down** → run `doctor.mjs --launch-metro` (opens a terminal with the start command, best-effort on macOS); poll `/json/list` until Metro answers. If unavailable or fails, print the start command and ask the user to run it.
3. **Metro up but app dead** (0 live Hermes targets) → recover programmatically:
   - Resolve bundle id: `/json/list` `appId` → `screen-map.md` `bundleId` → `agent-device apps` (e.g. `com.metrognome.pulse`).
   - `agent-device open <bundleId> --relaunch` (terminates + relaunches on the booted simulator/device).
   - Re-probe `/json/list` until a live Hermes target appears (≤30s).
   - **Note:** `agent-device metro reload` only refreshes a live JS bundle — it does NOT revive a dead session (3× no-op confirmed). Only `--relaunch` or a manual app open revives it.
4. **Auto-recovery unavailable or still dead** (agent-device absent, no booted simulator, headless device) → print **numbered, copy-pasteable** manual steps and wait:
   > 1. Make sure your simulator/device is booted and your app is installed.
   > 2. **Open/foreground the app now** — it must be running in the foreground for a live JS debug session.
   > 3. (Android) Make Metro reachable from the device: `adb reverse tcp:8081 tcp:8081`.
   >
   > Then re-check (`localhost:${port}/json/list` shows the app).
5. **Attach agent-device (always, once the session is OK — even when it was healthy from the start):** bundle id = `appId` of the live target in `localhost:${port}/json/list` (fallback: `screen-map.md` `bundleId`, then `agent-device apps`). Run `agent-device open <bundleId> --platform <ios|android>` — **no `--relaunch`** (idempotent foreground; keeps the current screen) and **never `--foreground`** (agent-device's own runner makes it ambiguous). If the output flags a React Native overlay, `agent-device react-native dismiss-overlay`. Interaction rules: `references/navigation.md` → *Interaction rules*.

**Once the session is healthy:** authenticate and navigate to the target screen via the screen map (`screenMap` in `config.json`, default `.metrognome/screen-map.md`) before Baseline — see **Navigation Memory** below and `references/navigation.md`.

**Environment bring-up (agent does silently):**
- Metro not running → `doctor.mjs --launch-metro` or start backgrounded (`npx expo start` / `npm start`).
- No simulator/device → boot an available one and `agent-device open` the app.

**Agent only asks when it cannot proceed:**
- No simulator/device exists and creating one requires interactive setup (no Xcode/Android SDK, no AVD).
- App isn't built/installed and the build requires input the agent lacks (signing credentials, interactive native build prompt).
- A user-owned RN DevTools/Fusebox browser holds the single CDP slot **and** the preset needs the debugger channel (every preset except `bundle-size`; react-devtools reports `tree-unavailable`). The agent cannot close a browser tab.

**CDP — do NOT open the JS Debugger:** The Hermes target appears on `localhost:8081/json/list` automatically — no action needed. Opening RN DevTools / Fusebox (Cmd+D → "Open JS Debugger") holds the **single CDP slot** (RN < 0.85) and blocks `agent-device cdp` / `react-devtools`. Never instruct the user to open the debugger. Never run `heap_sample.mjs` concurrently with `agent-device cdp` / `react-devtools`. See `references/tools.md`.

**On JSC:** every live preset is unavailable on that platform — measure on a Hermes platform, or route to `bundle-size`.

**On multiple devices:** pick one on a platform where the preset is available (Doctor's preset list) and pass `--platform` plus `--udid`/`--serial` on every agent-device call (`references/tools.md`). When the target bundle id is resolvable, confirm the app in foreground matches before starting baseline (wrong app = wrong baseline).

**On not-an-RN-project:** if the repo doesn't look like an RN/Expo app, confirm the target directory before proceeding.

## Consolidated run-start prompt

Present **one** AskUserQuestion (or compact numbered menu), with up to three groups. Pre-fill from `.metrognome/config.json`:

| Group | Question | Options |
|---|---|---|
| **Blockers** *(only when optional setup items were detected — missing CLIs or plugins)* | "Fix the optional setup items?" | Yes, fix & proceed (default) · Skip — I'll handle them · Show me what will change |
| **Commit mode** | "Commit shape?" | Commit each kept fix — `per-iteration` (default) · One commit at the end · Don't commit — leave staged |
| **Live report** | "Live HTML dashboard?" | Off (default) · On — write `.metrognome/report.html` |

After the response: apply any optional fixes chosen. Live-session bring-up runs regardless of this response — proceed to Baseline. Never spread these questions across multiple prompts.

## Performance Memory

metrognome builds a terse per-repo log of every perf gap it encounters — even outside an explicit run — and routes future work from those priors.

- **Read** `.metrognome/perf-memory.md` at the start of any run and any perf-related work in a `.metrognome/`-tracked repo: known hotspots, what was tried, what worked/reverted. Priors layered over the Callstack guides → faster, sharper routing.
- **Append** one terse line whenever a gap is discovered (Perf Map, autoresearch, or ad-hoc work) or a fix is validated/reverted.
- **Compact** when it grows: merge duplicates, move resolved entries to `.metrognome/archive/`.

Format and rules are in **`references/memory.md`**. The `UserPromptSubmit` hook reminds you; this skill does the work.

## Navigation Memory

metrognome also keeps a per-repo **navigation brain** — how to launch, authenticate, and reach each
screen — so it can get itself to the target screen instead of assuming it's already there.

- **Read** the screen map (`screenMap` in `config.json`, default `.metrognome/screen-map.md`) at session bring-up (after the live app session is healthy,
  before Baseline): run `Auth`, resolving `$NAME` secrets from `.metrognome/secrets.local.json`
  (gitignored), then navigate to the preset's target via the matching Route.
- **On a dead-end** (missing or stale Route): try autonomously first (snapshot, likely control, tap,
  confirm); if still stuck, ask the user for a text hint or a walkthrough, confirm via snapshot, and
  record the verified Route.
- **Write as you go**: every screen metrognome drives gets a `## Screens` block (how to recognise it,
  elements touched + selector/verb that worked, observed result, nuances that needed a retry), and
  every newly reached screen gets a Route — recorded right after the snapshot confirms the landing,
  so a fresh session knows its full way around the app.
- **OTP** is just another referenced secret (`$MG_OTP`) — no TOTP generation; unset + a real dynamic
  code needed → pause and ask.

Format and rules are in **`references/navigation.md`**.

## Configurations (menu item 4)

Display `.metrognome/config.json`, let the user edit, then write back. If absent, bootstrap with defaults.

Config keys:

| Key | Default | Options |
|---|---|---|
| `commitMode` | `per-iteration` | `per-iteration` · `one-commit` · `no-commit` |
| `liveReport` | `false` | `true` · `false` |
| `openReport` | `true` | `true` · `false` (only relevant when `liveReport` is `true`) |
| `runs` | `5` | integer ≥ 2 |
| `warmupDiscard` | `1` | integer ≥ 0 |
| `k` | `2` | float ≥ 1 |
| `budget` | `6` | integer ≥ 0 (0 = run until no fix clears the gate) |

## run-state.json schema

```json
{
  "preset": "listing", "target": "FeedScreen", "status": "running",
  "startedAt": "2026-06-02T18:00:00Z", "unit": "ms", "direction": "lower",
  "baseline": { "mean": 1190, "std": 12, "runs": 4 },
  "iterations": [
    { "n": 1, "hypothesis": "getItemLayout", "guide": "js-lists-flatlist-flashlist",
      "change": "Added getItemLayout to FeedScreen FlatList",
      "candidate": { "mean": 985, "std": 9, "runs": 4 },
      "decision": "KEEP", "delta": "-205ms (-17%)", "noiseBand": 24, "commit": "abc1234" }
  ],
  "netDelta": "-205ms (-17%)", "commits": ["abc1234"]
}
```

Rebuild after each iteration: `$MG report .metrognome/run-state.json --out .metrognome/report.html`.
If `openReport` is `true`, open `report.html` once at run start (auto-refreshes every 3 seconds).

## Ledger vs Memory

- **Experiment Ledger** — per-run, verbose, reproducible. `.metrognome/ledger/<timestamp>-<preset>.md`. Template: `assets/ledger.template.md`.
- **Performance Memory** — cumulative, terse, long-term. `.metrognome/perf-memory.md`. Each run distills into one line.

## Reference index

- `references/presets.md` — the 5 presets: trigger, drive, measure, guide, candidate fixes.
- `references/tools.md` — agent-device / react-native-best-practices cheatsheets + routing. **Read before invoking a tool.**
- `references/measurement.md` — N-run protocol, gate math, why single samples lie.
- `references/perf-map.md` — detectors, scoring, signal-vs-noise gating, Top-3 format.
- `references/memory.md` — Memory entry format, read/append/compaction policy.
- `references/navigation.md` — Screen Map format (App/Auth/Routes), secret resolution, OTP policy, dead-end escalation & learning.
- `references/senior-audit.md` — **Senior Engineer Audit** mode protocol: blast-radius ranking, reasoning steps, report schema, fix & prove loop. Read before running mode 5.
- `references/architectural-perf-catalog.md` — 10-entry corpus + diagnostic thresholds; reasoning substrate for mode 5.
- `.metrognome/config.json` — per-repo settings. Edited via **Configurations** menu.
- `assets/report.template.html` + `scripts/build_run_report.mjs` — live progress dashboard (when `liveReport` is on).
- `.metrognome/run-state.json` — written after each iteration (gitignored); drives the live report.
- `scripts/build_playbook.mjs` — reads ledger files, emits `.metrognome/playbook.md` + `playbook.json`.
- `.metrognome/playbook.md` — proven wins and dead ends distilled from past runs; read at loop start.
