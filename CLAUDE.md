# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

CrossLight is a personal fork of [CrossPoint](https://github.com/crosspoint-reader/crosspoint-reader) e-reader
firmware for the **Xteink X4 Pro**. (Upstream this file is a symlink to `AGENTS.md`; CrossLight replaces it so the
fork's own context loads too.)

## Read these, in order

1. **AGENTS.md**: upstream coding rules. Its table routes each kind of change to the right file in `.agents/rules/`
   and skill in `.agents/skills/`. Authoritative for *how* to write code here, including the firmware handoff and
   the rule that commits and pushes need Logan's explicit say.
2. **PLAN.md**: current state, decisions and scope. It is long and newest-first: read the top `UPDATE` sections and
   the first `RESUME HERE` anchor, then find the rest by heading (`grep -n '^#' PLAN.md`).

Where this file disagrees with those docs, the docs win, except for the overrides below.

## Overrides to AGENTS.md

- **Target is ESP32-S3, not C3.** AGENTS.md takes the C3 (~380 KB RAM, no PSRAM) as its baseline. The X4 Pro has 16 MB
  flash, 8 MB PSRAM, GT911 touch, dual warm/cold frontlight and native 1-bit SDMMC. X4 Pro facts win on conflict, but
  keep the memory discipline: the shared reader core also runs on the C3.
- **Work targets `crosslight`, not `develop`.** `develop` is an untouched upstream mirror: never commit to it. Topic
  branches come off `crosslight`. Remotes: `origin` = upstream, `fork` = `flyboy-byte/crosslight`.
- **Upstream sync:** `git fetch origin`, merge `origin/develop` into `develop`, then `develop` into `crosslight`.

## Commands

```bash
git submodule update --init --recursive    # freeink-sdk, needed by every build and by the host tests

pio run -e x4pro                           # firmware -> .pio/build/x4pro/firmware.bin (always pass -e; plain `pio run` is the C3)
pio run -e x4pro -t upload                 # wired flash
python3 scripts/debugging_monitor.py       # serial log

./bin/clang-format-fix -g                  # format modified files; needs clang-format 21+, never call it raw
pio check                                  # cppcheck
python3 scripts/gen_i18n.py lib/I18n/translations lib/I18n/    # after adding a STR_* key to english.yaml

# Host tests (GoogleTest, pure logic)
cmake -S test -B build/test -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/test && ctest --test-dir build/test --output-on-failure -j

# One suite, or one test
cmake --build build/test --target RelayFrameTest
build/test/relay_frame/RelayFrameTest --gtest_filter='RelayFrame.*'

# Standalone regression scripts, not part of ctest
python3 test/test_trusted_time.py          # likewise the other test/test_*.py
```

A new suite is a directory under `test/` plus an `add_subdirectory` line in `test/CMakeLists.txt`.

### Simulator

`pio run -e simulator_x4_pro` builds the firmware natively with an SDL window. The env lives in gitignored
`platformio.local.ini`; `simulator/` is a separate nested git repo (`flyboy-byte/crosslight-simulator`), also ignored
here. When upstream adds a `Hal*` method, the simulator needs a matching stub.

It can be scripted without anyone clicking:

```bash
CROSSPOINT_SIM_INPUT_SCRIPT="1500:TAP:240,706;4000:QUIT" CROSSPOINT_SIM_SCREENSHOTS="3000:/path/out.bmp" \
  timeout 20 .pio/build/simulator_x4_pro/program
```

- `fs_/` is its SD card. State in `fs_/.crosspoint/*.json` survives between runs, and stale state looks like a bug.
- It has no radio and no real e-ink timing, sleep current or PSRAM behaviour. Those need the device, so report
  such changes as not hardware-verified.
- It does not set `-DOMIT_FONTS`, so it hides the font trap below.

Full action list and traps: PLAN.md, "Scripted simulator QA".

### Releasing

The reader updates over Wi-Fi from this fork's GitHub releases. Bump `[crosslight] version` in `platformio.ini`
(`YY.M.BUILD`, must increase numerically, no `v`), build `x4pro`, and attach the binary as
`crosslight-<version>-x4pro.bin` to a release whose tag equals the version. A `partitions.csv` change cannot ship this
way; it needs a wired flash. Steps: PLAN.md, "Releasing CrossLight".

## Architecture

Layers, top to bottom: CrossLight features, the CrossPoint reader core, `lib/hal`, then `freeink-sdk` (submodule:
board profiles, drivers, FreeInkUI). Keep fork features in their own directories so upstream merges stay cheap.

- **Screens.** `ActivityManager` owns a stack of `Activity` objects and one shared render task and mutex. `loop()`
  handles input and changes state under `RenderLock`; `requestUpdate()` schedules drawing. New screens build on
  `UiListActivity`, `UiTabListActivity` or `UiAppHost`. See `docs/activity-manager.md` and
  `docs/contributing/touch-and-ui.md`.
- **Logic is split from screens.** Feature logic is in `src/{bible,claude,libre,glance,wifiaudit,bleaudit}`; its screens
  are in `src/activities/`. Parsers and codecs avoid Arduino dependencies so the host tests can compile them.
- **Adding a utility:** one include and one entry in `src/utilities/UtilityRegistry.cpp`. `HomeActivity` stays untouched.
- **Storage.** All SD access goes through `HalStorage`/`HalFile`. App state is JSON in `/.crosspoint/`; bulky data
  (Bible translations, fonts, signature databases) lives on the SD card, not in flash. A feature can look broken only
  because its data file is not on the card.
- **Leaving a Wi-Fi screen usually reboots.** `silentRestart*()` (`src/SilentRestart.h`) restarts to get a clean heap
  and reopens a target screen, so save state before calling it. A new return target needs a `SILENT_REBOOT_TARGET_*`
  value and handling in `src/main.cpp`.
- **Two routes to online data.** Glucose and Claude screens use either Wi-Fi to Logan's bridge server
  (`LibreBridgeClient`, `ClaudeBridgeClient`; URL and key files on the SD card) or Bluetooth through the phone app
  (`LibreBleServer`, `ClaudePhoneRelay`, framed by `RelayFrame`). Settings such as `glucoseSource` and
  `askClaudeViaPhone` choose per feature. The firmware owns the BLE contract and the phone app (separate `extraction`
  repo) conforms to it, so a wire-format change has to be coordinated:
  `docs/crosslight/ble-claude-relay.md`, `docs/crosslight/unified-api.md`.
- **Watch face on sleep.** With `glanceOnSleep` on, a timer wakes the chip every 5 minutes. That is a full reset:
  `glanceWakeCycle()` runs from `setup()`, before any activity exists, draws over the saved sleep screen and sleeps
  again. Its counters are kept in RTC memory (`src/glance/`).
- **Radio tools.** Passive scanners are ordinary utilities. Transmitting or capturing tools stay in `src/offensive`,
  hidden unless the SD card has `/offensive/enabled`; that work is paused. Read `src/offensive/README.md` first.

### Font trap

`x4pro` sets `-DOMIT_FONTS`: only the UI 10, UI 12, small and Noto Sans 14 fonts are registered in flash. Any other
built-in font id draws nothing on the device while looking correct in the simulator. Check
`setupDisplayAndFonts()` in `src/main.cpp`.
