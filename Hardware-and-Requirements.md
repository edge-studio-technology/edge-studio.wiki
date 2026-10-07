<!--
  MAINTAINERS: values not confirmed yet are marked ⬜ TBD or 🟡 Estimate.
  To update with real data:
    1. Measure on the board (steps below), on a clean install with Minima fully synced.
    2. Replace the value in the matching table cell and mark it ✅ Measured.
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
-->

What you need to run Edge Studio, and what optional hardware it can work with.

> Some values are still being measured and are marked ⬜ TBD (not measured yet) or 🟡 Estimate. They'll be filled in as testing completes.

## Raspberry Pi board

| Board | RAM | Status | Notes |
|---|---|---|---|
| Raspberry Pi 5 | 4 GB | ✅ Measured (idle) | Idle measured on microSD. Load tests in progress. |
| Raspberry Pi 4 Model B | ⬜ TBD | ⬜ TBD | |
| Raspberry Pi 3 Model B/B+ | ⬜ TBD | ⬜ TBD | |
| Raspberry Pi Zero 2 W | ⬜ TBD | ⬜ TBD | |

> [!NOTE]
> Other ARM or x86 Linux machines may work but are not the target platform.

## Operating system

A Debian-based Linux with `apt` (for example **Raspberry Pi OS**). The installer uses `apt` to install Docker and host packages, so other distributions aren't supported. Docker and Docker Compose are installed by the installer if missing.

Both 64-bit and 32-bit Raspberry Pi OS are supported:

| OS | Architecture | Status |
|---|---|---|
| Raspberry Pi OS 64-bit | arm64 | ✅ Tested (Debian 13 trixie) |
| Raspberry Pi OS 32-bit | armv7 | ⬜ TBD |

## System resources

| Resource | Minimum | Recommended | Status |
|---|---|---|---|
| RAM | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| Free storage at install | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| Storage type | microSD | SSD over USB 3 or NVMe | 🟡 Estimate |
| CPU | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| Power supply | Official Pi PSU for your board | Official Pi PSU for your board | 🟡 Estimate |

### Memory and CPU per service

| Service | RAM idle | RAM under load | CPU idle | CPU under load | Status |
|---|---|---|---|---|---|
| `minima` (blockchain node) | 600 MB | ⬜ TBD | 1.1 cores | ⬜ TBD | ✅ Measured (idle) |
| `backend` | 150 MB | ⬜ TBD | 0.01 cores | ⬜ TBD | ✅ Measured (idle) |
| `frontend` | 20 MB | ⬜ TBD | < 0.01 cores | ⬜ TBD | ✅ Measured (idle) |
| `update-agent` | 100 MB | ⬜ TBD | < 0.01 cores | ⬜ TBD | ✅ Measured (idle) |
| Host agent (system service) | 20 MB | ⬜ TBD | < 0.01 cores | ⬜ TBD | ✅ Measured (idle) |
| `mqtt` (optional broker) | Not measured | Not measured | Not measured | Not measured | Off by default |
| **Edge Studio total** | 860 MB | ⬜ TBD | 1.1 cores | ⬜ TBD | ✅ Measured (idle) |
| Docker engine | 360 MB | ⬜ TBD | 0.01 cores | ⬜ TBD | ✅ Measured (idle) |
| **Whole Pi, including the OS** | 1.4 GB | ⬜ TBD | 1.1 cores | ⬜ TBD | ✅ Measured (idle) |

> [!NOTE]
> Measured on a Raspberry Pi 5 (4 GB) running Edge Studio v0.42.2 with the Minima node synced. RAM is the highest reading and CPU the average. 1 core means one CPU core fully busy; a Pi 4 or Pi 5 has 4. "Idle" means no workflows enabled. "Under load" means several workflows running on a schedule with Integritas stamping. The figures above are not hardware guarantees.

> [!NOTE]
> In v0.42.2 the Minima node keeps about one CPU core busy even when nothing is happening. This is a known issue and is expected to drop in a later release.

### Storage growth over time

Edge Studio keeps workflow runs, device reads and proof history until you delete them, so disk use grows over time.

| What | Location on the Pi | Size after install | Growth | Status |
|---|---|---|---|---|
| Minima node data | `/opt/edge-studio/minima` | 1.1 GB once synced | ⬜ TBD per week | ✅ Measured (size) |
| Minima backups (up to 20 kept) | `/opt/edge-studio/minima/backups` | 0 | ⬜ TBD per backup | ⬜ TBD |
| Edge Studio database | `/opt/edge-studio/data` | 3 MB | ⬜ TBD per 1,000 workflow runs | ✅ Measured (size) |
| Camera captures (kept 7 days by default) | `/opt/edge-studio/data/captures` | 0 | Depends on resolution and how often you capture | 🟡 Estimate |
| Container logs | Docker | 0 | Capped at 30 MB per service | Fixed limit |
| Container images | Docker | 1.7 GB on disk (about 430 MB download) | Temporarily grows during updates | ✅ Measured |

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
