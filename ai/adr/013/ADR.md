# ADR-013: The prayer-times release integration (the design record of Step 1)

**Status:** Accepted by delegation on 2026-12-30. Section J carries the ten owner decisions. Each answer is the recommendation, taken under the owner's order to work autonomously. The public push of the release's bytes waits for the owner's explicit word.
**Date:** 2026-12-30
**Decision Makers:** the owner. The owner delegated the ten decisions of section J to the session (order of 2026-12-30, later that day).
**Source:** the board folder ATHA-502, its child ATHA-503, and the prayer-times programme's handoff spec (`$HOME/repos/prayer-times/docs/bake/HANDOFF.md`)

---

## Context

The application serves London only. `getTimetableDay(date)` in `stores/timetable.ts` is the one read point. It answers a day record or null. Every reader reaches it through `shared/prayer.ts`, `stores/sync.ts` and `stores/bootstrap.ts`. `PRAYER_TIMEZONE` in `shared/constants.ts` fixes one zone for the whole application. Its production readers are five sites in `shared/time.ts`, one in `shared/fasting.ts` and one in `components/sheets/screens/FastingCard.tsx`.

The prayer-times programme baked the offline release r20261221. The handoff spec is its contract. The application reads no network for prayer times, and the campaign that gathered the data is closed.

Facts of the release, measured on 2026-12-30 against the files themselves:

| Fact | Figure |
| --- | --- |
| Manifest | 48,410 bytes. Its sha256 equals the release record's pin `c34f82115242d568911990d9a97d78760066e2dd07ee89a1c2dbc63dde5c46ae`. |
| Files | 64: the manifest, 25 bundles, 13 cells sidecars, 25 fixtures. 22,682,184 bytes in all. |
| Shipping set, without the fixtures | 18,925,686 bytes. The fixtures hold 3,756,498 bytes. |
| Rows | 240: 25 covered and 215 uncovered. 240 distinct country codes. |
| Recipe entries | 206 over 196 distinct recipe ids. 1,412 place entries. |
| Engines | `astronomy-engine/1` on 146 entries, `noaa-lp/1` on 59, `publisher-meeus/1` on 1. |
| Schemas | `recipe-params/1` on 146 entries, `/2` on 59, `/3` on 1. |
| Clocks | Every recipe carries `clock.dst.mode` `iana`. |
| Rule kinds in use | `solar` 445, `angle` 389, `shadow` 266, `monthly_table` 173, `windows` 21, `date_table` 2. The kinds `gap`, `portion`, `clock` and `pair` are in the vocabulary and in no recipe. |
| Modifiers in use | `rounding` 1,296, `quantum_min` 1,296, `margin` 711, `unsolved_days` 174. `floor` and `cap` in none. |
| Extra column | `asr_hanafi` on 60 entries. |
| The bar | 73 entries pass all six prayers and serve 1,279 places. 132 entries fail one prayer or more and serve 132 places. 1 entry, London's, carries no bar record. |
| Bar failures | 162 recipe-prayers. 145 hold no score: 84 maghrib and 61 dhuhr. 17 hold a score: asr 6, fajr 7, isha 4. |
| Bundle bytes | 9,530,311. `fit_stats` holds 8,428,003 (88.4 percent), `places` 888,255, `params` 196,106. |
| Class rows | 28. Uncovered: 12 `STATED_PARAMETERS`, 2 `REGIONAL_BODY`, 1 `COMMUNITY_CONVENTION`. Covered: 11 `STATED_PARAMETERS`, 2 `COMMUNITY_CONVENTION`. No row carries `CERTIFIED_CODE`. |
| Stamp timezones | 22 distinct zones on the place entries. An uncovered row names none. |
| Fixtures | 1,412 lines and 25,576 sampled days. |
| The sidecar layout | Decoded here on one file. The header is `4 + 4 + 4 + 1 + k` bytes. The minutes follow day by day. The first day equals the fixture's first day. |

The handoff spec leaves the product decisions to the application. It also leaves six gaps that this record closes or names:

1. The class rows carry no body and no method (section K, ticket K2).
2. The spec names the night-portion rules and does not state their form (ticket K1).
3. The release names no zone for an uncovered country (section F).
4. The spec does not define the identity of a place for a device position (section D and ticket K4).
5. The manifest lists 240 codes. A position outside them has no row (section D).
6. The release exists only in the programme's working tree. This repository is public, and an EAS build reads only this repository (section C and decision J1).

## Decision

### A. The limits

