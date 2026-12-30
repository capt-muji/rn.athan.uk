# Plan 58: Prayer times release integration, Step 1

| Field | Value |
| --- | --- |
| Brief | ATHA-503, Step 1 of the folder ATHA-502: the design record, the ten owner decisions and the queue rows |
| Planned at | `uat` 4227fd254, version 2.54.8, 2026-12-30 |
| Planned by | The one session that plans, does and audits the row |
| Needs first | None. Row 58 is the only row in flight. |
| Steps count | 3, in one commit |
| Device | None. The step changes no product code. |
| Owner decisions still needed | The ten of ATHA-502 section 7 (section 2.2) |

## 1. Goal

The application is London-only and no design record exists for the release integration. The ten owner decisions have no answer. The queue holds row 58 alone: Steps 2 to 24 have no rows.

When DONE, `ai/adr/013/ADR.md` names each of the ten decisions with the owner's answer and its date. `ai/plans/README.md` carries one row per step from 2 to 24 with Needs first. Row 42 points at the handoff spec and at the design record. A stranger plans Step 2 from the ADR without a question. `yarn validate` passes and the commit carries its version bump.

The owner notices the change in two places. The queue shows rows 58 to 81. Section J of the ADR lists each decision with its options, one recommendation and its cost.

The owner's rules that apply, quoted:

- "No product code changes. No new dependency. Visuals are settled, so this step changes no pixel. Every decision is the owner's." (ATHA-503, Constraints)
- "Take no decision for me." (owner order 2026-12-30)
- "In that repository, read only the four sources that ATHA-502 section 1 names. Write nothing there." (owner order 2026-12-30)
- "Do not start ATHA-504." (owner order 2026-12-30)

The owner then ordered the session to work on its own and to ask nothing (owner order 2026-12-30, the same message). The two orders stand together: the session writes each decision and asks none.

## 2. Decisions

### 2.1 Taken

| What | Who | When | Where recorded |
| --- | --- | --- | --- |
| The queue settlement: rows 25 and 56 SUPERSEDED, rows 38 and 55 BLOCKED, row 42 re-pointed, row 58 added | the owner | 2026-12-30 | commit 4227fd254 |
| AGENTS.md committed alone with its version bump | the owner | 2026-12-30 | commit ca738b5ec |
| The session asks no question and works on its own | the owner | 2026-12-30 | this table |
| Each decision gets its options, one recommendation and its cost. No answer reads as the owner's. | the session | 2026-12-30 | section 2.2 |
| With the owner's answers open, the row ends BLOCKED | the session | 2026-12-30 | section 8 |
| `node_modules` came back through a frozen install. No package was added. | the session | 2026-12-30 | LOG.md |

### 2.2 The executor must not decide

The ten decisions of ATHA-502 section 7 are the owner's. Execution writes each one in section J of the ADR. Each one has five parts: the question, the options with their cost, one recommendation, the working answer and the step that consumes it first. The answer field of each one reads "open".

The session does not ask the ten questions, by the owner's order. They wait in the ADR and in the handoff.

Three situations stop work:

| Situation | The action |
| --- | --- |
| A passage of the ADR needs a release byte, a position, a publisher's URL or one line's record | Stop. Rewrite the passage with the aggregate figure. |
| The ADR needs a fact that the four sources do not hold | Stop. Record the fact as a programme-side ticket (ADR section K). Read nothing else there. |
| A later step is about to build on an open answer | Stop. The Needs first of that row names row 58 DONE. |

## 3. Pre-flight

The script is `$TMPDIR/athan-503/preflight-58.sh`. Run it with `bash` from any directory at the start of execution, after the planning commit. Before that commit the plan folder is untracked and the second check fails. The script makes seven checks and prints one line for each:

1. The checkout sits on `uat`.
2. The tree holds the seven deletions of Step 2 and nothing else.
3. `origin/uat` is an ancestor of `HEAD`.
4. The version is 2.54.8 or higher.
5. Row 58 is the only row in flight.
6. Seven anchors each count 1 or 0 as the script names them.
7. `node_modules/.bin/tsc` exists, so the gates can run.

