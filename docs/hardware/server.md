# Dell OptiPlex 5070 SFF — Server

## Intended Role

The Dell OptiPlex 5070 Small Form Factor desktop will become the first dedicated homelab virtualization host. It will be used for learning server administration, Linux, Windows Server, networking, and self-hosted services.

## Advertised Specifications

The following specifications are taken from the product listing and have not yet been physically verified.

| Component | Advertised specification |
|---|---|
| System | Dell OptiPlex 5070 Small Form Factor |
| CPU | Intel Core i5-9500 |
| CPU cores / threads | 6 / 6 |
| Memory | 8GB DDR4 |
| Storage | 256GB SSD |
| Operating system | Windows 11 Pro (listing) |

## Planned Configuration

- Install Proxmox VE as the bare-metal hypervisor after hardware inspection.
- Start with a small number of lightweight virtual machines because the installed memory is limited.
- Evaluate a memory upgrade after checking the installed DIMM layout and system compatibility.
- Evaluate additional storage only after measuring actual lab requirements.
- Connect the system to the BrosTrend switch using Ethernet.

No upgrades are assumed to have been completed until they are recorded and verified here.

## Initial Acceptance Checklist

- [ ] Inspect exterior condition and service tag privately.
- [ ] Confirm CPU model in BIOS or the operating system.
- [ ] Confirm installed RAM capacity, DIMM count, and speed.
- [ ] Check SSD health and capacity.
- [ ] Confirm Ethernet port and link operation.
- [ ] Check BIOS version and virtualization support.
- [ ] Record verified hardware details.

## Planned Learning Workloads

1. Ubuntu Server VM for Linux administration.
2. Windows Server evaluation VM for Active Directory and Group Policy practice.
3. Docker workloads after the virtualization host is stable.
4. Additional networking and monitoring labs as resources allow.

## Notes

Keep the Dell's service tag, serial number, MAC address, and exact internal IP assignment out of this public document.