Six rules bind every step of the integration:

1. London keeps its binary. The manifest's GB row pins `london.binary_sha256` `fb4a15524cca9506ddc22c291465f89ab95046f5d98e7ac3b91eb502c946d614`. The committed `assets/data/london-2026-2076.bin` carries that digest today (measured 2026-12-30).
2. Prayer times stay fully offline. No step reads the network for a prayer time, at load time or at run time.
3. No time is ever substituted. A null is a null, and the screen shows `--:--`.
4. No pixel changes without the owner's word. Step 17 collects every new pixel and every new string.
5. The application never edits a release. It verifies each file against its manifest digest before the first parse.
6. A user who gives no place keeps London's times. The update changes no time for a user who does nothing.

### B. The module layout

The runtime is pure TypeScript with no React Native import, so it runs in Jest's `unit` project.

| Module | Holds |
| --- | --- |
| `shared/prayerEngine/types.ts` | The engine adapter contract, the recipe document (`recipe-params/1`, `/2`, `/3`), the rule vocabulary, the prayer codes. |
| `shared/prayerEngine/engines/noaaLp.ts` | `noaa-lp/1`. It imports nothing. |
| `shared/prayerEngine/engines/astronomyEngine.ts` | `astronomy-engine/1`. It is the only file that imports the package `astronomy-engine` at exactly 2.1.19. It sets Delta T to zero before the first evaluation. |
| `shared/prayerEngine/engines/publisherMeeus.ts` | `publisher-meeus/1`. It imports nothing. Its altitude functions throw. |
| `shared/prayerEngine/engines/index.ts` | `engineFor(engine, version)`. It throws on any other pair. |
| `shared/prayerEngine/evaluator.ts` | `(document, date, place, engine)` to minutes per prayer, or null with the polar flag. It applies the rounding chain, the modifiers, `printed_cells` and `asr_hanafi`. |
| `shared/prayerEngine/cells.ts` | The sidecar decoder over a `Uint8Array`, by handoff spec section 5. |
| `shared/prayerEngine/fallback.ts` | The computed fallback, labelled `computed`. |
| `shared/release/types.ts` | The manifest, the covered row, the uncovered row, the bundle, the place entry, `own_cells`, `imsak`. |
| `shared/release/labels.ts` | The label vocabulary of section E. |
| `shared/release/place.ts` | The stamp match and the country match, as pure functions. |
| `shared/release/ladder.ts` | `serveDay(loaded, date, place)`: per prayer the minute or null, with its label. |
| `stores/release/registry.ts` | The IO seam. It reads the manifest, a bundle or a sidecar by name, verifies the digest and holds what it read. It is the only module that knows where the files sit. |
| `stores/place.ts` | The served place and its zone. Step 14 stores the choice under a key the owner approves. |
| `device/prayerPlace.ts` | The permission question and the position read for prayer times. It reuses `requestQiblaPermission` from `device/qibla.ts`. Its read needs a fresh fix: a cached fix from before a journey resolves the wrong country. Step 14 pins the maximum age of a cached fix from a measurement. |
| `stores/timetable.ts` | The read point, with the shape below. |

The read point keeps its signature. `getTimetableDay(date)` still answers a day record or null, so `shared/prayer.ts` stays untouched. Two exports join it:

- `resolveDay(date)` answers `{ day, sources }`: the day record and the label of each prayer.
- `getDaySources(date)` answers the labels alone.

One resolution serves both exports, once per date and per served place. The widgets never import the runtime: widget props stay JSON, and the application computes the days.

Two repository invariants bind the code: Jotai for state, and no nested call as a parameter.

### C. The path of the release in this repository

Decision J1 settles where the release lives. The bytes stay on the local lane `lane/release-integration` until the owner's word on the public push (section L).

| Set | Path | Bytes |
| --- | --- | --- |
| The shipping set: the manifest, the 25 bundles, the 13 sidecars | `assets/release/r20261221/` | 18,925,686 |
| The 25 fixtures | `shared/release/__tests__/fixtures/r20261221/` | 3,756,498 |

Every file stays byte for byte as the programme cut it, under the name the manifest gives it. The fixtures sit outside `collectCoverageFrom`, and Jest reads them from disk.

The files reach the app through Metro, as assets. Two of Metro's own rules carry them:

- The 13 sidecars are `.bin` assets. The repository carries the London binary the same way (`stores/timetableAsset.ts`).
- The manifest and the 25 bundles are `.json` assets. One scoped rule in `metro.config.js` makes a `.json` file under `assets/release/` an asset and never a source module. The rule changes nothing outside that directory.

