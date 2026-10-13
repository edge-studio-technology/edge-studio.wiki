Edge Studio checks for updates by itself and can install them from the browser. Your settings, devices, workflows, proof history and Minima node data are kept.

## Update from the app (recommended)

1. When an update is available, the sidebar shows an **Update** notice. You can also check any time from **Settings → Software update**.
2. The **Software update** page shows your current version, the new version, and **What's new**.
3. Click **Update now**.
4. A progress page tracks the update. The page may briefly disconnect while the web interface restarts. This is expected; leave the page open.
5. When it finishes, the page reports success and you're back on the new version.

Every update is signature-checked before anything is installed. An update that fails its checks is not applied.

Edge Studio checks for new versions about every 30 minutes. If you've just heard about a release, click **Check again** on the Software update page.

## Update by re-running the installer

Re-running the installer also updates Edge Studio and keeps your data. Use this if the in-app update isn't available or keeps failing, or if the release notes tell you to.

Follow the same steps as a fresh install. The verified method is in [Getting Started → Install Edge Studio](Getting-Started#1-install-edge-studio).

The installer keeps:

- Your settings file, `/opt/edge-studio/.env`
- The Edge Studio database, `/opt/edge-studio/data`
- Minima node data and backups, `/opt/edge-studio/minima`

Services restart during the reinstall, so Edge Studio is unavailable for a few minutes.

## Going back to an older version

Updates only move forward: the app never installs a version older than the one you have. Going back means re-running the installer for an older release yourself, and that isn't supported.

Newer versions store your sign-in PIN or password in a newer format, which they switch to the next time you sign in. Older versions can't read that format. If you reinstall an older version after signing in on a newer one, you won't be able to sign in.

## Before a big update

For important setups, take a fresh **Minima node backup** first (see [Backup and Restore](Backup-and-Restore)).

## If an update fails

- Refresh the Software update page and check the reported status.
- On the Pi, open a terminal or connect over SSH, then run `sudo edge-studio logs update-agent`. This prints the update service’s latest 100 log lines using the `edge-studio` command added by the installer (see [Command-line tool](Command-line-tool)).
- Re-run the installer as described above.
- Still stuck? See [Troubleshooting](Troubleshooting).
