Edge Studio turns a Raspberry Pi into a local workbench for connecting devices, automating data, and creating verifiable proof records — all from a browser on your own network.

This guide gets you from a fresh Raspberry Pi to your first proof record.

## Prerequisites

- A Raspberry Pi running Raspberry Pi OS (64-bit or 32-bit) with network and internet access
- SSH or terminal access to that machine
- A modern browser on a device that can reach the Pi's local IP address

See [Hardware & Requirements](Hardware-and-Requirements) for supported boards, storage, ports, and optional hardware.

Docker and Docker Compose are installed automatically by the installer if they're missing.

## 1. Install Edge Studio

Run the one-line installer on the Pi:

```bash
curl -fsSL https://raw.githubusercontent.com/edge-studio-technology/edge-studio/main/install.sh | sudo bash
```

The installer will:

- Check that it's running as root/`sudo` on a Linux host
- Install Docker if it isn't already present
- Download the Edge Studio runtime bundle to `/opt/edge-studio`
- Verify the bundle's signature before unpacking it
- Generate a self-signed TLS certificate
- Download the signature-verified app images and start them

### Recommended: check the installer first

The one-liner above runs the script straight away. To check it before running it, use the latest
release tag from the [tags page](https://github.com/edge-studio-technology/edge-studio/tags). Replace `<tag>` in the command below with that tag.

> [!IMPORTANT]
> Skip tags containing `-dev` for a normal installation; these are development builds.

```bash
# 1. Download the installer at the latest release tag, e.g. v0.41.0
curl -fsSL "https://raw.githubusercontent.com/edge-studio-technology/edge-studio/<tag>/install.sh" -o install.sh

# 2. Check it against the published checksum
curl -fsSL https://raw.githubusercontent.com/edge-studio-technology/edge-studio-manifests/main/edge-studio/release/install.sh.sha256 -o install.sh.sha256
sha256sum -c install.sh.sha256

# 3. Read it, then run it
less install.sh
sudo bash install.sh
```

Step 2 should print `install.sh: OK`. If it prints `FAILED`, make sure you used the latest release tag.
If it still fails, don't run the script. The checksum URL tracks the current release, so an older tag may not match.

The check confirms that the downloaded script matches the published checksum. It does not independently prove that the script is trustworthy: an attacker who can replace both the script and checksum can make them match. The installer is the starting point of trust for later signature checks. See the [security policy](https://github.com/edge-studio-technology/edge-studio/blob/main/SECURITY.md) for the installation trust model.

### Optional hardware

GPIO, camera, I2C sensors, and the built-in MQTT broker are off by default. Turn on only what you need
after install, from **Devices → Hardware support** in the app. If something is missing on the Pi, it
shows the setup commands to run.

<details>
<summary>Advanced: enable hardware at install time</summary>

For headless or scripted installs, set flags before `bash`, e.g. `sudo env ENABLE_GPIO=true bash install.sh`:

| Flag | Enables |
|---|---|
| `ENABLE_GPIO=true` | GPIO inputs and outputs (buttons, PIR motion sensors, LEDs) |
| `ENABLE_CAMERA=true` | Raspberry Pi Camera capture |
| `ENABLE_SENSORS=true` | I2C environmental sensors (BME280 / BME680) |
| `ENABLE_MQTT_BROKER=true` | A built-in local MQTT broker |

</details>

## 2. Open Edge Studio

In a browser, go to:

```txt
https://<pi-ip>:8080
```

(or `https://localhost:8080` if you're on the Pi itself).

> [!WARNING]
> Your browser will warn about the self-signed certificate. This is expected for a local install, but only continue after checking that you are connecting to your own Pi on a trusted network. Use the browser’s advanced option to proceed; the wording varies by browser. Traffic is encrypted, but a self-signed certificate does not independently prove the server’s identity. See [Advanced networking](Advanced-Networking#https-and-browser-warnings).

## 3. Complete first-run setup

On first launch, Edge Studio walks you through a short setup wizard:

1. **Create a local admin credential** — a 6-digit PIN, or a password with at least 8 characters (uppercase, lowercase, a number, and a symbol).
2. **Create or connect an Integritas Connect account** — this is what lets Edge Studio create proof records.
3. **Review and finish** — confirm the connected account and enter the dashboard.

There's a single local admin account (no username), so future sign-ins just need your PIN or password.

## 4. Take a quick tour

Once you're in, the sidebar covers everything you need:

- **Dashboard** — node and device status, wallet balance, and recent proof and read activity.
- **Minima** — monitor your local Minima node and peers, and manage [node backups](Backup-and-Restore).
- **Wallet** — view your balance, send and receive Minima, and see transaction history and your address book.
- **Integritas** — stamp files or workflow data to create a proof record, and check on-chain status.
- **Devices** — connect HTTP services, webhooks, MQTT, GPIO, environmental sensors, and Pi Camera as inputs, capture devices, or outputs.
- **Workflows** — build workflows from triggers, data steps, logic, and actions, with a live preview of the data flowing through.
- **Diagnostics** — review device reads, workflow runs, and proof history in one place.
- **Settings** — change your PIN or password, adjust app behaviour, and [install updates](Updating-Edge-Studio).

## 5. Create your first proof

Create a proof from a small test file before connecting hardware or building a workflow:

1. On the computer where you use the browser, save a text file named `first-proof.txt` containing `My first Edge Studio proof`.
2. Open **Integritas** and check that your Integritas Connect account is connected. The Pi needs internet access and your account must have stamping usage available.
3. Select **Stamp a file**, then choose your file under **Upload a local data file**.
4. Click **Stamp file** once and wait for the result. If stamping fails, read the displayed error before trying again.
5. Open **Diagnostics** and find the new proof in the Integritas history. Inspect its UID, hash, and proof status. A pending status means on-chain confirmation has not finished yet; see [Troubleshooting](Troubleshooting#an-integritas-proof-stays-pending) if it stays pending.

Keep the original file unchanged alongside any proof you download. After this works, explore [Starter Projects](Starter-Projects) to collect and stamp device data with workflows.

## Next steps

- Have real sensors, cameras, or an ESP32 board? See [Hardware & Requirements](Hardware-and-Requirements) and [Things you can test](Things-you-can-test).
- Keep your node safe: set up [Backup and Restore](Backup-and-Restore).
- Something not working? See [Troubleshooting](Troubleshooting).
- Want to develop locally instead of installing on a Pi? See the [README](https://github.com/edge-studio-technology/edge-studio#local-development) for native dev and full Docker dev setups.
- Curious about what's off by default and why? See [SECURITY.md](https://github.com/edge-studio-technology/edge-studio/blob/main/SECURITY.md).