`expo-asset` resolves each file through a static require. `expo-file-system` reads its bytes. The registry (Step 11) verifies a file's digest against the manifest before its first parse. Step 21 measures the compressed size of the package.

The flag of section I guards the requires. With the flag off, Metro folds them away, as it folds the mock window today. A store build then carries no release byte.

Rejected: a JSON import. An import makes a source module of the file. The bytes are lost, no digest can be verified, and 9,530,311 bytes of JSON enter the JavaScript bundle as literals.

Rejected: a config plugin that copies the directory into each native bundle. It needs an `app.json` entry, a resource registration in the Xcode project, and a read path that no code of this repository proves today. The asset plugin of the widgets copies Android resources alone.

Rejected: a renamed copy with an asset extension. It doubles the bytes in git, or it needs a generated directory that every dev server must rebuild.

Step 11 proves the read path on one simulator of each platform and records the readings. Step 3 needs no build.

A later release is a new directory, `assets/release/r<YYYYMMDD>/`, loaded whole. The application switches between releases atomically and never merges rows across two of them (handoff spec section 9).

**The vendoring command.** Step 3 writes it here when it runs. Every later release takes the same command with the new directory name.

### D. The serving ladder

For a date and the served place, each prayer takes the first rung whose condition holds:

| Rung | Condition | What serves | Label |
| --- | --- | --- | --- |
| 0 | The stamp match is the recipe and the line that the GB row's `london` object pins | The binary `london-2026-2076.bin` | `london` |
| 1 | A stamp match, and the date is not after `own_cells.exact_through` | The printed cell from `own_cells.cells_file`, exact to the minute | `printed` |
| 2 | A stamp match, and the date is after the boundary | The recipe's bar-passing prayers | `fitted` |
| 3 | No stamp match, or a bar-failing prayer, and the country row's class is one of the four body classes | The body's method, from Step 13 | `body` |
| 4 | The class is `COMPUTED_FALLBACK`, rung 3 serves nothing, or the position has no manifest row | The computed fallback | `computed` |

The four body classes are `STATED_PARAMETERS`, `CERTIFIED_CODE`, `REGIONAL_BODY` and `COMMUNITY_CONVENTION`. At any rung, a reserved cell (0xFFFF), an unsolved day, a polar day or a null zone answers null with the label `absent`.

Five rules bind the ladder:

- London is data, not a branch. The GB row's `london` object names the recipe and the line. Nothing else is special about them.
- A reserved cell is an honest null. The application never presents another value as the print.
- Until Step 13 lands, rung 3 serves nothing, because the release names no body. The prayer falls to rung 4 with the label `computed`, and no body is claimed.
- A bar-failing prayer never serves from its recipe (decision J10).
- The Extras night times stay as they are: computed from Maghrib and Fajr, with the fixed offsets of `TIME_ADJUSTMENTS`. Imsak renders as fajr minus the carried delta where a place entry carries the convention.

**The identity of a place.** Two picks exist. A country pick names one of the manifest's rows. A place pick names a stamp place of a country's bundle. The identity rule takes a place pick or a position:

- A place pick gives the identity exactly. The user picks a stamp place by name from the country's bundle.
- A position matches a stamp place when two conditions hold. The stamp lies in the position's country. The stamp also lies inside a quarter-degree box round the position: latitude and longitude each within 0.25 degrees of the stamp. The band of the handoff spec bounds longitude. The box adds the same bound to latitude. The stamp's own coordinates then give the identity, as the spec allows for a place without a locality id.
- Several stamps can match one position. The nearest one wins.
- A position matches no stamp by distance alone. Outside the box it matches none, whatever its distance.

Step 14 measures the worst minute error at the four corners of the box on the 25 fixtures. It pins the box from that measurement. Ticket K4 asks the programme to confirm the rule or to state its own.

**A consequence the owner reads before the launch.** A user in the United Kingdom outside London's box who grants the position leaves the London timetable. That user gets the computed fallback with the label `Computed` until Step 13 lands. The programme's law says so: London's times do not serve Edinburgh. A user who gives no place sees no change.

### E. The label vocabulary

The labels are a closed union, `ServedSource`. Step 17 settles the user-facing copy of each one, and every copy enters the locale catalog through the language wave.