The last line is `PREFLIGHT OK`. Any other last line is a stop.

## 4. Background the executor needs

| File | Read or changed | What it holds |
| --- | --- | --- |
| `ai/plans/README.md` | changed | The queue. Row 58 changes its status. Rows 59 to 81 are new. Row 42 gains the design record pointer. |
| `ai/adr/013/ADR.md` | new | The design record. |
| `ai/adr/012/ADR.md` | read | The shape of an ADR: the header fields, Context, Decision, Consequences, Alternatives Considered, Revision History. |
| `ai/plans/TEMPLATE.md` | read | The shape of a plan. |
| `stores/timetable.ts` | read | The read point `getTimetableDay(date)`. It answers a day record or null. |
| `shared/prayer.ts` | read | The two readers that carry every list to the read point. |
| `shared/constants.ts` | read | `PRAYER_TIMEZONE`, one zone for the whole application. |
| `shared/time.ts`, `shared/fasting.ts`, `components/sheets/screens/FastingCard.tsx` | read | The seven production sites that read the zone. |
| `device/qibla.ts` | read | The permission question and the position read. |
| `shared/flags.ts`, `app.config.ts`, `.env.example`, `eas.json` | read | The flag pattern and the build profiles. |
| `package.json`, `jest.config.js`, `plugins/androidWidgetAssets.js` | read | The dependencies, the two test projects and the asset copy at prebuild. |
| `scripts/build/*` at HEAD | read | The seven deleted files, for the facts of Step 2. |
| The four sources of ATHA-502 section 1 | read only | The handoff spec, the release record, the programme's law and the release. |

The pieces interact through one seam. The ADR is the contract of Steps 2 to 24. Each queue row cites its board ticket and the ADR. A later session plans a step from the row, the ticket and the ADR, and never from this plan folder.

No test covers a file under `ai/`. `yarn validate` gates each commit: 262 suites and 8259 tests at 100 percent coverage, measured at 4227fd254.

The obvious fix is wrong. The fix is to write each recommended answer as the owner's answer and to set DONE. That writes ten answers the owner never gave, and the audit then passes a false record.

## 5. Design

The invariant, as one sentence a test can check: each commit of the row changes only paths under `ai/` and the three version files.

The check: `git diff --name-only 4227fd254..HEAD` prints paths that match `^ai/` or name `package.json`, `app.json` or `shared/whatsNew.ts`.

The alternatives rejected:

| Alternative | Reason rejected |
| --- | --- |
| Take the ten recommended answers as the owner's | The record becomes false. The owner wrote "Take no decision for me." |
| Stop before any writing, because the owner is absent | The owner returns to an empty row. The ADR, the rows and the recommendations need no answer. |
| Ask the ten questions with the question tool | The owner ordered no questions. |
| Start Step 2 after the ADR | The owner wrote "Do not start ATHA-504." |

The concurrency trace: one session, one checkout, one branch at a time. The board moves with `--no-start`, so no agent run starts there.

The design review, as a stranger who must build this without a question. Each gap found is closed in this plan or in the ADR:

| Gap | Closed by |
| --- | --- |
| Where do the ten answers come from with the owner absent? | Section 2.2 and section 8: the answers stay open and the row ends BLOCKED. |
| Can a later session build on an open answer? | No. Each consuming row names row 58 DONE in Needs first. The ADR marks each working answer as open. |
| Can a stranger plan Step 2? | ADR section M: the seven files, their state at HEAD and the options with their costs. |
| What does the auditor check? | The acceptance list of ATHA-503 and the invariant of this section. |
| Does the ADR leak the programme's data into a public repository? | Aggregate figures only. No position, no publisher URL, no line record. The identifier gate runs on the file before the commit. |
| Do rows 59 to 81 collide with an order number? | The writer asserts one row per order number over the whole queue. |
| What if the owner answers during the row? | Section 2.2: the answer and its date go into section J, and the row goes on to EXECUTED. |

## 6. Steps

The checklist:

- [ ] Step 1: write `ai/adr/013/ADR.md`.
- [ ] Step 2: add rows 59 to 81, set row 58 and re-point row 42.
- [ ] Step 3: write `LOG.md`.

