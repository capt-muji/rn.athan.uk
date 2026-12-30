# Log 59

One file, in the order of the session. Each entry names the command and prints what it printed.

## 2026-12-30

### The planning

- `uat` stood at d4fa617d8, version 2.54.11, with row 58 DONE.
- `multica issue status ATHA-504 planning_2 --no-start --workspace-id <athan>` printed `Issue ATHA-504 status changed to planning_2.`
- The plan landed with row 59 READY. The commit is cd2442d55 at 2.54.12.

### The pre-flight

- The first run of `bash $TMPDIR/athan-503/preflight-59.sh` printed `PREFLIGHT FAIL: anchor: aapt dump in build-prod.zsh`. The anchor was wrong: its pattern also matched the existence check of `aapt`, so it counted two lines. The scripts were as expected.
- The second run printed seven `ok:` lines and `PREFLIGHT OK`.

### The branch and the board

- `git checkout -q -b build/59-build-scripts uat`.
- `multica issue status ATHA-504 in_progress --no-start --workspace-id <athan>` printed `Issue ATHA-504 status changed to in_progress.`

### Step 1: restore and repair

- `git checkout HEAD -- scripts/build/build-prod.zsh scripts/build/build-mock.zsh scripts/build/build-ios.zsh` brought the three files back.
- `python3 -I $TMPDIR/athan-503/repair_build_scripts.py <repo>` printed:

```
build-prod.zsh repaired: 6
build-mock.zsh repaired: 6
build-ios.zsh repaired: 3
build-mock.zsh repaired: 2
no identifier shape and no bare aapt remains in the three scripts
```

- `zsh -n scripts/build/<script>` for each of the three printed nothing. The three parse.
- `node scripts/check-identifiers.js --file scripts/build/<script>` for each of the three printed no refusal. The private list is absent on this machine, so the gate checked shapes only.
- `git diff -- scripts/build/build-prod.zsh scripts/build/build-mock.zsh scripts/build/build-ios.zsh` shows the repairs and nothing else. `git diff --stat` on the three files printed `3 files changed, 22 insertions(+), 17 deletions(-)`.

### Step 2: retire

- `git rm -q scripts/build/build-mock-variant.zsh scripts/build/build-mock-ramadan.zsh scripts/build/devcheck.py` recorded the three deletions. They were already absent on disk.
- `ls scripts/build/` printed `BUILD.md build-ios.zsh build-mock.zsh build-prod.zsh`.

### Step 3: BUILD.md

- `scripts/build/BUILD.md` is new text. Every claim in it comes from the three scripts, read whole at HEAD before the repairs.
- One claim needed a read of the code: `grep -n "storage-dev" stores/database.ts` printed line 26, `const DATABASE_ID = isProd() || isPreview() ? 'athan-storage' : 'athan-storage-dev';`.

### The choice and its source

- The owner delegated the choice on 2026-12-30, by the order to work on its own and to complete the tickets. The choice is the recommendation of ADR-013 section M.
- No build ran in this step, by ATHA-504. Each script's first proof build is Step 3's.
- From this commit on, the owner exports three variables before a build: `ATHAN_TEAM_ID`, `ATHAN_EAS_PROJECT_ID` and `ATHAN_DEBUG_CERT_SHA256`. Their values were in the three scripts at HEAD and are in git history. They are not reproduced here.
