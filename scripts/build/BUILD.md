# Building Athan: the three device build scripts

Three scripts build the app on this machine. Each one builds in its own detached worktree under `$HOME/athan-build/worktrees/`, so the main checkout's tree, index and branches stay untouched. No script fetches, and no script calls EAS.

| Script | What it builds | Usage |
| --- | --- | --- |
| `build-prod.zsh` | The local production Android APK. It serves the baked timetable. | `zsh scripts/build/build-prod.zsh <commit-or-branch> <out.apk>` |
| `build-mock.zsh` | A mock Android APK. It serves the mock window of one mocks file. | `zsh scripts/build/build-mock.zsh <commit-or-branch> <mocks-file> <out.apk>` |
| `build-ios.zsh` | An iOS release build, for a device or for a simulator. | `zsh scripts/build/build-ios.zsh <commit-or-branch> <out.app> <local or prod>` |

A script exits non-zero with `BUILD-<NAME> FAILED: <reason>` on any failed step. On success it prints `BUILD-<NAME> OK` with a report, and writes the same report to `<out>.build.txt`.

## What each script does

1. It resolves the ref to a commit. Local refs only: a branch name resolves to where it points now.
2. It creates its worktree at the commit, or moves the worktree there. A worktree with tracked changes refuses the move.
3. It links the main checkout's `node_modules` when the two `yarn.lock` files are identical. `build-mock.zsh` installs its own when they differ.
4. It writes the worktree's `.env` from the committed `.env.example`, without the lines that the script injects.
5. It runs `expo prebuild`, then the toolchain: Gradle on Android, `pod install` and `xcodebuild` on iOS. `build-mock.zsh` adds `--clean` when a prebuild input changed since the last build. The other two scripts always add it.
6. It verifies the artefact and writes the report.

## The inputs from outside the repository

No identifier is committed. Each script requires its inputs in its environment and stops when one is absent.

| Variable | What it holds | The scripts that need it |
| --- | --- | --- |
| `ATHAN_BUNDLE_ID` | The bundle id. On Android it is also the package. | All three |
| `ATHAN_EAS_PROJECT_ID` | The project id that prebuild writes into the native project | All three |
| `ATHAN_TEAM_ID` | The signing team | `build-ios.zsh`, for a device build |
| `ATHAN_DEBUG_CERT_SHA256` | The SHA-256 digest of the debug certificate that signs the owner's installed build | The two Android scripts |

| Variable | What it overrides | Default |
| --- | --- | --- |
| `IOS_DEST` | The `xcodebuild` destination | `generic/platform=iOS`. A simulator destination, for example `platform=iOS Simulator,id=<SIMULATOR_UDID>`, skips signing. |
| `IOS_SUFFIX` | A suffix on the bundle id and the app group, so the build installs beside the store app | None |
| `MOCK_WT`, `PROD_WT`, `IOS_WT` | The worktree path | `$HOME/athan-build/worktrees/<name>-build` |
| `MOCK_ARCHS`, `PROD_ARCHS` | The Android ABI list | `arm64-v8a` |

## The law of a build

`AGENTS.md`, Commands, binds every build:

- Every build compiles both platforms, iOS and Android. Start the Android script and the iOS script at the same time. Gradle and Xcode do not collide.
- Never run two scripts of one toolchain at once. Two Gradle runs collide on the build dirs under the shared `node_modules`. Each Android script refuses to start while another Gradle build runs.
- Before any install to a phone the owner uses, run `aapt2 dump badging <apk> | grep "^package"`. Stop if the package is not the fleettest id. Use `aapt2`, never `aapt`.
- A genuine `.fleettest` install exports its suffix inside its own prebuild and build: `IOS_SUFFIX=fleettest zsh scripts/build/build-ios.zsh ...`. Never pass the suffix as an argument.
- After any install, assert that User 0 alone carries the app: `adb -s <serial> shell dumpsys package <pkg> | grep '^    User '`. A second user takes a parallel copy. Remove it with `adb -s <serial> shell pm uninstall --user <n> <pkg>`.

## What each script verifies

| Script | The checks on the artefact |
| --- | --- |
| `build-prod.zsh` | The package, the `versionCode` and the `versionName` through `aapt2`. The signer digest through `apksigner`. The bundle is Hermes bytecode and holds no retired API domain. The APK holds the 223,548-byte timetable artifact. |
| `build-mock.zsh` | The same package, version and signer checks. The bundle is Hermes bytecode and holds every date of the mocks file. |
| `build-ios.zsh` | The bundle id, with its suffix where one is set. The report carries the display name and the version. |

## The outputs

- The artefact at `<out>`.
- The report at `<out>.build.txt`.
- The logs at `<out dir>/logs/<name>.*.log`.

The output path and the worktree path must not be under `/tmp` or inside the repository.

## Mock builds and production builds

- A mock build sets `EXPO_PUBLIC_ENV=local`. `stores/timetable.ts` then serves the mock window of `mocks/minutes.ts`. `stores/database.ts` opens `athan-storage-dev`, never the owner's storage.
- A production build sets `EXPO_PUBLIC_ENV=prod`. It serves the baked timetable artifact.
- On iOS the third argument picks the two: `local` or `prod`.
- Both Android scripts keep `versionCode 1000000` and sign with the debug keystore, so `adb install -r` replaces the owner's local build and keeps the app's data.
