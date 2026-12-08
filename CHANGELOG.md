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

- Cover: the official logo of PiKVM (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-15

### Added

- PiKVM over its local HTTPS API (kvmd): one device with the power and disk
  LEDs of the machine (ATX), the PiKVM temperature, and the Shut down, Power
  on, Force power off and Reset buttons.
- Certificate of the PiKVM trusted in two clicks (or typed); a changed one
  stops everything until trusted again.
- User name and password in the kvmd headers; a 403 on the ATX read refuses
  them (6-bit salted mark in /data), never tried again until new credentials
  or the Test button. Two-factor authentication: "Log in with a 2FA code"
  button, the session token in memory only, the code never kept.
- Shut down never held back (no option, pause, read nor command in flight);
  retried while the PiKVM does not take it, kept in /data and sent again by
  reads showing the machine on (3 times, 2 min at most).
- Power on, Force power off and Reset off by default, decided on a fresh read,
  one per 30 s, refused for 1 min after a shutdown.
- A kept shutdown is dropped as soon as a Power on or Reset leaves, and its
  tries keep the address, certificate and credentials of the PiKVM clicked.
- 429/5xx pause (1 min to 6 h) kept in /data; the last read paces a restart.

[Unreleased]: https://github.com/LM1LC3N7/gladys-pikvm/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-pikvm/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-pikvm/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-pikvm/releases/tag/v0.1.1
