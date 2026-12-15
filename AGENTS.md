# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build

```bash
mkdir build && cd build
cmake ..
cmake --build . --parallel
```

Optional CMake flags:
- `-DTESTING=ON` — build and register tests
- CLI11 is auto-fetched on macOS/Windows; on Linux it's optional (`-DSANE_BREAK_CLI_CONTROL_ENABLED` is set automatically based on whether `CLI11` is found)
- Layer shell (Wayland) support is conditionally compiled when `layer-shell-qt` is present

## Tests

Tests require `libgmock-dev` and use Qt Test + Google Mock.

```bash
# Build and run all tests
cmake -DTESTING=ON ..
cmake --build . --parallel --target check

# Headless (required on systems without a display)
QT_QPA_PLATFORM=offscreen cmake --build . --target check
```

`enable_testing()` lives in `test/CMakeLists.txt`, not the root, so the build root has
no test registry — `ctest` from `build/` reports "No tests were found!!!". Either use the
`check` target above, or run `ctest` from `build/test`:

```bash
cd build/test && QT_QPA_PLATFORM=offscreen ctest --verbose --output-on-failure
```

Screenshot harness (not part of `check`):
```bash
cmake --build . --target screenshot
```

## Formatting

Pre-commit hooks enforce formatting. Run manually:
```bash
pre-commit run --all-files
```

- C++: `clang-format` (`.clang-format` at root)
- CMake: `cmake-format` (`.cmake-format.py` at root)
- JS/CSS: Biome
- Python: ruff

Every `.cpp`/`.h` file must begin with the GPL-3.0 license header from `.github/license_header.txt`. The `insert-license` pre-commit hook adds it automatically.

## Architecture

The project is split into four static libraries and one executable:

| Target | Path | Role |
|---|---|---|
| `sane-core-idle` | `src/core/idle-time.h` | Minimal idle-time interface, shared with `sane-idle` |
| `sane-core` | `src/core/` | Platform-agnostic business logic and state machine |
| `sane-idle` | `src/idle/` | Platform-specific idle-time detection |
| `sane-lib` | `src/lib/` | Platform-specific system integrations (battery, auto-start, screen lock, sleep, program monitor) |
| `sane-gui` | `src/app/` | Qt widgets, tray, windows, sound |
| `sane-break-app` | `src/app/main.cpp` | Final executable |

Dependency order: `sane-core` ← `sane-idle` ← `sane-lib` ← `sane-gui` ← `sane-break-app`

### State machine (`src/core/app-states.h`)

`AppContext` owns a `std::unique_ptr<AppState>` and dispatches events to it. States:

- `AppStateNormal` — actively counting down to next break
- `AppStatePaused` — countdown suspended (idle, battery, meeting, focus mode, etc.)
- `AppStateBreak` — active break, delegates to a `BreakPhase`
  - `BreakPhasePrompt` — flashing heads-up window (phase 1)
  - `BreakPhaseFullScreen` — full-screen overlay (phase 2)
- `AppStatePostBreakIdle` — brief window after a break completes
- `AppStateMeeting` — break schedule suspended during a meeting/presentation

User-initiated commands travel as `MenuAction` variants (defined in the `Action` namespace). System/platform events (idle start/end, sleep, pause/resume) go through virtual methods on `AppState`.

### Core vs GUI split

`AbstractApp` (`src/core/app.h`) is the testable core. `SaneBreakApp` (`src/app/app.h`) extends it with actual Qt windows and is not tested directly. Dependencies (timers, idle detection, break windows, meeting prompt, DB) are injected via `AppDependencies`.

## Fork divergence from upstream

