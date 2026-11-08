# ha-taggle wiki

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/brand/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/brand/hero-light.svg" width="1600" alt="ha-taggle. Your Taggle water meter, live in Home Assistant. Receive-only · local · RTL-SDR · open source.">
</picture>

**New here?** The project website, **[ha-taggle.dancloud.au](https://ha-taggle.dancloud.au)**, shows what it does in two minutes. This wiki has the step-by-step guides.

ha-taggle is an open-source, receive-only Taggle water-meter radio decoder for Home Assistant in Australia. It decodes supported 922 MHz DSSS/BPSK transmissions with an RTL-SDR USB receiver and publishes hourly pulse usage over MQTT; manual dial readings calibrate litres. Only one transmitter in Gladstone, Queensland, has been field-verified, using an RTL-SDR Blog V4; other regions and models are unverified. As far as our [dated research](https://github.com/Spicynostalgia/ha-taggle/wiki/Research-and-Prior-Art) found, it is the first public over-the-air Taggle decoder.

> [!IMPORTANT]
> **The transmitter does not send the reading on your meter’s dial.** It sends a pulse counter with an **unknown starting offset and unknown litres per pulse**. [Guided calibration](Calibration) is available in **0.3.0**: two dial readings separated by enough normal water use can establish both. Follow **Calibration status** if another reading is needed. Until calibrated, usage stays in pulses. Check the estimated reading against the physical dial; this is experimental, not billing-grade measurement.

**[Start here: check your meter](Is-My-Area-Covered)** before buying hardware. Only one transmitter has been verified: Gladstone, QLD, with an RTL-SDR Blog V4. Other transmitters and areas are unverified.

<img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/card-light.png" alt="The ha-taggle card: today’s litres against your usual day, last hour, peak hour, meter reading, hourly and 7-day charts, leak and street rows" width="552">

*The card after calibration, with example data (fictional ID `123456`). Before calibration it shows **pulses** and a “Not litres yet” note. Real screenshots from the tested meter are on [Tested hardware](Tested-Hardware).*

> [!WARNING]
> **This project is experimental (version 0.3.1).** So far it has been confirmed on **only one transmitter**, in Gladstone, QLD. It might not work with your meter. Read [Is my area covered?](Is-My-Area-Covered) before you buy anything, and [Tested hardware](Tested-Hardware) for the Gladstone report and November 2026 VM results.

## Who is it for?

- You want water-use updates in Home Assistant. If you have not installed it yet, finish its [installation guide](https://www.home-assistant.io/installation/) and onboarding, then return here.
- Your water comes through a meter fitted with a **Taggle** radio transmitter. Several Australian councils use them.
- You'd like hourly water use on your own dashboard, not just in the council's portal.
- You've **never used a radio receiver before**. That's fine. This wiki assumes you haven't.

## What you get

- Water use for each hour, plus a running total for today, from supported "clear" (unencrypted) transmitters.
- Litres, and a water total for the Home Assistant [Energy dashboard](Energy-Dashboard), once you [calibrate](Calibration).
- An estimated **Meter reading** for Energy after guided calibration, plus a [possible-leak hint](Leak-Detection) from observed hourly use.
- A [dashboard card](Dashboard-Card) with a 48-hour chart, light and dark themes, and support for several meters.
- An approximate [comparison with nearby meters](Neighbourhood-Comparison), **on by default**. Neighbour litres are estimates, using assumed litres per pulse. Set `neighbourhood: false` in the receiver and restart it to stop collection; hiding the card row only changes the display.
- Everything runs on your own computer. Nothing is sent to the cloud.

## Your first setup

[Check your meter](Is-My-Area-Covered) → [Gather equipment](Hardware-and-Antennas) → [Choose an installation route](Getting-Started#which-install-method-should-i-use) → [Receive a reading and check ownership](First-Scan-and-Tap-Test) → [Calibrate](Calibration).

Allow time to set up the receiver, wait up to an hour for a reading, then calibrate over normal water use. Home Assistant or MQTT may take extra time if they are new to you.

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
| Check I'm receiving *my* meter | [First scan and water-use check](First-Scan-and-Tap-Test) |
| Put it on my dashboard | [Dashboard card](Dashboard-Card) |
| Turn "pulses" into litres | [Calibration](Calibration) |
| Understand a possible-leak hint | [Leak detection](Leak-Detection) |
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
> - **Configure only your own transmitter ID** for individual usage. Use the ID that belongs to your property.
> - **Look and photograph only. Leave the transmitter, meter and cables in place.** They belong to your water utility.
> - Encrypted (24-byte) meters show only their ID and signal strength. Usage is not available from these messages.
> - ha-taggle is unofficial. It is **not affiliated** with Taggle Systems or any council or utility.


## Related projects

[davidjb’s MQTT water-meter configuration](https://gist.github.com/davidjb/faffe4a8ce14dea58b9b9b3cee862aae) uses official Taggle cloud MQTT and multiplies pulses by 5 to obtain litres. It is a cloud integration example, separate from receiving radio messages locally.

See [Research and prior art](Research-and-Prior-Art) for the dated search, sources and limits behind the qualified first-public finding.

## How it works / protocol summary

The supported receive path samples I/Q at 2.4 MS/s with a default SDR centre of 922.2 MHz, targeting a carrier near 921.995 MHz. It despreads a 4095-chip PN sequence, demodulates BPSK, decodes rate-1/2 convolutional coding and validates two CRC-8 checks. Clear 18/21-byte frames supply three 16-bit counters, giving two hourly pulse differences. The starting offset and litres per pulse require calibration. Encrypted 24-byte frames supply only the clear ID and RF diagnostics; ha-taggle does not decrypt usage.

Only the 18-byte clear format has field confirmation, on one Gladstone transmitter. The 21-byte clear and 24-byte encrypted paths have generated tests only. See [Protocol](Protocol) for the supported layout and limits.

## Optional background

- [ha-taggle README](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md): quick start for Home Assistant and SDR users; detailed guides live in this wiki
- [Add-on documentation](https://github.com/Spicynostalgia/ha-taggle/blob/main/addon/DOCS.md)
- [Taggle Systems: products](https://taggle.com/products/)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [AI disclosure](AI-Disclosure): authorship and estimated resource use
- [RTL-SDR Blog: about RTL-SDR](https://www.rtl-sdr.com/about-rtl-sdr/)
