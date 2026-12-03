# JR East Station Melodies (発車メロディ)

Fabric addon for **Minecraft Transit Railway 4.0.5** on **Minecraft 1.20.4**. Per-platform
departure melodies with bilingual English / Japanese names, personal imports, shared server
recordings, and melody-controlled dwell time.

> **Status: never compiled or run.** Written without a compiler, a Minecraft instance, or MTR's
> compiled classes. Build it, then follow "First run" below - the mod reports which MTR hooks attached.

## Build

JDK 17+, then `./gradlew build`. The jar is `build/libs/station-melodies-mod-<version>.jar` (not `-sources`).
Install with **Fabric API**, **Fabric Language Kotlin** and **MTR 4.0.5+1.20.4**.
`./gradlew runClient` starts a dev client with MTR (downloaded from Modrinth Maven) beside the mod.

## What is in the mod

| Part | Where |
|---|---|
| Metadata | `src/main/resources/fabric.mod.json` (id, version, entrypoints, dependencies incl. MTR and Fabric Language Kotlin, mixin config) |
| Code | Kotlin in `src/main/kotlin` (common) and `src/client/kotlin` (client) |
| Mixins | `src/main/java/smjreast/mixin` + `station-melodies-mod.mixins.json` |
| Assets | `assets/station-melodies-mod/`: `icon.png`, `lang/en_us.json`, `lang/ja_jp.json` (Mod Menu name/description). Command and chat messages are still English text. |
| Data | None. The mod adds no recipes, loot tables, advancements or tags, so there is nothing to put in `data/`. |
| Reference catalogue | `station-melodies-catalogue.json` (names/metadata only, no audio) |
| Config (generated on first launch) | `config/jreastmelodies/config.json`: `playRadius`, `referenceDistance`, `maxDistance`, `maxSimultaneousSounds`, `sameStopGapMs`. Also created at runtime: `platform-config.json`, `personal-assignments.json`, `Custom Melodies/`, `Shared Melodies/`, `Shared Cache/`. |

## How it connects to MTR

MTR 4 simulates trains in its Transport Simulation Core, shaded inside the MTR jar. The mod uses two
mixins (`src/main/java/smjreast/mixin`), both soft (`require = 0`, so a mismatch cannot crash the game):

| Mixin | Target | Does |
|---|---|---|
| `PlatformMixin` | `org.mtr.core.data.Platform.getDwellTime()` | Returns the melody's dwell time for that platform instead of MTR's own. |
| `VehicleMixin` | `org.mtr.core.data.Vehicle.simulateStopped` | Notices a train has stopped at a platform and plays that platform's melody. |

Dwell = (full playback ? recording length : min(duration, recording length)) x repeat count.
The melody starts when the train stops, so it lasts as long as the train stands there.

`Platform.getDwellTime` and platform ids are confirmed from MTR's public source. **Not confirmed
against the 4.0.5 jar:** the exact signature of `Vehicle.simulateStopped`, how a vehicle exposes its
current platform id (`getVehicleExtraData` -> `getThisPlatformId` is a guess, read via reflection),
and the unit of dwell time (assumed milliseconds). Dwell times may also be baked into depot paths,
so after changing one you may need to refresh the depot path (e.g. TransitManager `/mtr generatePath <depot>`).

## First run (verifying the hooks)

1. Put an `.ogg` in `config/jreastmelodies/Shared Melodies/`, run `/stationmelodies shared refresh`.
2. Find a platform's id (TransitManager's `/platform` shows it), then:
   `/stationmelodies platform <id> set <melodyId>` and `... enable true`.
3. Let a train stop there, then run **`/stationmelodies mtr status`**:
   - *Vehicle hook calls* rising -> the departure hook attached.
   - *Dwell overrides applied* rising -> the dwell hook attached.
   - If a hook never fires, or `Last failure` shows, check `logs/latest.log`: the mod prints the real
     member names of MTR's classes whenever a guessed name is wrong, so it can be fixed in one edit.
4. `/stationmelodies platform <id> here` pins the melody to where you stand if MTR's position can't be read.
5. `/stationmelodies trigger <id>` plays it at your position without a train (tests audio and sync only).

## Commands

Admin (`/stationmelodies`, op level 3): `shared list|refresh|rename|delete`,
`platform <id> info|enable|set|duration|full|repeat|dwell|volume|override|here`, `trigger <id>`, `mtr status`.
Player (`/melodies`): `list|folder|refresh|import|rename|delete|preview|assign`.

## Features

Per-platform settings; bilingual library (reference catalogue holds names only; Japanese names are
never invented); personal imports with permanent ids so renames never break assignments; shared server
library with hash-checked chunked sync; personal selections override shared ones for that player only;
OGG Vorbis validation; positional OpenAL playback with volume, duration cut-off + fade, repeats, preview.

## Not done

- No GUI inside MTR's platform screen yet; everything is commands.
- Multiplayer and MTR behaviour untested.

## Copyright

No JR East audio is bundled. Recordings must come from users or administrators with the right to use them.
