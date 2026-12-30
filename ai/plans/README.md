# Plans: one queued session at a time, planned, executed, then audited

## Order

One row at a time: plan it, execute it, audit it, only then plan the next. A fresh session with nothing to continue starts with `/athan-next`. A session carrying a handoff continues with `/go`. A session that is running long closes with `/handoff`. The skill at `.agents/skills/athan-next/SKILL.md` reads the queue below and git, picks the step, runs it in this one session, and stops. A session does every phase itself and spawns no subagent, with two exceptions: the audit's one cold review, a reviewer that sees the diff but never the plan or the session, and a model that cannot see images delegating one image read to `vision`.

Planning specifies the work completely, down to contracts, names, behaviour, tests and acceptance criteria. A question the executor has to ask is a defect in the plan. Execution builds to those criteria: it chooses HOW, never WHAT, and never pushes. Audit checks the result against the plan, fixes what is wrong itself, then sets DONE and pushes `uat`. Work never returns to the executor.

Plan the first row that needs planning: resume a PLANNING row, refresh a NEEDS REPLAN row, before starting a NOT PLANNED row. The execution step resumes a plan left at IN PROGRESS. Pass over a row whose blocker has not moved, as a BLOCKED row is passed over. Row 18 is the live case: re-check `npm view expo dist-tags` each session. The day SDK 58 stable lands on npm, row 18 jumps the queue.

**Invariant: at most one row at a time is PLANNING, READY, IN PROGRESS or EXECUTED.** BLOCKED, OWNER-LED and research-parked rows hold no merged code, so several may wait at once. A plan anchors on one `uat` commit and quotes its code, its tests' expected numbers and the owner decisions taken against it. A row ahead changes that code, so a plan written early runs stale, and a stale anchor that still matches by text is the worst failure, because nothing catches it.

Every session ends by submitting the /handoff document, four lines: the job completed, the row it moved, the next job, what the owner types next. No gateway address, domain or key is ever written into this repository.

## Status

A row moves through NOT PLANNED, PLANNING, READY, IN PROGRESS, EXECUTED, DONE. Off that path:

- **NEEDS REPLAN:** the anchored code or an owner answer changed. The next planning session refreshes it.
- **BLOCKED:** waiting on the owner. The reason sits in the row.
- **OWNER-LED:** the owner's own reading or decisions. Nothing for an executor to run.
- **CANCELLED:** closed before planning. Never re-planned or re-queued without the owner.
- **SUPERSEDED:** other rows took the subject. Never re-queued either.

## The queue

The queue is the only tracking file. DONE rows keep order number and short name only, and their record is git history. **A plan's documentation dies with its merge: the session that merges the branch into `uat` deletes the plan folder in the same commit.** Code is the documentation, and MD files go stale. The one survivor is an artefact still cited by shipped code or config, named in the row. Open rows keep the pointers, the facts and Needs first (the rows that must be DONE before a plan runs).

