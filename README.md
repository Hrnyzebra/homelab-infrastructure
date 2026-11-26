# Homelab Infrastructure

A hands-on home lab for learning networking, Linux, Windows Server, virtualization, and infrastructure administration. This repository records the design, configuration decisions, experiments, and troubleshooting performed along the way.

## Goals

- Build practical networking knowledge: IP addressing, DNS, DHCP, routing, switching, and VLANs.
- Learn virtualization and server administration with Proxmox VE.
- Practice Linux administration, Windows Server, and Active Directory.
- Deploy and maintain useful self-hosted services.
- Keep clear, reproducible documentation and a troubleshooting record.

## Current Environment

This is the planned starting environment. Hardware and configuration details will be verified and updated as the lab is brought online.

| Component | Current role | Status |
|---|---|---|
| ASUS RT-AX86U | Main router, gateway, DHCP, firewall, Wi-Fi | In use |
| Raspberry Pi | Pi-hole DNS filtering | In use over Wi-Fi |
| BrosTrend 5-port 2.5GbE unmanaged switch | Wired connectivity for lab devices | Owned; server will connect here |
| Dell OptiPlex 5070 SFF (Core i5-9500, 8GB RAM, 256GB SSD as advertised) | Planned virtualization host | Purchased; awaiting setup |

> **Network safety:** This is a public portfolio. Exact internal addressing, public IP addresses, Wi-Fi details, credentials, tokens, and sensitive configuration exports are intentionally excluded. Private operational notes should be kept outside this public repository.

## Planned Learning Path

1. **Baseline and inventory** — verify hardware, document the physical topology, and record safe network details.
2. **Proxmox VE** — install the hypervisor and learn host networking, storage, and VM lifecycle management.
3. **Linux server** — deploy an Ubuntu Server VM and practice users, permissions, SSH, package management, and services.
4. **Core network services** — understand DNS and DHCP, using the existing Pi-hole and router.
5. **Windows Server** — build a small test domain and practice Active Directory and Group Policy.
6. **Containers and services** — learn Docker and deploy selected services.
7. **Network segmentation and monitoring** — add managed switching/firewall capability when appropriate; practice VLANs and monitoring.

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── network/
│   │   ├── topology.md
│   │   └── equipment.md
│   ├── hardware/
│   │   └── server.md
│   └── learning/
│       └── roadmap.md
└── troubleshooting/
    └── README.md
```

## Documentation Standard

For each lab, record:

- **Objective:** what the lab is intended to teach.
- **Environment:** hardware, software, and versions.
- **Procedure:** commands and configuration steps, with sensitive values redacted.
- **Validation:** how the result was tested.
- **Outcome:** what worked and what did not.
- **Lessons learned:** concepts understood and follow-up work.

## Change History

Project notes and configurations are added incrementally as each part of the lab is completed. See the repository commit history for the change record.