| Code | When | What the user reads (the English source) |
| --- | --- | --- |
| `london` | The binary serves | Today the screen shows no label. Step 17 decides whether one shows. |
| `printed` | A printed cell serves | The line's name: the place entry's `name`. |
| `fitted` | A recipe serves beyond the boundary | The line's name, with the word that separates a fitted time from a printed one. |
| `body` | A class path serves | The body and its method, exactly as the release spells them. |
| `computed` | The computed fallback serves | `Computed`. It never names a body and never claims a method. |
| `absent` | No time exists | No time. `--:--`, with the reason: not printed, polar or unsolved. |

The verified-through date is the release's only currency signal. The application shows it per country. A date that has passed is dated, never wrong (handoff spec section 7.3).

### F. The prayer timezone per place

The calendar day follows the served place's zone. The zone comes from four sources, in order:

1. A stamp match: the place entry's `tz`. Every one of the 1,412 entries carries one. The recipe's clock follows `params.clock`.
2. A device position with no stamp: the zone at the position, from an offline timezone boundary index (decision J3).
3. A country pick with no position: the device's own zone when that zone is one of the picked country's zones. Else the country's single zone, where the country has exactly one.
4. None of the three: a null zone.

A null zone is an honest null. The application serves nothing for that place and says that it needs the position. It never defaults to London's zone or to the phone's.

Step 15 makes the change in three parts:

- `PRAYER_TIMEZONE` becomes `prayerTimezone()`, a function that reads the served place's zone. The seven production sites call it.
- The module-level `Intl.DateTimeFormat` formatters become lazy: one per zone, cached in a map keyed by zone. London keeps `Europe/London`, so no existing instant moves.
- A generated table maps each country to its zones. Its source is the IANA zone file that lists the country of every zone. The generator follows the precedent of `scripts/lupt/generate.mjs`.

`yarn test:tz` stays the gate, with the date-line cases that ATHA-517 names.

### G. The engine of the computed fallback

The computed fallback runs on `astronomy-engine/1`, the package at exactly 2.1.19. Three facts decide it:

- The fallback needs an altitude lookup and a time-to-altitude solve. `publisher-meeus/1` has neither.
- The fallback has no margin to absorb an engine's bias. `noaa-lp/1` is the low-precision class, and no measurement here shows that a raw fallback on it holds one minute.
- `astronomy-engine` is already a dependency of Step 5 for 146 entries, so the fallback adds no package.

The registry facts, read on 2026-12-30: MIT license, 1,838,627 bytes unpacked, no dependency.

The convention is the fitter's: Delta T is zero. The adapter sets it once, before the first evaluation, and the fallback computes in the same convention as the recipes.

ATHA-514 expects `noaa-lp/1` and asks this record to confirm the engine. This record changes the engine to `astronomy-engine/1`, for the three facts above.

### H. The test strategy

| Step | The proof | Red before green |
| --- | --- | --- |
| 3 | The digest guard: the manifest, then every row's file, digest and byte length. A mismatch names the file. | One changed byte fails the guard. |
| 4, 5, 6 | Golden vectors from the programme's fitter, generated into this repository. | A wrong term fails a vector. |
| 7 | The evaluator on every rule kind and every modifier of the release. | A wrong rounding fails a case. |
| 8 | The runtime reproduces the fitter on every recipe of the release. | A changed parameter fails. |
| 9 | Recipe 72 against the binary over 2027 to 2076: 127,838 cells and the 3 printed cells, exact. The binary's digest pin. | One changed cell fails. |
| 10 | The decoder on synthetic bytes and on the 13 real files. | A reserved cell read as a time fails. |
| 11 | The manifest, the bundles on demand and the stamp match. | An unknown engine fails to load. |
| 12 | The fallback below and at 45 degrees, against the programme's vectors. | A smoothed null fails. |
| 14 | Place resolution on fixture positions only. | A match outside the box fails. |
| 15 | The zone per place under `yarn test:tz`. | A default zone fails. |
| 16 | The ladder, rung by rung, with London equal to today. | A substituted time fails. |
| 20 | The 25 fixtures: within one minute per bar-passing prayer, a bar-failing prayer absent, London's three cells exact. | A flipped bar flag fails. |
| 22 | The ledger ties to the bundles: each recipe id, engine, schema, parameters and line. | A changed parameter fails. |

Three laws bind every suite. No test reads the real clock. A position in a test is a fixture. Coverage stays at 100 percent on every touched line.

### I. The roll-out

The roll-out has four parts. Decision J9 took each part by delegation.

