# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

metrognome is a **Claude Code plugin** for React Native performance optimization. This repo IS the plugin itself — not an RN app that uses it. The plugin, once installed, adds a `/metrognome` command to any RN project and orchestrates metro-mcp and Callstack's tooling (agent-device, agent-react-devtools, react-native-best-practices) into a scientific propose→measure→keep/revert loop.

## Commands

```bash
# Static perf scan of a RN repo → graph.json
npm run scan -- <path-to-rn-app> [--out graph.json]

# Build standalone perf-map HTML from graph.json
npm run map -- graph.json [--out perf-map.html] [--open]

# Build live run-report HTML from run-state.json (pitch demo: use the sample)
npm run report -- skills/metrognome/assets/run-state.sample.json --out /tmp/report.html --open

# Verify the gate math (self-test with known inputs)
npm run stats:test

# Distil .metrognome/ledger/*.md into playbook.md + playbook.json
npm run playbook -- <ledger-dir>

# Doctor parser self-test
npm run doctor:test

# Offline smoke chain: perf_scan → build_perf_map → build_run_report
npm run smoke

# All self-tests (stats + doctor + playbook)
npm test
```

Direct node invocations (useful when iterating on a specific script):

```bash
node skills/metrognome/scripts/perf_scan.mjs <repo-or-src-path> --out graph.json
node skills/metrognome/scripts/build_perf_map.mjs graph.json --out perf-map.html --open
node skills/metrognome/scripts/build_run_report.mjs <run-state.json> --out report.html --open
node skills/metrognome/scripts/stats.mjs --baseline "1200,1180" --candidate "980,990" --min-effect 30 --k 2 --direction lower --unit ms
node skills/metrognome/scripts/stats.mjs --self-test
node skills/metrognome/scripts/doctor.mjs
```

Node ≥ 22 required (ESM throughout).

## Repo layout & architecture

```
.claude-plugin/      plugin.json + marketplace.json → self-installable via /plugin
.mcp.json            bundles metro-mcp (pinned dep, run via node; npx fallback) as an MCP server
commands/            /metrognome slash-command entrypoint (metrognome.md)
hooks/               SessionStart (npm install + daily CLI auto-update) + UserPromptSubmit (perf-memory nudge)
skills/metrognome/
  SKILL.md           the orchestrator — menu (5 items), run-options, loop, gate, config, ledger, memory
  references/        readonly reference docs read by SKILL.md at runtime:
    presets.md       the 5 presets (first-load · listing · memory-leaks · bundle-size · re-renders)
    tools.md         ⚑ tool routing, matrices, gotchas (commands come from each tool's own --help)
    measurement.md   N-run protocol + gate math explained
    perf-map.md      Perf Map detectors, scoring, signal-vs-noise design
    memory.md        Performance Memory format + read/write/compaction rules
  scripts/           standalone Node CLIs:
    perf_scan.mjs    Babel AST walker + 10 anti-pattern detectors → graph.json
    build_perf_map.mjs  merges graph.json + vendored 3d-force-graph → standalone HTML
    build_run_report.mjs  merges run-state.json + report template → live HTML dashboard
    stats.mjs        gate math (mean, stddev, pooledStd, KEEP/REVERT decision)
    doctor.mjs       preflight checker + .metrognome/ bootstrapper (incl. config.json)
    heap_sample.mjs  JS-heap leak sampling across open↔close cycles (needs a live app)
    build_playbook.mjs  distils ledger runs → playbook.md + playbook.json (proven wins / dead ends)
  assets/            vendored 3d-force-graph (offline, MIT), HTML templates, ledger template,
                     run-state.sample.json (pitch demo — use with npm run report)
templates/ci/        CI Autopilot workflow templates (device-free + device) for target repos
.github/workflows/   ci.yml (offline chain + plugin validate) · pages.yml (live demo build+deploy)
docs/                banner.svg/png, logo*.png/svg, perf-map.png, diagrams/ (loop · orchestration · gate · signal-vs-noise)
docs/pages/          index.html — landing page for the GitHub Pages live demo
examples/            sample-rn-app with seeded anti-patterns (fixture only — see below)
```

## Critical architectural rules

**metrognome is a public repo — everything committed must stay abstract.** Never commit details from any target app or other repo: app/repo names, bundle ids, screen names, UI labels or testIDs, OTP/PIN or other secret values, account data, error codes, emails, or screenshots. Examples in docs, tests, and fixtures must be generic (or come from `examples/sample-rn-app`). Per-app knowledge belongs only in that app's own `.metrognome/` (screen-map, perf-memory). The same applies to commit messages, PR titles/descriptions, CHANGELOG, and review comments. Before every commit/push, scan the diff and PR text for target-app specifics; when in doubt, genericize.

