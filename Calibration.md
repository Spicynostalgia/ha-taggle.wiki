# Calibration

Release **0.2.1** uses manual calibration: compare dial readings with ha-taggle's observed pulses to work out **litres per pulse** for your meter. Then enter that measured value in the receiver configuration to enable litre sensors and an Energy dashboard total.

Check [meter types and pulse sizes](Meter-Types-and-Pulse-Sizes) for identification drawings, expected values and confidence before calibrating your own meter.

> [!IMPORTANT]
> **The transmitter does not send the reading on your meter's dial.** It sends a wrapping pulse counter with an unknown starting value and an unknown number of litres per pulse. ha-taggle's `meter_count` is a different value again: it adds recovered hourly pulse differences. Neither value is the dial reading. In release **0.2.1**, [manual calibration](Calibration) converts usage differences to litres; it does not reconstruct the absolute dial reading. Guided calibration is not released. Never assume one pulse equals one litre.

The manual method needs aligned observations and arithmetic. You can keep using pulses while gathering readings. There are no guided reading-entry controls in this release.

> [!WARNING]
> **There's no default value.** Don't copy someone else's number, including the example on this page. Different meters and transmitters can use different pulse sizes.

> [!TIP]
> **What you'll need**
> - [ ] ha-taggle receiving your meter reliably (no unrecovered usage intervals)
> - [ ] Your phone camera
> - [ ] **A day or more**, and ideally at least **1,000 L** of normal use
> - [ ] Basic arithmetic, or the `taggle-calibrate` helper

## Step 1: Learn to read the dial

![Illustration: a mechanical water meter register with black whole-kilolitre wheels, red fractional digits, small red pointer dials and a star-shaped flow indicator](https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/register-dial.svg)

*Illustration of a typical dial (register). Read the printed unit and include the decimal digits. Your dial may look different; do not rely on digit colour alone.*

| Part | Colour | Meaning |
| --- | --- | --- |
| Digit wheels | **Black** | Whole **kilolitres** (kL), sometimes labelled **m³**. **1 kL = 1 m³ = 1,000 L.** |
| Digit wheels and/or small pointer dials | **Red** | Fractions of a kL: ×0.1 = **100 L**, ×0.01 = **10 L**, ×0.001 = **1 L** |
| Little star or wheel | Usually red or black | A **flow / leak indicator**. It spins with even tiny flows. It's **not** part of the reading. |

> [!TIP]
> **Leak check:** if the little star spins when every tap is off, you may have a leak.

### Worked example (fictional)

The dial shows **`01234 | 567`**, black digits then red digits.

- Black `01234` → 1,234 kL
- Red `567` → 0.567 kL
- Reading = **1234.567 kL** = **1234.567 m³** = **1,234,567 L**

If your red pointer dials show the same digits as the red wheels, don't add them twice.

> [!NOTE]
> **Meter serial ≠ reading.** The serial number stamped on the meter identifies the hardware. It's not a volume, and it's not the transmitter ID either.

## Step 2: Take two aligned readings

"Aligned" means the dial photo and the radio reading describe **the same moment**. It's the most important part of calibration.

1. [ ] Open **Settings → Devices & services → MQTT → Devices → Taggle 123456** (your ID). Wait for a **fresh** radio reading: **Last seen**, under Diagnostics, will have just updated.
2. [ ] Write down the time and the value of **`meter_count`** (the sensor `sensor.taggle_123456_meter_count`, with your ID).
3. [ ] **Go straight to the meter box** and photograph the dial. Keep the photo, because its timestamp is the real reading time.
4. [ ] Make sure **nobody uses water** between the radio reading and the photo.
5. [ ] Use water normally for **a day or more**. Aim for at least **1,000 L** of normal use so the dial's rounding matters less. Don't waste water to get there. Just wait longer.
6. [ ] Repeat steps 1–4 for the second reading.
7. [ ] Check there were **no unrecovered hourly intervals** and no counter reset between the readings. The card's chart shows gaps as dashed bars. A later frame can recover a single missed transmission; longer gaps may remain incomplete.

> [!NOTE]
> **Why not use the transmitter's own count?** `meter_count` adds the hourly differences ha-taggle recovers, counting overlapping intervals once. The transmitter's raw counter wraps at 65,536 and has an unknown starting offset relative to the dial. A litres-per-pulse value converts **differences** to volume; it does not establish that offset or an absolute dial total. Unrecovered intervals would make this manual calculation wrong.

> [!TIP]
> **What to expect:** most Australian homes with a Taggle have an **Elster/Honeywell V100** meter. Elster's [spec sheet](https://cdn.shopify.com/s/files/1/0556/0283/9744/files/V100_PSM_T_SML001_SpecSheet.pdf) lists **5 litres per pulse** for the common counter (5 black + 3 red digits) and **0.5 litres per pulse** for the 4×4-digit version. The tested Gladstone meter is a V100 and matches 5 L. Still calibrate your own: other meters and pulse units use 1, 2.5, 10, 25 or 100 L, and no standard fixes the value.

## Step 3: Do the maths

```text
litres_per_count = (reading2_L − reading1_L) ÷ (meter_count2 − meter_count1)
```

**Fictional example:**

| Observation | Dial | Litres | `meter_count` |
| --- | --- | --- | --- |
| Reading 1 | 1234.567 m³ | 1,234,567 L | 10,000 |
| Reading 2 | 1235.892 m³ | 1,235,892 L | 10,530 |
| **Difference** | | **1,325 L** | **530 pulses** |

