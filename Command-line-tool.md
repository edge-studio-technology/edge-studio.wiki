# Command-line tool

The installer adds a small `edge-studio` command on the Pi for quick checks over SSH. The browser interface is still the main way to use Edge Studio; the command-line tool is for troubleshooting.

```bash
edge-studio --help
```

## Check that Edge Studio is responding

```bash
edge-studio doctor
```

This prints a short health report if the backend is running and reachable through the web interface. If it prints nothing and exits with an error, see [Troubleshooting](Troubleshooting).

## View service logs

```bash
edge-studio logs              # last 100 lines from every service
edge-studio logs backend      # just one service
```

Services you can name: `backend`, `frontend`, `minima`, `update-agent`, and `mqtt` (if the broker is on).

The `logs` command uses Docker, so you may need `sudo`:

```bash
sudo edge-studio logs backend
```

## Other commands

`edge-studio --help` also lists `status`, `data-sources`, `automation` and `integritas` commands. These need a signed-in session, which the command-line tool doesn't support yet, so they currently return an error. Use the browser interface for these tasks.

## Calling another Pi

By default the tool talks to `https://localhost:8080`. To check a different Pi on your network:

```bash
EDGE_STUDIO_API_URL=https://<pi-ip>:8080/api edge-studio doctor
```
