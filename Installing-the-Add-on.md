# Installing the add-on

The recommended path for **Home Assistant OS**; also supports **Supervised** installs. This path was not re-tested in the November 2026 Docker VM run ([tested hardware](Tested-Hardware)). Newer Home Assistant menus call add-ons **apps**. The two words mean the same thing here.

Using Home Assistant Container or Core? Go to [Installing with Docker](Installing-with-Docker) instead.

> [!TIP]
> **What you'll need**
> - [ ] Home Assistant OS or Supervised, on **amd64** or **aarch64** hardware
> - [ ] Your RTL-SDR and antenna ([Hardware and antennas](Hardware-and-Antennas))
> - [ ] Your transmitter ID, if you've found it ([Finding your meter](Finding-Your-Meter)). Not essential yet.
> - [ ] Admin access to Home Assistant

## Step 1: Set up an MQTT broker

**[MQTT](Glossary#mqtt)** is a lightweight messaging system. A **[broker](Glossary#mqtt-broker)** is the post office in the middle: ha-taggle posts readings to it, and Home Assistant collects them.

> [!NOTE]
> **Already have MQTT working?** If Home Assistant's MQTT integration is set up and the broker is one the Supervisor can discover (usually the Mosquitto add-on), skip to Step 2.

1. [ ] Go to **Settings → Apps (Add-ons) → Store**.
2. [ ] Search for **Mosquitto broker**, open it and click **Install**.
3. [ ] Click **Start**. Turn on **Start on boot**.
4. [ ] Go to **Settings → Devices & services**. MQTT should appear as a **discovered** integration. Click **Configure** and **Submit**. The [Mosquitto add-on docs](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md) describe exactly this.

You don't need to create MQTT users. The Mosquitto docs explain that Home Assistant users work automatically, and the Supervisor hands ha-taggle its broker login for you.

> [!NOTE]
> **Why does ha-taggle use MQTT?** Home Assistant's [MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery) lets a program announce "here are my sensors" and have them appear in HA automatically. You don't write any YAML for the sensors.

## Step 2: Add the ha-taggle repository

**The easy way:** click this badge. It opens your own Home Assistant through [My Home Assistant](https://www.home-assistant.io/integrations/my/).

[![Open your Home Assistant instance and show the add app repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSpicynostalgia%2Fha-taggle)

**The manual way:**

1. [ ] Go to **Settings → Apps (Add-ons) → Store**.
2. [ ] Click the **⋮** menu (top right) → **Repositories**.
3. [ ] Paste `https://github.com/Spicynostalgia/ha-taggle` and click **Add**, then **Close**.

If your menus look different, see HA's guide to [installing a third-party app repository](https://www.home-assistant.io/common-tasks/os/#installing-a-third-party-app-repository).

## Step 3: Install

1. [ ] Refresh the Store page in your browser.
2. [ ] Find **Taggle water meter** and open it.
3. [ ] Click **Install**. Home Assistant downloads a ready-built, versioned GHCR image for amd64 or aarch64, substituting the architecture for `{arch}` in the image name.
4. [ ] Plug in the RTL-SDR (with the antenna and extension cable).

> [!WARNING]
> Nothing else may use the dongle. Stop any other SDR add-on (such as an ADS-B or rtl_433 add-on) that uses the same stick.

## Step 4: Configure

Open the add-on's **Configuration** tab.

**If you don't know your ID yet**, use these options to run a scan first:

```yaml
meter_ids: []
scan_minutes: 65
timezone: Australia/Brisbane
```

**If you know your ID** (fictional `123456` shown, so use yours):

```yaml
meter_ids:
  - 123456
log_all_meters: false
frequency: 922200000
gain: 40
device: "0"
timezone: Australia/Brisbane
litres_per_count: []
jsonl_logging: false
scan_minutes: 0
neighbourhood: true
neighbourhood_min_meters: 3
# Optional assumed neighbour scale; otherwise your first meter's scale, or pulses:
# neighbourhood_litres_per_count: 2.5
```

| Option | What it means | Beginner setting |
| --- | --- | --- |
| `meter_ids` | Your transmitter ID(s), the decimal number from the label | Your ID |
| `scan_minutes` | Above 0 = scan mode: print every ID heard, then stop. 0 = normal. | `65` for the first scan, then `0` |
| `timezone` | Used for "today" totals. Use the [IANA name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) and match Home Assistant. | e.g. `Australia/Sydney` |
| `litres_per_count` | Your calibration factor | Leave `[]` until you [calibrate](Calibration) |
| `frequency` | Radio centre frequency in Hz | Leave `922200000` |
| `gain` | Radio amplification, 0–50 dB | `40`. Try `49` if weak, lower if overloaded. |
| `device` | Which RTL-SDR: index (`"0"`) or USB serial | `"0"` |
| `log_all_meters` | Lets other IDs into log files | **Leave `false`** |
| `jsonl_logging` | Writes daily log files | `false` |
| `neighbourhood` | Anonymous comparison with nearby meters | `true` (default); see [Neighbourhood comparison](Neighbourhood-Comparison) |
| `neighbourhood_min_meters` | Privacy minimum (never below 3) | `3` |
| `neighbourhood_litres_per_count` | Optional assumed factor for neighbours | Leave unset |

After [calibration](Calibration), the add-on takes a **list**, not the Docker JSON map:

```yaml
litres_per_count:
  - meter_id: 123456
    value: 2.5
```

Docker instead uses `"litres_per_count": {"123456": 2.5}` in JSON. The factor is fictional; measure your own. See [Configuration reference](Configuration-Reference) for every default and range.

Click **Save**.

> [!NOTE]
> You don't type MQTT details anywhere. The add-on asks the Supervisor for them (`mqtt:need`) and never prints the password in its log.

## Step 5: Start it

1. [ ] Click **Start** on the **Info** tab. Turn on **Start on boot**.
2. [ ] Open the **Log** tab. You should see it start up without errors.
3. [ ] Now follow [First scan and tap test](First-Scan-and-Tap-Test). Allow at least an hour.

After a valid message arrives in normal mode, look in **Settings → Devices & services → MQTT**. You'll find a device called **Taggle 123456** (with your ID) and, after enough neighbours are heard, **Taggle neighbourhood**.

## Where is my data kept?

State is saved under the add-on's `/data` folder. It survives restarts and upgrades. **Include the add-on in your Home Assistant backups.** If you lose it, your running total starts again. See [Home Assistant backups](https://www.home-assistant.io/common-tasks/general/#backups).

## Further reading

- [ha-taggle add-on documentation](https://github.com/Spicynostalgia/ha-taggle/blob/main/addon/DOCS.md)
- [Home Assistant: apps (add-ons)](https://www.home-assistant.io/apps/)
- [Home Assistant: installing a third-party app repository](https://www.home-assistant.io/common-tasks/os/#installing-a-third-party-app-repository)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [Mosquitto broker add-on docs](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md)
- [My Home Assistant](https://www.home-assistant.io/integrations/my/)
- [Home Assistant developer docs: app configuration](https://developers.home-assistant.io/docs/apps/configuration/): what `usb: true` and `mqtt:need` mean
