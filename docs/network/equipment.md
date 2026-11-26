# Network Equipment Inventory

This inventory tracks the equipment used by the homelab. Details marked "verify" should be checked against the physical label or device interface before relying on them.

| Device | Model / description | Role | Connection | Status |
|---|---|---|---|---|
| Main router | ASUS RT-AX86U | Routing and Wi-Fi | Internet / LAN | In use |
| DNS device | Raspberry Pi (exact model to verify) | Pi-hole DNS filtering | Wi-Fi | In use |
| Ethernet switch | BrosTrend 5-port 2.5GbE unmanaged switch | Wired device connectivity | Ethernet | Owned; Dell planned |
| Server | Dell OptiPlex 5070 SFF | Virtualization and lab workloads | Ethernet via BrosTrend switch | Purchased; setup pending |

## Switch Notes

The BrosTrend switch is an unmanaged 5-port 2.5GbE switch.

- It can provide multi-gigabit Ethernet links when both connected devices and cabling support the negotiated speed.
- It forwards Ethernet traffic without requiring configuration.
- It does not provide managed VLAN configuration or per-port network policy.
- It is suitable for basic wired connectivity while learning routing, addressing, DNS, and server administration.
- A managed switch may be added later for hands-on VLAN and trunking exercises.

## Future Inventory Fields

As equipment is verified, add:
- Exact model and hardware revision
- Firmware version
- Port/link speed
- Management address (keep exact internal addresses in private notes)
- Power requirements
- Purchase date and warranty information

## Security

This public inventory intentionally excludes serial numbers, MAC addresses, exact internal addresses, credentials, and public IP addresses.
