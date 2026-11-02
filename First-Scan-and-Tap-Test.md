# First scan and tap test

Two checks prove you're receiving **your** meter:

1. **The scan** shows which transmitters your radio can hear.
2. **The tap test** runs a known amount of water, so you can see your meter respond.

> [!TIP]
> **What you'll need**
> - [ ] ha-taggle installed ([add-on](Installing-the-Add-on), [Docker](Installing-with-Docker) or [Python](Python-CLI))
> - [ ] The antenna in its best spot ([placement tips](Hardware-and-Antennas#placement))
> - [ ] **65 minutes** for the scan
> - [ ] A 10 L bucket, for the tap test
> - [ ] Nobody else using water during the tap test

## Part 1: The scan

### Why 65 minutes?

Transmitters send only **about once an hour**. A 65-minute scan makes sure you catch at least one message, with a few minutes spare.

### Start a scan

| Install | How |
| --- | --- |
| Add-on | Set `scan_minutes: 65` (and `meter_ids: []` if you don't know your ID). Save, then restart. Watch the **Log** tab. |
| Docker | `docker compose run --rm taggle --config /config/options.json --scan 65` |
| Python | `taggle-rx --config config.json --scan 65` |

Scan mode **doesn't** create MQTT entities or save usage. It stops on its own when the time is up.

### Read the output

Each valid message prints one line. This is a **made-up example**:

```json
{"meter_id": 123456, "snr_median_db": 12.4, "signal_level_dbfs": -43.2}
```

| Field | Meaning |
| --- | --- |
| `meter_id` | The transmitter ID it heard |
| `snr_median_db` | **[SNR](Glossary#snr)**, signal-to-noise ratio in decibels. Higher is better. |
| `signal_level_dbfs` | Signal level in **[dBFS](Glossary#dbfs)**. Closer to 0 means stronger. |
| `counts` | Raw counters. Shown **only** for IDs already in `meter_ids`, and only for clear (unencrypted) messages. |

> [!NOTE]
> **Is my SNR good enough?** There's no proven "good" number yet. The SNR here is measured *after* decoding (a "despread correlation" estimate), not straight off the antenna. The automated tests check test signals exceed 5 dB, but that's a test setting, not a rule. The real test is: **do you get a valid message every hour?** Use SNR to compare antenna positions.

> [!IMPORTANT]
> You'll probably hear **other people's meters** too. That's normal: radio goes everywhere. Hearing an ID doesn't make it yours. Only ever configure your own.

### Nothing heard?

1. [ ] Check the antenna is screwed on and the USB light is on.
2. [ ] Move the antenna to a window facing the meter, or higher up.
3. [ ] Use the USB extension to get the dongle away from the computer.
4. [ ] Try `gain: 49`. If things get *worse*, the receiver is overloading, so go back down.
5. [ ] Wait another **full 65 minutes** after each change.
6. [ ] Still nothing? Your area may use a different channel, or a mobile-network meter. See [Troubleshooting](Troubleshooting).

## Part 2: The tap test

The tap test proves an ID is yours. Do it even if your label is perfectly readable. It also confirms the counts work.

1. [ ] Put your ID (or best guess) in `meter_ids` and set `scan_minutes: 0`. Save and restart. This is normal mode.
2. [ ] Wait for a normal reading. `last_seen` updates. Note the time and the `last_hour` value.
3. [ ] Make sure **nothing else is using water**: no washing machine, irrigation or toilet refills.
4. [ ] Fill a **10 L bucket twice** (20 L total). Note the time.
5. [ ] Wait for the **next** hourly reading. `last_hour` should jump.
6. [ ] If the jump looks split, check the reading after that too. Your water may straddle two radio hours.
7. [ ] Reuse the water on the garden.

> [!NOTE]
> **Don't expect "20".** Until you [calibrate](Calibration), the numbers are **pulses**, not litres. You're just looking for a clear rise that lines up with your bucket test.

**Testing a guess from an unreadable label?** Repeat the test at a different time. A strong signal alone doesn't prove it's yours. Your meter is the one whose counts rise when *you* run water. If it doesn't match, remove that ID.

**Encrypted meter?** If `last_hour` stays unavailable but `last_seen` and SNR update, your transmitter is probably the encrypted (24-byte) type. A tap test can't work on it. Ask your utility to confirm your ID.

## Part 3: Back to normal

- [ ] `scan_minutes: 0`
- [ ] `meter_ids`: only your own ID(s)
- [ ] Save and restart

Your meter now appears in Home Assistant. Next: [Dashboard card](Dashboard-Card).

## Further reading

- [ha-taggle README: confirm you're receiving your meter](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#6-confirm-youre-receiving-your-meter)
- [ha-taggle README: find your meter ID](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#find-your-meter-id)
- [Wikipedia: signal-to-noise ratio](https://en.wikipedia.org/wiki/Signal-to-noise_ratio)
- [Wikipedia: dBFS](https://en.wikipedia.org/wiki/DBFS)
