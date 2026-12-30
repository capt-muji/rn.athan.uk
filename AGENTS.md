# AGENTS.md - Athan.uk

Rules for this repository. The global AGENTS.md owns writing, comments, evidence, delegation
and session hygiene. This file carries only what is specific to Athan.uk.

## Load at the start of every session

1. This file.
2. `opencode.json` (repo root): which MCP servers are wired and enabled.
3. `.agents/skills/`: `multica-cli` (the official Multica CLI skill; `BOARD-ATHAN.md`
   beside it holds this board's columns, keys and discipline), `athan-next` (the
   session-queue driver), `language-wave`, `writing-for-agents`. Load the matching
   skill instead of working from memory.

## Writing standard

ASD-STE100 (Simplified Technical English, Issue 9) binds every text an agent
writes here (owner order 2026-12-30): replies, tickets and comments on the
board, `PLAN.md`, `LOG.md`, `AUDIT.md`, ADRs, the README and other documents,
commit subjects and code comments. The global AGENTS.md carries the full
rules. The rules that bind most stand here so that they hold in any harness:

- One word has one meaning, and one thing has one name. Technical names and
  technical verbs of this repository are approved (the read point, the queue
  row, the mock build).
- Verbs: the infinitive, the imperative, the simple present, the simple
  past, the simple future with "will". Modals: "can", "must", "will" only.
  No "-ing" form as a verb. Active voice.
- An instruction uses the imperative, gives one instruction and has a
  maximum of 20 words. A description has a maximum of 25 words. A paragraph
  has a maximum of six sentences and one topic.
- Keep the articles. A noun cluster has a maximum of three words. Put a
  condition first. Spelling is American English.
- ASCII punctuation. No contraction, no idiom, no closer, no emphasis word.

Exceptions, verbatim: quoted output, code, paths, diffs, identifiers,
user-facing copy (it follows the locale catalog and the owner's approved
wording) and quoted owner words. A typed commit subject keeps its type and
its ticket key (`fix(widgets): ATHA-501 ...`). History is not rewritten: a
passage comes into the standard when a session edits it for another reason.

## Tool routing

Reach for these without being asked.

| Work | Route to |
|---|---|
| Drive the simulator: tap, type, scroll, snapshot | `agent-device` |
| Author or run a flow | `maestro` CLI, flows in `e2e/flows/*.yaml` (the scripts and flows drive, the maestro server is the interactive fallback) |
| iOS build / simulator | `xcodebuildmcp` |
| Expo project brief, dev-server smoke loop | `npx @expo/agent-cli status` / `smoke --ios` |
| Expo dev-server session tables | `npx expo command:ps` / `command:events` |
| Expo/EAS API question | the matching `expo-*` / `eas-*` skill |
| Code structure query | `codegraph` (see the block at the end) |
| "Are alarms armed?" | `yarn check:device` |
| Animation smoothness, 30fps floor | `e2e/scripts/frame-audit.sh` |
| Perf regression vs baseline | `e2e/scripts/baseline-compare.sh e2e/flows/<flow>.yaml` |
| Read or move a ticket on the board | `multica` CLI (see Workflow) |
| OCR an image or PDF (posters, charts, scans) | `$HOME/repos/prayer-times/tools/ocr/ocr` (macOS Vision; `ocr <file> [page-limit]`) |

Scripts measure. The `vision` subagent interprets.

## Workflow

The board is the tickets: the owner's self-hosted Multica (API on the home server, `SERVER_LAN_IP:3011`)
(browser front `https://kan.chabu.me`), driven through the `multica` CLI, which is
installed and configured entirely by `~/.multica/config.json` (server URL, app URL and
PAT together; the CLI never needs `MULTICA_PAT`). This repository's tickets live in the
`athan` workspace (identifier `ATHA-`), and the CLI's default workspace is the OTHER
repository's: every board command from here passes
`--workspace-id c2a08125-e1ec-464f-862c-607c1f26fb89`. Read
`.agents/skills/multica-cli/SKILL.md` and its companion `BOARD-ATHAN.md` before touching
the board: they hold the eleven columns, their keys and the discipline. Entry to a run is
`/athan-next`. The self-hosted Multica is the board of record; the old itsaplan board is
gone and nothing in this repository speaks to it.

## Product

Athan.uk: Muslim prayer times for London with a real-time countdown, offline support,
customisable athan notifications, home-screen and lock-screen widgets, and a qibla finder.
London-only, no accounts, no cloud sync. Invariants: the baked London Unified Prayer Timetable artifact
(2026-2076, stores/timetable.ts) is the source of truth for prayer times, the app works fully
offline from install, and notifications fire on time while backgrounded.

