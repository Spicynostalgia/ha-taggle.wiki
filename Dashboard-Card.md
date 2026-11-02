# Dashboard card

The Taggle card shows hourly use, today's total, a 48-hour chart and signal details. It follows your Home Assistant theme.

<img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-light.png" alt="Taggle card in a light theme with fictional calibrated usage and an expanded 48-hour history" width="552">

<p>
  <img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-dark.png" alt="Taggle card in a dark theme with fictional usage" width="330">
  <img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-mobile.png" alt="Taggle card at mobile width with fictional usage" width="260">
</p>

*Previews made with synthetic data. The card shows **pulses** until you calibrate. These previews show litres.*

> [!TIP]
> **What you'll need**
> - [ ] ha-taggle running, with your meter's entities in Home Assistant
> - [ ] [HACS](https://www.hacs.dev/docs/use/download/download/), the Home Assistant Community Store, if you want the easy install

## Install with HACS (recommended)

**HACS** is a community add-on store for custom cards and integrations. It's separate from the add-on Store.

**The easy way:**

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Spicynostalgia&repository=ha-taggle&category=plugin)

**The manual way:**

1. [ ] Open **HACS**.
2. [ ] Click **⋮** (top right) → **Custom repositories**.
3. [ ] Paste `https://github.com/Spicynostalgia/ha-taggle`, choose type **Dashboard**, and click **Add**. See [HACS custom repositories](https://www.hacs.dev/docs/faq/custom_repositories/).
4. [ ] Search HACS for **ha-taggle**, open it and click **Download**.
5. [ ] Reload your browser when asked.

## Install manually (no HACS)

1. [ ] Download [`dist/taggle-card.js`](https://github.com/Spicynostalgia/ha-taggle/blob/main/dist/taggle-card.js).
2. [ ] Copy it into your Home Assistant config folder as `www/taggle-card.js`. Files in `www` are served at `/local/`. If you just created the `www` folder, restart Home Assistant once.
3. [ ] Go to **Settings → Dashboards → ⋮ → Resources → Add resource**.
4. [ ] URL: `/local/taggle-card.js?v=0.2.0`. Type: **JavaScript module**.
5. [ ] Reload your browser.

> [!TIP]
> **Why `?v=0.2.0`?** Browsers cache files. Changing the number after you update the file forces a fresh download. HA's [resource docs](https://developers.home-assistant.io/docs/frontend/custom-ui/registering-resources/) recommend the same trick.

## Add the card

1. [ ] Open your dashboard → **✏️ Edit dashboard** → **Add card**.
2. [ ] Scroll to **Manual** (or search "Taggle water meter").
3. [ ] Paste one of the examples below, **replacing 123456 with your ID**.
4. [ ] **Save**.

### Basic (before calibration)

```yaml
type: custom:taggle-card
title: Water usage
entities:
  last_hour: sensor.taggle_123456_last_hour
  today: sensor.taggle_123456_today
  meter_count: sensor.taggle_123456_meter_count
  last_seen: sensor.taggle_123456_last_seen
  snr: sensor.taggle_123456_snr
  signal_level: sensor.taggle_123456_signal_level
```

### After calibration (litres)

Add the three litre entities. The card switches to litres automatically.

```yaml
type: custom:taggle-card
title: Water usage
entities:
  last_hour: sensor.taggle_123456_last_hour
  today: sensor.taggle_123456_today
  meter_count: sensor.taggle_123456_meter_count
  last_seen: sensor.taggle_123456_last_seen
  snr: sensor.taggle_123456_snr
  signal_level: sensor.taggle_123456_signal_level
  last_hour_litres: sensor.taggle_123456_last_hour_litres
  today_litres: sensor.taggle_123456_today_litres
  total_litres: sensor.taggle_123456_total_litres
```

### Using the device instead of entity names

Use the Home Assistant **device ID**, not the transmitter number. To find it, open the device page under **Settings → Devices & services → Devices**. The long ID is at the end of the page address.

```yaml
type: custom:taggle-card
device: your-home-assistant-device-id
```

### Several meters

<img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-multi.png" alt="Card showing two fictional meters, House and Granny flat" width="552">

```yaml
type: custom:taggle-card
title: Water usage
meters:
  - name: House
    entities:
      last_hour: sensor.taggle_123456_last_hour
      today: sensor.taggle_123456_today
      meter_count: sensor.taggle_123456_meter_count
      last_seen: sensor.taggle_123456_last_seen
  - name: Granny flat
    entities:
      last_hour: sensor.taggle_654321_last_hour
      today: sensor.taggle_654321_today
      meter_count: sensor.taggle_654321_meter_count
      last_seen: sensor.taggle_654321_last_seen
```

### Neighbourhood comparison row

The card adds a comparison line once the [neighbourhood](Neighbourhood-Comparison) sensors exist. It finds `sensor.taggle_neighbourhood_average_today`, `_median_today` and `_meters_counted` automatically. Until enough homes qualify, it shows "waiting for enough qualifying homes".

If you renamed those sensors:

```yaml
type: custom:taggle-card
entities:
  last_hour: sensor.taggle_123456_last_hour
  today: sensor.taggle_123456_today
neighbourhood:
  average_today: sensor.my_neighbourhood_average
  median_today: sensor.my_neighbourhood_median
  meters_counted: sensor.my_neighbourhood_count
```

To hide the row, add `neighbourhood: false` to the card. That only hides it. To stop collecting, turn off the receiver option too.

## Card options at a glance

| Option | Meaning |
| --- | --- |
| `title` | Card heading (default "Water usage") |
| `entities` | Map of keys to entity IDs: `last_hour`, `today`, `meter_count`, `last_seen`, `snr`, `signal_level`, `last_hour_litres`, `today_litres`, `total_litres` |
| `device` | Home Assistant device ID, instead of `entities` |
| `meters` | A list of `{name, entities}` or `{name, device}` for several meters |
| `neighbourhood` | `false` to hide, a map of entity IDs, or `{device: ...}` |

> [!NOTE]
> **Why are some chart bars dashed?** A dashed bar means **no reading** for that hour, because a message was missed. A flat solid line means zero use. The card shows gaps honestly instead of guessing.

## Further reading

- [ha-taggle README: dashboard card](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#dashboard-card)
- [HACS: download HACS](https://www.hacs.dev/docs/use/download/download/)
- [HACS: custom repositories](https://www.hacs.dev/docs/faq/custom_repositories/)
- [Home Assistant developer docs: registering resources](https://developers.home-assistant.io/docs/frontend/custom-ui/registering-resources/)
- [Home Assistant: dashboards](https://www.home-assistant.io/dashboards/)
- [My Home Assistant](https://www.home-assistant.io/integrations/my/)
