# Neighbourhood comparison

*New in 0.2.0. On by default.*

Your radio probably hears other homes' Taggle transmitters as well as yours. Version 0.2.0 turns those into an **anonymous average**, so you can see roughly how your water use compares with homes nearby. During normal operation it never shows or stores anyone else's meter ID; scan output and explicit logging have the exceptions described below.

On the card it looks like this (fictional numbers):

> Today 370 L · Neighbourhood avg 410 L · 10% below<br>
> Median 350 L · 14 homes

## How the privacy works

> [!IMPORTANT]
> **Short version:** neighbours' IDs are scrambled the moment they're heard. Only group averages over at least 3 homes are ever published. You can turn it off, and turning it off deletes the stored data.

1. **IDs are scrambled immediately.** To track each neighbour's counter from hour to hour, ha-taggle needs *some* label for each one. It uses an **[HMAC](Glossary#hmac)**, a keyed one-way scramble (HMAC-SHA256), of the decimal ID, cut to 16 hex characters. The real ID is never stored.
2. **The key is unique to your install.** The key ("salt") is 32 random bytes made on first run. It's saved as `neighbourhood.salt` in your data folder, readable only by the receiver (file mode `0600`), and never published. Two installs scramble the same neighbour differently, so their labels can't be matched up.
3. **Only group figures leave the receiver.** Home Assistant gets one **Taggle neighbourhood** device with five aggregate sensors. There are **no** per-neighbour entities, and no neighbour IDs in MQTT topics, payloads, attributes, normal logs, JSONL logs or `state.json`.
4. **Minimum of 3 homes.** Each figure stays **unknown** until at least `neighbourhood_min_meters` homes qualify. The default is 3, and lower values are raised to 3. This is a simple **[k-anonymity](Glossary#k-anonymity)** floor: no figure describes fewer than three homes.
5. **Old data is pruned.** A neighbour not heard for more than **7 days** is deleted, both at startup and during operation. `state.json` stores neighbours only under their opaque tracking keys.
6. **Your own meters are always excluded** from the neighbourhood group.
7. **Encrypted meters** count towards "meters heard" only. Their usage is unknown, so they're left out of averages.

> [!NOTE]
> **Two existing exceptions are unchanged.** **Scan mode** still prints every heard ID, because that's how you find your own. **`log_all_meters: true`** (off by default) still lets other IDs into JSONL logs if `jsonl_logging` is on. Leave it off.

> [!WARNING]
> **Keep your data folder private.** It holds the salt and the scrambled labels. They aren't public identifiers, but don't share them.

## Turning it off

| Install | Setting |
| --- | --- |
| Add-on | `neighbourhood: false`, then restart |
| Docker / Python | `"neighbourhood": false` in `config.json`, then restart |

On startup this **deletes** the neighbour state and the salt. On MQTT reconnect it removes neighbourhood discovery and retained aggregate state from Home Assistant. Your own meter's data is kept.

To just hide the card row, use `neighbourhood: false` on the [card](Dashboard-Card#neighbourhood-comparison-row). Collection keeps running in that case.

## Settings

| Option | Default | Meaning |
| --- | --- | --- |
| `neighbourhood` | `true` | Turn the feature on or off |
| `neighbourhood_min_meters` | `3` | Privacy floor (minimum homes per figure). Can be raised, never below 3. |
| `neighbourhood_litres_per_count` | unset | An *assumed* litres-per-pulse for neighbours (see below) |

## The sensors

Home Assistant may rename these. Check under the **Taggle neighbourhood** device.

| Entity | Unit | Meaning |
| --- | --- | --- |
| `sensor.taggle_neighbourhood_meters_heard` | meters | Different other meters heard in the last 24 h, including encrypted ones |
| `sensor.taggle_neighbourhood_meters_counted` | meters | Clear neighbours that qualify for today |
| `sensor.taggle_neighbourhood_average_today` | L or pulses | Average observed use today across qualifying neighbours |
| `sensor.taggle_neighbourhood_median_today` | L or pulses | **[Median](Glossary#median)** of the same totals |
| `sensor.taggle_neighbourhood_average_last_hour` | L or pulses | Average of each clear neighbour's latest interval ending within the last 2 h |
| `sensor.taggle_123456_vs_neighbourhood_today` | % | Your use today ÷ neighbourhood average × 100. **100% = the same as average.** |

The averages and median use the `measurement` state class, never `total_increasing`. They're not Energy totals.

### Who "qualifies" for today?

A neighbour counts towards today's average only once ha-taggle has heard **at least 6 hourly intervals** today, **and** at least **75%** of the hours elapsed since midnight. For example, at 08:00, six intervals is enough. A minute later, it needs a seventh.

**Missing hours are never filled in or scaled up.** A neighbour with 20 of 24 hours shows 20 hours' worth. Just after midnight the figures reset and may show *unknown* until enough data arrives.

## Litres or pulses?

ha-taggle **can't know** your neighbours' litres per pulse. It does this:

1. If you set `neighbourhood_litres_per_count`, it uses that.
2. Otherwise, if your **first** meter in `meter_ids` is calibrated, it **assumes** neighbours use the same factor.
3. Otherwise it shows pulses.

> [!NOTE]
> **Why is that assumption reasonable, and why might it be wrong?** Homes in the same council often have the same meter and transmitter model, so one pulse is usually the same volume. But that's **unverified**. A neighbour with a different meter would be counted wrongly.

Calibrating your first configured meter therefore also changes the default neighbourhood display to **assumed litres**. An explicit neighbour factor overrides that fallback; it does not calibrate any individual neighbour.

The percentage only appears when your figure and the neighbourhood figure use the **same unit** and the neighbourhood average is **nonzero**. If your meter isn't calibrated but the neighbourhood shows assumed litres, the percentage stays unknown.

## Caveats: read before you compare

- **It's who you can hear, not a survey.** Strong, nearby signals are over-represented. Your "neighbourhood" might be one side of the street.
- **Average vs median.** One leaking neighbour can drag the average up. The median (the middle value) barely moves, so the card shows both.
- **Partial days stay partial.** Everyone's "today" is what was heard, not a full day.
- **Household size differs.** A family of six and a single person aren't comparable.
- **Experimental.** It isn't billing data or a leak detector.

## Technical detail: cohorts, timing and MQTT

Each aggregate applies the privacy minimum to **its own cohort**: meters heard in the last 24 hours, clear neighbours qualifying for today, or clear neighbours with a recent interval for last hour. **Even the heard/counted counts stay unknown below their own floor.** Today's average, median and counted count use the same daily cohort. The last-hour average independently uses each clear neighbour's most recent interval **ending within the last two hours**; it does not require today's coverage qualification.

Today's six-interval and 75% requirements use observed intervals **ending on the current local date**, and elapsed local clock hours **including fractional hours**. Totals follow the same counter-wrap handling, overlap deduplication, gap handling and local interval-end date as your own meter. They are recomputed every minute; the daily cohort resets at midnight.

Discovery is retained under `homeassistant/sensor/`, with one **Taggle neighbourhood** device and default state topic **`taggle/neighbourhood/state`**. Stable default entity IDs are listed above; existing registry IDs and user renames are preserved, and collisions may add a suffix. See [Configuration reference](Configuration-Reference) for all option ranges.

## Further reading

- [ha-taggle add-on documentation](https://github.com/Spicynostalgia/ha-taggle/blob/main/addon/DOCS.md)
- [Wikipedia: HMAC](https://en.wikipedia.org/wiki/HMAC)
- [Wikipedia: k-anonymity](https://en.wikipedia.org/wiki/K-anonymity)
- [Wikipedia: median](https://en.wikipedia.org/wiki/Median)
- [Privacy and legal](Privacy-and-Legal)