**Alarm times read what the build carries.** A production build (local or store) serves the
baked artifact's times. A mock build serves the mock data, whose prayers sit either side of launch.
The owner installs both kinds on the phones, so read an alarm reading against the build that
produced it. Everything else in `check:device` is build-agnostic.

## The repository is public to the whole world

- Placeholders for every person- or device-specific value: `3T_SERIAL`, `X8_SERIAL`,
  `S23_SERIAL`, `8T_SERIAL`, `IPHONE_UDID`, `SIMULATOR_UDID`, `TEAM_ID`, `CERT_TEAM_ID`,
  `PHONE_ADDRESS`, `WIFI_NAME`, and `$HOME/...` for home paths. A shortened identifier is
  still an identifier.
- Never write a position, an address or a place name a phone or geocoder reported. Use the
  fixture positions the tests carry. Describe a measurement as indoors, outdoors, one room,
  another room.
- Never commit a device screenshot or recording. Transcribe what was read.
- Write what the owner decided, not how the owner said it. Quote the owner only where the
  exact words are the specification.
- The owner is the owner: never a gendered pronoun for the owner in any record, prose,
  comment, ticket, plan or log.
- A session that finds a file breaking these rules fixes it and tells the owner.

## Supervision

Every parent owns its children; no agent waits on a reply. The law binds every agent at
every depth - the lead, each lane, each executor, reviewer, griller, any agent deployed:
whoever deploys a child owns the whole subtree beneath it, and every dispatch prompt
carries this block so the duty travels. While any descendant runs, the parent checks the
session DB (`~/.local/share/opencode/opencode.db`, `MAX(time_created)` per `session_id`
in `session_message`) every 5 minutes, in the background - a `sleep 300` shell that
reads the subtree and reports, never a blocking wait in the parent's own turn - across
the WHOLE subtree, its children, their children, to the leaves, matched by the work's
name (`LIKE '%<ticket or step>%'`). Idle is legal only while some descendant is
progressing: liveness is judged at the deepest active node of a chain. A chain whose
every node is quiet past its work's explanation (a build ~15 min, a capture ~5 min) is
walked to its deepest dead node and respawned from its ticket that same minute.
Completion notifications are courtesy, never the mechanism (owner order 2026-10-31;
cadence 5-minute background checks, owner order 2026-10-31 later the same day).

## Hard rules

- OCR is local and free: every image and PDF is read with the macOS Vision binary above,
  never with a model-vision pass, because model OCR spends quota and misses coverage. The
  binary ships the Vision fast level: the accurate level hangs in plain CLI processes on this
  host. A capture whose text has not been extracted is an open item, never a finished one.
- Posture is aggressive: fix and report. Update the README when a change adds a user-facing
  feature.
- The iPhone Duo is banned from all work: no Duo-specific change, measurement, pose or build
  unless the owner files a ticket naming it (owner order 2026-10-21).
- EAS builds only under an explicit owner order for a production release (owner order
  2026-11-16: production builds and store submits run on EAS from main). Development builds
  stay local. Ad-hoc EAS use stays read-only: reading `EXPO_PUBLIC_ENV` is the permitted use,
  never build or push on your own initiative.
- Never recreate `releases.json` or any hand-edited release file. Store versions come from
  iTunes Lookup (iOS) and the in-app updates API (Android).
- Code is the documentation: MD files go stale and history lives in git. Only an artefact
  still cited by shipped code or config survives, named in its ticket.
- Version bump on every commit: `package.json`, `app.json` and `android/app/build.gradle`
  together, patch by default, minor when the commit subject is typed `feat`, patch resets at
  a minor. Majors are the owner's alone, behind a recorded order and an entry in
  `scripts/version-major-allowlist.json`. Fetch `origin` first: concurrent sessions have
  taken the same number twice. Bump `app.json` first, then prebuild, then build.
- Qibla is locked: never draw a heading the phone has not vouched for. Android draws only
  Google's fused sensor behind a forced wave, iPhone inside its reported accuracy cone. No
  invented constant, no tuned offset, no per-location calibration, ever.
- Never substitute prayer times: no copying yesterday or tomorrow, no averaging, no
  synthesised value.
- Visuals are settled: fixes change behaviour only. Touch no pixel without the owner's say.
- Animated components first-frame in their settled state. Only value changes animate.
- Tests never read the real clock: mock time before building any seed.
- Full unit coverage of every line a change touches, red before green, mutation pass on
  guarded logic.
- No `npx expo install --fix`: it would roll back the packages this repo runs ahead of
  Expo's pins on purpose. Name every package when upgrading.
