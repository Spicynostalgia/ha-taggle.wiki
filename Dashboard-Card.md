# Dashboard card

The optional Taggle card shows hourly use, today's total, a 48-hour chart and signal details. Standard Home Assistant sensor cards already work; installing this custom card is a separate step from the receiver add-on. This guide describes **card 0.2.1** with **receiver 0.2.1**.

<img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-light.png" alt="Taggle card in a light theme with fictional calibrated usage and an expanded 48-hour history" width="552">

<p>
  <img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-dark.png" alt="Taggle card in a dark theme with fictional usage" width="330">
  <img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-mobile.png" alt="Taggle card at mobile width with fictional usage" width="260">
</p>

*Example data showing the card after calibration, with litres enabled. These are fictional readings. Your first screen shows **pulses** until you measure litres per pulse.*

> [!TIP]
> **What you'll need**
> - [ ] ha-taggle running, with your meter's entities in Home Assistant
> - [ ] A way to access Home Assistant files, using the browser-only steps below or an existing [HACS](https://www.hacs.dev/docs/use/download/download/) installation

## Install with HACS

**HACS**, the Home Assistant Community Store, installs custom dashboard cards and integrations. It is separate from Home Assistant's add-on/app Store. If you do not have it, the [manual browser route](Dashboard-Card#install-manually-no-hacs) below needs no HACS. Alternatively, follow [Downloading HACS](https://www.hacs.dev/docs/use/download/download/), then its **Initial configuration** step before returning here. Downloading alone does not add HACS to the sidebar.

**The easy way:**

[![Open the card in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Spicynostalgia&repository=ha-taggle&category=plugin)

**The manual way:**

1. [ ] Open **HACS**.
2. [ ] Click **⋮** (top right) → **Custom repositories**.
3. [ ] Paste `https://github.com/Spicynostalgia/ha-taggle`, choose type **Dashboard**, and click **Add**. See [HACS custom repositories](https://www.hacs.dev/docs/faq/custom_repositories/).
4. [ ] Search HACS for **ha-taggle**, open it and click **Download**, selecting release **v0.2.1** to match this guide.
5. [ ] Reload your browser when asked.

## Install manually (no HACS)

First find **Home Assistant's configuration directory**, the one containing `configuration.yaml`. On Container, it is the host directory mapped to HA's `/config`, not necessarily a folder named `config` and not the receiver's checkout.

**Home Assistant OS, using only your browser:**

1. In **Settings → Apps (Add-ons) → Store**, install **File editor**. On **Info**, click **Start**, then **Open Web UI**. Its default base folder is HA's configuration directory. HA's [OS common tasks](https://www.home-assistant.io/common-tasks/os/#installing-a-third-party-app-repository) page covers file access too; find “Configuring access to files” on that page.
2. Open the folder browser. In the folder containing `configuration.yaml`, create a folder named `www` if absent. Open `www` and create `taggle-card.js`.
3. Open the linked card file below, select **v0.2.1** with GitHub's tag selector, then choose **Raw**. Copy the JavaScript into the empty `taggle-card.js` in File editor and **Save**. Leave `configuration.yaml` alone.

**If you already have file access:**

1. Open [`dist/taggle-card.js`](https://github.com/Spicynostalgia/ha-taggle/blob/main/dist/taggle-card.js), select tag **v0.2.1**, and choose **Download raw file**. Do not save the GitHub HTML page.
2. Save it as **`www/taggle-card.js` inside HA's configuration directory**, without `.txt` or `.html`. Create `www` if absent. The first line identifies the card version (`Taggle card 0.2.1`).

**Finish either manual route:**

1. After first creating `www`, restart **Home Assistant** once (use its restart action; for Container, restart your existing HA container). Files there are served under `/local/` only after this restart.
2. On your own HA instance, visit `/local/taggle-card.js`. It should show JavaScript, not a 404 or GitHub HTML. This is a path on your HA server, not an external download link.
3. Go to **Settings → Dashboards → ⋮ → Resources → Add resource**. Enable **Advanced Mode** in your user profile if Resources is hidden.
4. URL: `/local/taggle-card.js?v=0.2.1`. Type: **JavaScript module**. Save the resource.
5. Reload your browser, then continue with **Add the card** below.

> [!TIP]
> **Why `?v=0.2.1`?** Browsers cache files. Changing the number after you update the file forces a fresh download. HA's [resource docs](https://developers.home-assistant.io/docs/frontend/custom-ui/registering-resources/) recommend the same trick.

HACS installs the committed `dist/taggle-card.js`; no frontend build or dependencies are needed. Publishing a GitHub release enables versioned installation.

## Add the card

1. [ ] Open your dashboard → **✏️ Edit dashboard** → **Add card**.
2. [ ] Scroll to **Manual** (or search "Taggle water meter").
3. [ ] Paste an example below, preserving indentation. Replace **every** `123456` with your transmitter ID. [Copy actual entity IDs](Entities-Reference#find-and-copy-an-entity-id) if they differ from these defaults; friendly sensor names are not entity IDs.
4. [ ] **Save**.

> [!NOTE]
> In **card 0.2.1**, before the first observation the status can say **“Waiting for a reading”** or **“Usage unavailable”**, depending on entity availability. First confirm receiver startup and MQTT discovery, then allow an hourly transmission. A previously working meter losing usage needs [Troubleshooting](Troubleshooting). Confirmed encrypted messages cannot provide usage.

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

After [manual calibration](Calibration), update an explicit `entities:` map to include all three litre sensors as below. Once mapped, the card switches to litres automatically. **Device mode** below resolves those sensors from the registry without adding them to the YAML. Receiver sensor creation and card mapping are separate steps.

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

Use the Home Assistant **device ID**, not the transmitter number. To find it, open the device page under **Settings → Devices & services → Devices**. The long ID is at the end of the page address: `/config/devices/device/<device-id>` on your own HA server. Copy only the final long identifier, not `123456` or the friendly device name. Replace the placeholder in this example before saving.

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
    device: your-second-home-assistant-device-registry-id
```

*Example data with fictional meters. The second YAML entry uses its HA device registry ID so each entry selects a different configured meter.*

### Neighbourhood comparison row

The card adds a comparison line once the [neighbourhood](Neighbourhood-Comparison) sensors exist. It finds `sensor.taggle_neighbourhood_average_today`, `_median_today` and `_meters_counted` automatically. Until enough meters qualify, it shows "waiting for enough qualifying homes". That built-in label counts meters, not verified households.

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

The `neighbourhood` map can sit at card level **or inside each meter**. You can also use `neighbourhood: {device: your-neighbourhood-device-registry-id}`; registry unique IDs resolve renamed neighbourhood sensors. The row shows your observed today, the average, median, qualifying meters and percentage above/below when units match. The history chart remains your meter's observed intervals.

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
> **Why are some chart bars dashed?** They mark hourly intervals that have not been recovered. A later frame can recover a single missed transmission; longer gaps can remain incomplete. A solid zero mark means observed zero use. The card does not guess missing usage.

## Technical detail: entity resolution and history

MQTT discovery requests `sensor.taggle_<id>_<key>` and `sensor.taggle_neighbourhood_<key>` using [`default_entity_id`](https://www.home-assistant.io/integrations/sensor.mqtt/#default_entity_id). Defaults apply on first registration; existing registry IDs and user renames are preserved, and collisions can add a numeric suffix. An older installation may have name-derived IDs such as `sensor.taggle_123456_water_today`: use device mode or explicitly map the actual IDs. An `entities` **list** also works for default suggested entity names, as an alternative to the explicit map above.

The card follows Home Assistant's **theme and timezone** and uses its locale to format numbers and dates. Built-in labels and messages are currently English; you can set your own card title and meter names. It explicitly shows missing/unavailable values and provides a **48-hour chart with an accessible values table**. It reads only authenticated Home Assistant states and its entity registry.

## Updating the card

HACS users can choose a released update in HACS. Manual users replace `www/taggle-card.js`, update the resource's `?v=` value and reload the browser cache. Check the version comment at the start of the downloaded JavaScript. Keep receiver and card versions consistent with the guide you are following; new features are not enabled by changing the cache number alone.

## Further reading

- [HACS: download HACS](https://www.hacs.dev/docs/use/download/download/)
- [HACS: custom repositories](https://www.hacs.dev/docs/faq/custom_repositories/)
- [Home Assistant developer docs: registering resources](https://developers.home-assistant.io/docs/frontend/custom-ui/registering-resources/)
- [Home Assistant: dashboards](https://www.home-assistant.io/dashboards/)
- [My Home Assistant](https://www.home-assistant.io/integrations/my/)
