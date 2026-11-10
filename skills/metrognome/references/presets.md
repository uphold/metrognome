# Presets

Five presets. Each: **Metric** · **Drive** (agent-device) · **Measure** (tool) · **Gate** (metric · `stats.mjs` direction, unit, floor) · **Diagnose** (react-native-best-practices guide slug — Doctor prints the `guides:` dir; slug `<slug>` = `<guides>/<slug>.md`) · **Candidate fixes** (try one at a time, gate each). Always run the N-run protocol in `measurement.md`; never stack fixes. **This file owns each preset's prerequisites and gate floors** — other docs and the CI templates point here. Every live preset (all but `bundle-size`) needs **agent-device ≥ 0.21.29** and **Hermes on the measured platform**; Doctor prints each preset's availability, per platform when they differ. The ledger's `Metric` label is the metric named on the preset's **Gate** line, verbatim (`startupMs`, `longtask totalMs` / `render time`, `usedSize`, `bundle bytes`), so the playbook groups runs of the same measurement. `--target <Screen/Component>` names the focus; if omitted, ask or infer from the Perf Map Top-3 / Performance Memory.

## `first-load` — cold start

- **Prerequisites:** Metro running, ≥1 Hermes target, live app session, git `usable`. **RN ≥ 0.74 + New Arch** (`rnStartupTiming`; the probe below confirms it).
- **Metric:** startup time from cold launch — native start → JS bundle executed (`performance.rnStartupTiming`, lower is better). It does not include the first screen's mount/render.
- **Drive:** `agent-device open <App> --relaunch` (cold start).
- **Measure:** per cold run: `agent-device open <App> --relaunch` → `cdp target list` + `cdp target select <id>` (the target id changes on every relaunch — re-list and re-select each run) → `agent-device cdp runtime eval --expr '(t=>JSON.stringify({startTime:t.startTime,initializeRuntimeStart:t.initializeRuntimeStart,executeJavaScriptBundleEntryPointStart:t.executeJavaScriptBundleEntryPointStart,endTime:t.endTime,startupMs:t.endTime-t.startTime}))(performance.rnStartupTiming)'`. `JSON.stringify(performance.rnStartupTiming)` alone returns `{}` (fields are prototype getters). **Probe once before the baseline:** `agent-device cdp runtime eval --expr '(()=>{try{const t=performance.rnStartupTiming;return t&&t.startTime!=null&&t.endTime!=null?"ok":"unavailable"}catch{return "unavailable"}})()'`. `rnStartupTiming` comes from a TurboModule (RN 0.74+, New Arch); on Old Arch it is `undefined`, null fields, or a throw. On `unavailable`, first-load cannot be measured on this runtime: tell the user and pick another preset (agent-device reports no launch timing to fall back on). **Bundle evaluation at startup cannot be CPU-profiled** — `cdp profile cpu` only starts once the app is running; use it for post-launch work (e.g. first screen mount).
- **Gate:** `startupMs` — `stats.mjs --direction lower --unit ms --min-effect 30`.
- **Diagnose:** RN best-practices **bundle-code-splitting** + **js** startup.
- **Candidate fixes:** lazy-load non-home screens (`React.lazy` / dynamic `import()`); defer heavy top-level imports; trim/inline-config fonts; on Android, disable JS bundle compression (Hermes mmaps the uncompressed bundle → faster startup); move work out of module top-level into post-interaction.

## `listing` — scroll jank

- **Prerequisites:** Metro running, live app session, git `usable`. **RN ≥ 0.74** (`agent-device react-devtools` over the Metro debugger channel, dev build). **Displayed-frame FPS not available on iOS Simulator** (Apple constraint — see `references/tools.md` matrix); use Android/Flashlight or real iOS device for FPS.
- **Metric:** JS-thread jank / wasted re-renders during sustained scroll (lower is better). JS-side signals (re-renders, longtask, CPU profile) work on Simulator.
- **Drive:** `agent-device scroll` continuously on the target list.
- **Measure (Expo incl. iOS Simulator):** `agent-device react-devtools profile start` → scroll → `profile stop` (render time + ranked findings) → `profile report <Component>` / `profile commit <N>` to diagnose; `agent-device perf memory sample` / `perf cpu profile` for OS stats (**`perf frames` only meaningful on Android/device**). On Android or real iOS device, add Flashlight for FPS+CPU+RAM. Correlate with a Hermes JS CPU profile (`agent-device cdp profile cpu start` → scroll → `stop` → `hotspots`) when the cause is not a render.
- **Gate (every platform, the only one on iOS Simulator):** `longtask totalMs` (recipe: `references/tools.md` → *JS runtime*) — `stats.mjs --direction lower --unit ms --min-effect 20`. It catches every JS-thread stall, render or not; fewer commits can still hide longer ones. If `PerformanceObserver.supportedEntryTypes` lacks `longtask`, or every baseline run reads `count:0` (no stall over 50 ms), gate on the same runs' `profile stop` render time instead (`--unit ms --min-effect 5`). Both at 0 means the list has no JS-side jank: pick another target. Name the ledger's `Metric` after the path used (`longtask totalMs` or `render time`) so the playbook keeps them apart.
- **FPS alternative (Android / iOS device, when Flashlight is set up):** `--direction higher --unit fps --min-effect 2`.
- **Diagnose:** RN best-practices **js-lists-flatlist-flashlist** + FlashList migration guide.
- **Candidate fixes:** add `getItemLayout`; stable `keyExtractor` (never array index); `React.memo` the row + memoize its props; tune `initialNumToRender` / `windowSize` / `maxToRenderPerBatch`; `removeClippedSubviews`; migrate to **FlashList** if list is large and heterogeneous.

