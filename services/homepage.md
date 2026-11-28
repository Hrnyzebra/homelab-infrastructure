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