- No `console.log` (use the Pino logger), no secrets in git, no edits to `node_modules`, no
  removing failing tests, no CI changes, no shell-script workarounds for blocked commands.
- Upstream posts carry strict anonymity and the PR shape What, Why, How, Testing, with
  intent labels (`suggestion:`, `question:`, `nitpick:`) in review.
- The /handoff document is owner-invoked only: agents never call `handoff_write` and never
  produce a handoff document; context percentage is never a trigger for one. Ask the owner
  to run /handoff.
- Ask first: installing dependencies, deleting non-empty files, MMKV schema keys,
  notification scheduling logic, `app.json` and `eas.json`.
- Before measuring anything, read `e2e/README.md`: its Gotchas section documents Metro's
  env-blindness and the dev-env confound, and each one cost real time.

## Invariants

- Stack: Jotai state, MMKV storage, Reanimated animation, Expo Router. `@expo/ui` stays
  inside widget layouts. No nested calls as parameters. `useExhaustiveDependencies` is
  disabled only per line, with a reason.
- Prayer times: true UTC instants. Calendar days follow `PRAYER_TIMEZONE`
  (`Europe/London`). A prayer's moment is its row's `datetime`. Extras night times are
  computed from Maghrib and Fajr, never stored. The countdown rounds up (0 seconds never
  displays) and carries no `Platform` check. The Extras order is canonical.
- Notifications: candidates arm whole, in time order, against the 64-request budget, never
  a day count. A reminder never outruns its athan. Channel sound, audio attributes and
  importance are frozen at creation: a new generation means new channel ids and one-time
  legacy deletion. Never: microphone permission, in-app alarm observability
  (`yarn check:device` is it), notification library swap.
- Widgets: the runtime is not React. Modules are statically imported, props are JSON-only
  with a schema version and a `props == null` guard, timeline entries stay within the iOS
  budget. `expo-widgets` and `@expo/ui` are pinned exact. Run the widget runtime load suite
  after any install.

## Commands

- `yarn validate` before calling anything done. `yarn format` for fixes. `yarn test:tz` for
  date work.
- Device builds go through `scripts/build/build-prod.zsh`,
  `scripts/build/build-mock.zsh` and `scripts/build/build-ios.zsh`, never two of the
  SAME toolchain at once (two
  Gradle runs collide on the shared node_modules build dirs; Gradle and Xcode do not).
  Every build compiles BOTH platforms - iOS and Android - and launches both compilers in
  PARALLEL, never queued one after the other: the codebase is shared, so every build must
  prove the other platform unbroken, and the owner's standing order (2026-10-25) is that a
  one-platform build never happens, even when the change seems platform-specific. Before
  any install to a phone the owner uses, run `aapt2 dump badging <apk> | grep "^package"`
  and stop if it is not the fleettest id (aapt2, never aapt, and check the tool exists
  first). A genuine `.fleettest` install needs the suffix exported inside its own prebuild
  and build, never passed to it. After any install, assert the app is installed for User 0
  alone: `adb -s <serial> shell dumpsys package <pkg> | grep '^    User '` - Samsung's Dual
  Messenger user (95 on the S23) takes a parallel copy that reads as a second app; strip it
  with `adb -s <serial> shell pm uninstall --user <n> <pkg>` until exactly one user carries
  the app.
- Maestro needs `export PATH="$HOME/.maestro/bin:$PATH"`.

## Device testing

- Read the device atlas (`e2e/device-atlas-<model>.md`) before driving a phone: measure a
  screen once, write it back, replay after.
- A screenshot reaches a screen. It never proves what is on one: a records claim needs a
  logcat line or a dump.
- `@expo/agent-cli`: the routed reads only: `status`, `smoke --ios`, `doctor`, `typecheck`,
  `docs:sync`, `docs:search`. Never `--eas` (it starts a paid simulator session), `deploy`,
  `agents:setup`, `skills:sync`, `skills:clean`, `install`, `new`, `feedback`,
  `login`/`logout`/`register`/`whoami`, `status --explain` (an EAS service query),
  `--device` (it launches or binds a phone), and never `smoke --android` while a phone is
  connected.

## Worktrees

Verify a leftover branch is merged before deleting it. The build worktrees under
`$HOME/athan-build/worktrees/` are build caches, detached and branchless. They stay.

<!-- CODEGRAPH_START -->
## CodeGraph

Reach for `codegraph_explore` (or `codegraph explore "<query>"` in the shell) before grep,
find or file reads when locating or understanding code in this indexed repository.
<!-- CODEGRAPH_END -->
