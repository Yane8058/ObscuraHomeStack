# Network Monitoring Stack

Network visibility module for ObscuraHomeStack: device discovery and traffic analysis on the home LAN.

| Service | Purpose | Web UI |
|---|---|---|
| NetAlertX | Device inventory, new/offline device detection (ARP scan) | `http://<server-ip>:20211` |
| ntopng (Community) | Traffic analysis | `http://<server-ip>:3005` |
| ntopng-redis | Settings and user storage for ntopng | localhost only (`6380`) |

All services use `network_mode: host`, so they are not attached to `homelab-net`.

## Requirements

- Docker with the Compose plugin
- Free ports: `20211`, `20212` (NetAlertX GraphQL), `3005`, `6380`

```bash
sudo ss -tlnp | grep -E ':(20211|20212|3005|6380)\b'   # no output = free
```

## Configuration

Copy `.env.example` to `.env` and adjust the values.

| Variable | Description
|---|---|
| `BASE_PATH` | Root directory for persistent data |
| `TZ` | Timezone | `Europe/Lisbon` |
| `LAN_IFACE` | LAN network interface (`ip route \| grep default`) |
| `LAN_SUBNET` | LAN subnet |
| `NETALERTX_PORT` | NetAlertX web port |
| `NTOPNG_PORT` | ntopng web port |

## Setup

NetAlertX runs as UID/GID `20211` and needs to own its data directory:

```bash
source .env
mkdir -p "$BASE_PATH/netalertx/data"
sudo chown -R 20211:20211 "$BASE_PATH/netalertx/data"
docker compose config --quiet && docker compose up -d
docker compose ps
```

### Firewall

Allow the web UIs from the LAN only:

```bash
for port in 20211 20212 3005; do
  sudo ufw allow from 192.168.1.0/24 to any port "$port" proto tcp
done
```

## First run

### NetAlertX

1. Open **Settings** and set `SCAN_SUBNETS` to the LAN only: `<lan ip range> --interface=<name>`.
2. Remove any auto-detected Docker bridge or VPN entries.
3. Check that `ARPSCAN_RUN` is `schedule` (e.g. `*/5 * * * *`).
4. Save, then enable password protection.

### ntopng

Log in with `admin` / `admin` and change the password immediately.

## Resource limits

Limits are set per service under `deploy.resources.limits` in `docker-compose.yml`. Tune them against real usage:

```bash
docker stats --no-stream
docker inspect <container> --format '{{.State.OOMKilled}}'
```

## Troubleshooting

| Symptom | Check |
|---|---|
| No devices in NetAlertX | `docker exec netalertx arp-scan --interface=<name> <lan ip range>`. If it works, check `SCAN_SUBNETS`. |
| ARP scan never finishes | A large subnet (e.g. a Docker `/16`) is listed in `SCAN_SUBNETS`. Remove it. |
| `Unauthorized access attempt` alerts | Hard refresh (`Ctrl+Shift+R`), use the reload button in the header, then save Settings. |
| `Additional property resources is not allowed` | `resources` must be nested under `deploy`. |

Logs:

```bash
docker compose logs -f --tail=100
```

## Limitations

- ARP scanning only covers the local subnet: other VLANs, guest Wi-Fi and Tailscale peers are not discovered.