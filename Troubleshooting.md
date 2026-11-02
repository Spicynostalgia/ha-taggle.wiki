# Troubleshooting

Find your symptom, then work through the fixes in order. **Give each change at least an hour**, because the meter only sends about once an hour.

> [!TIP]
> **Before asking for help**, note your ha-taggle version, install type (add-on, Docker or Python), dongle model and the exact error text. **Remove your meter ID, passwords and IP addresses** before posting anything.

## Nothing received

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No IDs at all after a 65-minute scan | Antenna position | Move it to a window facing the meter, or higher. Use a USB extension to get away from computer noise. |
| | Antenna loose or wrong | Check the connection. Set dipole arms to about 8 cm each ([details](Hardware-and-Antennas#the-antenna)). |
| | Gain too low or too high | Try `gain: 49`. If it gets worse, go back to 40 or lower (overload). |
| | Metal lid or wall | Try a different side of the house |
| | Different channel or meter type | ha-taggle only listens near 922 MHz. Your area may differ, or use NB-IoT. See [Is my area covered?](Is-My-Area-Covered) |
| Other IDs heard, but not mine | Yours is weaker, or encrypted, or NB-IoT | Improve antenna placement. Check your label. See [Finding your meter](Finding-Your-Meter). |
| Scan worked but nothing in normal mode | ID typo or still scanning | Check `meter_ids` matches exactly and `scan_minutes: 0`. Restart. |

## The dongle won't open

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| "Device busy", "usb_claim_interface error" | Linux DVB TV driver claimed it | The tested image detached it automatically. If still busy, release or blacklist `dvb_usb_rtl28xxu` on the host ([how](Installing-with-Docker#device-busy-release-the-dvb-tv-driver)) |
| | Another program is using it | Stop other SDR add-ons or containers (ADS-B, rtl_433…) |
| "No supported devices found" | USB not passed through | Docker: check `/dev/bus/usb` is mapped. VM: pass the USB device to the VM. |
| | Power or cable | Try another USB port or a powered hub. Check the extension cable. |
| Errors after unplugging | — | The receiver retries every couple of seconds. Replug, or restart it. |

## Home Assistant shows nothing

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No Taggle device under MQTT | MQTT integration not set up, or on a different broker | Set up the [MQTT integration](https://www.home-assistant.io/integrations/mqtt/) on the **same broker** ha-taggle uses |
| | Still in scan mode | Set `scan_minutes: 0` and restart |
| | No valid message yet | Wait an hour after starting |
| Docker: can't connect to MQTT | `mqtt.host` is `localhost` | Use the broker's real IP or hostname |
| | Wrong username or password | Check the `mqtt` section of `config.json` |

## Readings look wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Usage "unavailable" but SNR updates | **Encrypted (24-byte)** transmitter | Only ID and signal are available. This can't be fixed: ha-taggle won't decrypt. |
| Everything unavailable | No valid message for **3 hours** | Check the log, antenna, USB and MQTT |
| Numbers far too big or small | Still in pulses, or wrong factor | [Calibrate](Calibration). Check m³ vs litres (×1,000). |
| Today's total lower than expected | Missed hours | Totals include only hours heard. Improve reception. |
| Dashed bars on the chart | Missed hours | Same as above. Gaps aren't guessed. |
| `meter_count` doesn't match the dial | Expected | It's a running total of heard intervals, not the dial |
| Energy dashboard missing early data | Expected | `total_litres` starts at calibration. There's no backfill. |

## Neighbourhood row says "unknown"

| Likely cause | Fix |
| --- | --- |
| Fewer than 3 neighbours qualify | Normal, especially in the morning or with weak reception. Better antenna placement helps. |
| Just after midnight | Figures reset. Wait for 6+ hours of data. |
| Units differ (your meter in pulses, neighbours in assumed litres) | Calibrate your meter |

## Card problems

| Symptom | Fix |
| --- | --- |
| "Custom element doesn't exist: taggle-card" | Resource not loaded. Reinstall via HACS or check the resource URL. Hard-refresh the browser. |
| "Waiting for MQTT entities" | Check the entity IDs in the card YAML match **Settings → Entities** |
| "Device lookup failed" | Use explicit `entities:` instead of `device:` |
| Old version still showing | Bump `?v=` on the resource URL and hard-refresh |

## Still stuck?

[Open an issue](https://github.com/Spicynostalgia/ha-taggle/issues). Include what you tried, and follow [Reporting compatibility](Reporting-Compatibility) for what to include and what to blur.

## Further reading

- [ha-taggle README: troubleshooting](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#9-troubleshooting)
- [ha-taggle add-on docs: troubleshooting](https://github.com/Spicynostalgia/ha-taggle/blob/main/addon/DOCS.md#troubleshooting)
- [RTL-SDR Blog: quick start guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [FAQ](FAQ)