1,325 ÷ 530 = **2.5 litres per pulse**. This is just an example. Measure your own.

### Using `taggle-calibrate` (three or more readings)

With more readings, the helper estimates litres per pulse and reports how closely the observations agree. A **CSV** is a text table with commas between columns. Save this fictional example as `readings.csv`, using a plain-text editor or a spreadsheet's CSV export:

```csv
time,register_reading,meter_count
2026-01-01T12:15:00Z,1234.567,10000
2026-01-02T12:15:00Z,1235.892,10530
2026-01-03T12:15:00Z,1237.217,11060
```

```sh
taggle-calibrate readings.csv --register-unit m3
```

- Times must include a timezone (`Z` or `+10:00`).
- `--register-unit` is `m3` or `L` (default `L`). Use `m3` for kL values too: they are the same volume. In the CSV, type a decimal point without thousands separators or unit letters.
- It prints proposed litres per pulse and an error figure (RMSE: root mean square error, in litres). Smaller errors mean the entered readings agree more closely, not that the result has independent validation. It **never** changes your configuration.
- Separate files work too: `time,register_reading` plus `--counts counts.csv` with `time,meter_count`. Times must match exactly.

`taggle-calibrate` comes with the [Python install](Python-CLI). Add-on users can run it on any computer with Python.

## Step 4: Sanity-check with a bucket

1. [ ] Just after a transmission, stop other water use and fill a known volume, e.g. **2 × 10 L**. Reuse the water.
2. [ ] Compare the corresponding recovered interval, and the following one if the draw crossed a boundary. At your measured litres per pulse, the draw should account for roughly **20 L**, subject to pulse rounding. A coarse pulse size can make this inconclusive; do not keep running water to force a result.

It's a rough check because pulses come in steps and hours can split your water. **Don't calibrate from the bucket alone.**

## Step 5: Apply litres per pulse

**Add-on:** replace the existing `litres_per_count` option on the **Configuration** tab, keeping all other options. This belongs in the add-on options, not Home Assistant's `configuration.yaml`:

```yaml
litres_per_count:
  - meter_id: 123456
    value: 2.5
```

**Docker / Python:** replace the existing `litres_per_count` property inside the complete copied [`config.json`](https://github.com/Spicynostalgia/ha-taggle/blob/main/config.example.json). The following is a **property fragment, not a complete JSON file**. Keep the outer braces and other settings, with commas between properties:

```json
"litres_per_count": {"123456": 2.5}
```

Add-on: click **Save**, then restart **Taggle water meter**. Docker: save `config.json`, then run `docker compose restart taggle` from its repository. Python: stop and restart the receiver process. New entities appear: `last_hour_litres`, `today_litres` and `total_litres`. Add them to your [card](Dashboard-Card#after-calibration-litres) and set up the [Energy dashboard](Energy-Dashboard).

> [!NOTE]
> **No retrospective recalculation.** `total_litres` adds each newly recovered interval using the litres per pulse active when it is first processed. Previously stored intervals are not recalculated or backfilled. A newly received frame may recover a recent earlier interval, even if that water was used before calibration. Hourly and daily litre displays use the current value.

## Common mistakes

| Mistake | Result |
| --- | --- |
| Mixing m³ and litres | Litres per pulse off by 1,000× |
| Using the meter serial as a reading | Nonsense |
| Unrecovered usage intervals between readings | Litres per pulse too high; reject this period |
| Photo taken long after the radio reading, with water used between | Wrong litres per pulse; reject and retake aligned readings |
| Copying the example 2.5 | Probably wrong for you |
| Calibrating across a counter reset | Invalid. Start again. |

Compare several independent low- and high-use days against the physical dial. If they disagree, check units, alignment and gaps, then take new aligned readings and replace the measured value. This remains experimental and is not billing-grade measurement.

## Technical detail: CSV fitting and validation

With more than two aligned observations, the helper fits changes from the first reading by **least squares through zero**, and reports RMSE in litres. It rejects duplicate or timezone-naive timestamps, nonfinite values, nonincreasing usable ranges and backwards readings. A register-only file (`time,register_reading`) and `--counts counts.csv` (`time,meter_count`) use **exactly matching timestamps**. The helper never scrapes a portal, uses credentials or changes your configuration.

A utility export can supply register values if units and timestamps are known. Do not round export times to a nearby radio endpoint. If the export contains interval litres, first form aligned cumulative values over complete intervals; the helper cannot infer sub-hour use or correct a delay between photo and radio endpoint. Keep both original timestamps, and assign a register value to a radio endpoint only when there was no intervening use.

A small fitting error does not prove the litres per pulse; a two-reading exact fit has no independent validation. Check several independent low- and high-use days. Counter resets invalidate a comparison; modulo differences cannot distinguish multiple 16-bit wraps between raw slots. Reject suspect intervals rather than fitting across them. Reuse bucket-check water, and check the following interval if the draw crosses a boundary. See [Configuration reference](Configuration-Reference#calibration-two-different-formats) for format differences and limits.

## Further reading

- [ha-taggle calibration guide](https://github.com/Spicynostalgia/ha-taggle/blob/main/docs/CALIBRATION.md)
- [Wikipedia: cubic metre](https://en.wikipedia.org/wiki/Cubic_metre)
- [Wikipedia: water metering](https://en.wikipedia.org/wiki/Water_metering)
- [Home Assistant: water in the Energy dashboard](https://www.home-assistant.io/docs/energy/water/)