| Part | The design |
| --- | --- |
| The flag | `FEATURE_FLAGS.globalPrayerTimes`, read from `EXPO_PUBLIC_GLOBAL_PRAYER_TIMES === '1'`. Off in store builds until the owner's release order. On in local and mock builds through `.env.example`. With the flag off, the read point answers as today. The release's requires sit behind the flag, so Metro folds them away. A build with the flag off carries no release byte. |
| The first launch | With the flag on, the first launch asks for the position once, through a screen the owner approves at Step 17. A refusal or a failure leaves the place on London and offers the picker. |
| The version | 3.0.0, the number the queue records for global. A major is the owner's alone: a recorded order and an entry in `scripts/version-major-allowlist.json`. The allowlist is empty today. |
| The release | A phased roll-out on both stores, at the percentages the owner sets at Step 24. One What's New entry. |

The flag follows the widgets flags' pattern in `shared/flags.ts`, and it names its flip condition in its JSDoc. It dies when the feature is stable.

### J. The ten owner decisions

Each decision has the same five parts: the question, the options with their cost, one recommendation, the answer and the step that consumes it first.

**The delegation.** The owner's order of 2026-12-30 first asked the ten questions one at a time, and the owner wrote "Take no decision for me." The owner then ordered the session to work on its own, to ask nothing and to complete the tickets (owner order 2026-12-30, later that day). Under that order each answer is the recommendation, taken by the session on 2026-12-30. The owner can change any answer before its consuming step starts, at the cost the decision names.

The delegation also covers two dependencies. The repository's law holds them behind the owner's word. One is `astronomy-engine` at exactly 2.1.19 (section G). The other is the boundary and zone indexes of decision J3. The order to complete the tickets is that word.

One act stays with the owner alone: the public push of the release's bytes (decision J1). Two owner orders stand against each other there. The integration needs the bytes in a repository, and the programme's law publishes nothing. So the bytes stay on a local lane until the owner gives that word.

#### J1. The release files and the recipe ledger

**The question:** Do the release files and the ledger enter this public repository as committed assets, or does a build copy them from the programme's tree?

| Option | The cost |
| --- | --- |
| A. Committed assets | 22,682,184 bytes in git. A public copy of 206 recipes, 1,412 stamp places and 4,656,193 printed cells. The repository's history is never rewritten. The programme's law says its output ships through the application's bakes and never as a public release. So A needs the owner's word that a public commit is a bake. |
| B. A copy at build time | A build and the release suites run only on a machine that holds the programme's tree. An EAS build from `main` can not see the files, against the owner's order of 2026-11-16 for production builds. A public clone can not build or test. The build scripts of Step 2 must exist first. A lost working tree needs a re-bake. |

**Recommendation:** A. B breaks three standing orders: production builds on EAS, a stranger can deploy a clone, and `yarn validate` as the gate. A breaks none, with the owner's word. The licence of each line lives in the programme's store and rides in the ledger of Step 22.

**Answer:** A, by delegation on 2026-12-30. **Consumed first by:** Step 3 (ATHA-505, row 60). **One-way door:** the public push. Step 3 commits the bytes on the local lane `lane/release-integration`. That lane merges into `uat` and pushes only on the owner's explicit word.

#### J2. How a user's place is chosen

**The question:** Is the place the device position, a picker, or both?

| Option | The cost |
| --- | --- |
| The device position only | One permission question and no new screen for the place. A user who refuses has no place and stays on London. A traveller can not choose another place. |
| A picker only | No permission question for prayer times. A new sheet with 240 names in 75 locales: a language wave, or device-localized names through `Intl.DisplayNames`. It is possible that Hermes lacks that API, so Step 14 proves it on both platforms. No stamp identity from the device. No zone for a multi-zone country without the position. |
| Both | The sum, in two parts. The position resolves the country, the stamp and the zone. The picker serves when the position is refused or wrong. |

**Recommendation:** both. The ruling of 2026-10-09 says the app asks for a location permission, and the owner's aim is every country by the user's location. The picker is the route back after a refusal.

**Answer:** both, by delegation on 2026-12-30. **Consumed first by:** Steps 14 and 17 (ATHA-516 and ATHA-519, rows 71 and 74).

#### J3. How a position becomes a country offline

**The question:** Does a user pick the country from the manifest's 240 names, or does an offline boundary index resolve the position?

