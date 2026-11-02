# Energy dashboard

Home Assistant's [Energy dashboard](https://www.home-assistant.io/docs/energy/) can track **water** as well as electricity and gas. After [calibration](Calibration), release **0.2.1** provides `total_litres`, a total of recovered usage. It is not an absolute dial reading.

> [!TIP]
> **What you'll need**
> - [ ] A calibrated meter (`litres_per_count` set)
> - [ ] The entity `sensor.taggle_123456_total_litres` (with your ID)

## Why only the litres total?

The Energy dashboard needs a sensor that:

- measures volume (device class **water**) in a unit like litres, and
- keeps **counting up** (state class **[total_increasing](Glossary#state-class)**).

Home Assistant's [water docs](https://www.home-assistant.io/docs/energy/water/) explain that a `total_increasing` sensor lets HA handle a meter reset without losing earlier use. The [sensor developer docs](https://developers.home-assistant.io/docs/core/entity/sensor/) note that water sensors allow only `total` and `total_increasing`.

| ha-taggle entity | Use for Energy? | Why |
| --- | --- | --- |
| `total_litres` | **Yes** | Litres, water device class, `total_increasing` |
| `meter_count` | No | Pulses, not a volume |
| `today_litres`, `last_hour_litres` | No | They reset or change every hour or day |
| `vs_neighbourhood_today`, neighbourhood sensors | No | Comparisons, not consumption |

## Set it up

1. [ ] Go to **Settings → Dashboards → Energy**, as the [water docs](https://www.home-assistant.io/docs/energy/water/) describe.
2. [ ] Find the **water** section and add a water source. Button wording varies between HA versions.
3. [ ] Pick **`sensor.taggle_123456_total_litres`** (with your ID). It may show as "Taggle 123456 Total litres". [Copy the actual entity ID](Entities-Reference#find-and-copy-an-entity-id) if Home Assistant has renamed it.
4. [ ] Optionally enter a price, then **Save**.

Data appears after an hour or two. Home Assistant builds hourly statistics.

> [!NOTE]
> **No retrospective recalculation.** `total_litres` adds each newly recovered interval using the litres per pulse active when that interval is first processed. Previously stored intervals are not recalculated or backfilled. A frame received after calibration may recover a recent earlier interval; that is different from importing historical usage. Hourly and daily litre displays use the current value.

## Things to know

- **Only unrecovered intervals are omitted.** A later frame can recover a single missed transmission; longer gaps may remain incomplete. The total is not a billing-grade dial reading.
- **It won't match your bill exactly.** Your bill uses the physical dial reading. Compare over weeks, not hours.
- **Changing litres per pulse** affects only newly recovered additions to `total_litres`; it does not revalue past additions or import past hourly Energy history.
- **Keep `state.json` safe** (back up the add-on or the Docker `data` folder). Deleting it restarts the running total.

## Further reading

- [Home Assistant: integrating your water usage](https://www.home-assistant.io/docs/energy/water/)
- [Home Assistant: Energy management](https://www.home-assistant.io/docs/energy/)
- [Home Assistant developer docs: sensor entity and state classes](https://developers.home-assistant.io/docs/core/entity/sensor/)
- [Home Assistant: MQTT sensor](https://www.home-assistant.io/integrations/sensor.mqtt/)
- [ha-taggle calibration guide: apply the factor](https://github.com/Spicynostalgia/ha-taggle/blob/main/docs/CALIBRATION.md#apply-the-verified-factor)
