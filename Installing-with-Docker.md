# Installing with Docker

Use this route for **Home Assistant Container**, or a receiver on a separate Linux computer. Docker runs the receiver in its own software container. Home Assistant OS users should follow the [add-on guide](Installing-the-Add-on). Existing Core users can also use this route; Core is a legacy HA installation method.

These instructions target **receiver 0.3.1**. The historical hardware test used **0.2.1**, so it does not verify every 0.3.0 feature in the field. The [2 November 2026 hardware test](Tested-Hardware) used Debian 13, Docker 26 + Compose v2, an RTL-SDR Blog V4 passed through to a VM, Home Assistant 2026.10.4 Container and Mosquitto 2. Only the same single Gladstone transmitter was tested. Ubuntu commands and the authenticated broker recipe below are not additional radio field tests.

You'll need a Linux **amd64 or arm64/aarch64** computer, the USB receiver and antenna, a running Home Assistant installation with an administrator account, and a reachable MQTT broker. A VM needs USB passthrough. Stop any other SDR software using this receiver.

## Step 1: Install Docker and get the files

Run Linux commands in a terminal **on the receiver's host**, not in Home Assistant's YAML editor.

**Already running Home Assistant Container? Keep your Docker installation.** Check:

```sh
docker --version
docker compose version
```

