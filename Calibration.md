# Calibration

ha-taggle starts out reporting **[pulses](Glossary#pulse)**, raw counts from the transmitter. Calibration works out **how many litres one pulse is worth** for *your* meter. After that you get litres and an Energy dashboard total.

> [!WARNING]
> **There's no default value.** Don't copy someone else's number, including the example on this page. Different meters and transmitters can use different pulse sizes.

> [!TIP]
> **What you'll need**
> - [ ] ha-taggle receiving your meter reliably (no missing hours)
> - [ ] Your phone camera
> - [ ] **A day or more**, and ideally at least **1,000 L** of normal use
> - [ ] Basic arithmetic, or the `taggle-calibrate` helper

## Step 1: Learn to read the dial

![Illustration: a mechanical water meter register with black whole-kilolitre wheels, red fractional digits, small red pointer dials and a star-shaped flow indicator](https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/register-dial.svg)

*Illustration of a typical register. Layouts vary, so always read the units printed on your meter.*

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
- Reading = **1234.567 m³** = 1234.567 × 1,000 = **1,234,567 L**

If your red pointer dials show the same digits as the red wheels, don't add them twice.

> [!NOTE]
> **Meter serial ≠ reading.** The serial number stamped on the meter identifies the hardware. It's not a volume, and it's not the transmitter ID either.

## Step 2: Take two aligned readings

"Aligned" means the dial photo and the radio reading describe **the same moment**. It's the most important part of calibration.

1. [ ] Wait for a **fresh** radio reading. `last_seen` will have just updated.
2. [ ] Write down the time and the value of **`meter_count`** (the sensor `sensor.taggle_123456_meter_count`, with your ID).
3. [ ] **Go straight to the meter box** and photograph the dial. Keep the photo, because its timestamp is the real reading time.
4. [ ] Make sure **nobody uses water** between the radio reading and the photo.
5. [ ] Use water normally for **a day or more**. Aim for at least **1,000 L** of normal use so the dial's rounding matters less. Don't waste water to get there. Just wait longer.
6. [ ] Repeat steps 1–4 for the second reading.
7. [ ] Check there were **no missing hours** and no counter reset between the two readings. The card's chart shows gaps as dashed bars.

> [!NOTE]
> **Why not use the transmitter's own count?** `meter_count` is ha-taggle's running total of the hourly intervals it actually heard. If it missed some hours, it missed that water too. That's why the period must have no gaps.

## Step 3: Do the maths

```text
litres_per_count = (reading2_L − reading1_L) ÷ (meter_count2 − meter_count1)
```

**Fictional example:**

| | Dial | Litres | `meter_count` |
| --- | --- | --- | --- |
| Reading 1 | 1234.567 m³ | 1,234,567 L | 10,000 |
| Reading 2 | 1235.892 m³ | 1,235,892 L | 10,530 |
| **Difference** | | **1,325 L** | **530 counts** |

1,325 ÷ 530 = **2.5 litres per count**. This is just an example. Measure your own.

### Using `taggle-calibrate` (three or more readings)

With more readings, the helper fits the best scale and tells you how well the readings agree. Make a CSV file (fictional values):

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
- `--register-unit` is `m3` or `L` (default `L`).
- It prints a proposed scale and an error figure (RMSE, in litres). It **never** changes your configuration.
- Separate files work too: `time,register_reading` plus `--counts counts.csv` with `time,meter_count`. Times must match exactly.

`taggle-calibrate` comes with the [Python install](Python-CLI). Add-on users can run it on any computer with Python.

## Step 4: Sanity-check with a bucket

1. [ ] Just after a transmission, with nothing else running, fill a known volume, e.g. **2 × 10 L**.
2. [ ] At the next update, `last_hour × your factor` should be roughly **20 L**.

It's a rough check because pulses come in steps and hours can split your water. **Don't calibrate from the bucket alone.**

## Step 5: Apply the factor

**Add-on** (Configuration tab):

```yaml
litres_per_count:
  - meter_id: 123456
    value: 2.5
```

**Docker / Python** (`config.json`):

```json
"litres_per_count": {"123456": 2.5}
```

Restart ha-taggle. New entities appear: `last_hour_litres`, `today_litres` and `total_litres`. Add them to your [card](Dashboard-Card#after-calibration-litres) and set up the [Energy dashboard](Energy-Dashboard).

> [!NOTE]
> **No backfill.** `total_litres` counts only water that arrives **after** calibration. Changing the factor later affects only *future* additions to the total. The hourly and daily litre figures always use the current factor.

## Common mistakes

| Mistake | Result |
| --- | --- |
| Mixing m³ and litres | Factor off by 1,000× |
| Using the meter serial as a reading | Nonsense |
| Missing hours between readings | Factor too high |
| Photo taken long after the radio reading, with water used between | Small errors |
| Copying the example 2.5 | Probably wrong for you |
| Calibrating across a counter reset | Invalid. Start again. |

Validate over several days, including low and high use days, before you trust it.

## Technical detail: CSV fitting and validation

With more than two aligned observations, the helper fits changes from the first reading by **least squares through zero**, and reports RMSE in litres. It rejects duplicate or timezone-naive timestamps, nonfinite values, nonincreasing usable ranges and backwards readings. A register-only file (`time,register_reading`) and `--counts counts.csv` (`time,meter_count`) use **exactly matching timestamps**. The helper never scrapes a portal, uses credentials or changes your configuration.

A utility export can supply register values if units and timestamps are known. Do not round export times to a nearby radio endpoint. If the export contains interval litres, first form aligned cumulative values over complete intervals; the helper cannot infer sub-hour use or correct a delay between photo and radio endpoint. Keep both original timestamps, and assign a register value to a radio endpoint only when there was no intervening use.

A small residual does not prove a scale; a two-reading exact fit has no independent validation. Check several independent low- and high-use days. Counter resets invalidate a comparison; modulo differences cannot distinguish multiple 16-bit wraps between raw slots. Reject suspect intervals rather than fitting across them. Reuse bucket-check water, and check the following interval if the draw crosses a boundary. See [Configuration reference](Configuration-Reference#calibration-two-different-formats) for format differences and limits.

## Further reading

- [ha-taggle calibration guide](https://github.com/Spicynostalgia/ha-taggle/blob/main/docs/CALIBRATION.md)
- [Wikipedia: cubic metre](https://en.wikipedia.org/wiki/Cubic_metre)
- [Wikipedia: water metering](https://en.wikipedia.org/wiki/Water_metering)
- [Home Assistant: water in the Energy dashboard](https://www.home-assistant.io/docs/energy/water/)