This is a fork of `AllanChain/sane-break` (`upstream` remote). Upstream allows postponing a break **once** per work session, capped at a fraction of the session; this fork allows postponing **any number of times, by any duration**. Upstream disagrees with this direction (see upstream issue #158), so the divergence is permanent — expect it to conflict on every catch-up merge.

Deliberate differences to preserve when merging upstream:

| File | Difference |
|---|---|
| `src/core/app.cpp` | `AbstractApp::canPostpone()` (which `postpone()` calls) has no `AlreadyPostponing` check; upstream rejects a second postpone there |
| `src/core/app-data.cpp` | `postpone()` accumulates `plannedSecondsToPostpone`, `earlyBreak()` accumulates `actualSecondsToNextBreakWhenBreak` (both overwrite upstream); `completeBreak()` clamps `nextSessionAdjustedSeconds` at 0 via the fork's `adjustedNextSessionSeconds()` helper, which wraps upstream's `PostponeRules::calculateImpact` (also used by the fork-only `secondsFromBreakEndToNextBigBreak()`) |
| `src/core/app-states.cpp` | `AppStateNormal::onIdleStart` no longer bails out while postponing (upstream dropped the same gate from `onPauseRequest` in v0.10.5, so only the idle one is still fork-only) |
| `src/app/app.cpp` | No "already postponed once" dialog (the `AlreadyPostponing` case is dropped from `openPostponeWindow()`'s switch); tray postpone presets call `postpone()` directly instead of opening the pre-filled dialog |
| `src/app/tray.cpp` | Postpone submenu stays visible while postponing; `buildPostponeMenu()` caps the preset ladder with `std::min(maxMinutes, smallEveryMinutes)` |
| `src/core/preferences.cpp` | `postponeMaxMinutePercent` defaults to 1000 (upstream: 50) and `postponeShrinkNextPercent` to 0 (upstream: 100), so a postponement shifts the whole schedule instead of being paid back out of the next session. Upstream's `nonNegativeInt` validators are kept on both |
| `src/app/postpone-window.cpp` | Hides the "Shorten your next work session" line when `postponeShrinkNextPercent` is 0 |
| `src/app/postpone-window.ui` | Warning label says the break can be postponed again |
| `src/app/break-windows.cpp` | `createOnScreen()` seeds the Strawberry media labels (fork-only media display feature) |
| `src/core/break-windows.{h,cpp}` | `BreakWindowData` carries the fork-only `secondsFromBreakEndToNextBigBreak` (next big break countdown); `BreakWindowData::create()` and the convenience `create()` overload take it as an extra optional argument, nulled for big breaks |
| `.github/workflows/build.yml` | `build-macos` is skipped unless `github.repository == 'AllanChain/sane-break'`: the fork has no Apple signing secrets, so the signing step failed on every push to `main` |
| `packaging/linux/CMakeLists.txt` | Sets `CPACK_DEBIAN_PACKAGE_VERSION` to `<version>+git<commit-date>.<hash>[.dirty<configure-time>]` so rebuilds at an unchanged upstream version still look newer to apt |

Upstream's `.github/workflows/docs.yml` (VitePress → GitHub Pages) is left untouched in the tree but disabled on the fork's GitHub (`gh workflow disable docs.yml`): Pages is not enabled here and the app's docs link points at upstream's site. Don't edit the file to fix a failing docs run.

`postponeMaxMinutePercent` (default 1000, UI max raised to 1000) is kept **only** so upstream code that reads it keeps compiling — it is not meant to constrain postponing. Deleting it breaks `buildPostponeMenu()` on the next merge.

`postponeShrinkNextPercent` is likewise kept, defaulting to 0. All the shrink machinery upstream built around it (`nextSessionBaseSeconds` vs `nextSessionAdjustedSeconds`, `finalizePendingPostBreak()`'s `undoPostponeShrink`, the 0 clamp) still works and is still tested — it is just inert at the default, so the code stays merge-compatible. The setting has no UI; it is changed through QSettings (`postpone/shrink-next-session-ratio`). Note that `postponeExtendBreakPercent` still defaults to 100: postponing lengthens the break itself, it just no longer shortens the sessions that follow.

When resolving a conflict in these areas: take upstream's structure, then re-remove the `isPostponing` gate from `onIdleStart` and re-apply the preset cap. `AppStatePaused::exit()` now delegates to upstream's `AppData::settlePauseAfterResume()`, which discards the postpone itself when a pause outlasts the would-be break — the fork's own `resetPostpone()` in the refill branch is gone, so take upstream's version whole. Note that the accumulating `earlyBreak()` is load-bearing — postpone credit is `planned − actual`, and a postpone session can now be cut short by an early break more than once.

Postpone behavior is covered in `test/test-app.cpp`: `postpone_multiple_times`, `postpone_after_early_break`, `postpone_longer_than_work_session`, `pause_during_postpone`, `long_pause_during_postpone_clears_postpone`, `postpone_does_not_shrink_next_sessions`, `postpone_shrinks_next_session_when_enabled`. Upstream's `idle_ignored_during_postpone` asserts the opposite of `pause_during_postpone` and is deleted on every merge; likewise upstream's `cli_rejects_postpone_when_already_postponing` in `test/test-command.cpp` is replaced by `cli_accepts_postpone_when_already_postponing`; `settings_normalize_invalid_config` asserts the two postpone defaults and has to be re-pointed at the fork's. Tests that need the shrink to observe what they assert set `postponeShrinkNextPercent` to 100 themselves; `init()` rebuilds the deps per test, so that never leaks. Tray wiring has no coverage — tests link `sane-core` only, so the tray lives outside their reach and needs a manual click.

### Platform-specific code

Each platform provides concrete implementations under `src/idle/linux/`, `src/idle/macos-idle.h`, `src/lib/linux/`, `src/lib/macos/`, `src/lib/windows/`, etc. Linux additionally has:
- `src/app/layer-shell/` — wlr-layer-shell Wayland protocol integration
- `src/lib/linux/wayland-check/` — runtime detection of Wayland compositor capabilities
- GNOME idle via D-Bus (`src/idle/linux/gnome/`)
- Wayland idle via `ext-idle-notify-v1` (`src/idle/linux/wayland/`)
- X11 idle via `libXss` (`src/idle/linux/x11/`)
