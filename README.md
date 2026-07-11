<p align="center">
  <img src="assets/logo-full.svg" width="420" alt="TaskForge — Automate. Record. Replay." />
</p>

# TaskForge v0.6

TaskForge is a local-first Windows x64 application for recording, editing, saving, and replaying mouse and keyboard workflows. This repository contains public downloads and user-facing release information; the application source code is private.

Visit the official website at [taskforgeautomation.com](https://taskforgeautomation.com).

> **Release status:** v0.6 is prepared but its installer has not yet been uploaded. Check the [release history](https://github.com/tombletok/TaskForge-Releases/releases) for availability.

<img src="assets/screenshots/taskforge-main.png" width="100%" alt="TaskForge v0.6 main workspace showing macro library and playback controls" />

## Features

- Record mouse movement, clicks, wheel input, keyboard actions, and timing.
- Run once, X times, or until stopped, with speed, countdown, mouse jitter, pause, and resume controls.
- Configure application-wide global shortcuts. Defaults: Run `F1`, Record unassigned, Stop `F2`, Pause/Resume `F10`.
- Edit timing, coordinates, keys, delays, and event order; simplify mouse-heavy recordings before saving.
- Search, rename, duplicate, delete, import, and export local `.tmacro` files.
- Use Screen coordinates or Windows window-relative Auto-detect and Selected window targeting.

## Download and installation

1. Open [TaskForge Releases](https://github.com/tombletok/TaskForge-Releases/releases).
2. Select the v0.6 release after it is published.
3. Download the Windows x64 installer.
4. Run the installer and follow the setup prompts.

Preview builds may be unsigned, so Windows can show a reputation or security warning. Verify that the installer came from this repository before continuing. The stable alias `TaskForge_latest_x64-setup.exe` will not resolve until the v0.6 Release is published.

## Basic use

1. Choose **New Macro**, name the workflow, and select Screen or window-relative targeting.
2. Start recording and complete the workflow after the countdown.
3. Press the configured Stop shortcut (`F2` by default).
4. Select the saved macro, choose repeat, speed, countdown, and jitter settings, then choose **Run**.
5. Use `F10` by default to pause/resume and `F2` to stop playback.

## More screenshots

| Settings | Job Editor |
| --- | --- |
| <img src="assets/screenshots/taskforge-settings.png" width="100%" alt="TaskForge Settings showing global shortcuts and window targeting information" /> | <img src="assets/screenshots/taskforge-jobeditor.png" width="100%" alt="TaskForge Job Editor showing simplified events and recording cleanup" /> |

## Requirements and limitations

- Supported release platform: Windows x64.
- TaskForge v0.6 is an early preview; it is not code-signed or presented as production-proven.
- Native macOS and Linux recording/playback are not verified.
- Window-relative targeting stops if its target is missing, ambiguous, cannot be focused, or has materially changed size.
- There is no auto-updater, cloud sync, or mandatory account.
- This repository has no public licence file. Do not assume redistribution rights.

## Support

Report bugs and request features through [GitHub Issues](https://github.com/tombletok/TaskForge-Releases/issues). Include your Windows version, TaskForge version, expected result, actual result, and reproduction steps.

For downloads and release notes, use the [TaskForge Releases page](https://github.com/tombletok/TaskForge-Releases/releases).

## Responsible use

TaskForge is intended for legitimate productivity, testing, accessibility, and desktop automation. Users are responsible for complying with applicable laws, workplace policies, software licences, and third-party terms. TaskForge does not endorse unauthorized access, cheating, platform manipulation, or other abuse.

Official installers belong in [GitHub Releases](https://github.com/tombletok/TaskForge-Releases/releases), not in the repository history.
