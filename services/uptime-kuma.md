# Uptime Kuma

## Purpose

Uptime Kuma is the first self-hosted application deployed in the homelab. It provides a web dashboard for monitoring the availability of network devices and services.

## Deployment Environment

| Setting | Value |
|---|---|
| Host | Ubuntu Server VM on Proxmox |
| Proxmox VM ID | 100 |
| Container name | uptime-kuma |
| Image | louislam/uptime-kuma:2 |
| Deployment method | Docker Compose |
| Web port | 3001/TCP |
| Persistent data path on VM | /opt/uptime-kuma/data |
| Compose project directory | /opt/uptime-kuma |

## Deployment Configuration

The Compose file used:

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - ./data:/app/data
```

## Validation

- [x] Docker Engine installed in Ubuntu Server.
- [x] Docker Compose plugin installed.
- [x] `docker compose config` validated the Compose configuration.
- [x] Uptime Kuma image pulled successfully.
- [x] Container created and started.
- [x] `sudo docker compose ps` reported the container as **Up** and **healthy**.
- [x] TCP port 3001 published on the host.

## Access

Open the Ubuntu VM's reserved private IP address on port 3001 from a device on the home network:

`http://<ubuntu-private-ip>:3001`

Do not configure internet-facing router port forwarding for this dashboard. Keep it accessible only from the trusted home network unless a secure remote-access design is deliberately configured later.

## Initial Web Setup

- [x] Opened the Uptime Kuma web dashboard from the main workstation.
- [x] Completed the initial administrator account setup.
- [x] Selected SQLite as the database.

## Initial Monitoring Plan

After creating the Uptime Kuma administrator account, add monitors gradually:

1. Ubuntu VM (for example, ping or HTTP checks).
2. Proxmox host.
3. Raspberry Pi / Pi-hole.
4. ASUS router.
5. Additional services as they are deployed.

Use the actual private addresses from the lab's private inventory when creating monitors. Do not publish internal addresses, credentials, cookies, or API tokens in this repository.

## First Monitor: Proxmox Host

- [x] Added a Ping monitor named **Proxmox Host**.
- [x] Targeted the Proxmox host's private management IP.
- [x] Configured a 60-second heartbeat interval.
- [x] Verified the monitor reports **Up**.
- [x] Observed 100% availability at the time of the screenshot.
- [x] Observed current ping below 1 ms.

This confirms that Uptime Kuma can reach the Proxmox host over the home LAN. The percentage reflects the monitor's recorded history at the time of capture, not a long-term availability guarantee.

## Initial Network Monitoring Rollout

The first four LAN monitors were added and showed **Up** in the dashboard screenshot.

| Monitor | Target | Check type | Observed status |
|---|---|---|---|
| Proxmox Host | Private Proxmox management address | Ping | Up |
| Ubuntu Server | Ubuntu VM private address | Ping | Up |
| ASUS Router | Router gateway address | Ping | Up |
| Raspberry Pi / Pi-hole | Raspberry Pi private address | Ping | Up |

- [x] Confirmed all four monitors appear on the dashboard.
- [x] Confirmed all four were reporting 100% at the time of the screenshot.
- [x] Confirmed the Raspberry Pi / Pi-hole monitor reported a current ping of 117 ms in that snapshot.

The displayed 100% values reflect the monitors' short history at setup time; they are not long-term uptime measurements. Ping latency varies with network and device load. Exact private IP addresses are intentionally kept out of this public documentation.

## Controlled Outage and Recovery Exercise

- [x] Added an HTTP(s) monitor named **Homepage Test** targeting the Homepage service.
- [x] Configured a 20-second heartbeat interval and one retry.
- [x] Confirmed the test monitor reported **Up** before the exercise.
- [x] Stopped only the Homepage Docker container with `sudo docker stop homepage`.
- [x] Observed Uptime Kuma detect the Homepage outage and change the monitor to **Down**.
- [x] Restored the service with `sudo docker start homepage`.
- [x] Confirmed the Homepage Test monitor returned to **Up**.

This controlled test demonstrated service availability monitoring, failure detection, and recovery verification. Only the Homepage container was stopped; Uptime Kuma and the other monitored infrastructure services remained running.

## Follow-up Monitoring Exercises

- [ ] Observe ping latency trends over a longer period.
- [ ] Confirm each monitor continues to report Up after host and VM restarts.
- [ ] Configure a notification channel and test alert delivery.

## Operational Commands

Run from `/opt/uptime-kuma` on Ubuntu:

```bash
sudo docker compose ps
sudo docker compose logs -f
sudo docker compose pull
sudo docker compose up -d
sudo docker compose down
```

The `data` directory is bind-mounted so the application's database and settings persist across container replacement. Back up this directory before making significant upgrades or changes.
