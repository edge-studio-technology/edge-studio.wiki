<!--
  MAINTAINERS: values not confirmed yet are marked TBD or Estimate.
  To update with real data:
    1. Measure on the board (steps below), on a clean install with Minima fully synced.
    2. Replace the value in the matching table cell and mark it Measured.
    3. Add a row to the measurement log below.
  Keep all numbers in the tables. Don't repeat them in prose, so there is only one place to edit.

  HOW TO MEASURE
  - Use the scripts in scripts/dev/benchmark/ in the repo (see the README there). They sample
    CPU and memory (PSS) per container and host service by cgroup, whole-Pi memory, disk I/O,
    and folder/image sizes. They also time start-up and drive workflow load through the API.
  - Don't use `docker stats` for memory: Raspberry Pi OS boots with cgroup_disable=memory,
    so it shows 0 for every container.
  - Idle = no workflows enabled. Under load = the `typical` and `stress` profiles in load.py.
  - Tables show the mean for CPU and the highest reading for RAM, rounded up.
  - Disk use: right after install, and again after 7 days.
  - Test both Raspberry Pi OS 64-bit (arm64) and 32-bit (armv7).

  MEASUREMENT LOG (date | board/RAM | storage | OS | Edge Studio version | measured by | notes)
  - 2026-10-07 | Pi 5 / 4 GB | microSD | Raspberry Pi OS 64-bit (Debian 13 trixie) | v0.42.2 | benchmark scripts | idle 1 h, Minima synced, no workflows enabled
  - 2026-10-07 | Pi 5 / 4 GB | microSD | Raspberry Pi OS 64-bit (Debian 13 trixie) | v0.42.2 | benchmark scripts | load.py typical 1 h (1,028 runs) and stress 1 h (18,590 runs); 5x compose restart; 2x reboot
  - 2026-10-08 | Pi 5 / 4 GB | microSD | Raspberry Pi OS 64-bit (Debian 13 trixie) | v0.42.2 | benchmark scripts | load.py typical overnight 12 h (12,240 runs); disk growth and memory trend
  - Under-load RAM for backend uses the idle reading after the database grew to 330 MB (236 MB), which is higher than during the load runs.
-->

What you need to run Edge Studio, and what optional hardware it can work with.

> Some values are still being measured and are marked TBD (not measured yet) or Estimate. They'll be filled in as testing completes.

## Raspberry Pi board

| Board | RAM | Status | Notes |
|---|---|---|---|
| Raspberry Pi 5 | 4 GB | Measured | Idle, load, start-up and reboot measured on microSD. |
| Raspberry Pi 4 Model B | TBD | TBD | |
| Raspberry Pi 3 Model B/B+ | TBD | TBD | |
| Raspberry Pi Zero 2 W | TBD | TBD | |

> [!NOTE]
> Other ARM or x86 Linux machines may work but are not the target platform.

## Operating system

A Debian-based Linux with `apt` (for example **Raspberry Pi OS**). The installer uses `apt` to install Docker and host packages, so other distributions aren't supported. Docker and Docker Compose are installed by the installer if missing.

Both 64-bit and 32-bit Raspberry Pi OS are supported:

| OS | Architecture | Status |
|---|---|---|
| Raspberry Pi OS 64-bit | arm64 | Tested (Debian 13 trixie) |
| Raspberry Pi OS 32-bit | armv7 | TBD |

> [!IMPORTANT]
> 32-bit Raspberry Pi OS (armv7) is supported until April 2027. Use 64-bit Raspberry Pi OS for new installs.

## System resources

| Resource | Minimum | Recommended | Status |
|---|---|---|---|
| RAM | 4 GB | 4 GB or more | Measured on Pi 5 (4 GB) |
| Free storage at install | 8 GB | 32 GB or more | Estimate from measured sizes |
| Storage type | microSD | SSD over USB 3 or NVMe | Estimate |
| CPU | TBD (Pi 4 not tested yet) | Raspberry Pi 5 | Measured on Pi 5 |
| Power supply | Official Pi PSU for your board | Official Pi PSU for your board | Estimate |

> [!NOTE]
> The whole Pi never used more than 1.4 GB of RAM in testing, so a 2 GB board may work but hasn't been tested. Edge Studio takes about 3 GB of storage right after install (container images and the synced Minima node). Updates need room for new images, and history grows over time; see [Storage growth over time](#storage-growth-over-time).

### Memory and CPU per service

| Service | RAM idle | RAM under load | CPU idle | CPU under load | Status |
|---|---|---|---|---|---|
| `minima` (blockchain node) | 600 MB | 660 MB | 1.1 cores | 1.1 cores | Measured |
| `backend` | 150 MB | 240 MB | 0.01 cores | 0.04 cores | Measured |
| `frontend` | 20 MB | 20 MB | < 0.01 cores | 0.02 cores | Measured |
| `update-agent` | 100 MB | 100 MB | < 0.01 cores | < 0.01 cores | Measured |
| Host agent (system service) | 20 MB | 20 MB | < 0.01 cores | < 0.01 cores | Measured |
| `mqtt` (optional broker) | Not measured | Not measured | Not measured | Not measured | Off by default |
| **Edge Studio total** | 860 MB | 950 MB | 1.1 cores | 1.2 cores | Measured |
| Docker engine | 360 MB | 370 MB | 0.01 cores | 0.01 cores | Measured |
| **Whole Pi, including the OS** | 1.4 GB | 1.3 GB | 1.1 cores | 1.2 cores | Measured |

