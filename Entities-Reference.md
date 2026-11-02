# Entities reference

Every sensor ha-taggle creates in Home Assistant. They arrive through **[MQTT discovery](Glossary#mqtt-discovery)**, so you don't write any YAML for them.

All IDs below use the fictional meter `123456`. Yours will use your ID. Home Assistant **may rename** entities, so check the device page if an ID doesn't match.

## Your meter: device "Taggle 123456"

One device per configured meter, with stable entity unique IDs. Default IDs are requested on first registration; existing registry IDs and user renames are preserved, and collisions may add a suffix.

| Entity ID | Unit | State class | What it is |
| --- | --- | --- | --- |
| `sensor.taggle_123456_last_hour` | pulses | measurement | Pulses in the most recent hourly interval |
| `sensor.taggle_123456_today` | pulses | — | Total of the intervals heard that **ended** today (local time). Partial if some hours were missed. |
| `sensor.taggle_123456_meter_count` | pulses | total_increasing | ha-taggle's running total of all intervals heard. **Not** the dial reading. |
| `sensor.taggle_123456_snr` | dB | measurement | Median despread correlation SNR estimate (diagnostic) |
| `sensor.taggle_123456_signal_level` | dBFS | measurement | Noise-subtracted signal level in the sampled band (diagnostic) |
| `sensor.taggle_123456_last_seen` | timestamp | — | When the last valid message arrived (diagnostic) |
| `sensor.taggle_123456_last_hour_litres` | L | — | `last_hour` × your factor. **Only after calibration.** |
| `sensor.taggle_123456_today_litres` | L | — | `today` × your factor. **Only after calibration.** |
| `sensor.taggle_123456_total_litres` | L | total_increasing | Running litres total for the **[Energy dashboard](Energy-Dashboard)**. **Only after calibration.** |
| `sensor.taggle_123456_vs_neighbourhood_today` | % | measurement | Your today ÷ neighbourhood average × 100. Only when [neighbourhood](Neighbourhood-Comparison) is on. |

The litre entities have device class **water**. SNR, signal level and last seen are in the device's **Diagnostic** section.

### Attributes

`last_hour` (and `last_hour_litres`) carry extra attributes, used by the card:

| Attribute | Meaning |
| --- | --- |
| `history` | Recent hourly intervals, used for the 48-hour chart |
| `hours_observed` | How many hourly intervals were heard today |
| `litres_per_count` | The factor in use (if calibrated) |
| `encrypted` | Whether the transmitter is the encrypted type |
| `raw_count` | The newest raw 16-bit counter value from the radio |

## Neighbourhood: device "Taggle neighbourhood"

See [Neighbourhood comparison](Neighbourhood-Comparison) for the rules. Each is **unknown** until at least 3 homes qualify.

| Entity ID | Unit | State class | What it is |
| --- | --- | --- | --- |
| `sensor.taggle_neighbourhood_meters_heard` | meters | measurement | Other meters heard in the last 24 h (including encrypted) |
| `sensor.taggle_neighbourhood_meters_counted` | meters | measurement | Clear neighbours qualifying for today |
| `sensor.taggle_neighbourhood_average_today` | L or pulses | measurement | Average of qualifying neighbours' today totals |
| `sensor.taggle_neighbourhood_median_today` | L or pulses | measurement | Median of the same |
| `sensor.taggle_neighbourhood_average_last_hour` | L or pulses | measurement | Average of each neighbour's latest interval within 2 h |

## When do entities go "unavailable"?

- **No valid message for 3 hours** → that meter's entities become unavailable.
- **Encrypted meter** → usage entities stay unavailable. SNR, signal level and last seen still work.
- **Receiver stopped** → everything goes unavailable. The MQTT "last will" marks it offline.

## What do "state classes" mean?

A **[state class](Glossary#state-class)** tells Home Assistant how to keep long-term statistics:

- `measurement`: a value at a point in time (like temperature). HA keeps min, max and mean.
- `total_increasing`: a counter that only goes up, except for resets. HA tracks how much it grew. The Energy dashboard needs this.

Read more in the [sensor developer docs](https://developers.home-assistant.io/docs/core/entity/sensor/).

## MQTT topics (advanced)

With the default `topic_prefix: taggle`:

| Topic | Contents |
| --- | --- |
| `taggle/status` | `online` / `offline` for the receiver |
| `taggle/123456/state` | JSON with the sensor values |
| `taggle/123456/attributes` | JSON attributes (history and so on) |
| `taggle/123456/available` | Diagnostics availability |
| `taggle/123456/counts_available` | Usage availability |
| `taggle/neighbourhood/state` | JSON aggregate values |
| `homeassistant/sensor/…/config` | Retained discovery messages |

Discovery **and cached state** are republished on broker reconnect and Home Assistant's MQTT birth message. Running two receivers? Give each a different `topic_prefix`. If you remove a meter **or change prefixes**, manually remove its old MQTT device/discovery topics.

## Technical detail: observed totals and timing

`last_hour` is the difference between the newest two **16-bit raw slots**. Usage requires clear frames; encrypted meters expose diagnostics while count entities remain unavailable. `meter_count` starts at the sum of the **two recoverable intervals**, deduplicates overlapping intervals across restarts, handles **16-bit count and 8-bit sequence wraps**, and skips unknown gaps. It is an observed cumulative total, **not** the physical meter register. The newest raw slot is available as `raw_count` in attributes.

Calibration changes affect **future additions** to `total_litres`; past Energy consumption is not revalued. Hourly and daily litre displays use the current factor. Deleting `state.json` loses the cumulative baseline.

The receiver recomputes today's observed total **once a minute**, including local midnight, without changing `last_seen`. Three raw slots yield **two hourly differences**. Their timestamps approximate transmitter interval endpoints, not utility clock-hour buckets. Missing hours stay missing.

The last will marks the receiver offline, and a meter becomes unavailable after **three hours without a valid frame**. See [Configuration reference](Configuration-Reference) for topic prefixes and [Protocol](Protocol) for counter limits.

## Further reading

- [Home Assistant: MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery)
- [Home Assistant: MQTT sensor](https://www.home-assistant.io/integrations/sensor.mqtt/)
- [Home Assistant developer docs: sensor entity](https://developers.home-assistant.io/docs/core/entity/sensor/)
- [MQTT.org](https://mqtt.org/)
