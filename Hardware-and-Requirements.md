<!--
  MAINTAINERS: every number on this page that isn't confirmed yet is marked with a status badge.
  To update with real data:
    1. Run the commands in "How these numbers are measured" on the board you're testing.
    2. Replace the value in the matching table cell.
    3. Change the cell's status from ⬜ TBD / 🟡 Estimate to ✅ Measured, and add the board + date
       to the "Measurement log" table at the bottom.
  Keep all numbers in the tables. Don't repeat them in prose, so there is only one place to edit.
-->

# Hardware & Requirements

What you need to run Edge Studio, and what optional hardware it can work with.

> **Status of this page:** some values are still being measured. Each value is marked:
>
> | Badge | Meaning |
> |---|---|
> | ✅ Measured | Confirmed on real hardware (see [Measurement log](#measurement-log)) |
> | 🟡 Estimate | Best guess, not yet confirmed |
> | ⬜ TBD | Not measured yet |

## Raspberry Pi board

| Board | RAM | Status | Notes |
|---|---|---|---|
| Raspberry Pi 5 | ⬜ TBD | ⬜ TBD | |
| Raspberry Pi 4 Model B | ⬜ TBD | ⬜ TBD | |
| Raspberry Pi 3 Model B/B+ | ⬜ TBD | ⬜ TBD | |
| Raspberry Pi Zero 2 W | ⬜ TBD | ⬜ TBD | |

Other ARM or x86 Linux machines may work but are not the target platform.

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

"Under load" means workflows running on a schedule plus Integritas stamping (see [How these numbers are measured](#how-these-numbers-are-measured)).

### Storage growth over time

Edge Studio keeps workflow runs, device reads and proof history until you delete them, so disk use grows over time.

| What | Location on the Pi | Size after install | Growth | Status |
|---|---|---|---|---|
| Minima node data | `/opt/edge-studio/minima` | ⬜ TBD | ⬜ TBD per week | ⬜ TBD |
| Minima backups (up to 20 kept) | `/opt/edge-studio/minima/backups` | 0 | ⬜ TBD per backup | ⬜ TBD |
| Edge Studio database | `/opt/edge-studio/data` | ⬜ TBD | ⬜ TBD per 1,000 workflow runs | ⬜ TBD |
| Camera captures (kept 7 days by default) | `/opt/edge-studio/data/captures` | 0 | Depends on resolution and how often you capture | 🟡 Estimate |
| Container logs | Docker | 0 | Capped at 30 MB per service (10 MB × 3 files) | ✅ Measured (fixed setting) |
| Container images | Docker | ⬜ TBD | Temporarily grows during updates | ⬜ TBD |

## Network

- A wired or Wi-Fi connection to your local network.
- **Internet access** for the Minima node, Integritas stamping, and software updates.
- A browser on a device that can reach the Pi.

| Port | Used for | Open by default |
|---|---|---|
| `8080` (HTTPS) | Edge Studio web interface | Yes |
| `9003` | Minima peer-to-peer network | Yes |
| `1883` | Built-in MQTT broker | No, only if you turn it on |

Edge Studio is built for a trusted local network. Don't forward these ports to the internet; see [SECURITY.md](https://github.com/edge-studio-technology/edge-studio/blob/main/SECURITY.md).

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

> ⚠️ Pi GPIO pins are 3.3 V. Never connect a GPIO pin directly to 5 V, motors, relays, or mains voltage.

Wiring and step-by-step setup for each device are shown in the app when you add it. More guides will be collected under [Starter Projects](Starter-Projects).

## How these numbers are measured

Measure on a clean install with the Minima node fully synced.

**Memory and CPU**, idle (no workflows enabled) and under load (for example, 5 workflows polling every 6 minutes, each with **Stamp data**; each workflow can stamp at most 10 times an hour):

```bash
sudo docker stats --no-stream --format "table {{.Name}}\t{{.MemUsage}}\t{{.CPUPerc}}"
```

Take several readings a few minutes apart and record the highest.

**Whole-system memory**:

```bash
free -h
```

**Disk use**, right after install, then again after 7 days:

```bash
sudo du -sh /opt/edge-studio/minima /opt/edge-studio/data
sudo docker system df
```

## Measurement log

| Date | Board / RAM | Storage | OS | Edge Studio version | Measured by | Notes |
|---|---|---|---|---|---|---|
| | | | | | | |