**No change may introduce XSS or any other security vulnerability.** Treat everything from a target repo or device as untrusted: source paths, component/file names, findings, run-state, ledger text, CLI/MCP output. In the HTML generators (`build_perf_map.mjs`, `build_run_report.mjs`, templates, `docs/pages/`), never inject that data via `innerHTML`/string-built markup — use `textContent`/DOM APIs, and escape `</script>` (`<` → `<`) when inlining JSON into a `<script>` tag. In scripts and hooks, never build shell commands by string interpolation of untrusted input (use `execFile`/arg arrays, quote shell vars), never `eval` it, keep path writes inside the intended directory, and never log or persist `secrets.local.json` values. Review every diff for these before committing.

**Signal-vs-noise is the core design invariant of the Perf Map.** RN static heuristics fire constantly in healthy code. Four mechanisms in `perf_scan.mjs` prevent noise dominating:
1. Severity weights (CRITICAL 10 · HIGH 5 · MEDIUM 1.5 · LOW 0.4)
2. Diminishing returns past `diminishAfter` (3) hits of the same detector per file
3. Log-scale centrality amplification — structural debt only, not LOW findings
4. Combined gate: hotspot iff `debt ≥ hotspotDebt (6)` **or** any HIGH/CRITICAL finding

All tuning knobs are in `perf_scan.mjs`'s `CONFIG` block. **Never tune against `examples/sample-rn-app`** — the fixture is circular (it contains exactly what the detectors hunt). Tune against a real OSS RN app. Scoring and calibration details are in `skills/metrognome/references/perf-map.md`.

**`references/tools.md` holds routing, matrices, and gotchas — not command surfaces.** Commands come from each tool's own version-matched help (`agent-device help workflow`, `agent-react-devtools --help`); `hooks/update-clis.sh` keeps both CLIs on `@latest` (daily, detached, SessionStart). Only add a command to tools.md when it carries a metrognome-specific hazard or teardown rule.

**`stats.mjs` is the gate arbiter.** Every KEEP/REVERT decision flows through it. The formula: `improvement > max(minEffect, k·pooledStdDev)`. Changes that don't clear both the absolute floor and the statistical noise band are reverted. The self-test (`--self-test`) covers edge cases including single-sample degradation.

**Import alias resolution matters.** `perf_scan.mjs` reads `tsconfig.json`/`jsconfig.json` `compilerOptions.paths` to resolve path aliases (`@/`, `#/`). Without this, fan-in (centrality) is meaningless — on bluesky, alias resolution took the graph from 814 edges to 8862. If `aliases (none found)` prints and the graph looks sparse, check for a babel `module-resolver` alias not mirrored in tsconfig.

## Plugin runtime context

When installed as a plugin, the plugin root is `${CLAUDE_PLUGIN_ROOT}`. Scripts are resolved as:

```bash
node "${CLAUDE_PLUGIN_ROOT}/skills/metrognome/scripts/perf_scan.mjs" …
```

If `$CLAUDE_PLUGIN_ROOT` is unset, the skill uses this fallback to locate itself:

```bash
MG="$(dirname "$(dirname "$(find "$HOME/.claude/plugins" -path '*metrognome*/scripts/perf_scan.mjs' | head -1)")")"
```

## What the plugin does in a target RN repo

When Doctor runs in a user's RN project it bootstraps:
- `.metrognome/perf-memory.md` — per-repo performance brain (one line per gap, committed with the app)
- `.metrognome/screen-map.md` (or `screenMap` in `config.json`) — per-repo navigation brain: launch, auth, and routes to each screen (committed with the app; secrets referenced by `$NAME`, never inlined)
- `.metrognome/secrets.local.json` — `$NAME` → value map for screen-map auth steps (gitignored, bootstrapped as `{}`)
- `.metrognome/config.json` — run settings (commitMode, liveReport, openReport, runs, warmupDiscard, k, budget, optional screenMap path); defaults written on first bootstrap, editable via **menu item 4 · Configurations**
- `.metrognome/ledger/` — verbose per-run experiment logs
- `.metrognome/playbook.md` — distilled cross-run wins/dead-ends (generated by `build_playbook.mjs`, read at loop start)
- `.metrognome/archive/` — compacted old memory entries
- `.metrognome/.gitignore` — excludes `report.html`, `run-state.json`, and `secrets.local.json` (generated/local-only artifacts)

The `commitMode` config key controls the final commit shape after a run:
- `per-iteration` (default) — keeps one commit per KEEP iteration, as today
- `one-commit` — `git reset --soft <baseline-sha>` + one summary commit at end of run
- `no-commit` — `git reset --soft <baseline-sha>`, leaving changes staged for the user to review

The live report (`liveReport: true`) writes `.metrognome/report.html` after each iteration via `build_run_report.mjs`. The report auto-refreshes every 3s and shows baseline, each iteration (KEEP/REVERT badge, delta vs noise band), and the net improvement. The sample run-state (`assets/run-state.sample.json`) renders a complete offline demo: `npm run report -- skills/metrognome/assets/run-state.sample.json --open`.

`hooks/hooks.json` has two hooks: a `SessionStart` that auto-installs npm deps on first load and daily-updates agent-device/agent-react-devtools to `@latest`, and a `UserPromptSubmit` that fires when a perf-related prompt lands in a `.metrognome/`-tracked repo to remind you to consult/update `perf-memory.md`.
