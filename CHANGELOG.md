# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of ATREA (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-05

### Added

- Atrea heat recovery ventilation (RD5 regulation) through the unit's local
  web page: current mode, program, fan power asked and current, outdoor,
  supply, extract, exhaust, indoor and average outdoor temperatures,
  temperature asked, heating, cooling, filters to change, active alerts and
  warnings and their codes.
- One session kept with the unit; a refused password is not tried again on
  its own after two refusals in a row.
- Commands behind "Allow the commands" (off by default): the mode (among
  those the unit lets be chosen) and the fan power (12 to 100 %); "Stop the
  unit" never depends on the option, is kept until a mode is chosen, is never
  given up while it has not reached the unit, and is sent again after a
  restart when it may not have landed (the guide lists when it can fail).
- "Test the connection" button, docs in English and French, cover image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-atrea/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-atrea/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-atrea/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-atrea/releases/tag/v0.1.1
