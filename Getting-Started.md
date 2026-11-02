# Getting started

This page is the map. Each step links to a page with full detail. Most people need an afternoon to set up, then **at least a day** of waiting before calibration.

![Illustration: the meter box sends an hourly radio message to an antenna and RTL-SDR, then the Home Assistant host, MQTT broker and dashboard](https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/setup-diagram.svg)

*Illustration of the receive-only setup. The MQTT broker can run on the same computer as Home Assistant.*

## The big picture in plain words

1. Your water meter counts water with a dial.
2. A Taggle **transmitter** in the meter box senses that dial movement as [pulses](Glossary#pulse). About once an hour, it broadcasts a short radio message with its **ID** and recent pulse counts.
3. Your **[RTL-SDR](Glossary#rtl-sdr)** (a USB radio) and an antenna pick up that message.
4. **ha-taggle** decodes it, checks it for errors and works out how many pulses happened in each hour.
5. It sends the numbers to an **[MQTT broker](Glossary#mqtt-broker)**. Home Assistant reads them from there.
6. The **dashboard card** shows them. After you [calibrate](Calibration), the pulses become litres.

> [!NOTE]
> **Why hourly?** The transmitter only sends about once an hour, so readings arrive about once an hour. ha-taggle can't show live flow, and it isn't an instant leak alarm.

## What you'll need

> [!TIP]
> **What you'll need**
> - [ ] A Home Assistant installation ([any type](https://www.home-assistant.io/installation/))
> - [ ] A water meter with a supported Taggle transmitter ([check here](Is-My-Area-Covered))
> - [ ] An RTL-SDR USB dongle, about AUD 60 ([details](Hardware-and-Antennas))
> - [ ] An antenna for 915–928 MHz (the stock dipole kit works)
> - [ ] A USB extension cable
> - [ ] Gloves and a torch for the meter box
> - [ ] A phone camera
> - [ ] About 65 minutes of patience for the first scan

## The roadmap

| Step | What you do | Time | Page |
| --- | --- | --- | --- |
| 1 | Check your council uses Taggle | 10 min | [Is my area covered?](Is-My-Area-Covered) |
| 2 | Open the meter box safely, photograph the transmitter label and dial | 15 min | [Finding your meter](Finding-Your-Meter) |
| 3 | Buy or gather the radio, antenna and cable | days (shipping) | [Hardware and antennas](Hardware-and-Antennas) |
| 4 | Install ha-taggle: add-on, Docker or Python | 20–40 min | [Add-on](Installing-the-Add-on) · [Docker](Installing-with-Docker) · [Python](Python-CLI) |
| 5 | Run a 65-minute scan, then a bucket "tap test" | 2–3 h | [First scan and tap test](First-Scan-and-Tap-Test) |
| 6 | Add the dashboard card | 10 min | [Dashboard card](Dashboard-Card) |
| 7 | Calibrate pulses to litres | 1+ days | [Calibration](Calibration) |
| 8 | Add the litres total to the Energy dashboard | 5 min | [Energy dashboard](Energy-Dashboard) |
| 9 | (Optional) Look at the neighbourhood comparison | — | [Neighbourhood comparison](Neighbourhood-Comparison) |

## Which install method should I use?

Home Assistant comes in a few [installation types](https://www.home-assistant.io/installation/).

| Your Home Assistant | Use |
| --- | --- |
| **Home Assistant OS** (Green, Yellow, Raspberry Pi image, VM image), or Supervised | [Installing the add-on](Installing-the-Add-on): easiest |
| **Home Assistant Container** (Docker) | [Installing with Docker](Installing-with-Docker) |
| **Home Assistant Core** (Python venv), or you want to experiment | [Python CLI](Python-CLI) or Docker |

> [!NOTE]
> **Why does it matter?** Add-ons (newer HA menus call them *apps*) need the Home Assistant Supervisor, and only HA OS and Supervised installs have it. Everyone else runs ha-taggle as a separate container or program. It still talks to HA through MQTT.

## Before you buy anything

- [ ] Check [Is my area covered?](Is-My-Area-Covered). A Taggle meter doesn't guarantee this receiver will work.
- [ ] Look in your meter box ([how](Finding-Your-Meter)). If the label says **NB-IoT**, it's a mobile-network device and ha-taggle can't receive it.

## Further reading

- [Home Assistant: installation types](https://www.home-assistant.io/installation/)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [Home Assistant: water in the Energy dashboard](https://www.home-assistant.io/docs/energy/water/)
- [RTL-SDR Blog: quick start guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/)
- [ha-taggle README: beginner guide](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#getting-started-beginner-guide)
