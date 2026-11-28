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
- [ ] Record a DHCP reservation or configure a stable address through the router.
- [ ] Practice Linux users, permissions, services, logs, and networking commands.


## First SSH Shell Exercises

The first three commands were run successfully from the Windows workstation over SSH.

| Command | Observed result | What it shows |
|---|---|---|
| `whoami` | `tetchy` | Current Linux user |
| `hostname` | `ubuntu-server` | VM's system hostname |
| `pwd` | `/home/tetchy` | Current working directory |

These verify the logged-in account, the machine name, and the current directory in the remote shell.

## Security Notes

Never commit passwords, SSH private keys, authentication tokens, or unredacted configuration files. Review command output and logs before adding them to this public repository. The initial DHCP address is recorded as a lab observation and may change.
