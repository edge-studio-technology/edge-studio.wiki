# Backup and Restore

There are two things worth backing up:

| What | Contains | How |
|---|---|---|
| **Minima node** | Wallet keys, seed phrase, coins, transaction history | In the app, under **Minima → Node backup & restore** |
| **Edge Studio** | Settings, devices, workflows, run history, proof history, stored secrets | By copying files on the Pi (see below) |

> ⚠️ **A Minima backup file is as sensitive as your seed phrase.** Anyone with the file and its backup password can take your funds. Store it somewhere safe and don't share it.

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

After a restore, the node re-syncs with the Minima network. This can take a while; the Minima page shows progress.

## Edge Studio backups

Edge Studio's own data lives in two places on the Pi:

- `/opt/edge-studio/data`: the database, with devices, workflows, history and settings
- `/opt/edge-studio/.env`: runtime settings, including `APP_SECRET`, the key that encrypts stored secrets

> ⚠️ **Always keep `.env` together with the `data` folder.** Stored secrets (such as your Integritas connection and Minima backup password) can't be decrypted without the `APP_SECRET` from the same install.

To back up, stop the backend so the database isn't mid-write, copy both, then start it again:

```bash
cd /opt/edge-studio
C="sudo docker compose -f docker-compose.yml -f docker-compose.release.yml --project-directory /opt/edge-studio"
$C stop backend
sudo tar -czf ~/edge-studio-backup-$(date +%F).tar.gz data .env
$C start backend
```

The archive contains secrets, so store it as carefully as a Minima backup.

To restore on the same or a fresh install, stop the backend, put `data` and `.env` back in `/opt/edge-studio` (keeping ownership `1000:1000` on `data`), then start the backend again.
