<!--
  MAINTAINERS: values not confirmed yet are marked ⬜ TBD or 🟡 Estimate.
  To update with real data:
    1. Measure on the board (steps below), on a clean install with Minima fully synced.
    2. Replace the value in the matching table cell and mark it ✅ Measured.
    3. Add a row to the measurement log below.
  Keep all numbers in the tables. Don't repeat them in prose, so there is only one place to edit.

  HOW TO MEASURE
  - Memory/CPU per service, idle (no workflows enabled) and under load (e.g. 5 workflows polling
    every 6 minutes, each with Stamp data; each workflow can stamp at most 10 times an hour).
    Take several readings a few minutes apart and record the highest:
      sudo docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}"
  - Whole-system memory:  free -h
  - Disk use, right after install and again after 7 days:
      sudo du -sh /opt/edge-studio/minima /opt/edge-studio/data
      sudo docker system df
  - Test both Raspberry Pi OS 64-bit (arm64) and 32-bit (armv7).

  MEASUREMENT LOG (date | board/RAM | storage | OS | Edge Studio version | measured by | notes)
  -
-->

What you need to run Edge Studio, and what optional hardware it can work with.

> Some values are still being measured and are marked ⬜ TBD (not measured yet) or 🟡 Estimate. They'll be filled in as testing completes.

## Raspberry Pi board

| Board | RAM | Status | Notes |
|---|---|---|---|
| Raspberry Pi 5 | ⬜ TBD | ⬜ TBD | |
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
| Raspberry Pi OS 64-bit | arm64 | ⬜ TBD |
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
| `minima` (blockchain node) | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| `backend` | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| `frontend` | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| `update-agent` | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| `mqtt` (optional broker) | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD |
| **Total** | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD | ⬜ TBD |

> [!NOTE]
> "Under load" means several workflows running on a schedule with Integritas stamping. The figures above are not measured hardware guarantees.

### Storage growth over time

Edge Studio keeps workflow runs, device reads and proof history until you delete them, so disk use grows over time.

| What | Location on the Pi | Size after install | Growth | Status |
|---|---|---|---|---|
| Minima node data | `/opt/edge-studio/minima` | ⬜ TBD | ⬜ TBD per week | ⬜ TBD |
| Minima backups (up to 20 kept) | `/opt/edge-studio/minima/backups` | 0 | ⬜ TBD per backup | ⬜ TBD |
| Edge Studio database | `/opt/edge-studio/data` | ⬜ TBD | ⬜ TBD per 1,000 workflow runs | ⬜ TBD |
| Camera captures (kept 7 days by default) | `/opt/edge-studio/data/captures` | 0 | Depends on resolution and how often you capture | 🟡 Estimate |
| Container logs | Docker | 0 | Capped at 30 MB per service | Fixed limit |
| Container images | Docker | ⬜ TBD | Temporarily grows during updates | ⬜ TBD |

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
