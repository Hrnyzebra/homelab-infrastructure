# Homepage Dashboard

## Purpose

Homepage is a self-hosted dashboard deployed in the homelab to provide a central landing page for links to infrastructure services.

## Deployment Environment

| Setting | Value |
|---|---|
| Host | Ubuntu Server VM on Proxmox |
| Proxmox VM ID | 100 |
| Container name | homepage |
| Image | ghcr.io/gethomepage/homepage:latest |
| Deployment method | Docker Compose |
| Web port | 3000/TCP |
| Compose project directory | /opt/homepage |
| Persistent configuration directory | /opt/homepage/config |

## Docker Compose Configuration

The Homepage service uses Docker Compose. Sensitive values are stored in the local `.env` file and must not be committed.

The service environment includes the allowed dashboard host and a variable reference for the Proxmox API token secret. The corresponding secret value is kept only in `/opt/homepage/.env`.

## Deployment Validation

- [x] Created `/opt/homepage/config`.
- [x] Validated the Compose configuration with `sudo docker compose config`.
- [x] Pulled the Homepage image.
- [x] Created the Homepage Docker network.
- [x] Started the Homepage container.
- [x] Confirmed `sudo docker compose ps` reports the container as **Up (healthy)**.
- [x] Confirmed TCP port 3000 is published.

## Access

Open Homepage from a device on the trusted home network:

`http://<ubuntu-private-ip>:3000`

Do not configure internet-facing router port forwarding for this dashboard.

## Dashboard Configuration

- [x] Opened the Homepage web interface.
- [x] Configured service links for Proxmox and Uptime Kuma.
- [x] Added links for the ASUS router and Pi-hole.
- [x] Configured service icons/logos for the listed infrastructure services.
- [x] Added and verified live widgets for Proxmox, Uptime Kuma, and Pi-hole.

## Proxmox Live Widget Integration

- [x] Created a dedicated Proxmox read-only group for Homepage.
- [x] Assigned the `PVEAuditor` role at the datacenter root path with propagation.
- [x] Created the dedicated `homepage@pve` service account.
- [x] Created the `homepage@pve!homepage` API token with privilege separation enabled.
- [x] Assigned the token the `PVEAuditor` role at `/` with propagation.
- [x] Stored the API token secret locally in `/opt/homepage/.env` with file mode `600`.
- [x] Passed the secret into the Homepage container through Docker Compose environment configuration.
- [x] Configured the Proxmox widget in `config/services.yaml`.
- [x] Verified that the Homepage dashboard displays live Proxmox metrics.

At the time of the verification screenshot, the Proxmox widget displayed:

| Metric | Observed value |
|---|---:|
| VMs | 1 / 1 |
| LXC containers | 0 / 0 |
| CPU | 5% |
| Memory | 50% |

These values are a point-in-time screenshot, not a fixed baseline. The API token secret is intentionally not included in this repository. The local `.env` file must remain private and must not be committed.

## Uptime Kuma Widget Integration

- [x] Created an Uptime Kuma status page with slug `homelab`.
- [x] Added the Homepage Uptime Kuma widget using the base URL and status-page slug.
- [x] Corrected a malformed URL in `services.yaml` (the port separator must be a colon).
- [x] Restarted Homepage and verified the widget is displaying successfully.

The status page is intended for access only on the trusted home network. Do not expose it publicly or publish private status-page details in this repository.

## Pi-hole v6 Widget Integration

The Pi-hole v6 service uses the following Homepage widget configuration in `config/services.yaml`:

```yaml
widget:
  type: pihole
  url: http://<pi-hole-ip>
  version: 6
```

- [x] Confirmed the Raspberry Pi is running Pi-hole v6.
- [x] Added the Pi-hole v6 widget using the Pi-hole base URL and `version: 6`.
- [x] Tested the Pi-hole statistics endpoint from inside the Homepage container; it returned HTTP 200 without authentication.
- [x] Removed the unnecessary `key` setting from the widget.
- [x] Restarted Homepage and verified that live Pi-hole query, blocked-query, and gravity statistics appear on the dashboard.

The application password is not required for this widget in the current local setup because the statistics endpoint responds successfully without authentication. Do not store or publish the application password in this repository. The configured Pi-hole service link points to the Pi-hole admin interface; the widget URL points to the Pi-hole base address.

## Pi-hole Blocklist Improvement

On 2026-11-28, the existing HaGeZi entries were found to have been added as allowlists instead of blocklists. Those entries were removed, and one consolidated HaGeZi Multi PRO list was added correctly as a blocklist:

`https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt`

After updating Gravity, Pi-hole reported **320,974 domains** in its Gravity database, up from the previously observed **76,105**. This is a point-in-time count; the actual count can change as the list is updated. The goal is improved ad, tracker, and malicious-domain coverage without unnecessary list duplication or breaking legitimate services.

## Operational Commands

Run from `/opt/homepage` on Ubuntu:

```bash
sudo docker compose ps
sudo docker compose logs -f
sudo docker compose pull
sudo docker compose up -d
sudo docker compose down
```

The `config` directory is bind-mounted to persist dashboard configuration across container replacement. Never commit secrets, API tokens, or private credentials to this public repository.