| Order | Session | Status |
| --- | --- | --- |
| 1 | An alert does what its bell shows | DONE |
| 2 | Alert sheet change is all or nothing | DONE |
| 3 | Android: a notification replaces the one before it | DONE |
| 4 | iOS: a notification replaces the one before it | DONE |
| 5 | Yesterday's still-due rows survive 00:00 | DONE |
| 6 | SDK 58 beta upgrade + alarmClock | DONE |
| 7 | Agent tooling | DONE |
| 8 | Expo Modules 2.0 spike: the SDK 58 beta API is iOS-only and has no Kotlin authoring API to migrate `modules/tls13` to | CANCELLED, never re-queue |
| 9 | Android home-screen widgets | DONE |
| 10 | Android widget polish + self-refresh | DONE |
| 11 | iOS widgets: containerBackground fix, first placement | DONE |
| 12 | Android widgets: proportional sizing | DONE |
| 13 | Android widgets open the app on tap | DONE |
| 14 | Widget timeline horizon 14 to 30 days | DONE |
| 15 | Widget polish | DONE |
| 16 | iOS widgets flag flip after the G.1 protocol | DONE |
| 17 | Blank card at placement, horizon to 3 days | DONE |
| 19 | Android lock-screen widgets: investigation only | DONE |
| 20 | Non-SDK packages to absolute latest | DONE |
| 21 | Dependency freshness sweep | DONE |
| 22 | Lock-screen countdown layout (iOS) | DONE |
| 23 | Lock-screen whole-day list: a 160x72pt card cannot hold six rows | CANCELLED, never re-queue |
| 24 | Android widget countdown | DONE |
| 25 | Moonsighting research, session 2 | SUPERSEDED 2026-12-30, never re-queue: the owner's hard stop of 2026-12-14 closed that research in the prayer-times programme. The prompts stay under `ai/prompts/` as history |
| 26 | SDK 58 preview.7 + RN 0.88.0-rc.2 | DONE |
| 27 | D1: sound through silent mode and DND | DONE |
| 28 | D3: rolling buffer + second reminder | DONE |
| 29 | D6: the help modal for a missed athan | DONE |
| 30 | Both stores answer for themselves | DONE |
| 31 | Android updates natively, releases.json deleted | DONE |
| 32 | The day roll (ISSUES #27) | DONE |
| 33 | Sound bug, ISSUES #42 keep test, help modal design | DONE |
| 34 | Dead-code sweep | DONE |
| 35 | Housekeeping batch | DONE |
| 36 | Extras explanation box: the owner approved the box as it stands | CANCELLED, never re-queue |
| 37 | D2 + D5: qibla finder on a cached location | DONE |
| 40 | Heading re-architecture: the fused sensor | DONE |
| 41 | Qibla on an offline map | DONE |
| 42 | Global prayer times | SUPERSEDED 2026-12-30, never re-plan here: ATHA-502, the folder "Prayer times release integration" (rows 58 to 81), took the subject. Its contract is the prayer-times programme's handoff spec at `$HOME/repos/prayer-times/docs/bake/HANDOFF.md`. Two rulings of 2026-10-09 bind the integration: the app asks for a location permission, and completely offline permits a yearly fetch, cached. The owner's stated aim is every country by the user's location, licensing is settled, and London users stay on the published timetable. The owner deferred five questions to the implementation: offsets, the reproduction claim, the launch set, the default Asr and elevation. The design record is `ai/adr/013/ADR.md` (ATHA-503). It answers them |
| 43 | Qibla felt, not read: the device proof rejected the feature | CANCELLED, never re-queue |
| 44 | Delete the qibla | DONE |
| 45 | Qibla on a flat world map | DONE |
| 47 | Gyro-fused heading | DONE |
| 48 | Heading source research | DONE |
| 49 | Native heading module: the Fused Orientation Provider | DONE |
| 50 | Which patch fixed the compass | DONE |
| 52 | Settling gate: timing and cold-open cost | DONE |
| 53 | Gate on the phone's own uncertainty | DONE |
| 56 | Worldwide prayer-times research round | SUPERSEDED 2026-12-30, never re-queue: the owner's hard stop of 2026-12-14 closed that research in the prayer-times programme. The programme's folder closed on 2026-12-21 with all 22 children done (ATHA-502, section 1) |

| Order | Session | Brief and plan | Status | Needs first |
| --- | --- | --- | --- | --- |
| 18 | SDK 58 next re-pin + Babel 8 rider | `ai/plans/SDK58-PROGRAMME.md` section 16 (carries facts A1 to A11) | DONE 2026-10-09, audited. The owner's ride-`next` policy is in force: repin to the newest expo every time, release candidates included. Landed at 1.29.281 to 1.29.284: `expo@58.0.6` with the aligned set, `react-native@0.88.0-rc.3`, all three patches rebuilt, `@expo/ui` and `expo-widgets` at 58.0.14 after the 58.0.5 pin crashed iOS at dyld launch (the app verified alive on the XS with real times, the 3T item struck by the owner). Release notes read: one Android widget fix at 58.0.11 (updates during active Glance sessions), nothing else touching us; expo-notifications 58.1.0 grew `enableRemoteNotifications: false` for local-only apps, a candidate for the next app.json pass. Durable lessons in section 16: the `@expo/ui` pair tracks the ExpoModulesCore ABI, and the Babel 8 rider stays blocked upstream, re-attempted at every re-pin | 6 |
| 38 | D4a. i18n scaffolding | `ai/plans/SDK58-PROGRAMME.md` D4 and its owner decisions. Plan: `ai/plans/39-localisation/` (research, PLAN.md waits on two owner rulings) | BLOCKED 2026-12-30: the owner ordered the prayer-times release integration first (ATHA-502, rows 58 to 81). The row returns to PLANNING when the owner releases it. Previous state: PLANNING since 2026-10-09. **Pivot: read `39-localisation/SINGLE-LANGUAGE-PIVOT.md` first** - one language at a time, Arabic column removed, release 2.0.0, all-or-nothing language commit (rulings D17 to D20). Research under the old two-column model, kept as evidence: The cheap half: a hand-rolled typed English catalog and `t()`, no i18n library, no second language, invisible to users. The English prayer NAME is an identifier (27 MMKV keys, 2 notification id formats, 11 audio slugs, 67 mp3s named from it, Android res/raw `[a-z0-9_]` only), so copy changes never rename it. Hermes has no `Intl.PluralRules` and the plural surface measured zero. TS catalogs, not JSON. The widget layout can never call the library (`react-stub.ts`). Notification copy bakes at schedule time, so the plan re-arms by replace-in-place with deterministic identifiers, no cancel pass (`39-localisation/R4-FINDINGS.md`) | 37 |
| 39 | D4b. Translation sweep | `ai/plans/SDK58-PROGRAMME.md` D4 and its owner decisions. Plan: `ai/plans/39-localisation/` (research, PLAN.md waits on two owner rulings) | NOT PLANNED. **Pivot 2026-10-09: `39-localisation/SINGLE-LANGUAGE-PIVOT.md` governs** - the single-language release is 2.0.0, global is 3.0.0. Research under the old two-column model, kept as evidence: The expensive half, the last thing before v2.0. RTL is the real work: 63 `left`/`right` style props, 30 row flex containers, 32 absolutely-positioned views, 30 measure sites, `I18nManager` used zero times (measured at `77eb52fe`, scripts in `39-localisation/scripts/`). Both column names always show, on the owner's ruling. 21 of 24 names fit 320dp, 23 of 24 fit 360dp. Two launch terms overflow the 123pt budget: French "Minuit islamique" 132pt, German "Sonnenaufgang" 126pt. Shrinking is rejected: `adjustsFontSizeToFit` is per-node and name and time are size-tied (`Prayer.tsx:108`, `Time.tsx:69`). The remedy is per-locale whole-list size, with a CI guard: first + second + 129pt <= screenWidth. The human-reviewer condition is withdrawn. Load-bearing for the measure sites: `List.tsx`'s `measureList` bails on `!isStandard`, so `measurementsListAtom` only ever holds the STANDARD list's rect | 38 |
| 51 | Upstream `expo-location` compass corrections | `ai/UPSTREAM-PRS.md`, asked by the owner after the heading sessions | NOT PLANNED. Three corrections to `expo-location`'s own code, so Expo maintains them and this repo carries nothing. iOS `headingFilter` is never set: on the XS, 731 of 731 readings were discarded. The Android 2-degree emission gate starves a slow turn (0.83 Hz at 2 degrees per second), so make it configurable. `headingAccuracy` is bucketed to 0-3 and the negative invalid-heading sentinel collapses into bucket 0, so propose an additional field. A 5-to-50 Hz rate change is weaker and optional. The FOP as an npm package is deliberately not recommended. Corrections go as PRs, there is no process to hand modules to Expo, and `ai/AGENTS.md` binds every post to anonymity: no app name, repo link, device serial or secret. UPDATE 2026-10-09: the corrections are filed as PR `expo/expo#51291` (all three in one, every option defaulting to today's behaviour). The row now waits on review and a published release; the patch dies at the first re-pin past that | 50 |
| 55 | The merge pipeline and the language wave | The board is the plan: T-540 (land the owner's visual batch, branch `owner-visuals-2` at a9c4d496, plus the general ellipsis rule), T-539 (the glow tint, branch `owner-glow-tint`, code-only, audit then park for the owner's eyes), T-327 (merge `lane1/T-327` at db58e880 into uat - the reconciliation onto the plain list, ritual + conformance review + validate + both-platform build + push), then T-491 (merge `lane1/T-491` at 1841c214, approved), then T-537 (the language wave: six in, six out, 75 held - sourcing complete in comments 5188 and 5217), then T-526 (the Sheet trim, unblocked by the T-327 merge). Anchored at uat `ce6cb9d0`. Two lanes may still be finishing when this row starts: verify their branches from git, never from a session report | BLOCKED 2026-12-30: the owner ordered the prayer-times release integration first (ATHA-502, rows 58 to 81). The row returns to READY when the owner releases it. Previous state: READY 2026-10-31 by owner order - jump the queue; row 57 (owner order 2026-11-18) runs first, this row resumes after it lands. Rows 25/38/39/42/51/54 wait | nothing |
| 54 | Patches, one line of qibla copy, repository hygiene | `ai/plans/54-patches-and-copy/FINDINGS.md`, asked by the owner at the close of row 53 | OWNER-LED: the owner paused app work part way through, and the rest waits on the owner's word. Hygiene check DONE. Patch questions answered: all three patches are still needed (detail: `ai/UPSTREAM-PRS.md`). The qibla copy is merged, its phone proof waived by the owner. LEFT: the build without the Android hunks is not made | 53 |
| 57 | Lock screen: restore stacked Layout 5 + background all lock layouts | DONE |
| 58 | Prayer times release integration, Step 1: the design record, the ten owner decisions and the queue rows (ATHA-503) | The board is the contract: ATHA-502 (the folder: 24 steps in ten stages) and ATHA-503 (this step). The source is the release r20261221 and its handoff spec at `$HOME/repos/prayer-times/docs/bake/HANDOFF.md`. The design record: `ai/adr/013/ADR.md`. It names the module layout, the ladder, the labels, the zone source, the engine of the computed fallback, the ten decisions and the programme-side tickets (its section K). No product code, no new dependency, no pixel. Plan: `ai/plans/58-release-design/PLAN.md` | IN PROGRESS 2026-12-30: planned at `uat` 4227fd254, version 2.54.8, by owner order. The only row in flight. The ten owner decisions of ATHA-502 section 7 stay open in ADR-013 section J. Without the owner's answers the row ends BLOCKED | nothing |
| 59 | Prayer times release integration, Step 2: settle the working tree, the seven build scripts (ATHA-504) | ATHA-504: Step 2 of ATHA-502, stage 1, size 2. ADR-013 section M holds the state of the seven deleted build scripts at HEAD. The owner writes the choice, restore or retire, on the ticket. No build runs in this step. | NOT PLANNED. The choice of restore or retire is the owner's, on ATHA-504. | nothing |
| 60 | Prayer times release integration, Step 3: vendor the release and pin every digest (ATHA-505) | ATHA-505: Step 3 of ATHA-502, stage 2, size 3. ADR-013 section C names the path, the transport and the vendoring command. The digest guard is red before green. The owner's word on decision 1 comes first. | NOT PLANNED | 58 (decision 1) |
| 61 | Prayer times release integration, Step 4: the engine noaa-lp/1 (ATHA-506) | ATHA-506: Step 4 of ATHA-502, stage 3, size 4. The low-precision solar solver, ported term by term from the programme's fitter file. Golden vectors come from that file. | NOT PLANNED | 60 |
| 62 | Prayer times release integration, Step 5: the engine astronomy-engine/1 (ATHA-507) | ATHA-507: Step 5 of ATHA-502, stage 3, size 3. The adapter over the package `astronomy-engine` at exactly 2.1.19, with Delta T zero. The owner's word on the install comes first (ADR-013 section B). | NOT PLANNED | 58 (the owner's word on the dependency) |
| 63 | Prayer times release integration, Step 6: the engine publisher-meeus/1 (ATHA-508) | ATHA-508: Step 6 of ATHA-502, stage 3, size 3. The London maker's published solar formula. Its altitude functions throw, so an angle rule can never leave the pinned convention. | NOT PLANNED | 60 |
| 64 | Prayer times release integration, Step 7: the evaluator, recipe documents /1, /2 and /3 (ATHA-509) | ATHA-509: Step 7 of ATHA-502, stage 3, size 7. The evaluator with the closed rule vocabulary, the modifiers, `printed_cells` and `asr_hanafi` (ADR-013 section B). Size 7, multi-session. | NOT PLANNED | 60, 61 |
| 65 | Prayer times release integration, Step 8: the golden parity tests (ATHA-510) | ATHA-510: Step 8 of ATHA-502, stage 4, size 4. The runtime reproduces the programme's fitter on every recipe of the release. | NOT PLANNED | 60, 64 |
| 66 | Prayer times release integration, Step 9: London's zero-regression test (ATHA-511) | ATHA-511: Step 9 of ATHA-502, stage 4, size 3. Recipe 72 against the untouched binary over 2027 to 2076: 127,838 cells and 3 printed cells, exact. | NOT PLANNED | 60, 64 |
| 67 | Prayer times release integration, Step 10: the cells sidecar decoder (ATHA-512) | ATHA-512: Step 10 of ATHA-502, stage 4, size 3. The decoder with the digest check, by handoff spec section 5. A reserved cell is an honest null. | NOT PLANNED | 60 |
| 68 | Prayer times release integration, Step 11: the registry loader (ATHA-513) | ATHA-513: Step 11 of ATHA-502, stage 4, size 4. The manifest first, bundles on demand, and the stamp match (ADR-013 sections B and D). | NOT PLANNED | 60 |
| 69 | Prayer times release integration, Step 12: the computed fallback, labelled Computed (ATHA-514) | ATHA-514: Step 12 of ATHA-502, stage 4, size 3. The fallback on `astronomy-engine/1`. ADR-013 section G changes the engine the ticket expected. The night-portion form waits on ticket K1. | NOT PLANNED. It waits also on ticket K1: the handoff spec must state the form of the night-portion rules. | 58 (decision 7), and ticket K1 |
| 70 | Prayer times release integration, Step 13: the class paths (ATHA-515) | ATHA-515: Step 13 of ATHA-502, stage 4, size 5. The class paths serve a body's method and label it. The release names no body today. Until ticket K2 lands, rung 3 serves nothing (ADR-013 section D). | BLOCKED: a new release whose class rows carry the body, its parameters and its provenance class (ticket K2, a programme change by owner order). | the new release of ticket K2 |
| 71 | Prayer times release integration, Step 14: place resolution (ATHA-516) | ATHA-516: Step 14 of ATHA-502, stage 5, size 5. A position or a pick to a country row and a stamp place (ADR-013 sections D, J2 and J3). A new MMKV key needs the owner's word. | NOT PLANNED | 58 (decisions 2 and 3) |
| 72 | Prayer times release integration, Step 15: the prayer timezone per place (ATHA-517) | ATHA-517: Step 15 of ATHA-502, stage 5, size 6. The calendar day follows the served place's zone. ADR-013 section F names the four zone sources. `yarn test:tz` is the gate. | NOT PLANNED | 58 (the zone source) |
| 73 | Prayer times release integration, Step 16: the serving ladder behind the read point (ATHA-518) | ATHA-518: Step 16 of ATHA-502, stage 6, size 6. The ladder behind the one read point. `resolveDay` and `getDaySources` join `getTimetableDay`, which keeps its signature (ADR-013 sections B, D and I). | NOT PLANNED | 65 to 69, 71, 72 |
| 74 | Prayer times release integration, Step 17: the UI design, for the owner's approval (ATHA-519) | ATHA-519: Step 17 of ATHA-502, stage 7, size 4. The method label, the Computed badge and the place picker. The owner approves every screen and every string in writing on the ticket. Every string goes through the language wave. | NOT PLANNED | 58 (decisions 2 and 3) |
| 75 | Prayer times release integration, Step 18: the UI implementation (ATHA-520) | ATHA-520: Step 18 of ATHA-502, stage 8, size 5. The approved labels, the place header and the picker. No pixel that Step 17 did not approve. | NOT PLANNED | 73, 74 |
| 76 | Prayer times release integration, Step 19: widgets and notifications on the same ladder (ATHA-521) | ATHA-521: Step 19 of ATHA-502, stage 8, size 5. Widgets and notifications read the same ladder for the served place, through the read point. | NOT PLANNED | 73 |
| 77 | Prayer times release integration, Step 20: the offline delta tests on the 25 fixtures (ATHA-522) | ATHA-522: Step 20 of ATHA-502, stage 9, size 3. The 25 release fixtures in the application's suite: within one minute per bar-passing prayer, a bar-failing prayer absent. | NOT PLANNED | 73, 76 |
| 78 | Prayer times release integration, Step 21: the size and performance measurement (ATHA-523) | ATHA-523: Step 21 of ATHA-502, stage 9, size 3. The measured cost of the release on both platforms, in a table in the design record. Read `e2e/README.md` before any measurement. | NOT PLANNED | 60, 73 |
| 79 | Prayer times release integration, Step 22: the per-recipe derivation ledger (ATHA-524) | ATHA-524: Step 22 of ATHA-502, stage 9, size 5. The derivation ledger beside the release, with its tie test. The generator is the programme's. | BLOCKED: the programme's ledger generator and its first ledger (ticket K3, a programme change by owner order). | the ledger of ticket K3 |
| 80 | Prayer times release integration, Step 23: the README's calculation chapter (ATHA-525) | ATHA-525: Step 23 of ATHA-502, stage 9, size 4. The README's calculation chapter: how every time is computed, with worked examples and the ledger. | NOT PLANNED | 64, 73 |
| 81 | Prayer times release integration, Step 24: the device proof, the What's New entry and the release decision (ATHA-526) | ATHA-526: Step 24 of ATHA-502, stage 10, size 5. The device proof on both platforms, the What's New entry and the release decision. EAS only on the owner's order. The version number is the owner's. | NOT PLANNED | 59, 75, 76, 77, 78, 80, and every row from 58 to 80 DONE |

