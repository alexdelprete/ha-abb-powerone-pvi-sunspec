# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Marketplace category** - the manifest declares the `energy.solar_batteries` category, used by
  the Home Assistant 2026.11 Marketplace for browsing.
- **Validation engine** - the options form uses probatio, Home Assistant's validation engine,
  instead of voluptuous. No user-visible change; Home Assistant 2026.9.0 remains the minimum.
- **Development tooling** - tests run on `pytest-homeassistant` 2026.11.0, the test package
  published by Home Assistant core.
- **Marketplace connectivity filter** - the manifest declares `modbus`.

### Fixed

- **Setup on Home Assistant 2027.5 and later** - removed the connection class constant that
  Home Assistant deletes in 2027.5; with it the integration would no longer have loaded.

## [4.2.0] - 2026-10-03

### ⚠️ Requirements

- Requires Home Assistant **2026.9.0** or newer (v4.1.8 required 2025.10.0)

### 🔧 Changed

- Modbus now goes through Home Assistant's shared Modbus connection (`modbus-connection`, bundled with HA)
  instead of a private pymodbus client: the integration no longer installs pymodbus, and it can share the
  inverter with other integrations reading it. Entities and their unique IDs are unchanged
- Removed the vendored pymodbus payload/constants modules
- Robust error handling: every failure to read the inverter (link down, timeout, refused or short reply, transport
  error) marks the sensors unavailable with a translated message and recovers on the next poll; readings SunSpec marks
  as "not implemented" show as unknown instead of bogus values
- The options flow tests new connection settings before saving them and refuses settings that reach a different
  inverter; changing only the polling interval is never blocked
- Config flow errors are translated (English, Portuguese) and the form keeps what you typed after an error

### 🐛 Bug Fixes

- Stopped passing the deprecated `via_device` to the device registry (setup would fail from HA 2027.8)
- Deleting the inverter device on its own is now refused as intended (the check never matched)
- An unknown inverter type no longer fails the whole poll with a `KeyError`
- An empty options register no longer fails the first read
- The total-energy scale factor is read as signed, per SunSpec
- A malformed hex model code in the options register no longer fails the first read
- Vendor operating state 32 reads "Fan Stuck" (was "Fan Staucked")
- **Operating State** now decodes register 108 with the SunSpec states (Off, Sleeping, Starting, MPPT,
  Throttled, Shutting Down, Fault, Standby); since 2021 it used ABB's Aurora table, so a producing inverter
  showed "Out OC". Its values change: update automations that test this sensor. ABB's own state stays in
  **Vendor Operating State**

### 🧪 Tests

- New test suite running the real API, coordinator, config flow and sensors against an in-memory Modbus unit

## [4.1.8] - 2026-08-11

Maintenance release adding local brand images and repository health fixes.

### ✨ Improvements

- Added local `brand/` folder (icons/logos) served natively by Home Assistant 2026.3+

### 🐛 Bug Fixes

- Removed URLs from config flow translation descriptions (hassfest compliance)
- Converted `Endian` enum to `StrEnum` (behavior unchanged)

### 🔧 CI/CD Improvements

- Removed expired `WORKFLOW_PAT` references breaking workflow authentication
- Modernized release workflow with version validation
- Fixed Lint for ruff 0.16.2 (docs excluded, PLR0917 ignored, Python 3.14)

### 📦 Dependencies

- Bumped `homeassistant` dev dependency to 2026.8.1 (resolves all Dependabot security alerts)

