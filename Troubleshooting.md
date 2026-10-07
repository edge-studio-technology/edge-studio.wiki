Common problems and how to fix them. Most commands below run on the Pi over SSH.

The commands assume the default installation at `/opt/edge-studio`. The installer adds an `edge-studio` command on the Pi for troubleshooting; you do not need to install it separately. `sudo docker compose` manages the app’s containers. Copy each complete command into the Pi’s terminal.

## Checking what's running

```bash
sudo docker compose -f /opt/edge-studio/docker-compose.yml -f /opt/edge-studio/docker-compose.release.yml --project-directory /opt/edge-studio ps                # list services and their state
edge-studio doctor   # does the backend answer?
sudo edge-studio logs backend
```

## I can't open Edge Studio in my browser

- Use **`https://`**, not `http://`: `https://<pi-ip>:8080`.
- Check the Pi's IP address with `hostname -I`.
- Make sure your computer is on the same network as the Pi.
- Use [Checking what’s running](#checking-whats-running) to inspect service status. For stopped services, use the [start command](#start-stop-or-restart-edge-studio).
- Right after a reboot or install, give it a minute or two to start.

## My browser warns that the connection isn't private

> [!WARNING]
> Your browser will warn about the self-signed certificate. This is expected for a local install, but only continue after checking that you are connecting to your own Pi on a trusted network. Use the browser’s advanced option to proceed; the wording varies by browser. Traffic is encrypted, but a self-signed certificate does not independently prove the server’s identity. See [Advanced networking](Advanced-Networking#https-and-browser-warnings).

## "Backend health error: HTTP 502"

The web interface is up but can't reach the backend. Check the backend logs:

```bash
sudo edge-studio logs backend
```

If you see `SqliteError: unable to open database file`, fix the data folder permissions:

```bash
sudo mkdir -p /opt/edge-studio/data
sudo chown -R 1000:1000 /opt/edge-studio/data
sudo chmod 700 /opt/edge-studio/data
sudo docker compose -f /opt/edge-studio/docker-compose.yml -f /opt/edge-studio/docker-compose.release.yml --project-directory /opt/edge-studio restart backend
```

## Minima isn't syncing or looks stuck

On the **Minima** page:

1. Wait a few minutes. A new node can take a while to catch up.
2. Click **Resync** to re-sync the node from the network.
3. If it's still stuck, click **Restart** to restart the node. Restarts can take several minutes because the node shuts down safely first; leave it running.

Check the node logs with `sudo edge-studio logs minima`.

## A hardware device shows "Action required"

Go to **Devices → Hardware support**. When something on the Pi is missing, it shows the exact setup commands to run. Run them over SSH, reboot if asked, then refresh Hardware support.

- **Camera:** check the Pi can see it with `rpicam-still --list-cameras`. If nothing is listed, check the ribbon cable and camera settings.
- **BME280/BME680 sensor:** turn on I2C (`sudo raspi-config` → *Interface Options* → *I2C*), then reboot. If reads fail on address `0x76`, try `0x77`.
- **GPIO:** use BCM pin numbers (GPIO17), not physical header pin numbers (pin 11).

## An Integritas proof stays "pending"

Proofs start as pending and update once they're confirmed on-chain. This can take several minutes. Edge Studio checks for you in the background.

If proofs stay pending for a long time or fail, check that the **Integritas** page shows your account as **Connected**, and that the Pi has internet access.

## A workflow didn't run or failed

- Open **Diagnostics** to see each run, its blocks, and any error details.
- Check the workflow is **enabled**.
- Workflows that send payments, control a device, capture from the camera, or stamp data can run at most **1,000 times in any rolling hour**. Past that limit the run is blocked, and the error shows when the next run is allowed. For example, a workflow that stamps data every 3 seconds hits the limit within the hour; every 4 seconds or slower stays under it.

## I forgot my PIN or password

There's no password reset. You can clear the local account and run first-run setup again:

```bash
curl -fsSL https://raw.githubusercontent.com/edge-studio-technology/edge-studio/main/scripts/dev/clear-db.sh | sudo TARGET=users bash
```

This clears the local account, sessions, and Integritas Connect link. Your devices, workflows and history are kept. You'll need to reconnect Integritas during setup.

## Start, stop or restart Edge Studio

Stop the services:

```bash
sudo docker compose -f /opt/edge-studio/docker-compose.yml -f /opt/edge-studio/docker-compose.release.yml --project-directory /opt/edge-studio stop
```

Start existing stopped services:

```bash
sudo docker compose -f /opt/edge-studio/docker-compose.yml -f /opt/edge-studio/docker-compose.release.yml --project-directory /opt/edge-studio start
```

Restart running services:

```bash
sudo docker compose -f /opt/edge-studio/docker-compose.yml -f /opt/edge-studio/docker-compose.release.yml --project-directory /opt/edge-studio restart
```

Edge Studio starts by itself when the Pi boots, unless you stopped it with `stop`. In that case use the start command above. These commands operate on existing containers. If containers are missing, re-run the installer so it includes the installation’s hardware configuration.

## Reset data

To wipe data and start fresh, use the reset script. You'll be asked to confirm before anything is deleted.

```bash
# Everything: accounts, devices, workflows, history
curl -fsSL https://raw.githubusercontent.com/edge-studio-technology/edge-studio/main/scripts/dev/clear-db.sh | sudo bash

# Only history (workflow runs, device reads, proofs)
curl -fsSL https://raw.githubusercontent.com/edge-studio-technology/edge-studio/main/scripts/dev/clear-db.sh | sudo TARGET=history bash

# Only devices and workflows
curl -fsSL https://raw.githubusercontent.com/edge-studio-technology/edge-studio/main/scripts/dev/clear-db.sh | sudo TARGET=automation bash
```

This doesn't touch the Minima node or its wallet.

## Still stuck?

- Send feedback from the **Feedback** button in the app sidebar.
- [Open a GitHub issue](https://github.com/edge-studio-technology/edge-studio/issues). Include what you tried and the relevant log lines, and **remove any secrets** first.