## How a dependency upgrade is queued

- Blast radius decides, not the version number. Measure before queuing: install the candidate in a scratch worktree, run `tsc`, Biome and the full suite, count what fails.
- A patch, minor or harmless major batches with the others: one commit each, one session.
- A major that breaks code, tests or tooling gets its own session.
- Two breaking majors never share a session, even on separate branches: each needs its own device proof, and a failure with two suspects costs more to diagnose than the two sessions save.
- A major blocked upstream is not queued until the blocker moves. The four `@babel` packages belong to row 18.
- One package per branch and per commit always, because `yarn.lock` is one resolved graph and two packages in a commit cannot be reverted apart.

## Waiting on the owner

A planning session may turn one of these into a plan only after the owner approves it in that session. Row 53 locked the qibla compass, and the four qibla items below wait until the owner unlocks or schedules it:

- The dashes approval page's open choices C2, C5 to C10 and C13.
- Android card PNG backgrounds stay, because `cornerRadius()` is a no-op below API 31. Revisit only if the 3T stops being the floor device.
- Redesign the hint drawing: Android draws a phone only after it has been waved, so the drawing must show a path through the air, not a twist. The motif ban list binds every future drawing on this sheet, the hint included: no compass rose or radiating rays, no hexagram or filled eight-point star, no pinwheel or square Kufic; a repeated-block motif must have all four mirror axes; colours from `COLORS.qibla` alone.
- Two heading levers are dead and must never be revived: the field-magnitude and dip check (a 10 uT offset swings the heading 30.8 degrees while passing gates of 10% on magnitude and 5 on dip, because a compass reads only the horizontal field), and hard-iron calibration harvested from a flat turn (geometrically impossible: a circle lies on infinitely many spheres, only a figure of eight determines the offset).
- Apply a one-line fix in `awaitNorth` for two cases that need the sheet opened twice with no close between. Three smaller findings closed with the lock.
- A heading watch can be stranded with the magnetometer armed, on every phone that reads `expo-location` and predates row 53.
- Comments in the qibla files name the owner, against the anonymity rules in `ai/AGENTS.md`.

