# Log 58

One file, in the order of the session. Each entry names the command and prints what it printed.

## 2026-12-30

### the state at the start

- `git fetch -q origin uat`, then the three counts of the skill: unpushed 0, unaudited 0. `uat` stood at c49a27fc9, version 2.54.6.
- `git status --short` printed nine rows: ` M AGENTS.md` and seven ` D` rows under `scripts/build/`.
- `multica issue get ATHA-502 --workspace-id <athan> --output json`, `multica issue children ATHA-502 ...` and `multica issue get ATHA-503 ...`: the folder, its 23 children and Step 1.
- In the programme's repository, four reads only: `docs/bake/HANDOFF.md` (30,960 bytes), `tools/bake/RELEASES.md` (14,224), `AGENTS.md` (22,113) and the directory `data/bake/r20261221/` (64 files, 22 MB).

### the dependency tree

- `yarn validate` stopped at once: `/bin/sh: tsc: command not found`, exit 127.
- `ls node_modules | wc -l` printed 0. The directory was absent.
- `yarn install --frozen-lockfile --non-interactive`: `Done in 143.43s.`, exit 0. `ls node_modules | wc -l` printed 591. `git status --short` printed the same nine rows. No package was added and no tracked file changed.

### the baseline

- `yarn validate` on the tree at c49a27fc9, with one markdown edit uncommitted:

```
Test Suites: 262 passed, 262 total
Tests:       2 skipped, 8259 passed, 8261 total
Statements   : 100% ( 6614/6614 )
Branches     : 100% ( 2949/2949 )
Functions    : 100% ( 1432/1432 )
Lines        : 100% ( 5937/5937 )
Done in 128.30s.
exit=0
```

### commit 1: AGENTS.md alone

- `git add AGENTS.md package.json app.json shared/whatsNew.ts`, then `git commit -q -F <message>`.
- `node scripts/check-version-discipline.js --message-file <message>` printed `DISCIPLINE OK 2.54.6 -> 2.54.7 (patch, docs)`.
- The hook's validate printed 262 suites, 8259 tests and 100 percent on the four measures. Exit 0. The commit is ca738b5ec.

### commit 2: the queue settlement

- The edit ran through a script with four assertions: one row per order number, three closed rows in order, five cells in each open row.
- The script printed `rows: 57 | closed tail: [24, 25, 26, 41, 42, 43, 53, 56] | open tail: [51, 55, 54, 57, 58]`.
- `git diff --stat -- ai/plans/README.md` printed `1 file changed, 6 insertions(+), 5 deletions(-)`.
- The hook's validate printed 262 suites, 8259 tests and 100 percent. Exit 0. The commit is 4227fd254 at 2.54.8.

### commit 3: the plan

- `bash $TMPDIR/athan-503/preflight-58.sh` before the planning commit printed `PREFLIGHT FAIL: status is not the seven deletions`, because the plan folder was untracked. The plan now names the correct moment for the script.
- `bash $TMPDIR/athan-503/preflight-58.sh` after the planning commit printed seven `ok:` lines and `PREFLIGHT OK`.
- `multica issue status ATHA-503 planning_2 --no-start --workspace-id <athan>` printed `Issue ATHA-503 status changed to planning_2.`
- The hook's validate printed 262 suites, 8259 tests and 100 percent. Exit 0. The commit is b61f7a726 at 2.54.9.

### the branch and the board

- `git checkout -q -b docs/58-release-design uat` at b61f7a726.
- `multica issue status ATHA-503 in_progress --no-start --workspace-id <athan>` printed `Issue ATHA-503 status changed to in_progress.`

### The measurements behind ADR-013

Each ran on 2026-12-30 against the release directory. Each was a Python read of the files named, with `-I`.

