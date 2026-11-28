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

```yaml
services:
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      HOMEPAGE_ALLOWED_HOSTS: 192.168.50.65:3000
    volumes:
      - ./config:/app/config
```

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

## Next Configuration Tasks

- [ ] Open the Homepage web interface.
- [x] Configure service links for Proxmox and Uptime Kuma.
- [x] Add links for the ASUS router and Pi-hole.
- [x] Configure service icons/logos for the listed infrastructure services.
- [ ] Review Homepage configuration and widgets.
- [ ] Record a screenshot after dashboard configuration.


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