## Files here

- Briefs: the `athan-next` skill in `.agents/skills/` (self-contained plan/execute/audit phases), with the `multica-cli` skill beside it for the board; started with `/athan-next`. `SDK58-PROGRAMME.md` holds the row 18 and D4 briefs.
- `TEMPLATE.md` fixes the shape of every plan. A plan folder is scaffolding: it is created at PLANNING and deleted at DONE, in the merge that lands the work.
- Surviving session folders: `27-silent-mode-bypass/FINDINGS.md` (cited by `shared/help.ts`), `39-localisation/` (rows 38 and 39) and `54-patches-and-copy/FINDINGS.md` (row 54). Beside this folder, `ai/prompts/` holds the two moonsighting prompts. Every other session's record lives in git history.

## Who changes a status, and who pushes

- A planning session sets PLANNING, READY, OWNER-LED, BLOCKED or NOT PLANNED, and fills Needs first.
- An execution session sets IN PROGRESS, EXECUTED, NEEDS REPLAN or BLOCKED. It commits and merges into `uat`, and never pushes.
- An audit session sets DONE for an EXECUTED row and never sets a row back to READY: it repairs what the executor got wrong itself. Auditing an unfinished plan leaves the status as it is, so the executor resumes its own plan.
- `uat` is the integration branch. Only planning and audit sessions push it, and only when every commit on `uat` that is not yet on `origin/uat` has been audited. A planning session that finds unaudited commits asks the owner to run the audit step first, unless it is replanning a NEEDS REPLAN row, which it does without pushing.
