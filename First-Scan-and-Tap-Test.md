# First scan and water-use check

Use a scan to find nearby transmitters, then a **water-use check** to help confirm which one is yours. Check the transmitter label where possible; signal strength alone does not establish ownership. The check uses your **household tap**: leave the meter and transmitter untouched.

> [!TIP]
> **What you'll need**
> - [ ] ha-taggle 0.2.1 installed ([add-on](Installing-the-Add-on), [Docker](Installing-with-Docker) or [Python](Python-CLI))
> - [ ] The antenna connected and positioned ([placement tips](Hardware-and-Antennas#placement))
> - [ ] **65 minutes** for the scan
> - [ ] A 10 L bucket and nobody else using water during the water-use check

## Part 1: The scan

### Why 65 minutes?

Transmitters typically send about once an hour. Scan for 65 minutes to cover an expected hourly transmission opportunity. Messages can still be missed, and other channels or transmitter types may not be supported.

### Start a scan

**Stop normal reception first. Only one program can use the USB receiver.**

- **Add-on:** on **Configuration**, set `scan_minutes: 65` and use `meter_ids: []` if you do not know your ID. Keep other options. Click **Save**, then **Restart** (or **Start** if stopped) on **Info**. Watch **Log**.
- **Docker:** run the following from the cloned `ha-taggle` directory:

  ```sh
  docker compose stop taggle
  docker compose run --rm taggle --config /config/options.json --scan 65
  ```

- **Python:** stop the existing receiver process or service, then run:

  ```sh
  taggle-rx --config config.json --scan 65
  ```

**Ctrl+C stops a foreground scan early.** Scan mode makes no MQTT connection, creates no entities and writes no state or log files. It stops when the time is up; it does not switch to normal reception automatically.

### Read the output

Each valid message prints one line. This is a fictional **0.2.1** example:

```json
{"meter_id": 123456, "snr_median_db": 12.4, "signal_level_dbfs": -43.2}
```

| Field | Meaning |
| --- | --- |
| `meter_id` | The transmitter ID heard |
| `snr_median_db` | **[SNR](Glossary#snr)**, signal-to-noise ratio in decibels. Higher is better for comparing positions. |
| `signal_level_dbfs` | Signal level in **[dBFS](Glossary#dbfs)**. Closer to 0 means stronger. |
| `counts` | Raw counters. Shown **only** for IDs already in `meter_ids`, and only for clear (unencrypted) messages. |

Release 0.2.1's scan has **no timestamp or byte-length field**. Missing `counts` for an unconfigured ID does not establish encryption. Counts for your configured ID establish a supported clear format, but not whether it is 18 or 21 bytes. See [supported formats and field-test limits](Hardware-and-Antennas#technical-detail-transmitter-support) and [Protocol](Protocol).

> [!NOTE]
> **Is my SNR good enough?** There is no proven threshold. This is an estimate measured after decoding, not straight off the antenna. Generated tests use 5 dB as a test setting, not a reception rule. Judge whether your own transmitter is received consistently over several hourly opportunities.

> [!IMPORTANT]
> Scan output can contain **other people's IDs**. Keep it private. Hearing an ID does not make it yours; configure only your own transmitter.

### Nothing heard?

1. Check startup now: the receiver should be detected and the log should show `Reading samples in async mode...`. A V4 can also show `RTL-SDR Blog V4 Detected`. A USB light is not a reliable detection check. Fix errors before waiting.
2. Check the antenna connection. Move it to a window facing the meter or higher up.
3. Use the USB extension to move the receiver away from the computer.
4. Try gain 49; reduce it if reception gets worse. Add-on: **Save → Restart**. Docker: edit `gain` in `config.json`; the next scan command reads it. Python: stop and rerun the scan after editing.
5. Once startup is healthy, compare reception over a full **65 minutes** after each change. Scan mode can remain silent between decoded frames; 0.2.1 has no listening heartbeat.
6. Still nothing? Check [Troubleshooting](Troubleshooting) for USB, channel and mobile-network-meter checks.

## Part 2: The water-use check

This provides evidence about ownership and usable pulses. It is **not proof of ownership or litre calibration**. If the label is unreadable, ask your utility to confirm the transmitter ID when the result is uncertain.

1. Put only your own ID (or the candidate you are checking) in `meter_ids`, replacing fictional `123456`. Return to normal mode using Part 3 below.
2. Open **Settings → Devices & services → MQTT → Devices → Taggle 123456** (your ID). Wait for **Last seen**, under Diagnostics, to update. Note its time and **Last hour** pulses.
3. Stop other water use: washing machine, irrigation and toilet refills included.
4. Fill a **10 L bucket twice** (20 L total) from a household tap. Note the time and reuse the water.
5. Look for corresponding usage at the next update; check the following update too if the draw straddled two intervals. It need not exceed the previous hour's usage.

> [!NOTE]
> **Do not expect “20”.** Until [calibration](Calibration), these are **pulses**, not litres. A 20 L draw may be too small for a clear result at an unknown pulse size. No visible change is inconclusive. Repeat during normal water use; do not keep running water to force a result.

Repeat uncertain identification at another time. A coincident neighbour's water use can resemble your test. Remove an unconfirmed candidate from `meter_ids`, apply the change, and use the [old-device cleanup guidance](Entities-Reference#remove-an-old-or-unconfirmed-id). Never keep a neighbour's ID configured.

**Diagnostics update but usage is unavailable?** Encryption is one possible cause; a counter/sequence discontinuity can also temporarily hide usage. Check the `encrypted` attribute on Last hour where available, or report uncertainty. Confirmed encrypted messages provide ID and signal information only, so this check cannot use their pulses.

## Part 3: Back to normal

Keep only your own confirmed ID in `meter_ids`, then use your installation's action:

| Install | Return to normal reception |
| --- | --- |
| Add-on | Set `scan_minutes: 0`, **Save**, then **Start/Restart Taggle water meter**. |
| Docker | Let the one-off scan finish or stop it with Ctrl+C. Save `config.json`, then run `docker compose up -d taggle` from the receiver repository. |
| Python | Stop the scan, save `config.json`, then run `taggle-rx --config config.json` without `--scan`. |

**Do not add `scan_minutes` to Docker/Python JSON**; it is add-on-only. Devices should appear as soon as normal mode connects to MQTT, before radio values arrive. If none appear, check [MQTT discovery](Troubleshooting#home-assistant-shows-nothing). Next: optionally add the [dashboard card](Dashboard-Card).

## Further reading

- [Wikipedia: signal-to-noise ratio](https://en.wikipedia.org/wiki/Signal-to-noise_ratio)
- [Wikipedia: dBFS](https://en.wikipedia.org/wiki/DBFS)
