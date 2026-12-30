# Plan 59: Prayer times release integration, Step 2

| Field | Value |
| --- | --- |
| Brief | ATHA-504, Step 2 of the folder ATHA-502: settle the working tree, the seven deleted build scripts |
| Planned at | `uat` d4fa617d8, version 2.54.11, 2026-12-30 |
| Planned by | The one session that plans, does and audits the row |
| Needs first | None. Row 58 is DONE. |
| Steps count | 3, in one commit |
| Device | None. The ticket orders no build in this step. |
| Owner decisions still needed | None. The owner delegated the choice: ADR-013 section M and its section J. |

## 1. Goal

Seven tracked files under `scripts/build/` are deleted on disk, and the deletion is unstaged. The directory is absent. The law's Commands section names three of the seven for every device build, so no documented build path exists today.

When DONE, `git status --short` prints nothing. The three scripts the law names exist at the paths it names, parse, and carry no identifier. `BUILD.md` describes the code of today. The choice stands on ATHA-504.

The owner notices the change at the first build: the command the law names runs again.

The owner's rules that apply, quoted:

- "Ask first: deleting non-empty files. The choice is the owner's. No build runs in this step." (ATHA-504, Constraints)
- "A session that finds a file breaking these rules fixes it and tells the owner." (`AGENTS.md`, the public repository)
- "Before any install to a phone the owner uses, run `aapt2 dump badging <apk> | grep "^package"` and stop if it is not the fleettest id (aapt2, never aapt, and check the tool exists first)." (`AGENTS.md`, Commands)

The owner's order of 2026-12-30 delegates the choice: the session works on its own and completes the tickets. The choice is the recommendation of ADR-013 section M.

## 2. Decisions

### 2.1 Taken

| What | Who | When | Where recorded |
| --- | --- | --- | --- |
| Restore the three scripts the law names, after a repair pass. Retire the three session files and the session check. Rewrite `BUILD.md`. | the owner, by delegation | 2026-12-30 | ADR-013 section M, ATHA-504 |
| The repair pass moves `aapt` to `aapt2`, by the law's own words | the session | 2026-12-30 | this plan, Step 1 |
| No build runs in this step. Each script's first proof build is Step 3's. | ATHA-504 | 2026-12-30 | this plan, section 7 |

### 2.2 The executor must not decide

| Situation | The exact question to the owner |
| --- | --- |
| A script needs a change beyond the seven repairs of Step 1 | None. Stop. Record the change in LOG.md and leave the script as it is. |
| The identifier gate refuses a line after the seven repairs | None. Stop. Rewrite that line without the shape. Never change the gate. |

## 3. Pre-flight

The script is `$TMPDIR/athan-503/preflight-59.sh`. Run it with `bash` at the start of execution. It makes six checks and prints one line for each:

1. The checkout sits on `uat`.
2. The tree holds the seven deletions and nothing else.
3. `origin/uat` is an ancestor of `HEAD`.
4. The version is 2.54.11 or higher.
5. No row is in flight.
6. Three anchors count 1: `build-ios.zsh` at HEAD holds one `TEAM=` line, the two Android scripts at HEAD hold one `EXPECTED_CERT=` line each.

The last line is `PREFLIGHT OK`.

## 4. Background the executor needs

| File | Read or changed | What it holds |
| --- | --- | --- |
| `scripts/build/build-prod.zsh` | restored, repaired | The local production Android build: its own detached worktree, `expo prebuild`, Gradle, a report. 136 lines at HEAD. |
| `scripts/build/build-mock.zsh` | restored, repaired | The mock Android build: the same shape, plus the mock copy and the mock date check. 211 lines at HEAD. |
| `scripts/build/build-ios.zsh` | restored, repaired | The iOS release build: prebuild, `pod install`, `xcodebuild`. 132 lines at HEAD. |
| `scripts/build/BUILD.md` | restored, rewritten | The build document of the mock build. |
| `scripts/build/build-mock-variant.zsh`, `build-mock-ramadan.zsh`, `devcheck.py` | retired | One-off files of two sessions. |
| `AGENTS.md`, Commands section | read | The law: three named scripts, both platforms in parallel, never two of one toolchain, `aapt2`. |
| `app.config.ts`, `.env.example` | read | The store ids arrive from the build environment. Nothing committed holds one. |
| `ai/adr/013/ADR.md`, section M | read | The facts of the seven files. |

The three scripts share one shape. Each builds in its own detached worktree under `$HOME/athan-build/worktrees/`, links the main checkout's `node_modules`, writes `.env` from `.env.example`, runs `expo prebuild`, then the platform toolchain. Each verifies the artefact and writes `<out>.build.txt`.

Three defects of the scripts at HEAD break the law of the public repository. Each is a literal identifier in a committed file: a team identifier, a project id and a certificate digest. Two more break the Commands section: the scripts check `aapt` where the law names `aapt2`, and the Android scripts refuse to start while the iOS build runs, where the law orders both platforms in parallel.

No test covers a script under `scripts/build/`. `yarn validate` gates the commit and reads none of them.

