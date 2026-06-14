# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this repository is

**DEEP CURRENT** is a deep-sea-themed HTML5 **slot machine game**, packaged for
submission to the [Stake.com](https://stake.com) / Stake Engine game library.
It is a *casino game frontend* plus its *math-review metadata*, not a
general-purpose web app or library.

Key facts (keep these in sync if mechanics change):

- Target **RTP**: `96.5%`
- **Variance**: High
- **Max win**: `10,000×`
- **Grid**: cluster-pays, `6` columns × `4` base rows, expandable to `6 × 7`
- **Runtime**: a single self-contained `index.html` with **PixiJS v7.4.2 inlined**
- **No external runtime assets or CDN requests** — everything (engine, art,
  audio) is embedded inline. This is a hard constraint for Stake submission.

### Repository layout (important)

The repository tracks **two zip archives** at the root, not loose source files:

```
deep-current-front.zip   # the playable frontend package
deep-current-math.zip     # the math-review metadata package
```

To inspect or edit the code, unzip first. Each archive expands into a single
top-level folder:

```
deep-current-front/
  index.html              # THE game — single-file, PixiJS inlined + game logic
  README.md               # frontend submission notes
  submission-manifest.json# machine-readable submission descriptor

deep-current-math/
  index.json              # Stake-style mode manifest (lists base mode)
  math-model.json         # symbol frequencies, pay table, mechanics, review notes
  books_base.jsonl.zst    # zstd-compressed deterministic base-game event book
  lookUpTable_base_0.csv  # 100,000-row weighted lookup table (weight,total,payout*100)
  README.md               # math-review notes
```

> The repo intentionally ships the build as zips. If you change anything inside,
> re-zip with the **same top-level folder name** (`deep-current-front/` /
> `deep-current-math/`) so the package structure is preserved. Do not commit the
> unzipped working copies — keep the archives as the source of truth.

## The game frontend (`deep-current-front/index.html`)

This is the heart of the project. It is ~1.15 MB / ~1450 lines and contains
**two `<script>` blocks**:

1. **Script 1** (`~line 99` onward): the entire **PixiJS v7.4.2** library,
   minified and inlined. Do not hand-edit this; treat it as a vendored dependency.
2. **Script 2** (`~line 1209` to end): all **game logic** — config constants,
   RNG, rendering, mechanics, RGS bridge, and the math simulator.

Everything below refers to Script 2.

### Core configuration constants (top of Script 2)

- `SYMBOLS` — 9 symbols keyed by id `1–9`, each with `name`, `tier`, colors,
  and base `weight`. Tiers: Low (1–3), Mid (4–5), High (6), Wild/Anglerfish (7),
  Money/Bio-Crystal (8), Scatter/Vent (9).
- `PAY_TABLE` — cluster pays for the 6 paying symbols (ids `1–6`) by cluster
  size `5–10+`.
- `PAY_SYMBOLS=[1,2,3,4,5,6]` — only these pay; 7 (wild) substitutes, 8/9 are
  feature symbols.
- Grid: `COLS=6, BASE_ROWS=4, MAX_ROWS=7`. `ROWS` is mutable (Depth Bloom grows it).
- `RTP_TARGET=.965`, `MAX_WIN_MULTIPLIER=10000`.
- `STAKE_AMOUNT_SCALE=1000000` — Stake passes money as integers; multiply/divide
  by this to convert between Stake wire amounts and display amounts.
- `BET_LEVEL_TEMPLATES` — per-currency bet ladders for `USD` (0.10–1,000, default
  1.00), `JPY` (10–150,000, default 100), `MXN` (1–15,000, default 10). Currency
  is read from the `currency` query param.
- `THERMAL_SYMBOL_WEIGHTS` — alternate symbol distribution used during the
  Thermal Lock bonus.
- `SYMBOL_ART` — inline base64 WebP art per symbol id.
- `SeededRNG` / `WeightedShuffleBag` — deterministic, seed-driven RNG used for
  provably-fair play and the in-browser math simulation.

### The four mechanics

When describing or modifying gameplay, use these names (they appear in the
manifest, README, and HUD):

1. **Pressure Cascade** — winning clusters are removed, symbols sink, new ones
   refill; chained wins cascade (`resolveCascades`, `scanWinningClusters`).
2. **Lure Drift** — the Anglerfish (wild, id 7) hunts the highest-value symbol
   each step (`lureDrift`, `findHuntTarget`, `HUNT_VALUE`); reaching the bottom
   row can trigger the bonus.
3. **Depth Bloom** — every 3rd cascade grows the grid by a row up to `MAX_ROWS`,
   and bonus-row wins get a `2^(bloomRows)` multiplier (`triggerDepthBloom`).
4. **Thermal Lock** — the bonus/respin feature triggered by Lure Drift reaching
   bottom or 3+ Vent-Scatters; Bio-Crystals lock and respin, filling the grid
   for jackpots (`triggerThermalLock`, `runThermalLock`, `finishThermalLock`).

### RGS / Stake Engine integration

The game talks to Stake's Remote Gaming Server through a small bridge
(`createStakeBridge`, `~line 1295`):

- Reads `rgs_url` and `sessionID` (also accepts `sessionId` / `session_id`) from
  the URL query string.
- `authenticateStakeSession` → `POST {rgs_url}/wallet/authenticate` on launch.
- `requestRgsPlay` → `POST {rgs_url}/wallet/play` on each spin.
- `/wallet/end-round` is used to close rounds; active rounds are restored on
  reload (`isActiveRound`, `playReplayRound`).
- Response parsing is defensive (`getRoundFromResponse`, `getRoundEvents`,
  `getRoundAmount`, `getRoundPayoutMultiplier`) because the round shape varies.
- Amount conversion helpers: `stakeAmountToDisplay`, `displayToStakeAmount`,
  `toDisplayConfigAmount`.
- **Social currencies** `SC` and `GC` render **without** a `$` prefix (see `money`).

If there is no `rgs_url`, the game runs in a local **demo** mode using its own
seeded RNG (`demo`, `runSpinRound({demo:true})`).

### In-browser math model / review helpers

The frontend can self-validate its math without a backend:

- `simulateMathModel(spins=10000, seed)` runs a pure-JS simulation of all four
  mechanics and returns RTP breakdown + mechanic trigger rates. It applies a
  `calibrationScalar` so the reported RTP lands on `RTP_TARGET` (96.5%).
- `window.exportMathModel()` runs that simulation and logs/returns the report.
- `runMathModelOnLoad()` runs a 10,000-spin pass automatically on page load.

Review helpers are exposed on `window` for Stake reviewers (all alias the same
object — keep them all pointing at the live control surface):

- `window.deepCurrentPhase8` (and `deepCurrentPhase5/6/7`, `deepCurrentFinal`,
  `deepCurrentStakeSubmission`) — control surface: `startSpin`, `runSpinRound`,
  `forceCascade`, `forceVents`, `forceJackpot`, `setBet`, `regenerateSeed`,
  `toggleStats`, `exportMathModel`, `stakeBridge`, and a `state()` snapshot.
- `window.exportMathModel`, `window.deepCurrentPremiumArt`, `window.AudioEngine`.

Debug UI: press **`D`** to toggle the stats panel (`toggleStats`,
`handleReviewKeys`). The provably-fair seed is shown below the grid with a
**`NEW SEED`** button (`regenerateSeed`, `updateSeedDisplays`).

## The math package (`deep-current-math/`)

This is **review/publishing metadata**, consumed by Stake's tooling — not
executed by the frontend.

- `index.json` — mode manifest. One `base` mode at cost `1.0`, pointing at the
  event book and lookup table.
- `math-model.json` — canonical symbol frequencies, pay tables, grid dims,
  mechanic list, and `mathReviewNotes`. This should mirror the constants in
  `index.html`.
- `lookUpTable_base_0.csv` — 100,000 rows of `index,weight,payoutMultiplier*100`
  (payout is stored ×100, so `9650` = `96.5×`). Average payout calibrates to
  96.5% RTP.
- `books_base.jsonl.zst` — zstd-compressed JSONL event book (one round per line).
  Decompress with `zstd -dc books_base.jsonl.zst | head`.

> **Important caveat (from the math README):** the included book and lookup table
> are **deterministic review artifacts** for publishing/integration checks. For a
> final regulated release they must be replaced with the **certified backend math
> book** after full statistical validation. Do not represent these as
> certified-final.

## Development workflow

There is **no build system, package manager, test runner, or CI** in this repo.
It is a static single-file deliverable.

### Working on the code

```bash
# 1. Unzip the package you want to edit
unzip -o deep-current-front.zip       # → deep-current-front/
unzip -o deep-current-math.zip        # → deep-current-math/

# 2. Edit the file(s)

# 3. Run the game locally (any static server; needs http:// for some browser APIs)
cd deep-current-front && python3 -m http.server 8000
#   open http://localhost:8000/index.html
#   add ?rgs_url=...&sessionID=...&currency=USD to exercise the RGS bridge
#   with no rgs_url it runs in seeded demo mode

# 4. Validate math in the browser console
#   window.exportMathModel()   → RTP + trigger-rate report
#   press D                    → debug stats panel

# 5. Re-zip preserving the top-level folder name, then commit the .zip
zip -r deep-current-front.zip deep-current-front
```

### Decompressing the event book

```bash
zstd -dc deep-current-math/books_base.jsonl.zst | head    # inspect rounds
```

## Conventions & guardrails

- **Single-file, zero external requests.** Never add CDN links, external script
  tags, or runtime asset fetches to `index.html` — it breaks the Stake
  submission constraint. Keep PixiJS and all art/audio inlined.
- **Don't hand-edit the inlined PixiJS** (Script 1). It is vendored. Change game
  behavior in Script 2 only.
- **Keep the three sources of truth consistent.** RTP, variance, max win, grid
  size, symbol weights, pay tables, and mechanic names appear in `index.html`,
  `math-model.json`, `submission-manifest.json`, and both READMEs. If you change
  one, update the others.
- **Preserve the `window.deepCurrent*` review helpers and `exportMathModel`.**
  Stake reviewers depend on them; the aliases must keep pointing at the live
  control object.
- **Determinism matters.** Math simulation and provably-fair play rely on
  `SeededRNG`. Don't introduce `Math.random()` into the simulation/payout paths.
- **Money handling.** Stake amounts are integers scaled by `STAKE_AMOUNT_SCALE`
  (1,000,000). Always convert via the existing helpers; social currencies
  (`SC`, `GC`) render without `$`.
- **Re-zip with the same folder name** so the package layout stays valid, and
  keep the `.zip` archives as the committed artifacts.

## Git workflow

- Active development branch for this work: `claude/claude-md-docs-2c4oqs`.
- Default branch: `main`.
- Remote: `javierg720/deepcurrent`.
- Commit with clear messages; push with `git push -u origin <branch>`. Do not
  open a pull request unless explicitly asked.