| The read | What it printed |
| --- | --- |
| `shasum -a 256 manifest.json` | `c34f82115242d568911990d9a97d78760066e2dd07ee89a1c2dbc63dde5c46ae` |
| `shasum -a 256 assets/data/london-2026-2076.bin` (this repository) | `fb4a15524cca9506ddc22c291465f89ab95046f5d98e7ac3b91eb502c946d614`, equal to the manifest's `london.binary_sha256` |
| The manifest's counts | `covered 25 uncovered 215`, `distinct codes: 240`, `TW row present: False` |
| Every bundle's recipe entries | `recipe entries 206 place entries 1412`, then `distinct recipe ids: 196` |
| The engines, the schemas and the clocks | `astronomy-engine/1` 146, `noaa-lp/1` 59, `publisher-meeus/1` 1. `/1` 146, `/2` 59, `/3` 1. `iana` 206 |
| The rule kinds and the modifiers | `solar 445, angle 389, shadow 266, monthly_table 173, windows 21, date_table 2`. `rounding 1296, quantum_min 1296, margin 711, unsolved_days 174` |
| The bar | `all six pass: 73 serving 1279 places`, `a failing prayer: 132 serving 132 places`, `recipes with no bar record: 1` |
| The failures with a score | 17 rows. asr 6, fajr 7, isha 4, with the per-recipe figures of ADR-013 section J10 |
| The failures with no score | `unscored failures: 145`: maghrib 84 and dhuhr 61 |
| The bundle bytes | `fit_stats 8428003, params 196106, places 888255`, sum 9,530,311 |
| The sizes | `bundles 9530311 sidecars 9346965 fixtures 3756498 manifest 48410`, then `shipped without fixtures 18925686` |
| The class rows | uncovered: 12 `STATED_PARAMETERS`, 2 `REGIONAL_BODY`, 1 `COMMUNITY_CONVENTION`. covered: 11 and 2 |
| The stamp timezones | `stamp tz distinct: 22` |
| The fixtures | `fixture lines 1412 day samples 25576` |
| One sidecar, decoded | `BH.cells.bin`: line 1081, 355 days, 6 events, record 4,279 bytes. The first day is 2026-06-16 and its six minutes equal the fixture's |

### The registry reads

The path was TinyFish (`fetch_content`, format `json`) on six URLs of `registry.npmjs.org`. All six returned.

| Package | Version | License | Unpacked bytes | Runtime dependencies |
| --- | --- | --- | --- | --- |
| `astronomy-engine` | 2.1.19 | MIT | 1,838,627 | none |
| `world-atlas` | 2.0.2 | ISC | 8,219,628 | none (nine files in all) |
| `@photostructure/tz-lookup` | 11.8.0 | CC0-1.0 | 88,016 | none |
| `@turf/boolean-point-in-polygon` | 7.5.1 | MIT | 18,561 | four |
| `geo-tz` | 8.1.9 | MIT | 74,179,650 | four |
| `topojson-client` | 3.1.0 | ISC | 67,594 | one, `commander` |

### The code map

- `grep -rn PRAYER_TIMEZONE` over the source, tests excluded: five code sites in `shared/time.ts`, one in `shared/fasting.ts`, one in `components/sheets/screens/FastingCard.tsx`.
- `grep -rn getTimetableDay`: the definition in `stores/timetable.ts`, two callers in `stores/bootstrap.ts` and `stores/sync.ts`, four in `shared/prayer.ts`.
- `git show HEAD:scripts/build/<file>` for each of the seven files: the line counts and the state of ADR-013 section M.
- `ls -a .github`: no such directory. No CI runs the suite.

### Findings

- The identifier gate prints this on every run: `Identifier gate: no private list at $HOME/.config/athan/identifier-denylist.txt, so only shapes are checked.` The private list is absent on this machine. The gate's `--learn` mode rebuilds it.
- `scripts/build/build-ios.zsh` at HEAD carries a literal team identifier on one line. The repository's law requires the `TEAM_ID` placeholder. The value is not reproduced here. Step 2 scrubs it on a restore.
- The ATHA-514 text expects `noaa-lp/1` for the computed fallback. ADR-013 section G names `astronomy-engine/1`.
- The handoff spec does not define the identity of a place for a device position. ADR-013 section D proposes a rule and ticket K4 asks the programme.

### The programme's repository

- `git status --short` in the programme's tree printed nothing before the reads and nothing after them. Nothing was written there.