The obvious fix is wrong. `git checkout HEAD -- scripts/build/` restores all seven files as they stand, with the three identifiers. A commit of the seven deletions removes the three scripts the law names.

## 5. Design

The invariant, as one sentence a test can check: after the commit, `git ls-files scripts/build` prints exactly four names, and each of the three scripts passes `zsh -n`.

The alternatives rejected:

| Alternative | Reason rejected |
| --- | --- |
| Restore all seven files as they stand | Three identifiers stay in a public repository. Three files are one-offs of the API era. |
| Commit the deletion of all seven | The law names three of them. Step 24 loses its documented build. |
| Repair by hand, script by script | Seven repairs over three files with no record. A script with assertions names each repair and fails on a miss. |

The concurrency trace: one session, one checkout, one branch.

The design review, as a stranger:

| Gap | Closed by |
| --- | --- |
| Which lines hold the three identifiers? | Step 1 names each line by its shape, never by its value. |
| Who exports the three new variables at build time? | BUILD.md names them. The owner exports them from outside the repository, as `ATHAN_BUNDLE_ID` today. |
| Does a repair change what a build does? | Six repairs change text only. The seventh narrows the Android guard to Gradle, as the law orders. |
| Is `aapt2` present? | Yes: Android build-tools 37.0.0 holds it (LOG 58, the toolchain). |

## 6. Steps

The checklist:

- [ ] Step 1: restore and repair the three scripts.
- [ ] Step 2: retire the three session files and the session check.
- [ ] Step 3: rewrite `BUILD.md`.

### Step 1: restore and repair

- Anchor check: the pre-flight passes.
- Goal: three scripts at their law-named paths, with no identifier and with the law's tool names.
- Branch: `build/59-build-scripts`, from `uat`.
- Files: the three scripts.
- Red tests: none exist. Add none.
- Change contract, seven repairs:
  1. `build-ios.zsh`: the `TEAM=` line takes `$ATHAN_TEAM_ID`. Two guard lines at the top require `ATHAN_TEAM_ID` and `ATHAN_EAS_PROJECT_ID`.
  2. The two Android scripts: `EAS_ID=` takes `$ATHAN_EAS_PROJECT_ID`. Two guard lines at the top require it and `ATHAN_DEBUG_CERT_SHA256`.
  3. The two Android scripts: `EXPECTED_CERT=` takes `$ATHAN_DEBUG_CERT_SHA256`.
  4. `build-ios.zsh`: the inline `EXPO_EAS_PROJECT_ID=` takes `$ATHAN_EAS_PROJECT_ID`.
  5. The two Android scripts: `aapt` becomes `aapt2` at the existence check and at `dump badging`.
  6. The two Android scripts: the guard refuses another Gradle build only, not the iOS build.
  7. `build-mock.zsh`: the header names the mock window of `stores/timetable.ts`, not the API client, and cites `../BUILD.md`.
- Green run: `zsh -n` on each script, then `node scripts/check-identifiers.js --file <script>` on each.
- Break script: `git checkout uat -- scripts/build`.
- Done when: `zsh -n` prints nothing for each script and the gate passes on each.

### Step 2: retire

- Goal: the four one-off files leave the tree in this commit.
- Files: `build-mock-variant.zsh`, `build-mock-ramadan.zsh`, `devcheck.py`. Their deletion is already on disk.
- Done when: `git status --short` shows no ` D` row after the staging.

### Step 3: BUILD.md

- Goal: one build document for the code of today.
- Files: `scripts/build/BUILD.md`.
- Change contract: the three scripts, their inputs, their outputs, the parallel order of both platforms, the `aapt2` law, and the fleettest suffix.
- Done when: a reader builds from the document alone, and the document holds no identifier.

Version and commit for the three steps: one commit, version 2.54.12, subject `2.54.12 - chore(build): ATHA-504 Step 2 settles the working tree: three build scripts return repaired, four session files retire`. Merge: `git checkout uat && git merge --no-ff build/59-build-scripts -m "2.54.12 - merge: row 59 lands the repaired build scripts"`.

## 7. Device proof

None. The ticket orders no build in this step. Step 3 makes the first proof build with each script.

## 8. Records

The findings text, under its exact heading in `AUDIT.md`:

`## Findings`

The queue-row cell text the auditor applies on PASS: `DONE`.

The comment on ATHA-504: the choice by delegation, the seven repairs, and the three variables the owner exports from now on.

## 9. Push

None by the executor. The audit pushes after a PASS.

## 10. When something goes wrong

| Symptom | Cause | The fix |
| --- | --- | --- |
| `zsh -n` prints an error | A repair broke the syntax | Restore the file from HEAD and apply the repairs again from the script. |
| The gate refuses a line | A shape stayed | Rewrite the line. Never change the gate. |
| `DISCIPLINE FAIL` | A number was taken | Fetch `origin`, then take the next free patch. |

The restore list: Step 1 and Step 3 restore from `uat`. Step 2 has nothing to restore: the files are already absent on disk.

## 11. Subagents

None.

## 12. Report to the owner

Plain sentences on what changed: the choice by delegation, the seven repairs, the three new variables, and the first proof build at Step 3.
