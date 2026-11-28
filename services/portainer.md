# Portainer Community Edition

## Purpose

Portainer provides a web-based interface for managing the Docker environment running on the Ubuntu Server VM. It complements command-line Docker administration and is useful for inspecting containers, logs, statistics, images, volumes, networks, and application stacks.

## Deployment Environment

| Setting | Value |
|---|---|
| Host | Ubuntu Server VM on Proxmox |
| Container name | portainer |
| Image | `portainer/portainer-ce:lts` |
| Deployment method | Docker Compose |
| Web interface | HTTPS on TCP port 9443 |
| Compose project directory | `/opt/portainer` |
| Persistent Docker volume | `portainer_data` |
| Docker API access | Local Docker socket |

## Docker Compose Configuration

The deployment uses:

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: unless-stopped
    ports:
      - "192.168.50.65:9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```

The web interface is bound to the Ubuntu VM's private LAN address rather than all host interfaces. The Docker socket mount gives Portainer administrative control over the local Docker engine, so access to the Portainer administrator account and web interface must be protected. Do not expose this interface directly to the public internet.

## Initial Setup and Validation

- [x] Created `/opt/portainer/compose.yaml`.
- [x] Pulled the Portainer CE LTS image.
- [x] Created the Portainer Docker network and persistent named volume.
- [x] Started the Portainer container.
- [x] Completed initial administrator setup.
- [x] Skipped Edge Compute because this lab currently manages a local Docker environment.
- [x] Selected the automatically detected local Docker environment.
- [x] Confirmed the local environment was shown as **Up**.
- [x] Confirmed Portainer listed the existing Homepage, Uptime Kuma, and Portainer containers, along with the completed `hello-world` test container.

## Management Exercises

- [x] Opened Homepage container logs and reviewed normal startup messages.
- [x] Opened Homepage container statistics and inspected memory, CPU, network, I/O, and process information.
- [x] Opened Uptime Kuma container statistics for comparison.
- [x] Restarted the Homepage container through the Portainer interface.
- [x] Verified through Uptime Kuma that the restart caused a brief availability failure and subsequent recovery.

The Uptime Kuma event history recorded a Homepage check failure with `ECONNREFUSED`, followed by a successful `200 - OK` response after the container recovered. At the time of verification, all five monitors were Up and none were Down.

## Access

From a device on the trusted home network, open:

`https://<ubuntu-private-ip>:9443`

Portainer initially uses a self-signed TLS certificate, so the browser may display a certificate warning on first access. Do not configure internet-facing router port forwarding for Portainer.

## Operational Commands

Run from `/opt/portainer` on Ubuntu:

```bash
sudo docker compose ps
sudo docker compose logs -f
sudo docker compose pull
sudo docker compose up -d
sudo docker compose down
```

The `portainer_data` named volume stores Portainer's persistent application data. Back it up before making significant upgrades or changes. Never commit administrator credentials, API keys, or other secrets to this public repository.

## Future Exercises

- [ ] Inspect container details, environment settings, mounts, and published ports.
- [ ] Practice starting, stopping, and restarting a non-critical test container.
- [ ] Inspect Docker images, volumes, and networks.
- [ ] Deploy a small test stack through Portainer and compare it with Docker Compose commands.
- [ ] Review Portainer backup and upgrade procedures.
