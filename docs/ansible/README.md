# Ansible Lab

## Purpose

Ansible is the homelab's configuration-management and automation tool. It is being used to manage Linux systems from a central control node, beginning with the existing Ubuntu Server VM and then expanding to additional managed hosts.

## Control Node

| Setting | Value |
|---|---|
| Host | Ubuntu Server VM on Proxmox |
| Linux account | `tetchy` |
| Ansible Core | 2.20.1 |
| Python | 3.14.4 |
| Project directory | `~/ansible-lab` |

Ansible was installed from Ubuntu's package repositories:

```bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

## Project Structure

```text
ansible-lab/
├── inventory/
│   └── hosts.ini
└── playbooks/
    ├── install-tree.yml
    └── system-info.yml
```

## Inventory and SSH Configuration

The current inventory is:

```ini
[linux_servers]
ubuntu-server ansible_host=192.168.50.65 ansible_user=tetchy ansible_connection=ssh ansible_ssh_private_key_file=/home/tetchy/.ssh/ansible_ed25519 ansible_become_exe=/usr/bin/sudo.ws ansible_python_interpreter=/usr/bin/python3.14
```

The `linux_servers` group contains the `ubuntu-server` host. SSH key authentication uses a dedicated Ed25519 key pair; the private key remains only on the control node and is not stored in this repository. The public key was installed for the `tetchy` account on the Ubuntu VM. A direct SSH test confirmed login without entering the account password.

The explicit become executable is used because Ubuntu's sudo-rs password prompt caused Ansible privilege escalation to time out. The traditional `/usr/bin/sudo.ws` executable is available and worked with Ansible's become prompt. This setting is scoped to the Ansible inventory and does not change Ubuntu's system-wide sudo configuration.

The interpreter is pinned to `/usr/bin/python3.14` to avoid Ansible's Python interpreter discovery warning.

Connectivity was verified with:

```bash
ansible linux_servers -i inventory/hosts.ini -m ping
```

The command returned `SUCCESS` and `pong` over SSH without requesting the SSH account password.

**Scope note:** The first SSH-managed target is the same Ubuntu VM hosting Ansible, reached through its LAN address. This confirms remote SSH execution, but the next milestone is adding a separate VM or Linux machine to the inventory.

## Administration Playbook

The playbook `playbooks/install-tree.yml` currently contains:

```yaml
---
- name: Configure Ubuntu administration tools
  hosts: linux_servers
  become: true

  vars:
    admin_packages:
      - tree
      - htop
      - curl
      - git

  tasks:
    - name: Install administration packages
      ansible.builtin.apt:
        name: "{{ admin_packages }}"
        state: present
        update_cache: true

    - name: Ensure SSH service is running
      ansible.builtin.service:
        name: ssh
        state: started
        enabled: true
```

Execute it from `~/ansible-lab`:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/install-tree.yml --ask-become-pass
```

The playbook ensures that the `tree`, `htop`, `curl`, and `git` packages are installed and that the SSH service is running and enabled at boot. The `admin_packages` variable separates the desired package list from the task that installs it. Privileged tasks prompt for the Ubuntu account's sudo password; credentials are not stored in this repository.

## System Information Playbook

The playbook `playbooks/system-info.yml` gathers Ansible facts and prints a short system report:

```yaml
---
- name: Generate Server Information Report
  hosts: linux_servers

  tasks:
    - name: Display server information
      ansible.builtin.debug:
        msg:
          - "Hostname: {{ ansible_facts['hostname'] }}"
          - "Operating System: {{ ansible_facts['distribution'] }}"
          - "Version: {{ ansible_facts['distribution_version'] }}"
          - "Release: {{ ansible_facts['distribution_release'] }}"
          - "OS Family: {{ ansible_facts['os_family'] }}"
```

This is a read-only playbook. It was updated to use the `ansible_facts` dictionary syntax rather than deprecated top-level fact variables.

## Concepts Practiced

- [x] Installed and verified Ansible Core.
- [x] Ran the Ansible ping module against localhost.
- [x] Created an inventory with a host group and host alias.
- [x] Created and executed an Ansible YAML playbook.
- [x] Used `become: true` for privileged administration.
- [x] Used the `ansible.builtin.apt` module to ensure packages are present.
- [x] Used a YAML variable to define the desired package list.
- [x] Used the `ansible.builtin.service` module to ensure SSH is started and enabled.
- [x] Re-ran a playbook and observed `changed=0`, demonstrating idempotency.
- [x] Gathered system facts and printed a custom system report.
- [x] Created a dedicated Ed25519 SSH key pair for Ansible.
- [x] Configured SSH key authentication.
- [x] Changed the inventory from local execution to SSH-based execution.
- [x] Successfully ran the Ansible ping module over SSH.
- [x] Successfully ran the system information playbook over SSH.
- [x] Successfully ran package and SSH service management over SSH with privilege escalation.

The managed target is currently the same Ubuntu VM as the control node, reached over its LAN address. No second managed machine has been added yet.

## Next Learning Milestones

- [ ] Add a separate Linux VM as a managed node.
- [ ] Add a second host to the inventory and run tasks against multiple hosts.
- [ ] Learn variables, handlers, templates, and conditional tasks.
- [ ] Organize reusable tasks into Ansible roles.
- [ ] Use Ansible to maintain and deploy selected homelab services.

Do not commit passwords, private SSH keys, tokens, or other secrets to this public repository.
