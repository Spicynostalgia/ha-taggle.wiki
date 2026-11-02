# Installing with Docker

For **Home Assistant Container** or **Core** users, or anyone who'd rather run the receiver on a separate Linux box (a Pi, mini PC or NAS). Home Assistant OS users should use the [add-on](Installing-the-Add-on) instead.

> [!TIP]
> **What you'll need**
> - [ ] A **Linux** host with [Docker Engine](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/)
> - [ ] An amd64 or arm64 (aarch64) CPU
> - [ ] Your RTL-SDR plugged into that host
> - [ ] An **existing MQTT broker** that Home Assistant already uses (e.g. [Mosquitto](https://mosquitto.org/)), plus its address, username and password
> - [ ] Home Assistant's [MQTT integration](https://www.home-assistant.io/integrations/mqtt/) set up and pointed at that broker

## Step 1: Stop Linux grabbing the dongle

RTL-SDR dongles started life as TV tuners. Linux often loads a **DVB TV driver** for them automatically. That driver then holds the device and ha-taggle gets "device busy" errors.

> [!NOTE]
> **Why "blacklist"?** Blacklisting tells Linux "don't load this driver automatically". Both the [RTL-SDR quick start guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) and the [V4 guide](https://www.rtl-sdr.com/V4/) recommend it.

On the **host** (not inside a container):

```sh
# See whether the TV driver is loaded:
lsmod | grep dvb_usb_rtl28xxu

# Unload it now (temporary):
sudo rmmod dvb_usb_rtl28xxu

# Stop it loading in future (permanent):
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee --append /etc/modprobe.d/blacklist-dvb_usb_rtl28xxu.conf
```

Unplug and replug the dongle, or reboot.

> [!TIP]
> You **don't** need to install RTL-SDR drivers on the host. The ha-taggle image already includes the RTL-SDR Blog driver.

## Step 2: Get the files

```sh
git clone https://github.com/Spicynostalgia/ha-taggle.git
cd ha-taggle
cp config.example.json config.json
mkdir -p data
chmod 700 data
chmod 600 config.json
```

`chmod 600` keeps `config.json` readable only by you. It will contain your broker password.

## Step 3: Edit `config.json`

```json
{
  "meter_ids": [123456],
  "log_all_meters": false,
  "frequency": 922200000,
  "sample_rate": 2400000,
  "gain": 40,
  "device": "0",
  "timezone": "Australia/Brisbane",
  "litres_per_count": {},
  "mqtt": {
    "host": "192.168.1.10",
    "port": 1883,
    "username": "your-mqtt-user",
    "password": "your-mqtt-password",
    "topic_prefix": "taggle",
    "discovery_prefix": "homeassistant"
  },
  "data_dir": "/data",
  "jsonl_logging": false,
  "neighbourhood": true,
  "neighbourhood_min_meters": 3,
  "neighbourhood_litres_per_count": null
}
```

- [ ] `meter_ids`: your transmitter ID (fictional `123456` shown). Use `[]` while scanning if you don't know it.
- [ ] `timezone`: your [IANA timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), matching Home Assistant.
- [ ] `mqtt.host`: your broker's IP address or hostname. **Not `localhost`**, because inside a container that means the container itself.
- [ ] `data_dir`: leave as `/data`. Compose maps it to `./data` on the host.
- [ ] `litres_per_count`: leave `{}` until you [calibrate](Calibration). Later it becomes `{"123456": 2.5}` (with your own ID and factor).
- [ ] `sample_rate`: leave at `2400000`. It's fixed.

## Step 4: Scan first (recommended)

```sh
docker compose pull
docker compose run --rm taggle --config /config/options.json --scan 65
```

This listens for 65 minutes and prints each heard ID with its signal strength. It doesn't connect to MQTT or save anything. Read [First scan and tap test](First-Scan-and-Tap-Test) to make sense of the output.

## Step 5: Run it

```sh
docker compose up -d
docker compose logs -f
```

The supplied `docker-compose.yml`:

- uses the image `ghcr.io/spicynostalgia/ha-taggle:latest`. Replace `:latest` with a version such as `:0.2.0` to pin it.
- passes USB through with `/dev/bus/usb:/dev/bus/usb`
- mounts `config.json` read-only and `./data` for saved state
- restarts automatically (`unless-stopped`)

Once a valid message arrives, the meter appears in Home Assistant under **Settings → Devices & services → MQTT**.

> [!WARNING]
> **Back up `./data`.** It holds your running total (`state.json`) and, with neighbourhood comparison on, a private random key (`neighbourhood.salt`). Keep both private.

## Running on a NAS

Many NAS units run Docker. The main extra step is USB access. The container needs `/dev/bus/usb`, and the host's DVB driver must not claim the stick. If your NAS can't blacklist kernel modules, check whether `dvb_usb_rtl28xxu` is loaded at all. Some NAS kernels don't include it.

## Updating

```sh
docker compose pull
docker compose up -d
```

## Further reading

- [ha-taggle README: standalone Docker](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#standalone-docker)
- [Docker: install Docker Engine](https://docs.docker.com/engine/install/)
- [Docker Compose overview](https://docs.docker.com/compose/)
- [RTL-SDR Blog: quick start guide (Linux driver blacklist)](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [Home Assistant: installation types](https://www.home-assistant.io/installation/)
- [Eclipse Mosquitto](https://mosquitto.org/)
