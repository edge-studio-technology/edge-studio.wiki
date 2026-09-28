There are two things worth backing up:

| What | Contains | How |
|---|---|---|
| **Minima node** | Wallet keys, seed phrase, coins, transaction history | In the app, under **Minima → Node backup & restore** |
| **Edge Studio** | Settings, devices, workflows, run history, proof history, stored secrets | By copying files on the Pi (see below) |

> [!WARNING]
> **A Minima backup file is as sensitive as your seed phrase.** Anyone with the file and its backup password can take your funds. Store it somewhere safe and don't share it.

## Minima node backups

### 1. Set a backup password

A backup password is required before any backup can be made.

1. Go to **Minima → Node backup & restore**.
2. Click the **key icon** (Set backup password).
3. Enter a backup password, plus your current PIN or password, and save.

One password protects every manual and automatic backup. It's stored encrypted and never shown again, so **keep a copy somewhere safe**. Without it you can't restore your backups.

To change it, use the key icon again. Removing the password also turns off automatic backups.

### 2. Make a backup

- **Manual:** click **Backup now**.
- **Automatic:** tick **Auto backups (nightly)**. A backup runs every night at 00:30 UTC.

Edge Studio keeps the latest **20 backups**, manual and automatic combined, and deletes the oldest when a new one is made. On the Pi they're stored in `/opt/edge-studio/minima/backups`.

### 3. Keep a copy off the Pi

Backups on the Pi won't help if its SD card fails. Download important backups:

1. Click **Download** on a backup in the list.
2. Re-enter your PIN or password to confirm.

Only download over a network you trust.

### Restore a backup

Restoring **replaces the current node state** (wallet and coins) with the backup's.

- **From the list:** click **Restore** on a backup, then re-enter your PIN or password.
- **From a file:** click the **upload icon** (Restore from backup), drop in a `.bak` file, and re-enter your PIN or password. If the file was made with a different backup password, enter it in **Password override**.

After a restore, the node re-syncs with the Minima network. This can take a while.

## Edge Studio backups

Edge Studio does not yet have an integrated backup and restore feature for its own settings and data. The manual file-copy procedure below is a temporary workaround until that feature is implemented. It is separate from the Minima backup feature above.

### Back up application data over SSH

Edge Studio's own data lives in two places on the Pi:

- `/opt/edge-studio/data`: the database, with devices, workflows, history and settings
- `/opt/edge-studio/.env`: runtime settings, including `APP_SECRET`, the key that encrypts stored secrets

> [!WARNING]
> **Always keep `.env` together with the `data` folder.** Stored secrets (such as your Integritas connection and Minima backup password) can't be decrypted without the `APP_SECRET` from the same install.

To back up, stop the backend so the database isn't mid-write, copy both, then start it again:

```bash
cd /opt/edge-studio
sudo docker compose -f docker-compose.yml -f docker-compose.release.yml stop backend
sudo install -d -m 700 /var/backups/edge-studio
sudo tar -czf /var/backups/edge-studio/app-$(date +%Y%m%d-%H%M%S).tar.gz data .env
sudo docker compose -f docker-compose.yml -f docker-compose.release.yml start backend
```

Check that `tar` finishes without errors, and restart the backend even if the copy fails. The archive contains secrets and is not encrypted; the backup directory above is accessible only to root. Copy the archive to secure storage off the Pi.

This copies the default `data` directory (including captures and certificates stored there) and `.env`. It does not copy the Minima node, Docker images, host hardware setup, or update-agent state. Custom data paths need their own backup procedure.

### Restore the saved application data on the same installation

This procedure is for the same installation and app version, with the default paths and unchanged runtime configuration (`.env`). It is not a full-device recovery or a supported migration between app versions. Restore Minima separately using its node backup if needed.

1. Confirm that the app version and `.env` configuration have not changed since the backup. If either has changed, this procedure does not cover that recovery; keep the archive and seek help before replacing files. Copy your archive back to the Pi and list it with `sudo tar -tzf /path/to/app-backup.tar.gz`. It should contain `data/` and `.env`; use only an archive you created and trust.
2. Stop the services using the stop command in [Troubleshooting](Troubleshooting#start-stop-or-restart-edge-studio). Keep the app stopped until restoration is complete.
3. Keep a recovery copy of the current `/opt/edge-studio/data` directory and `/opt/edge-studio/.env` outside the installation directory. Move the current `data` directory aside rather than extracting over it: old SQLite journal files must not remain alongside the restored database.
4. Extract the archive with `sudo tar -xzpf /path/to/app-backup.tar.gz -C /opt/edge-studio`. Replace the example archive path with your saved file. This replaces `.env` and restores `data` with the saved permissions.
5. Use the start command in Troubleshooting to start the existing containers.
6. Sign in with the credential from the backup and check your devices, workflows, history, and Integritas connection before deleting the recovery copy. Enabled workflows can resume when the backend starts.

A restore on a real Pi still needs verification before relying on this workaround as your only recovery method.