If both work and Compose reports **v2**, skip package installation. If Compose is missing (`docker: 'compose' is not a docker command`), install it for your existing Docker package source using the [Compose instructions for your existing Docker source](https://docs.docker.com/compose/install/linux/). Do not replace a working engine with another package source. Ensure `git` and `nano` are installed before cloning.

For a **new Docker installation**, use the commands for your distribution. These use distribution packages:

**Debian 13** (the tested distribution):

```sh
sudo apt update
sudo apt install -y docker.io docker-compose git nano
```

**Ubuntu 24.04** (not field-tested here):

```sh
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git nano
```

For other releases, use the [Docker installation selector](https://docs.docker.com/engine/install/) and ensure Compose v2 works. If you need Docker access without `sudo`:

```sh
sudo usermod -aG docker "$USER"
```

**Log out and back in**, then check `docker compose version` before continuing.

Get the release's files:

```sh
git clone https://github.com/Spicynostalgia/ha-taggle.git
cd ha-taggle
git checkout --detach v0.3.1
cp config.example.json config.json
mkdir -p data
chmod 700 data
chmod 600 config.json
nano docker-compose.yml
```

Change the receiver `image:` line to `ghcr.io/spicynostalgia/ha-taggle:0.3.1`. In `nano`, press **Ctrl+O**, **Enter** to save, then **Ctrl+X** to exit. **All later commands run from this cloned `ha-taggle` directory** unless stated otherwise.

## Step 2: Edit `config.json`

```sh
nano config.json
```

Edit the copied file, keeping the outer braces and other settings:

- Replace the number in `"meter_ids": [123456]` with **your transmitter ID**. Fictional `123456` must not stay configured. If the label is unreadable, use `"meter_ids": []` for the scan in Step 3. Normal mode needs your confirmed transmitter ID.
- Set `"timezone": "Australia/Brisbane"` to **Home Assistant's named timezone**, for example `Australia/Sydney`, `Australia/Adelaide` or `Australia/Perth`. Brisbane is not an Australia-wide default; daylight saving differs. This setting controls “today”. Compose's `TZ: UTC` does not override it.
- Change **`host` inside the existing `"mqtt": { ... }` block** to the broker computer's LAN IP, then set its `port`, `username` and `password`. Do not add a literal `mqtt.host` key. Follow the address and broker instructions below if needed.
- Keep `"data_dir": "/data"`; Compose maps it to `./data` on the host.
- Keep `"sample_rate": 2400000`; only that rate is supported.
- Keep `"litres_per_count": {}` for [guided calibration](Calibration). Do not copy an example litres-per-pulse value.
- **Neighbourhood comparison is on by default.** It publishes group statistics with assumed litres per pulse, not individual neighbour IDs/usage. To disable collection before starting, set `"neighbourhood": false`. [Read its assumptions and privacy exceptions](Neighbourhood-Comparison).

JSON needs **double quotes**, commas between entries, **no comments** and **no trailing comma**. Save and exit `nano` with **Ctrl+O → Enter → Ctrl+X**. `chmod 600` above keeps the broker password readable only by your host user. See [Configuration reference](Configuration-Reference) for defaults, ranges and setting formats. Never add add-on-only `scan_minutes` to standalone JSON.

### Find the broker address

Use the broker computer's address on your home network, without a URL scheme, port or network prefix length. On Debian/Ubuntu, run this on the **broker host**:

```sh
ip -br address
```

Fictional address example:

```text
enp1s0  UP  192.168.1.50/24
```

Here you would use **`192.168.1.50`**, without `/24`. Choose the active Ethernet or Wi-Fi LAN interface; ignore `lo`, `docker0` and `br-…` bridge addresses. Your address will differ. Reserving it for this computer in your router avoids later address changes.

Even if the broker runs on this same computer, **do not use `localhost` inside the receiver container**: it means that container itself. The copied example's `"mqtt"` hostname works only when a matching service/hostname exists on the same network. It does not resolve automatically between the separate Compose projects here.

### No broker yet? Authenticated Mosquitto setup

Skip this if you already have a broker. This creates a separate broker and keeps your existing Home Assistant Container configuration. Keep the broker on your trusted LAN and do not forward port 1883 to the internet.

Run from the cloned `ha-taggle` directory. This is a separate broker Compose file; it does not replace the receiver's `docker-compose.yml` or your HA configuration.

```sh
mkdir -p mosquitto/config
chmod 755 mosquitto mosquitto/config
docker run --rm -it --user "$(id -u):$(id -g)" \
  -v "$PWD/mosquitto/config:/mosquitto/config" \
  --entrypoint mosquitto_passwd eclipse-mosquitto:2 \
  -c /mosquitto/config/passwords taggle
sudo chown 1883:1883 mosquitto/config/passwords
sudo chmod 600 mosquitto/config/passwords
nano mosquitto/config/mosquitto.conf
```

The password command prompts twice without putting the password in shell history. `-c` creates a new password file: use it only for initial creation. The image's [broker user is UID/GID 1883](https://github.com/eclipse-mosquitto/mosquitto/blob/master/docker/generic/README.md), matching the ownership above.

Put this in `mosquitto/config/mosquitto.conf`, then save:

```text
listener 1883
allow_anonymous false
password_file /mosquitto/config/passwords
log_dest stdout
```

Create `mosquitto/compose.yaml` with:

```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2
    user: "1883:1883"
    restart: unless-stopped
    ports: ["1883:1883"]
    volumes:
      - ./config:/mosquitto/config:ro
```

Then:

```sh
chmod 644 mosquitto/config/mosquitto.conf
docker compose -f mosquitto/compose.yaml up -d
docker compose -f mosquitto/compose.yaml ps
docker compose -f mosquitto/compose.yaml logs --tail=30
```

Confirm the broker stays running and opens its port 1883 listener before continuing. If it cannot read the password file, check the ownership and permissions above. Use username **`taggle`** and the password you just chose in both the receiver JSON and HA's MQTT integration. Keep port 1883 on your trusted home network; do not forward it from the internet.

After editing broker configuration, use `docker compose -f mosquitto/compose.yaml restart mosquitto`. Broker command reference: [Mosquitto password files](https://mosquitto.org/man/mosquitto_passwd-1.html).

Use `-c` only for a new password file: it overwrites an existing file. For a later password change, omit it. Paths in this Compose file are relative to the `mosquitto` directory; keep this layout and do not share the password file.

### Add MQTT to Home Assistant

A running broker alone is not enough. In HA, open **Settings → Devices & services → Add integration → MQTT**. Enter the broker computer's **LAN IP**, port **1883**, username **`taggle`** and the password you chose (or your existing broker credentials). If MQTT is already configured, check it uses the same broker. Keep MQTT discovery enabled.

## Step 3: Pull the image and scan

Scan if you need to find your transmitter ID. **Stop normal reception first**, even if you are returning here from a working installation:

```sh
docker compose pull taggle
# Validate JSON without printing broker credentials:
docker compose run --rm --no-deps --entrypoint python3 taggle -m json.tool /config/options.json > /dev/null
docker compose stop taggle
docker compose run --rm taggle --config /config/options.json --scan 65
```

Look for receiver detection and `Reading samples in async mode...` before waiting. Scanning prints decoded IDs and signal details, with no MQTT or saved state/log files. **Ctrl+C stops the foreground scan** early. Once startup is healthy, allow **65 minutes** to cover a typical hourly transmission opportunity; reception is not guaranteed. Since 0.3.0, scans include UTC timestamps derived from the radio samples and signal measurements to one decimal place. Scans have no normal-mode heartbeat. Counts appear only for configured IDs with clear frames.

If you started with empty `meter_ids`, identify a candidate from your label or the [water-use check](First-Scan-and-Tap-Test), then edit `config.json`. Keep only your own confirmed transmitter ID in normal use. A scan must end before normal reception can use the same USB receiver.

## Step 4: Start normal operation and check discovery

```sh
docker compose up -d taggle
docker compose ps taggle
docker compose logs -f taggle
```

Normal startup on the tested V4 included:

```text
RTL-SDR Blog V4 Detected
Reading samples in async mode...
```

Check the selected image with `docker compose images taggle`; the device page also reports the receiver software version. The container should stay running. Fix USB/startup errors now. In **0.3.1**, look for `Listening on 922.2 MHz for meter(s): 1 configured; first reading can take up to an hour` and `MQTT connected` in normal mode. A listening summary appears every 15 minutes, counting other meters without listing their IDs. It does not prove your own meter was heard; see [startup and heartbeat examples](First-Scan-and-Tap-Test#normal-mode-startup-and-heartbeat).

Once MQTT connects, open **Settings → Devices & services → MQTT → Devices**. **Taggle 123456** (your ID) and the enabled **Taggle neighbourhood** device should appear **before a radio reading**. If absent, check broker connectivity, configured IDs, discovery and scan mode; waiting for a transmission does not fix discovery.

Leave the receiver running for up to an hour. On your Taggle device, check **Last seen** under Diagnostics and **Last hour** pulses. Neighbourhood values remain unknown until their [separate groups qualify](Neighbourhood-Comparison). **Ctrl+C in `logs -f` only closes the log viewer**; the detached receiver keeps running.

Next: [check ownership using a household tap](First-Scan-and-Tap-Test), then optionally add the [dashboard card](Dashboard-Card). In **card 0.3.1**, a new card says **“Waiting for first reading (can take up to an hour)”**. A previously working meter losing usage needs [Troubleshooting](Troubleshooting).

## Technical detail: container behaviour

The supplied [docker-compose.yml](https://github.com/Spicynostalgia/ha-taggle/blob/main/docker-compose.yml) uses `ghcr.io/spicynostalgia/ha-taggle:0.3.1` for amd64/aarch64. The steps above pin **`:0.3.1`** so the receiver matches this guide. A commented `build` block enables local builds. It maps `/dev/bus/usb:/dev/bus/usb` on Linux, mounts `config.json` read-only at `/config/options.json`, mounts `./data` for persistent state, and restarts with `unless-stopped`. `device` can be an RTL index or its USB serial. The image includes the RTL-SDR Blog driver; no host driver installation or transmit software is needed.

If a working SDR disconnects, the receiver retries after two seconds. It aligns incoming samples with wall time again. If no samples arrive, retry delay grows to 60 seconds with a clear reminder every ten minutes; see [no-SDR backoff](Troubleshooting#no-sdr-retry-backoff-in-030). Memory queues have size limits. Samples can still be lost if processing falls behind; raw unsigned IQ cannot measure that loss.

**Back up `config.json` and `./data`**, especially `state.json` and `neighbourhood.salt`; keep them private. Manual factor/offset pins live in config; cumulative totals, entered dial readings, selected unit and the automatic solution live in state. Restarts preserve them. Deleting state loses the baseline and does not repair reception. Keep the same persistent mount when recreating the container.

## Device busy: release the DVB TV driver

Linux may load a DVB TV driver for the USB receiver. **In the Debian VM test the image detached it automatically; no blacklist was needed.** If you get “device busy”, also check for another SDR app/container, and confirm USB passthrough on a VM.

If the driver still prevents access, run on the **host**, not in the container:

```sh
lsmod | grep dvb_usb_rtl28xxu
sudo rmmod dvb_usb_rtl28xxu
# Optional permanent blacklist if needed:
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee --append /etc/modprobe.d/blacklist-dvb_usb_rtl28xxu.conf
```

Then unplug/replug the USB receiver or reboot. The [quick start guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) and [V4 guide](https://www.rtl-sdr.com/V4/) explain the blacklist. On a NAS, USB access is still required; some NAS kernels have no DVB module, while others may need host-specific changes.

## Updating

1. Stop the receiver with `docker compose stop taggle` before copying `config.json` and the private `data` directory to your backup location.
2. Select the released version you intend to use in `docker-compose.yml`. This guide covers **0.3.1**. Review its release notes before changing versions.
3. Run the commands below from the same receiver directory, keeping the existing data mount:

   ```sh
   docker compose pull taggle
   docker compose up -d taggle
   docker compose logs -f taggle
   ```

Update receiver and [card](Dashboard-Card#updating-the-card) together to **0.3.1**, and check both versions. Do not reinstall with an empty data directory to troubleshoot reception.

## Further reading

- [Docker: install Docker Engine](https://docs.docker.com/engine/install/)
- [Docker Compose overview](https://docs.docker.com/compose/)
- [RTL-SDR Blog: quick start guide (Linux driver blacklist)](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/)
- [Home Assistant: MQTT integration](https://www.home-assistant.io/integrations/mqtt/)
- [Home Assistant: installation types](https://www.home-assistant.io/installation/)
- [Eclipse Mosquitto](https://mosquitto.org/)
