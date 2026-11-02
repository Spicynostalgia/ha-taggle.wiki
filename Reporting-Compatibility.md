# Reporting compatibility

So far ha-taggle is confirmed on **one** transmitter. Every report, **including "it didn't work"**, helps others decide whether to buy hardware.

## Where to report

[Open an issue on GitHub](https://github.com/Spicynostalgia/ha-taggle/issues). You need a free GitHub account. GitHub explains [how to create an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue). Pull requests that update the "reported working" list are welcome too.

## What to include

Copy this template into your issue:

```markdown
**Council / utility:** e.g. Example Regional Council, QLD
**Suburb or town (optional, general area only):**
**Result:** Working / ID heard but no usage / Nothing heard
**Installation style:** clip-on / separate tag / integrated / not sure
**Label text (ID removed):** e.g. "taggle", barcode, no model number
**Frame length:** 18 / 21 / 24 bytes / unknown
**SNR (snr_median_db):** typical value, e.g. 10–14 dB
**Dongle:** e.g. RTL-SDR Blog V4
**Antenna and placement:** e.g. stock dipole, 8 cm arms, window 15 m from meter
**Frequency and gain:** e.g. 922200000, 40
**ha-taggle version and install type:** e.g. 0.2.0 add-on
**Tap test passed?** yes / no / not tried
**Photo:** transmitter with ID and barcodes BLURRED
```

> [!TIP]
> **How do I find the frame length?** Check the add-on log or `--scan` output. If you see `counts` for your configured ID, it's a clear frame (18 or 21 bytes). If usage stays unavailable while `last_seen` updates, it's probably 24-byte encrypted. Say "unknown" if you're not sure.

## What NOT to include

> [!WARNING]
> - ❌ Your real transmitter ID, or anyone else's
> - ❌ Barcodes (they often encode the ID or serial)
> - ❌ Your street address
> - ❌ Your `config.json`, add-on options, `state.json`, `neighbourhood.salt` or JSONL logs
> - ❌ MQTT usernames, passwords or IP addresses
> - ❌ Radio recordings (`.cu8` files)
> - ❌ Scan output listing other people's IDs

When quoting a log line, replace the ID with `123456`.

## How to blur a photo

1. [ ] Open the photo in your phone's built-in editor, or a free editor on a computer.
2. [ ] Use the **markup / draw** tool and pick a thick, **fully opaque** pen or box.
3. [ ] Cover the **ID**, every **barcode**, and any **serial numbers**, completely.
4. [ ] **Zoom in and check.** Nothing should be readable.
5. [ ] Save as a **new copy** and share that.

> [!CAUTION]
> **Use a solid box, not a light blur or pixelation.** Weak blurs can sometimes be reversed. Some phone editors also keep the original inside the edited file. Saving a screenshot of the edited photo is a simple way to make sure only the covered version is shared.

## Further reading

- [ha-taggle issues](https://github.com/Spicynostalgia/ha-taggle/issues)
- [GitHub Docs: creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue)
- [ha-taggle README: tested hardware](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#tested-hardware)
- [Is my area covered?](Is-My-Area-Covered)
- [Contributing](Contributing)
