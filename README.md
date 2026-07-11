<p align="center">
  <img src="assets/taskforge-app-icon.png" width="128" alt="TaskForge anvil and hammer icon" />
</p>

<h1 align="center">TaskForge v0.6</h1>

<p align="center">
  A free Windows desktop macro recorder for recording, editing, and replaying keyboard and mouse automation.
</p>

<p align="center">
  <a href="https://github.com/tombletok/TaskForge-Releases/releases"><strong>Download TaskForge</strong></a>
  ·
  <a href="https://github.com/tombletok/TaskForge-Releases/releases/tag/v0.6">View v0.6 release details</a>
  ·
  <a href="https://taskforgeautomation.com">Website</a>
</p>

> **Release preparation:** TaskForge v0.6 uses application version `0.6.0`. The installer and specific v0.6 release link will become public when the draft GitHub Release is published.

## Overview

TaskForge records mouse and keyboard activity into reusable local macro jobs. You can review and edit a recording, configure how it should run, then replay it while monitoring progress or pausing and stopping safely.

TaskForge v0.6 is distributed as an NSIS installer for 64-bit Windows 10 and Windows 11. It does not require an online account or subscription.

## Screenshots

<p align="center">
  <img src="assets/screenshots/taskforge-main.png" width="100%" alt="TaskForge v0.6 main workspace showing the macro library and playback controls" />
  <br />
  <em>Main workspace — manage saved macros and configure playback.</em>
</p>

| Settings | Job Editor |
| --- | --- |
| <img src="assets/screenshots/taskforge-settings.png" width="100%" alt="TaskForge Settings showing configurable global shortcuts and playback defaults" /> | <img src="assets/screenshots/taskforge-jobeditor.png" width="100%" alt="TaskForge Job Editor showing recorded events and simplification controls" /> |
| Configure defaults, global shortcuts, and application preferences. | Simplify, inspect, reorder, edit, and delete recorded steps. |

## Core features

- Record mouse movement, clicks, wheel input, keyboard actions, and event timing.
- Save recordings to a searchable local macro library.
- Replay once, a chosen number of times, or until stopped.
- Pause, resume, and stop active playback.
- Adjust playback speed, pre-run countdown, and optional mouse jitter.
- Monitor playback state and progress in a compact activity view.
- Import and export portable `.tmacro` job files.
- Use screen coordinates or Windows window-relative targeting.
- Open Settings and Help directly in the application.

## Recording and playback

Create a macro, choose Screen or window-relative targeting, and start recording after the configured countdown. TaskForge captures supported mouse and keyboard events until you use the configured Stop shortcut.

Before playback, select a saved macro and configure its repeat mode, speed, countdown, and jitter. TaskForge shows live status while the job is active. Playback can be paused, resumed, or stopped without closing the application.

Window-relative jobs can use Auto-detect or a Selected window. TaskForge resolves the target at playback time and stops rather than sending input if the target is missing, ambiguous, cannot be focused, or has materially changed size.

## Repeat, timing, and playback controls

- **Once:** run the complete job one time.
- **X times:** run it for a chosen number of iterations.
- **Until stopped:** continue until the configured Stop command is used.
- **Playback speed:** slow down or accelerate recorded timing.
- **Countdown:** provide preparation time before recording or playback begins.
- **Mouse jitter:** optionally vary pointer coordinates during playback.

## Job Editor

The Job Editor provides simplified and raw event views. It supports inspecting event details, editing timing, coordinates, keys, and delays, reordering or deleting steps, selecting multiple events, and undoing or redoing changes. **Simplify Recording** removes excess mouse-movement noise from large recordings while retaining meaningful actions.

## Global hotkeys

TaskForge uses configurable application-wide shortcuts that can operate while the main window is minimized.

| Action | Default |
| --- | --- |
| Run | `F1` |
| Record | Unassigned |
| Stop | `F2` |
| Pause/Resume | `F10` |

Bindings can be changed in Settings. Stop always retains a binding, and TaskForge keeps the previous binding if Windows rejects a shortcut because another application already owns it.

## Import and export

Macros are stored locally and can be exported as `.tmacro` files for backup or transfer. Imported jobs are added to the local library. Review imported automation before running it, particularly when it was created for a different screen layout or application state.

## Installation

1. Open [TaskForge Releases](https://github.com/tombletok/TaskForge-Releases/releases).
2. Open **TaskForge v0.6** after it is published.
3. Download `TaskForge_0.6.0_x64-setup.exe` from the release Assets section.
4. Run the installer and follow the setup prompts.
5. Launch TaskForge from the Start menu or installed shortcut.

The NSIS installer uses the normal per-user installation mode, so administrator rights are not ordinarily required. Automating an elevated application may require TaskForge to run with matching privileges.

## Compatibility and requirements

- Windows 10 or Windows 11, 64-bit x64.
- NSIS `.exe` installer.
- Windows is the only supported platform in this release.
- No internet connection or online account is required for normal recording, editing, storage, or playback after installation.
- No macOS or Linux package is included in the v0.6 release.

## Windows security warning

The v0.6 installer is not digitally signed. Microsoft Defender SmartScreen may therefore display an unrecognised publisher warning. Verify that the installer was downloaded from this official GitHub release and compare its SHA-256 checksum with the value in the release notes before deciding whether to continue.

## Privacy and ethical design

TaskForge keeps macro files and settings on the local computer. Normal recording, editing, import, export, and playback do not require an account or upload recorded automation to a remote service. The v0.6 application does not include an active telemetry or analytics integration.

Recording begins and ends under user control. TaskForge is intended for legitimate productivity, testing, accessibility, and desktop automation. Users are responsible for complying with laws, workplace policies, software licences, and third-party terms. Do not use TaskForge for unauthorised access, cheating, manipulation, or harmful automation.

## Availability and source licence

TaskForge v0.6 is free to download and use. It is **not currently an open-source release**: this public repository distributes installers and user documentation, does not contain the application source code, and has no open-source licence. The application package metadata identifies the current licence as proprietary. Do not assume rights to modify or redistribute the application.

## Known limitations

- The current public release is Windows-only and unsigned.
- Screen-coordinate macros depend on the expected display layout and application state.
- Window-relative playback stops when its target is missing, ambiguous, cannot be focused, or has materially changed size.
- Automating elevated windows can require matching privileges.
- Very large recordings may need **Simplify Recording** for easier review and editing.
- There is no automatic updater or cloud synchronisation in v0.6.

## Support and feedback

Report bugs and request features through [GitHub Issues](https://github.com/tombletok/TaskForge-Releases/issues). Include your Windows version, TaskForge version, expected result, actual result, and clear reproduction steps. Do not include passwords, tokens, personal recordings, or other sensitive data.

## Licence

No recognised open-source licence is included in this repository. TaskForge v0.6 is distributed for use under its current proprietary status. A licensing change requires an explicit owner decision and is not implied by public availability or by GitHub-generated source archives for this releases-only repository.

## Release history

- [TaskForge v0.6 release details](https://github.com/tombletok/TaskForge-Releases/releases/tag/v0.6) — available publicly after the draft is published.
- [All TaskForge releases](https://github.com/tombletok/TaskForge-Releases/releases)

Historical releases retain their original version names and tags.
