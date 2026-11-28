# Ubuntu Server VM

## Purpose

This is the first Linux virtual machine running on the Proxmox homelab host. It is the initial environment for practicing Linux administration, SSH, package management, users and permissions, services, and networking.

## Verified VM Details

| Setting | Value |
|---|---|
| Proxmox node | pve |
| Proxmox VM ID | 100 |
| Proxmox VM name | ubuntu-server |
| Operating system | Ubuntu Server 26.04.1 LTS |
| VM network interface | ens18 (VirtIO) |
| IPv4 address at first login | 192.168.50.65 (DHCP; may change) |
| Linux login username | tetchy |
| OpenSSH server | Selected for installation |

The IP address above was observed at the first successful login. It is currently a DHCP assignment, not a documented permanent reservation.

## Initial Installation

- [x] Created VM 100 in Proxmox.
- [x] Attached the Ubuntu Server ISO.
- [x] Allocated 2 virtual CPU cores.
- [x] Allocated 2GB memory.
- [x] Created a 32GB virtual disk.
- [x] Connected the VM to bridge vmbr0 using the VirtIO network model.
- [x] Installed Ubuntu Server 26.04.1 LTS.
- [x] Installed OpenSSH server during setup.
- [x] Completed installation and rebooted from the virtual disk.
- [x] Logged in successfully at the VM console.
- [x] Confirmed the VM received an IPv4 address.

## First Login Observations

At the first successful login, the Ubuntu welcome screen reported:

- Kernel: Linux 7.0.0-44-generic x86_64
- Root filesystem usage: 36.2% of 14.66GB
- Memory usage: 15%
- Swap usage: 0%
- IPv4 address on ens18: 192.168.50.65
- 51 updates available immediately after installation

## Initial Updates

- [x] Refreshed package metadata with `sudo apt update`.
- [x] Installed available updates with `sudo apt upgrade -y`.
- [x] Update process completed and returned to the shell.
- [x] Update output reported the running kernel was already up to date.
- [x] No containers required restarting.
- [ ] Reboot to refresh the current login session and load any updated services.

The update process reported that the current user session was running some outdated binaries. A reboot is a straightforward way to refresh the VM before starting remote administration.

## Next Tasks

- [x] Verified SSH service is active.
- [x] Enabled SSH to start automatically at boot.
- [x] Connected successfully from the Windows workstation using SSH to the Ubuntu VM.
- [x] Created a DHCP reservation for the Ubuntu VM in the ASUS router using the VM's ens18 MAC address; retained its current address.
- [ ] Practice Linux users, permissions, services, logs, and networking commands.



## Initial Resource Baseline

Captured after updates and the first reboot using `free -h` and `df -h`.

### Memory (`free -h`)

| Metric | Observed value |
|---|---:|
| Total RAM visible to Ubuntu | 1.6 GiB |
| Used RAM | 359 MiB |
| Free RAM | 1.1 GiB |
| Available RAM | 1.3 GiB |
| Buff/cache | 327 MiB |
| Swap configured | 2.0 GiB |
| Swap used | 0 B |

### Filesystems (`df -h`)

| Filesystem | Size | Used | Available | Use |
|---|---:|---:|---:|---:|
| Root logical volume (`/`) | 15G | 5.3G | 8.7G | 38% |
| Boot partition (`/boot`) | 2.0G | 186M | 1.7G | 11% |

The VM was assigned a 32GB virtual disk. The installer created a roughly 15GB root logical volume and left approximately 15GB free in the LVM volume group. The root filesystem can be expanded later if required; no storage change is needed for this initial lab.

**Observation:** At this baseline, Ubuntu has available memory and no swap usage. Continue monitoring resource use as additional services are installed.

## First SSH Shell Exercises

The first three commands were run successfully from the Windows workstation over SSH.

| Command | Observed result | What it shows |
|---|---|---|
| `whoami` | `tetchy` | Current Linux user |
| `hostname` | `ubuntu-server` | VM's system hostname |
| `pwd` | `/home/tetchy` | Current working directory |

These verify the logged-in account, the machine name, and the current directory in the remote shell.


## Process and Resource Monitoring Exercises

The first process-monitoring commands were run successfully over SSH.

### Process list — `ps aux`

- Displayed a snapshot of running processes.
- Observed core system processes including `systemd`, `sshd`, `cron`, and `systemd-networkd`.
- Observed kernel worker threads (shown in square brackets, such as `[kworker/...]`).

### Live process monitor — `top`

At the time of the screenshot:

| Metric | Observed value |
|---|---:|
| Tasks | 115 total |
| Running tasks | 1 |
| Sleeping tasks | 114 |
| Load average | 0.09, 0.13, 0.09 |
| CPU idle | 100.0% |
| Memory total | 1,642 MiB |
| Memory used | 374.8 MiB |
| Memory available | 1,276.6 MiB |
| Swap total | 2,048 MiB |
| Swap used | 0 MiB |

Press `q` to exit `top`.

**Learning note:** `ps aux` is a point-in-time process listing; `top` continuously refreshes process and resource information. These are useful first-line tools when investigating high CPU or memory usage.


### Sorting processes by resource usage

Commands executed successfully over SSH:

```bash
ps aux --sort=-%mem | head -10
ps aux --sort=-%cpu | head -10
```

- The memory-sorted output showed `fwupd`, `snapd`, `unattended-upgrades`, and `networkd-dispatcher` among the largest memory users at the time of observation.
- The CPU-sorted output showed very low CPU use across the listed processes, consistent with an otherwise idle VM.
- `--sort=-%mem` sorts by memory percentage, descending.
- `--sort=-%cpu` sorts by CPU percentage, descending.
- `head -10` limits displayed output to the first ten lines.

These are point-in-time snapshots; process rankings will change as workloads run.


## Docker Installation

- [x] Added Docker's official Ubuntu APT repository and signing key.
- [x] Refreshed package metadata successfully from Docker's repository.
- [x] Installed Docker Engine, Docker CLI, containerd, Buildx, and the Docker Compose plugin.
- [x] Ran the official `hello-world` test image successfully.
- [x] Confirmed the Docker daemon pulled the image, created a container, and printed `Hello from Docker!`.

**Validation:** `sudo docker run hello-world` completed successfully. Docker Engine is working inside the Ubuntu VM.

## Security Notes

Never commit passwords, SSH private keys, authentication tokens, or unredacted configuration files. Review command output and logs before adding them to this public repository. The initial DHCP address is recorded as a lab observation and may change.
