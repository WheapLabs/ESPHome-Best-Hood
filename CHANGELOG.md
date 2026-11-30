# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

Pending changes wait as notes in [changes/](changes/README.md); each merge into `main`
turns them into a new version here, with its tag and GitHub release.

## [1.4.1] - 2026-11-30

### Fixed

- The Bluetooth watchdog no longer restarts the ESP32 every 6 minutes on a hood that answers but never reports
  its fan speed: any value from the hood now counts as a working link, and the log names the missing fan speed
  characteristic instead ([#19](https://github.com/WheapLabs/esphome-best-hood/issues/19)).
- The Bluetooth diagnostic sensor shows the link as connected on such hoods too.

## [1.4.0] - 2026-11-24

### Added

- Automatic Bluetooth watchdog: if the encrypted link to the hood stays down, the ESP32 retries a
  clean Bluetooth reconnect after 2 and 4 minutes, then performs a clean reboot after 6 minutes to
  reset the BLE stack without needing a power cycle (reboot is skipped while `hood_mac` is still
  the placeholder `AA:BB:CC:DD:EE:FF` during initial setup).

### Fixed

- Reset the cached fan speed on Bluetooth disconnect so the `Bluetooth` diagnostic sensor only
  reports connected again once encrypted readings actually resume.

## [1.3.0] - 2026-11-09

### Added

- `extra_settings: "true"` adds the light colour temperature and the SmartSense mode, sensitivity,
  light and light delay found on the HBN542912SS. Off by default: the entities are then hidden and
  never read or written, so other hoods work as before. Found and tested by the contributor in
  [#16](https://github.com/WheapLabs/esphome-best-hood/issues/16)
  ([#17](https://github.com/WheapLabs/esphome-best-hood/pull/17)).

### Changed

- The automatic check validates the file with ESPHome 2026.10.2, the latest release.

### Fixed

- HBN542912SS: the fan speed set from Home Assistant now reaches the hood. With more than 4 fan
  speeds, `best-hood.yaml` writes and reads the speed on characteristic `21017` instead of `21005`,
  which this model ignores; the new `fan_speed_char` setting can force either one. Hoods with 4
  speeds are unchanged. Found and tested by the contributor in
  [#12](https://github.com/WheapLabs/esphome-best-hood/issues/12)
  ([#17](https://github.com/WheapLabs/esphome-best-hood/pull/17)).

## [1.2.1] - 2026-11-03

### Documentation

- README (EN/FR): on the HBN542912SS, setting the fan speed from Home Assistant
  does not work yet, and speed changes made elsewhere can take up to 60 s to show
  ([#12](https://github.com/WheapLabs/esphome-best-hood/issues/12)).

## [1.2.0] - 2026-11-02

### Added

- A check on every pull request: `esphome config` on `best-hood*.yaml` with throwaway
  secrets, and a secret scan (gitleaks).
- `best-hood.yaml`: two substitutions, `fan_speeds` (default `"4"`) and
  `light_levels` (default `"3"`), for hoods with more levels. Set both to `"8"`
  on an HBN542912SS ([#12](https://github.com/WheapLabs/esphome-best-hood/issues/12)).
  The defaults behave exactly as before.

### Documentation

- README (EN/FR): the HBN542912SS is confirmed working, with 8 fan speeds and
  8 light levels; explain the two substitutions, and note its light colour
  temperature characteristic (`21090`)
  ([#12](https://github.com/WheapLabs/esphome-best-hood/issues/12)).

## [1.1.0] - 2026-10-26

### Removed

- `best-hood-wcs1306ss.yaml`: with the GATT cache fix of v1.0.1, a WCS1306SS
  works fully with `best-hood.yaml` (fan with 4 speeds, light on/off and
  levels, delay off, SmartSense;
  [#1](https://github.com/WheapLabs/esphome-best-hood/issues/1),
  [#8](https://github.com/WheapLabs/esphome-best-hood/pull/8)). If you use
  the old file, switch to `best-hood.yaml`.

### Documentation

- README (EN/FR): one file, `best-hood.yaml`, for the three confirmed models
  (HBN1306SS, HBN65366SS, WCS1306SS); add the HBN65366SS and WCS1306SS notes.

## [1.0.1] - 2026-10-24

### Fixed

- Both files raise ESP-IDF's GATT characteristic cache
  (`CONFIG_BT_GATTC_MAX_CACHE_CHAR: "100"`). The default of 40 silently hid
  the last characteristics of hoods that have more: on an HBN65366SS (54
  characteristics) the light level (`21026`) and delay-off (`21050`) were
  missing and logged `Cannot poll, not connected`
  ([#5](https://github.com/WheapLabs/esphome-best-hood/pull/5)).

## [1.0.0] - 2026-10-21

### Added

- `best-hood.yaml`: local Bluetooth control of the Best HBN1306SS with an
  ESP32 (fan with 4 speeds, light with 3 levels, SmartSense, delay-off,
  connection and diagnostics), no cloud.
- `best-hood-wcs1306ss.yaml` for the WCS1306SS: fan, light on/off and
  SmartSense, the only features it offers over Bluetooth
  ([#1](https://github.com/WheapLabs/esphome-best-hood/issues/1), [#2](https://github.com/WheapLabs/esphome-best-hood/pull/2)).
- English and French README with the protocol notes.
- This changelog and a pull request template.

### Fixed

- "Find your hood's Bluetooth address": each nearby `BEST…` hood and its
  address are now logged while the ESP32 is not connected
  ([#2](https://github.com/WheapLabs/esphome-best-hood/pull/2)).

[1.4.1]: https://github.com/WheapLabs/esphome-best-hood/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/WheapLabs/esphome-best-hood/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/WheapLabs/esphome-best-hood/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/WheapLabs/esphome-best-hood/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/WheapLabs/esphome-best-hood/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/WheapLabs/esphome-best-hood/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/WheapLabs/esphome-best-hood/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/WheapLabs/esphome-best-hood/releases/tag/v1.0.0
