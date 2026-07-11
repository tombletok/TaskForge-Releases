# TaskForge v0.6

TaskForge v0.6 is the current public Windows release of the TaskForge desktop macro recorder and automation tool.

## Highlights

- Record mouse movement, clicks, wheel input, keyboard actions, and timing.
- Save and replay automation jobs from a searchable local library.
- Edit timing, coordinates, keys, delays, event order, and selections before playback.
- Switch between simplified and raw event views and simplify mouse-heavy recordings.
- Pause, resume, and stop active playback with visible progress and status.
- Run jobs once, a selected number of times, or until stopped.
- Adjust playback speed, countdown, and optional mouse jitter.
- Configure global Run, Record, Stop, and Pause/Resume shortcuts.
- Import and export portable `.tmacro` job files.
- Use screen coordinates or Windows window-relative Auto-detect and Selected window targeting.
- Updated main workspace, Settings, Help, Job Editor, and activity presentation.

## Screenshots

### Main workspace

![TaskForge v0.6 main workspace](https://raw.githubusercontent.com/tombletok/TaskForge-Releases/main/assets/screenshots/taskforge-main.png)

### Settings

![TaskForge v0.6 Settings](https://raw.githubusercontent.com/tombletok/TaskForge-Releases/main/assets/screenshots/taskforge-settings.png)

### Job Editor

![TaskForge v0.6 Job Editor](https://raw.githubusercontent.com/tombletok/TaskForge-Releases/main/assets/screenshots/taskforge-jobeditor.png)

## Compatibility

- Windows 10 and Windows 11.
- 64-bit x64 NSIS installer.
- Windows-only public package for this release.
- No macOS or Linux package is included.
- An internet connection or online account is not required for normal use after installation.

## Installation

1. Download `TaskForge_0.6.0_x64-setup.exe` from the **Assets** section below.
2. Run the installer.
3. Follow the setup prompts.
4. Launch TaskForge from the Start menu or installed shortcut.

The installer is not digitally signed. Microsoft Defender SmartScreen may display an unrecognised publisher warning. Verify that the installer came from this official GitHub release and compare its SHA-256 checksum before deciding whether to continue.

## Privacy and responsible use

TaskForge stores macros and settings locally. Normal recording, editing, import, export, and playback do not require an online account or upload recorded automation to a remote service. The v0.6 application does not include an active telemetry or analytics integration.

Use TaskForge only for lawful, authorised productivity, testing, accessibility, and desktop automation. You are responsible for complying with workplace policies, software licences, and third-party terms.

TaskForge v0.6 is free to download and use, but it is not currently an open-source release. The public repository contains release documentation and assets rather than the application source, and no open-source licence is present.

## Known limitations

- Windows-only and unsigned.
- Screen-coordinate macros depend on the expected display layout and application state.
- Window-relative playback stops if its target is missing, ambiguous, cannot be focused, or has materially changed size.
- Automating elevated applications may require TaskForge to run with matching privileges.
- Very large recordings may benefit from **Simplify Recording** before detailed editing.
- No automatic updater or cloud synchronisation is included in v0.6.

## Installer verification

- **Filename:** `TaskForge_0.6.0_x64-setup.exe`
- **Size:** 4,937,917 bytes (approximately 4.71 MiB)
- **SHA-256:** `385E8A2C7534AE0167268A0394011D2EB6F63FAD5ACBC7B31855D26D30B28BE5`

## Feedback and issues

Report bugs or request features through [TaskForge-Releases Issues](https://github.com/tombletok/TaskForge-Releases/issues). Include your Windows version, TaskForge version, expected result, actual result, and reproduction steps without sharing sensitive data.
