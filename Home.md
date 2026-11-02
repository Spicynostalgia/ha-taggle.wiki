# ha-taggle wiki

**ha-taggle reads your own Taggle smart water meter's radio signal and shows your water use in Home Assistant.**

It uses a cheap USB radio called an [RTL-SDR](Glossary#rtl-sdr). Software decodes the meter's hourly radio message. The readings go to Home Assistant over [MQTT](Glossary#mqtt), and a dashboard card shows them. ha-taggle is **receive-only**: it listens and never sends anything to the meter.

<img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-light.png" alt="The Taggle dashboard card in a light theme, showing fictional hourly water usage and a 48-hour history chart" width="552">

*Dashboard preview made with synthetic data and fictional meter IDs.*

> [!WARNING]
> **This project is experimental (version 0.2.1).** So far it has been confirmed on **only one transmitter**, in Gladstone, QLD. It might not work with your meter. Read [Is my area covered?](Is-My-Area-Covered) before you buy anything, and [Tested hardware](Tested-Hardware) for the Gladstone report and November 2026 VM results.

## Who is it for?

- You already run [Home Assistant](https://www.home-assistant.io/installation/).
- Your water comes through a meter fitted with a **Taggle** radio transmitter. Several Australian councils use them.
- You'd like hourly water use on your own dashboard, not just in the council's portal.
- You've **never used a radio receiver before**. That's fine. This wiki assumes you haven't.

## What you get

- Water use for each hour, plus a running total for today, from supported "clear" (unencrypted) transmitters.
- Litres, and a water total for the Home Assistant [Energy dashboard](Energy-Dashboard), once you [calibrate](Calibration).
- A [dashboard card](Dashboard-Card) with a 48-hour chart, light and dark themes, and support for several meters.
- An optional, anonymous [comparison with nearby homes](Neighbourhood-Comparison).
- Everything runs on your own computer. Nothing is sent to the cloud.

## I want to…

| I want to… | Go to |
| --- | --- |
| See the whole journey before I start | [Getting started](Getting-Started) |
| Check if my council uses Taggle | [Is my area covered?](Is-My-Area-Covered) |
| See the actual tested equipment and results | [Tested hardware](Tested-Hardware) |
| Find my meter and its ID safely | [Finding your meter](Finding-Your-Meter) |
| Know what to buy | [Hardware and antennas](Hardware-and-Antennas) |
| Install it on Home Assistant OS | [Installing the add-on](Installing-the-Add-on) |
| Install it with Docker | [Installing with Docker](Installing-with-Docker) |
| Run it from the command line | [Python CLI](Python-CLI) |
| Check I'm receiving *my* meter | [First scan and tap test](First-Scan-and-Tap-Test) |
| Put it on my dashboard | [Dashboard card](Dashboard-Card) |
| Turn "pulses" into litres | [Calibration](Calibration) |
| Track water in the Energy dashboard | [Energy dashboard](Energy-Dashboard) |
| Fix a problem | [Troubleshooting](Troubleshooting) and the [FAQ](FAQ) |
| Understand how the radio decoding works | [How it works](How-It-Works) |
| Look up sensors and MQTT topics | [Entities reference](Entities-Reference) |
| Look up configuration defaults and ranges | [Configuration reference](Configuration-Reference) |
| Read the radio and frame layout | [Protocol](Protocol) |
| Develop or publish a release | [Contributing](Contributing) |
| Know the privacy and legal side | [Privacy and legal](Privacy-and-Legal) |
| Tell the project my meter works (or doesn't) | [Reporting compatibility](Reporting-Compatibility) |
| Look up a word | [Glossary](Glossary) |

## Ground rules

> [!IMPORTANT]
> - **Only receive your own meter.** Configure only the transmitter ID that belongs to your property.
> - **Never touch, open, unplug or move the transmitter or meter.** They belong to your water utility.
> - Encrypted (24-byte) meters show only their ID and signal strength. The project **will not** try to break their encryption.
> - ha-taggle is unofficial. It is **not affiliated** with Taggle Systems or any council or utility.


## Further reading

- [ha-taggle README](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md): the beginner front door; technical detail lives in this wiki
- [Add-on documentation](https://github.com/Spicynostalgia/ha-taggle/blob/main/addon/DOCS.md)
- [Taggle Systems: products](https://taggle.com/products/)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [RTL-SDR Blog: about RTL-SDR](https://www.rtl-sdr.com/about-rtl-sdr/)
