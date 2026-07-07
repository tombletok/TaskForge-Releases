# Manual commit from Ubuntu server run (You need to be inside the Git repo folder):
cd /opt/taskforge/repo && git pull origin master

# TaskForge

TaskForge-Releases is the public release and documentation repository for TaskForge. The main application source code is currently private while the product is in early development. Official installers, release notes, documentation, and changelogs are published here.

## Current public release

- Version: `0.0.4-alpha`
- Platform: Windows x64
- Status: Early alpha
- Release page: [Latest release](https://github.com/tombletok/TaskForge-Releases/releases/latest)

## Download

Download the latest official Windows installer from the GitHub Releases page:

- [Download TaskForge for Windows](https://github.com/tombletok/TaskForge-Releases/releases/latest)

## Installation

1. Open the latest release page.
2. Download the Windows x64 installer asset.
3. Run the installer on your Windows PC.
4. Follow the on-screen setup steps.

If Windows shows a security prompt, confirm that you are installing the official TaskForge release from the public releases repository.

## Screenshots

Screenshots will be published here as public-safe release previews.

## Changelog

- Initial public release documentation repository created.
- Release distribution now points users to the public TaskForge-Releases repository.
- Public-facing messaging now separates releases and documentation from the private source repository.

For the latest notes, visit the [release history](https://github.com/tombletok/TaskForge-Releases/releases).

## Roadmap

- Publish release notes for each official build.
- Add more screenshots and installation guidance.
- Document supported versions and update behavior.
- Expand FAQ and known-issues notes as the product matures.

## FAQ

- **What is TaskForge?**
  TaskForge is a lightweight Windows desktop automation tool for recording, saving, and replaying repeatable mouse and keyboard workflows.
- **Is TaskForge free?**
  TaskForge is currently distributed as an early public release. Check the release page for current availability details.
- **Where can I download TaskForge?**
  Download the official installer from the [latest release page](https://github.com/tombletok/TaskForge-Releases/releases/latest).
- **Is the source code public?**
  No. The main application source code remains private while the product is in early development.
- **Why is the source code private?**
  The team is keeping the implementation private during early development while still publishing safe public releases and documentation.
- **Does TaskForge store my macros in the cloud?**
  No. TaskForge is local-first and keeps macro files on your computer unless you choose to export them elsewhere.
- **Does TaskForge require an account?**
  No. TaskForge does not require a cloud account for normal use.
- **How do I report bugs?**
  Use the GitHub Issues section or the support instructions in the latest release notes.
- **How do updates work?**
  Updates are published as new GitHub Releases. Download the newest installer from the latest release page when an update is available.
- **Is TaskForge production-ready?**
  Not yet. It is still in early alpha and should be treated as an evolving release.

## Privacy and local-first note

TaskForge is designed to keep macro files on the user's computer. It does not require a cloud account for normal use, and it is intended to be straightforward to install and run locally.

## Responsible use

TaskForge is intended for legitimate productivity, testing, accessibility, and desktop automation workflows. Users are responsible for ensuring their use complies with applicable laws, workplace policies, software licences, and third-party terms of service. TaskForge does not endorse abuse, unauthorized access, platform manipulation, or violation of any service rules.

## Support and bug reports

- Use the [latest release page](https://github.com/tombletok/TaskForge-Releases/releases/latest) for the current download and release notes.
- Report bugs and request features through the public GitHub issue tracker when it is available for the release.
- Include your Windows version, TaskForge version, and the steps you followed when describing a problem.

## Notes

- This repository is for public releases and documentation only, not source code.
- No private deployment secrets, SSH keys, or internal infrastructure details are stored here.
- Official installers should be published as GitHub Release assets rather than committed directly to the repository.
