# ESPHome: local Bluetooth control for Best / Broan-NuTone range hoods

Control a **Best** range hood (the "Best Kitchen" app) from Home Assistant **without the cloud**, using a cheap ESP32 running ESPHome.

## Supported models

| Model | File | What works over Bluetooth |
|---|---|---|
| **HBN1306SS** | `best-hood.yaml` | everything below |
| **HBN65366SS** | `best-hood.yaml` | everything below (tested in [PR #5](https://github.com/WheapLabs/esphome-best-hood/pull/5)) |
| **WCS1306SS** | `best-hood.yaml` | everything below (tested in [issue #1](https://github.com/WheapLabs/esphome-best-hood/issues/1), with v1.0.1) |
| **HBN542912SS** | `best-hood.yaml`, [set to 8 levels](#hoods-with-8-fan-speeds-and-8-light-levels) | everything below, with 8 fan speeds and 8 light levels (tested in [issue #12](https://github.com/WheapLabs/esphome-best-hood/issues/12)) |

All four models use the same file, `best-hood.yaml`. The HBN542912SS needs three lines changed, see below.

Other Best / Broan-NuTone hoods using the same app may work: please open an issue with your model, working or not.

With `best-hood.yaml` you get in Home Assistant:

| Entity | What it does |
|---|---|
| Fan | 4 speeds, off (8 on the HBN542912SS, see below) |
| Light | on/off and a continuous slider (brightness is mapped to level 1-3, or 1-8) |
| SmartSense | the hood's automatic mode |
| Delay off | the hood's delayed stop |
| Bluetooth | is the ESP32 connected to the hood |
| Model, Wi-Fi signal, Restart, Reconnect | diagnostics |
| Light colour temperature, SmartSense mode, sensitivity, light and light delay | only with `extra_settings: "true"` (HBN542912SS, see below) |

Changes made with the hood's own buttons show up in Home Assistant right away. The phone app keeps working alongside the ESP32.

## What you need

- An ESP32 with Bluetooth (tested: ESP-WROOM-32 "esp32dev"), powered near the hood (a few metres).
- ESPHome (the Home Assistant app or the CLI).

## Install

1. Copy `best-hood.yaml` into your ESPHome folder.
2. Add to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `best_hood_api_key` (generate one in the ESPHome dashboard), `best_hood_ap_password`.
3. Put your hood's Bluetooth address in `hood_mac` (see below).
4. Install on the ESP32, then add the device in Home Assistant (it is discovered automatically).

### Find your hood's Bluetooth address

The hood only appears on Bluetooth **after** it hears the wake-up advertisement. Flash the file once with the placeholder address, then watch the ESP32 logs for a minute. As long as the ESP32 is not connected, it prints every hood whose name starts with `BEST`:

```
[I][hood]: Found 'BEST WCS1306SS' at XX:XX:XX:XX:XX:XX (RSSI -62)
```

Put that address in `hood_mac` and install again. Until then, `Connection open error, status=133` lines are normal: the ESP32 is trying to reach the placeholder address.

Shortcut: on our HBN1306SS the Bluetooth address is the hood's Wi-Fi MAC + 2 (for example Wi-Fi `…:A0` → Bluetooth `…:A2`), so your router may already show it.

Nothing shows up? Keep the ESP32 within a few metres of the hood and close the Best Kitchen app on your phone while testing.

### Hoods with 8 fan speeds and 8 light levels

Most hoods have 4 fan speeds and 3 light levels. Some, like the HBN542912SS, have 8 and 8. Set it at the top of `best-hood.yaml`:

```yaml
substitutions:
  fan_speeds: "8"
  light_levels: "8"
```

With 8 fan speeds, the file also writes and reads the speed on `21017` instead of `21005` (`fan_speed_char`): the HBN542912SS
ignores speed writes to `21005`. If your hood has 8 speeds but still uses `21005`, or the other way round, replace the
`fan_speed_char` line with `fan_speed_char: "21005"` (or `"21017"`) and please tell us in an issue.

Thanks to the contributor in [issue #12](https://github.com/WheapLabs/esphome-best-hood/issues/12) who found and tested this, `21017` included.

### Extra settings (HBN542912SS)

The HBN542912SS also has a light colour temperature and more SmartSense options. Turn them on at the top of
`best-hood.yaml`:

```yaml
substitutions:
  extra_settings: "true"
```

| Entity | Characteristic | Values |
|---|---|---|
| Light colour temperature | 21090 | 0 (warmest) to 7 (coolest) |
| SmartSense mode | 21092 | Heat only (1), Heat and air quality (2) |
| SmartSense sensitivity | 21042 | Low (0), Medium (1), High (2) |
| SmartSense light | 21094 | SmartSense also turns the light on (0/1) |
| SmartSense light delay | 21096 | 1 to 10 min (sent in milliseconds, `60000` = 1 min) |

Off by default: these entities are then hidden and never read or written, so hoods without these settings work and
log exactly as before. Thanks to the contributor in [issue #16](https://github.com/WheapLabs/esphome-best-hood/issues/16) who found them.

## How it works

The protocol was found by analysing the Best Kitchen app:

1. **Wake-up advertisement.** The hood is invisible on Bluetooth until it sees an advertisement with company ID `0x5665` and the bytes `E4 D6 14 27 35 47`. The ESP32 broadcasts it all the time. These 6 bytes are **not an address**: they are a fixed constant hard-coded in the Best Kitchen app (`[228, 214, 20, 39, 53, 71]`), the same for every hood and every phone, so you don't need to change them.
2. **Pairing without bonding.** Reads fail until the link is encrypted, but the hood drops the connection if asked to store a bond. "Just Works" encryption **without bonding** (`auth_req_mode: no_bond`) works, so it is redone on every connection.
3. **Values** are single ASCII digits in GATT service `47e36221-a32f-4980-bf17-341fd4f20000`:

| Characteristic (…suffix) | Meaning |
|---|---|
| 21001 | fan on/off (0/1) |
| 21005 | fan speed (0 = off, 1-4); on the HBN542912SS, it reports the speed but ignores writes |
| 21017 | fan speed on the HBN542912SS (0 = off, 1-8), read and written |
| 21020 | light on/off (0/1) |
| 21026 | light level (0 = off, 1-3; 1-8 on the HBN542912SS) |
| 21040 | SmartSense (0/1) |
| 21050 | delay off (0/1) |
| 21090, 21092, 21042, 21094, 21096 | HBN542912SS extra settings, see [Extra settings](#extra-settings-hbn542912ss) |
| 11065 | model |

Writes need a response. The hood notifies every change.

**Safety:** the ESP32 never writes anything before it has received the hood's current values, so an ESP32 reboot never switches the hood off.

## Known limits

- Tested on **one** HBN1306SS (September 2026), **one** WCS1306SS (October 2026, v1.0.1, [issue #1](https://github.com/WheapLabs/esphome-best-hood/issues/1)), **one** HBN65366SS (October 2026, thanks to the contributor in [PR #5](https://github.com/WheapLabs/esphome-best-hood/pull/5)) and **one** HBN542912SS (November 2026, 8 speeds and 8 levels, thanks to the contributor in [issue #12](https://github.com/WheapLabs/esphome-best-hood/issues/12)).
- Which hoods use `21017` for the fan speed is a guess from one model: `best-hood.yaml` picks it for every hood with more than 4 speeds.
- The wake-up bytes work on every model tested so far. If your hood stays invisible, please report it.
- ESPHome logs `Cannot poll, not connected` for a characteristic your hood doesn't have, even while the link is fine.
- ESPHome also logs it for a characteristic the ESP32 can't *see*: by default ESP-IDF caches only 40 GATT characteristics and silently drops the rest. Best hoods can have more: an HBN65366SS has 54, and `21026` and `21050` were among the missing ones until the limit was raised. `best-hood.yaml` sets `CONFIG_BT_GATTC_MAX_CACHE_CHAR: "100"`, which is what made the WCS1306SS work completely (it was tested with v1.0.1 or later; an older copy of the file needs this line).
- The Bluetooth watchdog reconnects after 2 and 4 minutes without a working link and restarts the ESP32 after 6. A
  hood that answers but never reports its fan speed is not restarted: the log says
  `fan speed (21005) was never received` instead, and fan control stays off until we know where your model keeps it
  ([issue #19](https://github.com/WheapLabs/esphome-best-hood/issues/19)).
- A hood firmware update could change the protocol.
- The hood's Wi-Fi/cloud control is not used.

## Contributing

Issues and pull requests are welcome. Work on a branch, give the pull request an English title
`type(scope): summary` (`feat`, `fix`, `docs`, `refactor`, `chore`, `test`; 72 characters at most),
fill in the [template](.github/pull_request_template.md) and add a change note in [changes/](changes/README.md)
(`changes/<short-name>.<patch|minor|major>.md`) instead of editing `CHANGELOG.md`. Every pull request is checked
automatically (the YAML must pass `esphome config`, the change notes must be valid, and a secret scan must find
nothing). Never commit a real Bluetooth or IP address, Wi-Fi credentials or API keys.

Releases are automatic: after each merge into `main`, GitHub turns the waiting notes into a new version in
[CHANGELOG.md](CHANGELOG.md), then tags it and publishes its [release](https://github.com/WheapLabs/esphome-best-hood/releases).

## License

MIT — © 2026 WheapLabs. Not affiliated with Best or Broan-NuTone.