| Option | The cost |
| --- | --- |
| A picker over the 240 names | No new dependency. The user picks each time. The position alone serves nothing. |
| An offline boundary index | One new dependency. Measured on the registry, 2026-12-30: `world-atlas` 2.0.2 (ISC, Natural Earth TopoJSON, 8,219,628 bytes unpacked for all its files). It pairs with a point-in-polygon function, hand-written or `@turf/boolean-point-in-polygon` 7.5.1 (MIT, 18,561 bytes, four dependencies). An error near each border. It is possible that a coarse 1:110m cut omits small states, so a test pins that every manifest code resolves. |

**Recommendation:** the boundary index, with the picker of J2 as its fallback. The zone index of section F is the same class of dependency: `@photostructure/tz-lookup` 11.8.0 (CC0-1.0, 88,016 bytes, no runtime dependency) is the measured candidate. `geo-tz` 8.1.9 is rejected: 74,179,650 bytes unpacked and four dependencies.

**Answer:** the index, by delegation on 2026-12-30. **Consumed first by:** Step 14 (ATHA-516, row 71).

#### J4. How a later release arrives

**The question:** Does a later release arrive with an app update, or through the cached yearly fetch of 2026-10-09?

| Option | The cost |
| --- | --- |
| With an app update | A later release waits on a store release. A user on an old version keeps the old release, which stays correct because the banked data is final. |
| The cached yearly fetch | Network code, a host for the files, a signed digest and a second release-switch path. No host exists: the programme publishes nothing. The handoff spec forbids a network read at load time and at run time. |

**Recommendation:** with an app update. The programme is closed and its data is final.

**Answer:** an app update, by delegation on 2026-12-30. **Consumed first by:** Step 3 (the vendoring command) and Step 24 (ATHA-526, row 81).

#### J5. The launch set

**The question:** Does the launch cover every country at once, or the 25 covered countries first?

| Option | The cost |
| --- | --- |
| Every country, one launch | The launch waits on two programme changes (tickets K1 and K2). Six labels (section E). A picker with 240 names. |
| The 25 covered countries first | A second release cycle. A user in the other 215 countries keeps London's times. The covered countries still need the computed fallback for their 145 unscored recipe-prayers. |

**Recommendation:** every country, one launch. It is the owner's stated aim and the folder's definition of done. The flag keeps the whole feature dark until the set is whole.

**Answer:** every country, by delegation on 2026-12-30. **Consumed first by:** Steps 12, 13 and 17 (rows 69, 70 and 74).

#### J6. Which Asr a user sees

**The question:** Does a user see the standard Asr only, or a setting for the Hanafi school?

| Option | The cost |
| --- | --- |
| The standard Asr only | A user of the Hanafi school at one of the 60 entries with the column sees the standard time. |
| A setting for the Hanafi school | A new setting and its pixels at Step 17. A stored key, which needs the owner's word. A label for the 146 entries without the column. Widgets and notifications that follow the setting at Step 19. |

**Recommendation:** the standard Asr at launch. London ships one Asr today: the binary never bakes the Hanafi column. Step 17 can propose the setting as a later item.

**Answer:** the standard Asr, by delegation on 2026-12-30. **Consumed first by:** Steps 16 and 17 (rows 73 and 74).

#### J7. The form of the night-portion rules

**The question:** Which form do the night-portion rules take at and above 45 degrees of latitude?

| Option | The cost |
| --- | --- |
| The programme's measured form | The programme measured it on 2026-12-14 on the best official line of 20 countries, and the handoff spec does not state it. One programme ticket states the form (K1). Step 12 waits on it. |
| A form the owner names | The application carries a rule that no release was fitted against. |

**Recommendation:** the programme's form, stated in the handoff spec. A day the stated rule leaves unsolved is null, never a guess. The rows for IS, NO, SE, FI and DK are `COMPUTED_FALLBACK`, and those countries lie at and above 45 degrees north.

**Answer:** the programme's form, by delegation on 2026-12-30. **Consumed first by:** Step 12 (ATHA-514, row 69). Step 12 starts when ticket K1 lands and the handoff spec states the form.

#### J8. Whole or trimmed

**The question:** Does the release ship whole, or trimmed?

| Option | The cost |
| --- | --- |
| Whole | 18,925,686 bytes installed on each platform before compression. The download delta is not measured. Step 21 measures it. |
| Trimmed | `fit_stats` is 8,428,003 of the 9,530,311 bundle bytes, and the runtime reads only `params`, `places` and the bar. A transform at vendoring time needs a second digest ledger and breaks the rule that the application never edits a release. A serving cut from the programme's bake avoids the break and is a programme change (K4). |

**Recommendation:** whole. Ticket K4 puts the measured share to the programme as a candidate for the next release. Step 21 reports the figures against any budget the owner sets.

