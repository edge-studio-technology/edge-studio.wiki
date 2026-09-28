Use this page to understand the default installation’s network access. Custom installations may use different ports.

> [!WARNING]
> Edge Studio is intended for a trusted local network. Do not expose its web interface, backend, Minima RPC, MQTT broker, or host helpers directly to the public internet. A login screen is not a substitute for a supported public deployment.

## Ports and access

| Default port | Purpose | Default access |
|---|---|---|
| `8080` TCP | Edge Studio HTTPS web interface | Published on the Pi’s network interfaces |
| `9003` TCP | Minima peer-to-peer traffic | Published on the Pi’s network interfaces |
| `9005` TCP | Minima RPC | Bound to `127.0.0.1`, accessible from the Pi itself; also used internally by the backend |
| `1883` TCP | Optional MQTT broker | Published only when the built-in broker is enabled |

Publishing a Docker port makes it available through the host, subject to network controls. It does not set up router port forwarding. You do not need to configure router forwarding to open the web interface from another device on the same LAN.

Minima peer traffic is different from RPC: peers communicate with the blockchain node through `9003`; RPC provides node commands through `9005`. Keep RPC bound to localhost. Do not change `MINIMA_RPC_BIND` to `0.0.0.0` to troubleshoot browser access.

The backend and update service are reached through the frontend’s HTTPS proxy; they do not need their own public ports. Keep the Docker socket and host helper services private.

## Internet access

The Pi needs outbound internet access for Minima connectivity, Integritas Connect and stamping, and software downloads and updates. Opening an inbound router port does not fix blocked outbound traffic. This guide does not provide a complete destination allowlist for restricted networks.

## HTTPS and browser warnings

Open `https://<pi-ip>:8080`. The installer creates a self-signed certificate, which browsers do not trust automatically. Encryption protects traffic in transit, but accepting that certificate does not independently verify who is serving it.

Before continuing past the warning, check the Pi’s address and use a network you trust. Do not enter credentials, import a seed phrase, or transfer node backups through a connection whose identity you cannot verify. An unexpected certificate change on an existing installation should be investigated before signing in.

## MQTT devices

Enable the built-in broker only when needed, from **Devices → Hardware support**, and use the connection details shown by the app. Port `1883` uses MQTT without TLS; keep devices and broker on a trusted network and do not forward it through your router. You can also configure a separate broker.

## Troubleshooting access

Check the Pi’s address with `hostname -I`, confirm that both devices can reach each other on the LAN, and use HTTPS with the configured port. Guest Wi-Fi or client isolation may prevent devices from communicating even when they use the same access point. See [Troubleshooting](Troubleshooting) for service checks.

The repository’s [security policy](https://github.com/edge-studio-technology/edge-studio/blob/main/SECURITY.md) records the deployment boundaries and accepted risks.