> [!NOTE]
> Measured on a Raspberry Pi 5 (4 GB) running Edge Studio v0.42.2 with the Minima node synced. RAM is the highest reading and CPU the average. 1 core means one CPU core fully busy; a Pi 4 or Pi 5 has 4. "Idle" means no workflows enabled. "Under load" is the highest of three tests: 5 workflows stamping data every minute plus 2 webhook devices (about 1,000 runs an hour), run for 1 hour and again for 12 hours, and 10 workflows stamping every 15 seconds plus 5 webhook devices posting every second (about 18,600 runs an hour) for 1 hour. Memory use levelled off after a few hours in the 12-hour test. The figures above are not hardware guarantees.

> [!NOTE]
> In v0.42.2 the Minima node keeps about one CPU core busy even when nothing is happening. This is a known issue and is expected to drop in a later release.

### Storage growth over time

Edge Studio keeps workflow runs, device reads and proof history until you delete them, so disk use grows over time.

| What | Location on the Pi | Size after install | Growth | Status |
|---|---|---|---|---|
| Minima node data | `/opt/edge-studio/minima` | 1.1 GB once synced | About 300 MB per week | Measured (12 h, extrapolated) |
| Minima backups (up to 20 kept) | `/opt/edge-studio/minima/backups` | 0 | TBD per backup | TBD |
| Edge Studio database | `/opt/edge-studio/data` | 3 MB | About 11 MB per 1,000 workflow runs (a third of them stamping) | Measured (12 h) |
| Camera captures (kept 7 days by default) | `/opt/edge-studio/data/captures` | 0 | Depends on resolution and how often you capture | Estimate |
| Container logs | Docker | 0 | Capped at 30 MB per service | Fixed limit |
| Container images | Docker | 1.7 GB on disk (about 430 MB download) | Temporarily grows during updates | Measured |

> [!WARNING]
> There is no automatic clean-up of workflow history yet. For example, 5 workflows that stamp data every minute plus 2 webhook devices posting every 10 seconds added about 265 MB a day in testing. Choose a schedule no more frequent than you need, and use a larger card or an SSD for busy workflows.

### Start-up time

| Event | Web interface ready | Minima node answering | Status |
|---|---|---|---|
| After rebooting the Pi | About 35 s | About 40 s | Measured |
| After restarting the services | About 3 s | About 8 s | Measured |

> [!NOTE]
> Times are from the reboot or restart command, with the Minima node already synced. A brand-new node, or one that was off for a long time, needs extra time to catch up with the network.

## Network

- A wired or Wi-Fi connection to your local network.
- **Internet access** for the Minima node, Integritas stamping, and software updates.
- A browser on a device that can reach the Pi.

| Port | Used for | Published on the Pi by default |
|---|---|---|
| `8080` (HTTPS) | Edge Studio web interface | Yes |
| `9003` | Minima peer-to-peer network | Yes |
| `1883` | Built-in MQTT broker | No, only if you turn it on |

> [!WARNING]
> Use Edge Studio on a trusted local network. Do not forward its web interface or MQTT broker to the internet. Publishing a port on the Pi does not configure port forwarding on your router. See [Advanced networking](Advanced-Networking) for port access, Minima peer traffic, and HTTPS guidance.

## Optional hardware

None of this is required. Turn on each type from **Devices → Hardware support**, which shows any missing setup steps on the Pi.

| Hardware | Connects via | Turn on | Notes |
|---|---|---|---|
| Raspberry Pi Camera Module | Camera ribbon (CSI) | Camera | Check the Pi can see it: `rpicam-still --list-cameras` |
| BME280 / BME680 environmental sensor | I2C (GPIO2 = SDA, GPIO3 = SCL) | I2C sensors | Enable I2C on the Pi and reboot first. Address `0x76` or `0x77` |
| Push button | GPIO input | GPIO | Wire GPIO → button → GND |
| PIR motion sensor (HC-SR501 style) | GPIO input | GPIO | Allow 60–90 s warm-up after power-on |
| LED | GPIO output | GPIO | Use a 220–330 Ω resistor in series |
| ESP32 or other MQTT devices | Wi-Fi / MQTT | MQTT broker (optional) | Or use your own MQTT broker |

> [!WARNING]
> Pi GPIO pins are 3.3 V. Never connect a GPIO pin directly to 5 V, motors, relays, or mains voltage.

Wiring and step-by-step setup for each device are shown in the app when you add it. More guides will be collected under [Starter Projects](Starter-Projects).