### Step 1: the design record

- Anchor check: the pre-flight passes.
- Goal: one ADR from which a stranger plans Step 2 without a question.
- Branch: `docs/58-release-design`, from `uat` at 4227fd254.
- Files: `ai/adr/013/ADR.md`.
- Red tests: none exist for `ai/`. Add none.
- Change contract: the ADR carries sections A to M. A: the limits. B: the module layout. C: the path of the release. D: the serving ladder. E: the label vocabulary. F: the zone of a place. G: the engine of the computed fallback. H: the test strategy. I: the roll-out. J: the ten decisions. K: the programme-side tickets. L: the queue rows and the stage barrier. M: the facts of Step 2.
- Green run: `node scripts/check-identifiers.js --file ai/adr/013/ADR.md`, then `yarn validate`.
- Break script: `git checkout uat -- . && git clean -fd ai/adr/013` returns to the planned state.
- Done when: each of the ten decisions carries its question, its options with their cost, one recommendation, the open answer and the consuming step. Section M names each of the seven files.

### Step 2: the queue rows

- Anchor check: row 58 exists once, row 59 does not exist.
- Goal: one row per step from 2 to 24, each with Needs first, and one status that tells the truth.
- Branch: the same.
- Files: `ai/plans/README.md`.
- Red tests: none exist. Add none.
- Change contract: rows 59 to 81 in step order, in the open table. Each brief names its board ticket and the ADR. Rows 70 and 79 read BLOCKED on a programme change. Row 58 reads its true status. Row 42 names `ai/adr/013/ADR.md`.
- Green run: the row-count assertion, the identifier gate on the file, then `yarn validate`.
- Break script: `git checkout uat -- ai/plans/README.md`.
- Done when: 24 rows from 58 to 81 exist, each order number once, and no second row is in flight.

### Step 3: the log

- Goal: `LOG.md` records what ran, with each command and its result.
- Files: `LOG.md` in this folder.
- Done when: a reader finds every measurement of the ADR in the log with its command.

Version and commit for the three steps: one commit on the branch, version 2.54.10, subject `2.54.10 - docs(adr): ATHA-503 Step 1 writes the design record and the queue rows`. The queue rows cite the ADR, so the three steps land together.

Review: read the diff as a stranger before the merge. Merge: `git checkout uat && git merge --no-ff docs/58-release-design -m "2.54.10 - merge: row 58 lands its design record and queue rows"`.

## 7. Device proof

None. The step changes no product code, so no build and no device can show a change.

## 8. Records

The findings text, under its exact heading in `AUDIT.md`:

`## Findings`

The queue-row cell text the auditor applies. With the owner's ten answers stamped in section J:

`DONE`

Without them:

`BLOCKED 2026-12-30: the design record and rows 59 to 81 are written and audited. The ten owner decisions of ATHA-502 section 7 carry options, one recommendation and a cost each, in `ai/adr/013/ADR.md` section J. The row goes EXECUTED, then DONE, when the owner confirms or changes the ten answers`

The docs commit message: section 6, Step 3.

## 9. Push

None. The row is not DONE, and the audit session pushes only after a PASS.

## 10. When something goes wrong

| Symptom | Cause | The fix |
| --- | --- | --- |
| The commit hook dies in an unrelated suite | A jest worker fault | Run the commit again once. If the suite fails again, stop and record the suite in LOG.md. |
| `DISCIPLINE FAIL ... not a single class step` | Two commits took one number | Fetch `origin`, then take the next free patch. |
| The identifier gate refuses a passage | A shape the repository does not carry | Rewrite the passage. Never change the gate. |
| A board move fails | The board is unreachable | Retry once. Then record the move as open in the handoff. |
| The owner answers mid-row | The owner returned | Write each answer and its date in section J. Continue to EXECUTED and the audit. |

The restore list per step: Step 1 deletes `ai/adr/013/`. Step 2 restores `ai/plans/README.md` from `uat`. Step 3 deletes `LOG.md`.

## 11. Subagents

None.

## 12. Report to the owner

Plain sentences on what changed and what was proven. The ten decisions, each with one recommendation and its cost. The progress table. The four-line handoff.