**Answer:** whole, by delegation on 2026-12-30. **Consumed first by:** Step 3 (row 60).

#### J9. The roll-out: the flag, the staged release and the version number

**The question:** Does the feature roll out behind a flag, as a staged release, and at version 3.0.0?

| Option | The cost |
| --- | --- |
| The flag of section I | One variable in `.env.example`, two tests, and the flag's deletion after stability. |
| A phased roll-out | The owner's action in each store console at each step. No code. |
| 3.0.0 | A recorded owner order and an entry in `scripts/version-major-allowlist.json`. |
| The alternative: no flag | Every user of the store build sees the first launch question on the day the store releases. |

**Recommendation:** all three as section I writes them, with London as the default place.

**Answer:** as section I writes, by delegation on 2026-12-30. **Consumed first by:** Step 16 (the flag, row 73) and Step 24 (row 81).

#### J10. A bar-failing prayer near the bar

**The question:** A recipe sits within about 99.5 percent within one minute of the print on its held-out days, and one prayer fails the bar. Does that prayer fall to the class path, as the handoff spec orders?

**Measured on the release, 2026-12-30.** The premise holds for part of the set only:

| The failures | Count | The record |
| --- | --- | --- |
| No score at all | 145 | 84 maghrib and 61 dhuhr. 144 hold a monthly table with the six fitted months only. One holds a solar maghrib with no scored day. |
| A score, within two minutes on every scored day | 9 | asr on 6 recipes: 97.8 to 99.8 percent within one minute, worst 2 minutes. fajr on 3 recipes: 92.4 to 98.4 percent, worst 2 minutes. |
| A score, far off on the worst day | 8 | fajr on 4 recipes and isha on 4 recipes. The worst day deviates by 5 to 1,358 minutes. |

| Option | The cost |
| --- | --- |
| Keep the handoff's rule | All 162 recipe-prayers fall to the class path or to the computed fallback. Neither has a proof against the print for that place. |
| A word to the programme | A second tier in the bar record for a prayer within two minutes on every held-out day. A programme ticket, a re-bake, a change in `fit_stats`, and one more label in 75 locales. |

**Recommendation:** keep the rule for the 153, and ask the programme for the second tier for the 9 (ticket K5). The application reads the tier from the release and never hardcodes a count.

**Answer:** the handoff's rule stands, by delegation on 2026-12-30. Ticket K5 carries the question to the programme. **Consumed first by:** Steps 8, 16 and 20 (rows 65, 73 and 77).

### K. The programme-side tickets this design needs

The owner orders each ticket in the programme's repository. Nothing in this repository writes there.

| Ticket | The change | The step that waits |
| --- | --- | --- |
| K1 | The handoff spec states the form of the night-portion rules: the fraction and the night it measures. It also states the treatment of a day the sun does not rise or set, and the blend above 45 degrees if one applies. | Step 12 |
| K2 | A new release whose class rows carry the body's name, the method's name, its parameters and its provenance class. 28 rows. | Step 13 |
| K3 | The ledger generator and its first ledger. | Step 22 |
| K4 | Two questions of the spec. First: the identity of a place for a device position (section D). Second: a serving cut of the bundles without `fit_stats` (decision J8). | Steps 3 and 14 |
| K5 | The word on decision J10: a second tier of the bar, or none. | Steps 8 and 16 |

### L. The queue rows and the stage barrier

Row 58 is Step 1. Rows 59 to 81 are Steps 2 to 24, in step order. Each row names its board ticket, cites this record and carries its Needs first.

The folder's law says two things in tension. A stage is a barrier: every step of a stage lands before the next stage plans. Three steps wait on the programme: Step 12 (K1), Step 13 (K2) and Step 22 (K3). The queue's law passes a BLOCKED row over.

The reading of this record: a step BLOCKED on a programme change does not hold the next stage's planning. Step 16 lands without Step 13, as its own Needs first says. Step 24 needs every row DONE, so each BLOCKED step lands before Step 24. This reading is the session's, and the owner can change it.

**The lane.** Row 60 creates the local lane `lane/release-integration`, off `uat`. Every later row that needs the release's files runs on the lane: its plan, its build and its audit. The lane's copy of this queue is the record of those rows. `uat` keeps its rows unchanged until the lane merges. The lane merges into `uat` and pushes only on the owner's explicit word on decision J1.

### M. The outcome of Step 2: the seven deleted build scripts

