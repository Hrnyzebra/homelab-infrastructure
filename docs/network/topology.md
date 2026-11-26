# Network Topology

## Purpose

Record the physical layout of the home network and how the homelab connects to it. This is a public, sanitized diagram; exact internal IP addresses and sensitive settings are kept private.

## Current and Planned Layout

```text
                         Internet
                            |
                     ASUS RT-AX86U
                      Main router
                       /       \
                 Wi-Fi         Ethernet
                   |               |
             Raspberry Pi    BrosTrend 5-port
               Pi-hole        2.5GbE switch
                                  |
                           Dell OptiPlex 5070
                         (planned Proxmox host)
```

## Connection Notes

- The ASUS RT-AX86U is the main router and wireless access point.
- The Raspberry Pi currently connects to the network over Wi-Fi and runs Pi-hole.
- The Dell OptiPlex 5070 will connect by Ethernet to the BrosTrend unmanaged switch.
- The switch provides wired connectivity; it is unmanaged and does not provide VLAN configuration.
- The router-to-switch uplink and switch link speeds will be verified during setup.

## Network Services

| Service | Current device | Notes |
|---|---|---|
| Default gateway / routing | ASUS RT-AX86U | Exact address intentionally omitted from this public document |
| DNS filtering | Raspberry Pi / Pi-hole | Confirm upstream DNS and client configuration during a later lab |
| DHCP | To be verified | Identify the device responsible before making changes |
| Virtualization | Dell OptiPlex 5070 | Planned Proxmox VE host |

## Validation Checklist

- [ ] Confirm the router LAN subnet and gateway locally.
- [ ] Confirm the DHCP server and address pool.
- [ ] Confirm the Pi-hole address and DNS settings locally.
- [ ] Connect the Dell by Ethernet and confirm link status.
- [ ] Verify the switch negotiates the expected link speed.
- [ ] Confirm the Dell can reach the gateway and resolve DNS.

## Security Notes

Do not add Wi-Fi passwords, router credentials, public IP addresses, VPN keys, authentication tokens, or unredacted configuration backups to this repository. Keep a separate private inventory for exact IP assignments and secrets.
