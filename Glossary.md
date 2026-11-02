# Glossary

Plain-English meanings of the terms used in this wiki, in alphabetical order.

### Add-on

An extra program that Home Assistant OS installs and manages for you. Newer Home Assistant menus call these **apps**. They need the Home Assistant Supervisor. See [Home Assistant: apps](https://www.home-assistant.io/apps/).

### BPSK

**Binary phase-shift keying.** A way to send bits by flipping a radio wave's phase: normal = one value, upside-down = the other. See [Wikipedia](https://en.wikipedia.org/wiki/Phase-shift_keying) and [How it works](How-It-Works#4-flipping-the-wave-bpsk).

### Calibration

Using readings from your meter’s dial to work out litres per pulse and the radio counter’s starting offset. Guided calibration in **0.3.0** can establish both, providing usage litres and an estimated absolute Meter reading; follow status if more readings are needed. See [Calibration](Calibration).

### Chip

One tiny step of a spreading code. Each data bit here is spread into 4,095 chips.

### Class licence

An Australian radio licence that covers everyone using certain equipment, with no application or fee, provided they follow its rules. See [ACMA: class licences](https://www.acma.gov.au/class-licences).

### Clear frame

A radio message that isn't encrypted, so ha-taggle can read its counters (the 18- and 21-byte formats).

### Convolutional code

An error-correcting code that adds redundant bits based on the current and previous few bits, so a receiver can fix some errors. See [Wikipedia](https://en.wikipedia.org/wiki/Convolutional_code).

### CRC

**Cyclic redundancy check.** A short checksum used to detect corrupted data. See [Wikipedia](https://en.wikipedia.org/wiki/Cyclic_redundancy_check).

### dB

**Decibel.** A logarithmic unit for ratios. +3 dB is roughly double, +10 dB is ten times.

### dBFS

**Decibels relative to full scale.** 0 dBFS is the loudest signal the receiver can represent. Negative numbers are quieter. See [Wikipedia](https://en.wikipedia.org/wiki/DBFS).

### Dipole

An antenna made of two equal arms pointing in opposite directions. Each arm is about a quarter wavelength long.

### DSSS

**Direct sequence spread spectrum.** Spreading each bit over a long pseudo-random code so a weak signal can be recovered from noise. See [Wikipedia](https://en.wikipedia.org/wiki/Direct-sequence_spread_spectrum).

### DVB driver

The Linux TV-tuner driver (`dvb_usb_rtl28xxu`) that can grab an RTL-SDR before ha-taggle can use it. See [Installing with Docker](Installing-with-Docker#device-busy-release-the-dvb-tv-driver).

### Encrypted frame

A 24-byte Taggle message whose contents are scrambled. ha-taggle reads only the ID and signal strength, and never tries to decrypt it.

### Gain

How much the radio amplifies the incoming signal. Too little and weak signals vanish. Too much and strong signals distort ("overload").

### HACS

**Home Assistant Community Store.** A community tool for installing custom cards and integrations. See [HACS](https://www.hacs.dev/docs/use/download/download/).

### HMAC

**Hash-based message authentication code.** A one-way, keyed scramble. The same input and key always give the same output, but you can't reverse it without the key. See [Wikipedia](https://en.wikipedia.org/wiki/HMAC).

### I/Q

**In-phase and quadrature** samples: pairs of numbers that together describe a radio signal. `rtl_sdr` outputs them as unsigned 8-bit values (`.cu8`). See [Wikipedia](https://en.wikipedia.org/wiki/In-phase_and_quadrature_components).

### IANA timezone

A standard timezone name like `Australia/Brisbane`. See the [list on Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

### k-anonymity

A privacy idea: never publish a figure that describes fewer than *k* people. ha-taggle uses k = 3 or more. See [Wikipedia](https://en.wikipedia.org/wiki/K-anonymity).

### kL

**Kilolitre** = 1,000 litres = 1 cubic metre (m³).

### LIPD

**Low interference potential devices.** The Australian class licence covering low-power transmitters like Taggle's. See [ACMA](https://www.acma.gov.au/licences/low-interference-potential-devices-lipd-class-licence).

### m-sequence

**Maximum-length sequence.** A pseudo-random binary pattern made by a shift register. It repeats only after the longest possible run. See [Wikipedia](https://en.wikipedia.org/wiki/Maximum_length_sequence).

### Median

The middle value when numbers are sorted. Unlike the average, a single extreme value (like a leaking house) barely moves it. See [Wikipedia](https://en.wikipedia.org/wiki/Median).

### meter_count

ha-taggle's running total of recovered hourly pulse differences. Different from the wrapping radio counter and **not** the dial reading.

### MQTT

A way for programs to pass messages. Technically, a lightweight publish/subscribe protocol, widely used in home automation. See [mqtt.org](https://mqtt.org/) and [Wikipedia](https://en.wikipedia.org/wiki/MQTT).

### MQTT broker

The server that passes MQTT messages between programs, for example the [Mosquitto add-on](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md).

### MQTT discovery

A Home Assistant feature where a program announces its sensors over MQTT and they appear automatically. See [Home Assistant](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery).

### NB-IoT

**Narrowband Internet of Things.** A mobile-phone-network technology. NB-IoT Taggle meters can't be received by ha-taggle.

### PN code

**Pseudo-noise code.** A sequence that looks random but is predictable, used for spreading. See [Wikipedia](https://en.wikipedia.org/wiki/Pseudorandom_noise).

### Pulse

One "tick" from the water meter to the transmitter, representing a fixed amount of water. You find that amount by [calibration](Calibration).

### Quarter-wave

An antenna element a quarter of the radio wavelength long, about 8 cm at 922 MHz. See [Wikipedia: monopole antenna](https://en.wikipedia.org/wiki/Monopole_antenna).

### Register

The dial reading (register reading) is the total volume on the physical water meter. The register is its display, not the transmitter ID or radio counter.

### RTL-SDR

A USB software-defined radio based on the Realtek RTL2832U chip. See [RTL-SDR Blog: about](https://www.rtl-sdr.com/about-rtl-sdr/).

### Salt

A random secret mixed into the HMAC so the scrambled labels are unique to your install.

### Scan mode

A temporary mode that prints every ID heard, with signal strength, without saving data or using MQTT.

### SDR

**Software-defined radio.** A radio where filtering and decoding are done in software. See [Wikipedia](https://en.wikipedia.org/wiki/Software-defined_radio).

### SNR

**Signal-to-noise ratio.** How much stronger the signal is than background noise, in dB. See [Wikipedia](https://en.wikipedia.org/wiki/Signal-to-noise_ratio).

### State class

A Home Assistant sensor property that controls long-term statistics: `measurement` for point-in-time values, `total_increasing` for counters. See [Home Assistant developer docs](https://developers.home-assistant.io/docs/core/entity/sensor/).

### Transmitter ID

The decimal number on the Taggle label (often `ID:xxxxxx`) that's sent in every radio message. Not the meter serial number.

### Viterbi algorithm

A method for decoding convolutional codes by finding the most likely original message. See [Wikipedia](https://en.wikipedia.org/wiki/Viterbi_algorithm).

## Further reading

- [How it works](How-It-Works)
- [Wikipedia: software-defined radio](https://en.wikipedia.org/wiki/Software-defined_radio)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