**Full Release Notes:** [docs/releases/v4.1.8.md](docs/releases/v4.1.8.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.7...v4.1.8>

---

## [4.1.7] - 2026-08-11

Critical bug fix release restoring compatibility with pymodbus 3.13.0 and newer.

### 🐛 Critical Bug Fixes

- Fixed integration failing to load with pymodbus >= 3.13.0 (`cannot import name 'pack_bitstring' from
  'pymodbus.pdu.pdu'`) by vendoring the removed `pack_bitstring`/`unpack_bitstring` helpers into `pymodbus_payload.py`

**Full Release Notes:** [docs/releases/v4.1.7.md](docs/releases/v4.1.7.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.6...v4.1.7>

---

## [4.1.6] - 2025-10-15

Maintenance release with dependency updates and CI/CD improvements.

### 📦 Dependencies

- Bumped pymodbus from 3.11.1 to 3.11.2
- Updated Home Assistant requirement to 2025.10.0+
- Updated development dependencies

### 🔧 CI/CD Improvements

- Fixed lint workflow: upgraded to Python 3.13 for HA 2025.10.2 compatibility
- Updated GitHub Actions dependencies

### 📚 Documentation

- Restructured release documentation following best practices

**Full Release Notes:** [docs/releases/v4.1.6.md](docs/releases/v4.1.6.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5...v4.1.6>

---

## [4.1.5] - 2025-10-12

Official stable release with comprehensive code quality improvements, critical bug fixes, and modernization to Home
Assistant 2025.3.0+ best practices.

### 🐛 Critical Bug Fixes

- **Fixed Sensor Availability** - Sensors now properly show as "unavailable" when inverter is offline instead of
  displaying stale data
- **Fixed Integration Unload KeyError** - Removed invalid cleanup of non-existent `hass.data[DOMAIN][entry_id]`
- **Fixed RuntimeWarning** - Added missing `await` to `api.close()` coroutine call
- **Fixed Duplicate Cleanup Error** - Removed incorrect `async_on_unload()` registration causing double cleanup
- **Fixed Resource Leak** - Per-entry resources now properly cleaned up for all config entries

### ✨ Code Quality Improvements

- Fixed all ruff warnings across entire codebase
- Created centralized logging helpers in `helpers.py`
- Added comprehensive type hints to all classes and instance variables
- Improved error handling patterns with dedicated helper methods
- Renamed `ConnectionError` to `VSNConnectionError` (avoid shadowing Python builtin)
- Fixed IPv6 address validation in `host_valid()` function

### ♻️ Modernization

- Updated to Home Assistant 2025.3.0+ patterns
- Refactored update listener to official HA pattern with automatic cleanup
- Optimized callbacks with proper `@callback` decorator usage
- Modernized integration unload process following HA best practices

### 📦 Dependencies

- Updated ruff from 0.13.3 to 0.14.0
- Updated softprops/action-gh-release from 2.3.4 to 2.4.0
- Compatible with pymodbus >= 3.11.1

### ⚠️ Requirements

- **Requires Home Assistant 2025.3.0 or newer**

**Full Release Notes:** [docs/releases/v4.1.5.md](docs/releases/v4.1.5.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.0...v4.1.5>

---

## [4.1.5-beta.6] - 2025-10-11

⚠️ **This is a BETA release** - Please test thoroughly before using in production

### 🐛 Critical Bug Fixes

- **Fixed Sensor Availability** - Sensors now properly show as "unavailable" when inverter is offline
  - Changed `api.py` to raise exceptions instead of returning `False` on connection failures
  - Fixes issue where sensors displayed stale data at night
  - `connect()` method now raises `VSNConnectionError` when inverter unreachable
  - `async_get_data()` method now raises exceptions when data read or connection fails

### 🧹 Other Changes

- Added `.zed` folder to `.gitignore`

**Full Release Notes:** [docs/releases/v4.1.5-beta.6.md](docs/releases/v4.1.5-beta.6.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.5...v4.1.5-beta.6>

---

## [4.1.5-beta.5] - 2025-10-10

⚠️ **This is a BETA release** - Please test thoroughly before using in production

### 🐛 Bug Fixes

- **Fixed Update Listener Management** - Removed incorrect `async_on_unload()` registration causing duplicate cleanup
- **Fixed Incorrect Async/Await Usage** - Corrected `@callback` decorator usage on synchronous methods

### ♻️ Refactoring

- **Refactored Update Listener** to official HA pattern from Config Entry Options docs
- **Optimized Callbacks** - Changed `async_reload_entry` and `async_update_device_registry` to `@callback`
- Removed `update_listener` from `RuntimeData` dataclass
- Removed manual cleanup in `async_unload_entry` (handled automatically by HA)

### 📦 Dependencies

- Bumped ruff from 0.13.3 to 0.14.0
- Bumped softprops/action-gh-release from 2.3.4 to 2.4.0

**Full Release Notes:** [docs/releases/v4.1.5-beta.5.md](docs/releases/v4.1.5-beta.5.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.4...v4.1.5-beta.5>

---

## [4.1.5-beta.4] - 2025-10-09

⚠️ **This is a BETA release** - Please test thoroughly before using in production

### 🔄 Integration Lifecycle Improvements

- **Modernized Unload Process** to follow HA 2025.3.0+ recommended pattern from Config Entry States blog post
- **Fixed Resource Leak** - Per-entry resources now properly cleaned up for all config entries
- Conditional cleanup with walrus operator (only if platform unload succeeds)
- Uses `async_loaded_entries(DOMAIN)` for last-entry check

### ⚠️ Requirements

- **Requires Home Assistant 2025.3.0 or newer**

**Full Release Notes:** [docs/releases/v4.1.5-beta.4.md](docs/releases/v4.1.5-beta.4.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.3...v4.1.5-beta.4>

---

## [4.1.5-beta.3] - 2025-10-08

⚠️ **This is a BETA release** - Please test thoroughly before using in production

### 🐛 Bug Fixes

- **Fixed KeyError on Integration Unload** - Removed invalid cleanup of non-existent `hass.data[DOMAIN][entry_id]`
- **Fixed RuntimeWarning** - Added missing `await` to `api.close()` coroutine call
- Code style improvements in `helpers.py`

**Full Release Notes:** [docs/releases/v4.1.5-beta.3.md](docs/releases/v4.1.5-beta.3.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.2...v4.1.5-beta.3>

---

## [4.1.5-beta.2] - 2025-10-07

⚠️ **This is a BETA release** - Please test thoroughly before using in production

### ✨ Code Quality Improvements

Continuation of beta.1 code quality improvements:

- Fixed all remaining ruff warnings in pymodbus compatibility modules
- Fixed PIE796 warnings (converted duplicate enum values to aliases)
- Removed unnecessary variable assignments before return statements
- All modules now fully compliant with ruff linting standards

**Full Release Notes:** [docs/releases/v4.1.5-beta.2.md](docs/releases/v4.1.5-beta.2.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.1...v4.1.5-beta.2>

---

## [4.1.5-beta.1] - 2025-10-06

⚠️ **This is a BETA release** - Please test thoroughly before using in production

### 🐛 Bug Fixes

- Fixed IPv6 address validation in `host_valid()` function (was only accepting IPv4)

### ✨ Code Quality Improvements

- Renamed `ConnectionError` to `VSNConnectionError` (avoid shadowing Python builtin)
- Fixed all TRY300 warnings (moved return statements outside try blocks)
- Fixed all TRY301 warnings (abstracted raise statements to helper functions)
- Fixed RET505 warnings (removed unnecessary else after return)
- Replaced f-strings in logger calls with `%s` formatting (ruff G004)
- Created centralized logging helpers module (`helpers.py`)
- Refactored all modules to use centralized logging helpers
- Added comprehensive type hints to all classes
- Created helper methods for consistent exception handling
- Moved `host_valid()` utility to `helpers.py` for better organization
- Fixed Pylance type checker warnings

**Full Release Notes:** [docs/releases/v4.1.5-beta.1.md](docs/releases/v4.1.5-beta.1.md)

**Full Changelog:** <https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.0...v4.1.5-beta.1>

---

## [4.1.0] - Previous stable release

See GitHub releases for details on v4.1.0 and earlier versions.

[Previous release notes available on GitHub](https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/releases)

---

## Links

- [Unreleased]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.6...HEAD
- [4.1.6]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5...v4.1.6
- [4.1.5]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.0...v4.1.5
- [4.1.5-beta.6]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.5...v4.1.5-beta.6
- [4.1.5-beta.5]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.4...v4.1.5-beta.5
- [4.1.5-beta.4]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.3...v4.1.5-beta.4
- [4.1.5-beta.3]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.2...v4.1.5-beta.3
- [4.1.5-beta.2]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.5-beta.1...v4.1.5-beta.2
- [4.1.5-beta.1]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/compare/v4.1.0...v4.1.5-beta.1
- [4.1.0]: https://github.com/alexdelprete/ha-abb-powerone-pvi-sunspec/releases/tag/v4.1.0