Step 2 landed on 2026-12-30 as row 59, by delegation. The owner's order to work on its own and to complete the tickets is the choice's source. Before it, seven tracked files under `scripts/build/` were deleted on disk, the deletion was unstaged, and no documented build path existed.

| Action | Files | What changed |
| --- | --- | --- |
| Restored and repaired | `build-prod.zsh`, `build-mock.zsh`, `build-ios.zsh` | The seven repairs below. `zsh -n` passes on each. |
| Retired | `build-mock-variant.zsh`, `build-mock-ramadan.zsh`, `devcheck.py` | Their deletion is committed. They were one-offs of two sessions of the API era. |
| Rewritten | `BUILD.md` | The three scripts of today: inputs, outputs, checks and the law of a build |

| Repair | File | What left, and what replaced it |
| --- | --- | --- |
| 1 | `build-ios.zsh` | A literal team identifier became `$ATHAN_TEAM_ID`. A guard line at the top requires it. |
| 2 | The two Android scripts | A literal project id became `$ATHAN_EAS_PROJECT_ID`. A literal certificate digest became `$ATHAN_DEBUG_CERT_SHA256`. Guard lines require both. |
| 3 | `build-ios.zsh` | A second literal project id became `$ATHAN_EAS_PROJECT_ID`. |
| 4 | The two Android scripts | `aapt` became `aapt2` at the existence check and at `dump badging`, by the law's own words. |
| 5 | The two Android scripts | The guard refuses another Gradle build only. The law orders both platforms in parallel. |
| 6 | `build-mock.zsh` | Its header names the mock window of `stores/timetable.ts`. The old header named an API client that no longer exists. |

The three variables come from the build environment, as `ATHAN_BUNDLE_ID` does. Their values stood in the scripts before the repair and are in git history. No document reproduces them.

No build ran in Step 2, by its ticket. Each script's first proof build is Step 11's, on a simulator of each platform. Step 21 measures on both platforms.

The rejected option retired all seven files. Under it the Commands section of `AGENTS.md` names the raw `expo prebuild` path. Every later step, Step 11 first, builds through raw commands, with no one-command build and no report file.

## Consequences

### Positive

- Every step from 2 to 24 has a queue row, a contract on the board and one design record.
- London's path is data in the ladder, and its digest pin stays checkable.
- A user who does nothing sees no change, on any platform.
- Each decision names its cost and the step that consumes it, so the owner can change any one of them at that cost.

### Negative

- The application grows by at least 18,925,686 bytes before compression (decision J8).
- Three steps wait on the programme's repository: Steps 12, 13 and 22 (section K).
- A user in the United Kingdom outside London's box who grants the position leaves the London timetable after the update (section D).

### Neutral

- ATHA-514 expects `noaa-lp/1` for the computed fallback. This record names `astronomy-engine/1` (section G).

## Alternatives Considered

### A JSON import of the bundles

**Pros:** One line per file, and synchronous from the first read.
**Cons:** The import loses the file's bytes, so no digest can be verified against the manifest. Metro inlines 9,530,311 bytes of JSON into the JavaScript bundle.
**Why Rejected:** The handoff spec orders a digest check of each file before use.

### A second read point for the world

**Pros:** `shared/prayer.ts` stays untouched with no change to `stores/timetable.ts`.
**Cons:** Two read points break the invariant of one choke point. The widgets and the notifications read through one seam today.
**Why Rejected:** Handoff spec section 4 orders one change at the one read point.

### `noaa-lp/1` for the computed fallback

**Pros:** It imports nothing, so Step 12 needs no package.
**Cons:** It is the low-precision class, and no measurement here shows that a raw fallback on it holds one minute.
**Why Rejected:** The fallback claims one minute (the programme's fourth ruling) and has no margins.

## Related Decisions

- Queue row 42, the standing row of the subject, now SUPERSEDED by rows 58 to 81.
- `ai/plans/carried-from-mosque-db-2026-11-14.md`, the five-bullet worklist. Its bullets two to five are Steps 3, 11, 14, 16 and 23.

---

## Revision History

| Date | Author | Change |
| --- | --- | --- |
| 2026-12-30 | the session that planned row 58 | Initial draft: the design record of Step 1 |
| 2026-12-30 | the session that planned row 58 | The ten answers, by delegation under the owner's later order. The lane for the release's bytes. The fixes of the cold read |
| 2026-12-30 | the session that planned row 58 | The second reader's 21 findings. Section C moves the transport to Metro assets. Section M records the outcome of Step 2 |
