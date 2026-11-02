# FAQ

### Will this work with my meter?

Maybe. It's been confirmed on **one** transmitter, in Gladstone, QLD. If yours is a clear-format Taggle near 922 MHz, it has a good chance. Encrypted Taggles give ID and signal only. NB-IoT models don't work at all. See [Is my area covered?](Is-My-Area-Covered)

### Is this legal?

ha-taggle only **receives**. It never transmits. See [Privacy and legal](Privacy-and-Legal) for the Australian context. It's not legal advice.

### Can it damage my meter or affect my bill?

No. It's a radio *listener*. It can't send anything to the meter. Your bill still comes from the utility's own readings. **Never touch the utility's equipment.**

### Can it show live flow or alert me to a leak instantly?

No. The transmitter sends about **once an hour**, so the fastest you'll know is about an hour later. You *can* build Home Assistant automations on hourly use, for example "water used between 2 am and 4 am".

### Why pulses and not litres?

The transmitter counts pulses from the meter. How many litres one pulse represents depends on your meter, so you measure it once. See [Calibration](Calibration).

### Why doesn't `meter_count` match the dial on my meter?

`meter_count` is ha-taggle's own running total of the hours it actually heard. It starts small (the first couple of hours heard) when you install. The dial counts since the meter was installed.

### Why are some hours missing?

Radio messages get missed: interference, a car parked over the box, or the computer being busy. ha-taggle **doesn't guess** missing water. Gaps show as dashed bars.

### Can I decode my neighbour's meter?

Don't. Configure only your own ID. The optional [neighbourhood comparison](Neighbourhood-Comparison) gives anonymous averages without anyone's ID being stored or shown.

### Will you add support for encrypted meters?

**No.** The project will not attack encryption. Encrypted meters show their ID and signal only.

### Does it need the internet?

Only to install it. After that it runs locally: radio → your computer → your MQTT broker → Home Assistant.

### Can I run it on the same Pi as Home Assistant?

Usually yes, on a Pi 4 or 5. ha-taggle processes millions of samples per second, so watch CPU load on smaller machines.

### Can I use one dongle for ha-taggle and something else (ADS-B, rtl_433)?

Not at the same time. One program owns the dongle. Buy a second one.

### I have two properties or a granny flat with two meters.

Put both IDs in `meter_ids` (if both are yours and in range), then show both on [one card](Dashboard-Card#several-meters).

### Is the neighbourhood comparison accurate?

It's indicative only. It reflects homes your antenna can hear, assumes they use the same litres per pulse, and partial days stay partial. See the [caveats](Neighbourhood-Comparison#caveats-read-before-you-compare).

### How do I turn off the neighbourhood comparison?

Set `neighbourhood: false` and restart. That deletes the stored neighbour data.

### Is this made by Taggle or my council?

No. ha-taggle is an unofficial, community project. It's not affiliated with Taggle Systems or any utility.

## Further reading

- [Troubleshooting](Troubleshooting)
- [Glossary](Glossary)
- [ha-taggle README](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md)
- [ha-taggle issues](https://github.com/Spicynostalgia/ha-taggle/issues)
