# Installing with Docker

For **Home Assistant Container/Core**, or a receiver on a separate Linux Pi, mini PC or NAS VM. Home Assistant OS users should follow the recommended [add-on path](Installing-the-Add-on).

This sequence was [tested on 2 November 2026](Tested-Hardware) with **Debian 13, Docker 26 + Compose v2**, an RTL-SDR Blog V4 passed through to a VM, Home Assistant 2026.10.4 Container and Mosquitto 2. The public ha-taggle v0.2.1 image pulled without login.

You'll need a Linux **amd64 or arm64/aarch64** host, the SDR and antenna, Home Assistant, and a reachable MQTT broker. A VM needs USB passthrough. Stop any other SDR program using the dongle.

## Step 1: Install Docker and get the files

On Debian/Ubuntu, run these on the receiver's host:

```sh
sudo apt update && sudo apt install -y docker.io docker-compose git
sudo usermod -aG docker $USER
```

**Log out and back in** so the group change takes effect. In the tested Debian packages, `docker-compose` provides **Compose v2**, used as **`docker compose`** (with a space).

```sh
git clone https://github.com/Spicynostalgia/ha-taggle.git
cd ha-taggle
cp config.example.json config.json
mkdir -p data && chmod 700 data && chmod 600 config.json
nano config.json
```

## Step 2: Edit `config.json`

Keep the copied example and change:

- **`meter_ids`** to your decimal transmitter ID, e.g. fictional `[123456]`. Use `[]` temporarily if you need a scan to find it.
- **`timezone`** to your IANA name, e.g. `Australia/Brisbane`, matching Home Assistant.
- **`mqtt.host`** to the broker machine's **LAN IP**, e.g. `192.168.1.50`; set its port, username and password too. If the broker runs on this same machine, still use its LAN IP from the receiver container. **Never `localhost`**: inside the receiver container it means that container itself. The example's `"mqtt"` works only if a hostname/service named `mqtt` exists, such as on the same Compose network; it does not resolve automatically in this setup.
- **`data_dir`** stays `/data` inside Docker; Compose maps it to `./data` on the host.
- **`sample_rate`** stays `2400000`; only that rate is supported.
- **`litres_per_count`** stays `{}` until [calibrated](Calibration). Later Docker uses `"litres_per_count": {"123456": 2.5}`; the add-on instead uses a list of `{meter_id, value}`. Measure your own factor; 2.5 is fictional.

See [Configuration reference](Configuration-Reference) for every option, default and range. `chmod 600` keeps your private config, including broker password, readable only by you.

### No broker yet? Optional Mosquitto setup

The VM test used **`eclipse-mosquitto:2`**. From the repository directory, create its config:

```sh
mkdir -p mosquitto
nano mosquitto/mosquitto.conf
```

For an isolated **LAN-only test**, the file contains:

```text
listener 1883
allow_anonymous true
```

Anonymous access is for that test setup; **add a password for real use** and put the matching credentials in ha-taggle and Home Assistant. Keep the broker on your trusted LAN.

Create a separate `mosquitto-compose.yml` (adjust the host path if needed):

```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2
    restart: unless-stopped
    ports: ["1883:1883"]
    volumes: ["./mosquitto/mosquitto.conf:/mosquitto/config/mosquitto.conf:ro"]
```

```sh
docker compose -f mosquitto-compose.yml up -d
```

Use **this machine's LAN IP** in `mqtt.host`. Publishing port 1883 makes it reachable from the separate receiver and HA containers.

### Add MQTT to Home Assistant

A running broker alone is not enough. In HA, go to **Settings → Devices & services → Add integration → MQTT**. Enter **the broker machine's IP** (e.g. `192.168.1.50`), port **1883**, and your broker credentials. If MQTT is already configured, check that it points to this same broker.

## Step 3: Pull the image and scan

```sh
docker compose pull
docker compose run --rm taggle --config /config/options.json --scan 65
```

Scanning is optional but useful: it prints heard IDs, SNR and signal level, without MQTT or saved state/log files. Wait up to **65 minutes**; **Ctrl-C** stops it early. Counts are printed only for already configured clear-format meters. In the VM test, real frames appeared within a minute, but your meter may send only hourly. See [First scan and tap test](First-Scan-and-Tap-Test).

If you started with an empty `meter_ids`, edit `config.json` now and configure **only your own ID**. The scan must finish before normal mode can use the same dongle.

## Step 4: Start normal operation and follow logs

```sh
docker compose up -d
docker compose logs -f
```

Normal startup on the tested V4 included:

```text
RTL-SDR Blog V4 Detected
Reading samples in async mode...
```

After **`Reading samples in async mode...`**, the log may go **quiet for up to an hour** until a configured meter is heard. This is normal. Scan mode can show neighbours sooner, but stop normal mode first with `docker compose stop taggle` to free the SDR. After scanning, start normal mode again with `docker compose up -d`.

After a valid frame, look under **Settings → Devices & services → MQTT** for **Taggle 123456** (your ID) with [usage sensors and diagnostics](Entities-Reference). The real meter in the test arrived on its hourly schedule. Today's neighbourhood figures can remain unknown even when several IDs have been heard, until [three neighbours qualify](Neighbourhood-Comparison). **Ctrl-C exits the log view**; the detached receiver keeps running.

Next: [tap test](First-Scan-and-Tap-Test), then [dashboard card](Dashboard-Card). A new card's red **“Usage unavailable”** is normal before the first supported frame.

## Technical detail: container behavior

The supplied [docker-compose.yml](https://github.com/Spicynostalgia/ha-taggle/blob/main/docker-compose.yml) uses `ghcr.io/spicynostalgia/ha-taggle:latest` for amd64/aarch64. Use a version such as **`:0.2.1`** to pin a release. A commented `build` block enables local builds. It maps `/dev/bus/usb:/dev/bus/usb` on Linux, mounts `config.json` read-only at `/config/options.json`, mounts `./data` for persistent state, and restarts with `unless-stopped`. `device` can be an RTL index or its USB serial. The image includes the RTL-SDR Blog driver; no host driver installation or transmit software is needed.

The receiver restarts its SDR process after disconnects and reanchors incoming samples to wall time. Memory queues are bounded. Input backpressure can still lose samples; raw unsigned IQ cannot measure that loss.

**Back up `./data`**, especially `state.json` and `neighbourhood.salt`; keep both private. Deleting state loses the cumulative baseline.

## Device busy: release the DVB TV driver

Linux may load a DVB TV driver for the dongle. **In the Debian VM test the image detached it automatically; no blacklist was needed.** If you get “device busy”, also check for another SDR app/container, and confirm USB passthrough on a VM.

If the driver still prevents access, run on the **host**, not in the container:

```sh
lsmod | grep dvb_usb_rtl28xxu
sudo rmmod dvb_usb_rtl28xxu
# Optional permanent blacklist if needed:
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee --append /etc/modprobe.d/blacklist-dvb_usb_rtl28xxu.conf
```

Then unplug/replug the dongle or reboot. The [quick start guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) and [V4 guide](https://www.rtl-sdr.com/V4/) explain the blacklist. On a NAS, USB access is still required; some NAS kernels have no DVB module, while others may need host-specific changes.

## Updating

```sh
docker compose pull
docker compose up -d
```

## Further reading

- [Docker: install Docker Engine](https://docs.docker.com/engine/install/)
- [Docker Compose overview](https://docs.docker.com/compose/)
- [RTL-SDR Blog: quick start guide (Linux driver blacklist)](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [Home Assistant: installation types](https://www.home-assistant.io/installation/)
- [Eclipse Mosquitto](https://mosquitto.org/)
