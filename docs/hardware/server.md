# Dell OptiPlex 5070 SFF — Server

## Intended Role

The Dell OptiPlex 5070 Small Form Factor desktop is the first dedicated homelab virtualization host. It will be used for learning server administration, Linux, Windows Server, networking, and self-hosted services.

## Verified Hardware

Specifications below were confirmed in the Dell BIOS on arrival.

| Component | Verified specification |
|---|---|
| System | Dell OptiPlex 5070 Small Form Factor |
| BIOS | 1.16.0 |
| CPU | Intel Core i5-9500 |
| CPU cores | 6 |
| Memory | 8GB DDR4 SDRAM |
| Memory speed | 2666 MHz |
| Memory configuration | 1 × 8GB DIMM; three slots shown empty |
| Memory channel mode | Single channel |
| Storage | 256GB M.2 PCIe SSD |
| Graphics | Intel HD Graphics |

The BIOS reports 8,192MB installed memory and 8,055MB available to the system at the time of inspection. The single installed 8GB DIMM is in DIMM 1.

## Hardware Acceptance Test

**Status:** Initial checks passed.

- [x] Exterior inspection — owner reports internal parts looked good.
- [x] System powers on and boots.
- [x] Dell pre-boot system performance check — success; all tests passed.
- [x] Dell memory diagnostic — passed.
- [x] CPU model confirmed in BIOS.
- [x] Installed memory capacity, DIMM layout, and speed confirmed in BIOS.
- [x] M.2 PCIe storage detected in BIOS (256GB).
- [x] BIOS version recorded.
- [x] Intel Virtualization Technology (VT-x) — enabled in BIOS.
- [x] Intel VT for Direct I/O (VT-d) — enabled in BIOS.
- [x] Windows reports the 256GB SK hynix M.2 PCIe SSD HealthStatus as Healthy (basic health status check; full SMART/reliability data not yet reviewed).
- [x] Ethernet link verified in Windows: adapter status Up at 1 Gbps.
- [x] Windows IPv4 configuration verified: address assigned, subnet mask 255.255.255.0 (/24), and default gateway present. Exact private addresses are intentionally excluded from this public document.

## Proxmox VE Deployment

**Status:** Installed and web interface access verified.

| Setting | Result |
|---|---|
| Hypervisor | Proxmox VE |
| Version shown in web interface | 9.3.1 |
| Installation disk | 256GB SK hynix NVMe SSD |
| Filesystem selected | ext4 |
| Node hostname | pve |
| Management interface | Ethernet (nic0) |
| Network | Static IPv4 configuration on the home /24 network |
| Web interface | Accessed successfully from the main workstation |
| Authentication | Root login verified after resetting the installation password |

The installer summary showed the configured gateway and DNS resolver. Exact internal IP addresses, DNS addresses, MAC addresses, and credentials are intentionally excluded from this public document.

**Subscription notice:** The web interface displayed the standard “No valid subscription” notice. This is expected for a community installation without a paid Proxmox subscription and does not indicate an installation failure.


## Initial Host Maintenance

- [x] Disabled the Proxmox enterprise repositories (no paid subscription).
- [x] Enabled the Proxmox VE no-subscription repository.
- [x] Kept the Debian Trixie and Trixie security repositories enabled.
- [x] Refreshed package metadata and applied available updates; the update task reported: "Your System is up-to-date".
- [ ] Reboot after updates to load the updated kernel and verify the host returns online.

**Update output note:** The message `No /etc/kernel/proxmox-boot-uuids found, skipping ESP sync.` appeared during initramfs generation. Proxmox staff describe this as a notice when the host is not configured to use `proxmox-boot-tool`; it is not by itself an error. Do not initialize or modify EFI partitions solely because of this message. See the [Proxmox staff explanation](https://forum.proxmox.com/threads/update-initramfs-u.153710/).


### Boot mode verification

- [x] Host boot mode verified as UEFI (`/sys/firmware/efi` exists).
- [x] `grub-efi-amd64` package is installed.
- [x] `grub-pc` package is not installed.

## Planned Configuration and Upgrades

- Start with a small number of lightweight virtual machines because the installed memory is limited.
- Consider a 32GB RAM upgrade after verifying the system's memory requirements and workload needs.
- Evaluate additional storage only after measuring actual lab requirements.
- Connect the system to the BrosTrend switch using Ethernet.

No hardware upgrades are assumed to have been completed until they are recorded and verified here.

## Planned Learning Workloads

1. Ubuntu Server VM for Linux administration.
2. Windows Server evaluation VM for Active Directory and Group Policy practice.
3. Docker workloads after the virtualization host is stable.
4. Additional networking and monitoring labs as resources allow.

## Notes

Keep the Dell's service tag, serial number, MAC address, Wi-Fi credentials, exact internal IP assignments, and passwords out of this public document.