## `memory-leaks` — RAM stability

- **Prerequisites:** Metro running, ≥1 Hermes target, live app session, git `usable`. `heap_sample.mjs` reads the Hermes CDP heap over its own socket — run `agent-device cdp target clear` then `agent-device cdp stop` first (one debugger slot on RN < 0.85).
- **Metric:** JS-heap growth across open↔close cycles; should return to baseline after GC — sustained growth = leak. Works on iOS Simulator, iOS device, Android.
- **Drive:** `agent-device` cyclic open/close ×N (e.g. 10 cycles) via a `.ad` replay script.
- **Measure (primary — cross-platform incl. iOS Simulator):** `heap_sample.mjs --once` per cycle; or `heap_sample.mjs --cycles N` for a GC-bracketed series. Output: comma-separated `usedSize` for `stats.mjs`. Each reading: `HeapProfiler.collectGarbage` → 400 ms → `Runtime.getHeapUsage` → record `usedSize`. Leak = `usedSize` never returns to baseline after GC. **Note:** `getHeapUsage` tracks the Hermes JS-object heap only (TypedArray buffers separate); native leaks won't appear.
- **Measure (alternative):** `agent-device cdp memory usage sample --gc` / `usage leak-signal`; to find *which* objects leak, `cdp memory snapshot capture` (baseline · action · cleanup) → `snapshot leak-triplet` / `retainers`, or `cdp memory allocation start|stop|hotspots` for allocation sites. Never run concurrently with `heap_sample.mjs`; read `jm_N`/`ms_N` IDs from output (see `references/tools.md`).
- **Gate:** `usedSize` — `stats.mjs --direction lower --unit bytes --min-effect 2000000 --k 2` (2 MB floor; lower to e.g. 500000 for a small targeted leak). `--baseline` from before, `--candidate` from after.
- **Diagnose:** RN best-practices **js-memory-leaks**.
- **Candidate fixes:** return cleanup from `useEffect` (remove listeners, `clearInterval`/`clearTimeout`); cancel in-flight requests/subscriptions on unmount; avoid capturing large closures in long-lived refs; detach native event emitters.

## `bundle-size` — JS bundle bytes

- **Prerequisites:** git `usable`. **No device, Metro, or session required** — build-time only; skip session bring-up entirely. Works on Hermes and JSC.
- **Metric:** production JS bundle size in bytes (lower is better).
- **Drive:** n/a — produce a release bundle (`npx react-native bundle …` / `expo export`) and measure bytes; optionally use a source-map explorer.
- **Measure:** bundle byte size before/after; Perf Map flags `barrelImport` sites as suspects.
- **Gate:** bundle bytes — `stats.mjs --direction lower --unit bytes --min-effect 5000` (~5 KB).
- **Diagnose:** RN best-practices **bundle-barrel-exports** + tree-shaking/code-splitting guides.
- **Candidate fixes:** import leaf modules directly (not through barrel `index`); code-split rarely-used screens; drop or swap heavy deps (e.g. moment → lighter date lib); enable tree-shaking-friendly imports.

## `re-renders` — wasted renders

- **Prerequisites:** Metro running, live app session, git `usable`. **RN ≥ 0.74** (`agent-device react-devtools` over the Metro debugger channel, dev build).
- **Metric:** wasted/excessive re-renders on the target screen (lower is better).
- **Drive:** `agent-device` interactions on the target screen (those that feel laggy).
- **Measure:** `agent-device react-devtools profile start` → interaction → `profile stop`. Not the commit count: `React.memo` cuts the components rendered per commit, not the commits. Diagnose with `profile report <Component>` / `profile commit <N>`; `react-devtools inspect @cN` to see why props change. Verify a fix by repeating the same start → interaction → stop and comparing.
- **Gate:** `render time` from `profile stop` — `stats.mjs --direction lower --unit ms --min-effect 5`.
- **Diagnose:** RN best-practices **js-profile-react** + **js-react-compiler**.
- **Candidate fixes:** memoize handlers (`useCallback`) and derived values (`useMemo`); `React.memo` pure children; hoist static styles out of render; split oversized contexts; stop defining components inside components.

---

## Mapping the Performance Map to a preset

Each detector carries its preset, so a Top-3 line maps directly:

| Detector | Preset |
|---|---|
| `listNoItemLayout`, `indexAsKey`, `oversizedList` | `listing` |
| `nestedComponent`, `inlinePropLiteral`, `listRowNoMemo` | `re-renders` |
| `effectNoCleanup` | `memory-leaks` |
| `barrelImport` | `bundle-size` |
| `heavyEntryImport`, `imageNoDims` | `first-load` |


---

## Senior Engineer Audit — preset mapping

Architectural findings from the Senior Engineer Audit (mode 5) map to gate presets per
`references/senior-audit.md`. Two categories of findings:

**Gate-provable** (enter the measure→gate loop when chosen):
- State placement / context shape / render cascades / referential instability / components
  inside components / over-memoization → **`re-renders`** preset
- Loading strategy (under-split) → **`first-load`** or **`bundle-size`** preset
- Native animation / scroll jank → **`listing`** preset

**Advisory — not currently auto-provable** (applied and flagged for eyes-on):
- Request/effect waterfalls (no waterfall-timing gate)
- Main-thread blocking / INP (no INP gate)
- TurboModule migration (architecture change, not single-gate provable)

