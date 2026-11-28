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

**Status:** Initial checks passed; remaining storage and network checks are pending.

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

**Privacy:** The service tag and MAC address visible in the BIOS are intentionally not reproduced here.

## Planned Configuration

- Install Proxmox VE as the bare-metal hypervisor after remaining checks.
- Start with a small number of lightweight virtual machines because the installed memory is limited.
- Consider a 32GB RAM upgrade after verifying the system's memory requirements and workload needs.
- Evaluate additional storage only after measuring actual lab requirements.
- Connect the system to the BrosTrend switch using Ethernet.

No upgrades are assumed to have been completed until they are recorded and verified here.

## Planned Learning Workloads

1. Ubuntu Server VM for Linux administration.
2. Windows Server evaluation VM for Active Directory and Group Policy practice.
3. Docker workloads after the virtualization host is stable.
4. Additional networking and monitoring labs as resources allow.

## Notes

Keep the Dell's service tag, serial number, MAC address, Wi-Fi credentials, and exact internal IP assignment out of this public document.
