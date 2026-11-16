# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Calendar Versioning](https://calver.org/) following [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339).

## [Unreleased]

### Changed

- <kbd>Win</kbd>+<kbd>letter</kbd> hotkeys now cycle through the instances of the application on the current virtual desktop if one is already focused (e.g., pressing <kbd>Win</kbd>+<kbd>E</kbd> repeatedly switches between Explorer windows)

## [2026-11-10] - 2026-11-10

### Added

- <kbd>Win</kbd>+<kbd>C</kbd> for the Claude desktop app

### Changed

- Windows Terminal moved from <kbd>Win</kbd>+<kbd>C</kbd> to <kbd>Win</kbd>+<kbd>T</kbd>

## [2026-11-04] - 2026-11-04

### Added

- <kbd>Win</kbd>+<kbd>N</kbd> for Notepad++

### Removed

- <kbd>Win</kbd>+<kbd>+</kbd> for Notepad++ - that shortcut is kept free for the Windows Magnifier

## [2026-05-04] - 2026-05-04

### Changed

- Consolidated all scripts into a single [MyScripts.ahk](MyScripts.ahk) with a shared `ActivateOrRun` helper. Toggle a binding by commenting or uncommenting its line.

### Removed

- Per-application `.ahk` files (`Firefox.ahk`, `Chrome.ahk`, `IntelliJ.ahk`, etc.) — superseded by `MyScripts.ahk`.

## [2025-10-19] - 2025-10-19

### Added

- <kbd>Win</kbd>+<kbd>O</kbd> for Microsoft OneNote

## [2025-10-13] - 2025-10-13

### Added

- <kbd>Win</kbd>+<kbd>C</kbd> for Windows Terminal

### Changed

- Update top AHK 2.0

## [2021-09-13] - 2021-09-13

### Added

- Initial AutoHotkey v1 version

[Unreleased]: https://github.com/koppor/autohotkey-scripts/compare/2026-11-10...HEAD
[2026-11-10]: https://github.com/koppor/autohotkey-scripts/compare/2026-11-04...2026-11-10
[2026-11-04]: https://github.com/koppor/autohotkey-scripts/compare/2026-05-04...2026-11-04
[2026-05-04]: https://github.com/koppor/autohotkey-scripts/compare/2025-10-19...2026-05-04
[2025-10-19]: https://github.com/koppor/autohotkey-scripts/compare/2025-10-13...2025-10-19
[2025-10-13]: https://github.com/koppor/autohotkey-scripts/compare/2021-09-13...2025-10-13
[2021-09-13]: https://github.com/koppor/autohotkey-scripts/releases/tag/2021-09-13
