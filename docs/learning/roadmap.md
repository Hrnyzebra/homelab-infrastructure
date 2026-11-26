# Homelab Learning Roadmap

This roadmap is intentionally incremental. Each stage should include a working result, a validation step, and documentation before moving on.

## Stage 1 — Inventory and Network Fundamentals

**Topics:** physical topology, Ethernet, private IPv4 addressing, subnet masks, default gateways, DHCP, DNS.

**Exercises:**
- Identify the router, Pi-hole, switch, and server connections.
- Learn how a client receives an IP address, gateway, and DNS resolver.
- Test connectivity to the gateway and test name resolution.
- Document the sanitized topology.

**Completion evidence:** verified topology and a short troubleshooting record.

## Stage 2 — Proxmox VE

**Topics:** hypervisors, bridges, storage, virtual machines, snapshots, backups.

**Exercises:**
- Inspect the Dell hardware and enable hardware virtualization if required.
- Install Proxmox VE.
- Configure management networking safely.
- Create and manage a small Linux VM.
- Learn how to back up and restore a VM.

**Completion evidence:** installation notes, host overview, and a working VM.

## Stage 3 — Linux Administration

**Topics:** shell, users and groups, permissions, package management, services, logs, SSH, firewall basics.

**Exercises:**
- Install Ubuntu Server in a VM.
- Create a non-root administrator account.
- Update packages and inspect running services.
- Configure SSH securely.
- Read system logs and diagnose a deliberately introduced low-risk issue.

**Completion evidence:** reproducible setup notes and troubleshooting example.

## Stage 4 — DNS and DHCP

**Topics:** DNS records and resolution, recursive resolvers, DHCP leases, scopes, reservations.

**Exercises:**
- Understand the existing Pi-hole DNS path.
- Verify which device provides DHCP before changing anything.
- Test DNS resolution with command-line tools.
- Document how a client obtains network settings.

**Completion evidence:** sanitized DNS/DHCP flow diagram and test results.

## Stage 5 — Windows Server and Active Directory

**Topics:** domains, domain controllers, users, groups, organizational units, Group Policy, DNS integration.

**Exercises:**
- Build an isolated test domain in a VM.
- Create test users and groups.
- Join a test client.
- Apply and validate a simple Group Policy.

**Completion evidence:** lab diagram, configuration notes, and validation steps.

## Stage 6 — Containers and Services

**Topics:** Docker images, containers, volumes, networks, Compose, updates, backups.

**Exercises:**
- Install Docker in a suitable Linux VM.
- Deploy a small test service.
- Persist data with a volume.
- Document update and recovery steps.

**Completion evidence:** Compose file with secrets excluded and service documentation.

## Stage 7 — Advanced Networking

**Topics:** managed switching, VLANs, access ports, trunks, inter-VLAN routing, firewall rules, monitoring.

**Exercises:**
- Add managed network equipment when the budget allows.
- Create isolated lab VLANs.
- Test permitted and blocked traffic.
- Monitor network health and troubleshoot connectivity.

**Completion evidence:** sanitized VLAN diagram, rule rationale, and test results.

## Working Rule

Do not change the main home network blindly. Make one change at a time, record the previous state, validate the result, and keep a rollback path. Use isolated VMs and test networks for experiments that could interrupt household connectivity.
