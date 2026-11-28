# Ansible Lab

## Purpose

Ansible is being introduced as the homelab's configuration-management and automation tool. The initial exercises use the existing Ubuntu Server VM as the control node and a local inventory target. The next learning milestone is managing a separate Linux host over SSH.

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
    └── install-tree.yml
```

## Inventory

The initial inventory is:

```ini
[local]
ubuntu-server ansible_connection=local ansible_become_exe=/usr/bin/sudo.ws
```

The `local` group contains the `ubuntu-server` host alias. The `ansible_connection=local` setting runs tasks on the control node itself for initial learning. The explicit become executable is used because the installed Ubuntu sudo-rs prompt caused Ansible privilege escalation to time out; the traditional `/usr/bin/sudo.ws` executable is available and worked with Ansible's become prompt. This is scoped to the Ansible inventory and does not change Ubuntu's system-wide sudo configuration.

Basic connectivity was verified with:

```bash
ansible localhost -m ping -c local
ansible local -i inventory/hosts.ini -m ping
```

Both tests returned `pong`.

## First Playbook

The playbook `playbooks/install-tree.yml` currently contains:

```yaml
---
- name: Configure Ubuntu administration tools
  hosts: local
  become: true

  tasks:
    - name: Install useful packages
      ansible.builtin.apt:
        name:
          - tree
          - htop
          - curl
          - git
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

The playbook ensures that the `tree`, `htop`, `curl`, and `git` packages are installed and that the SSH service is running and enabled at boot. Privileged tasks prompt for the Ubuntu account's sudo password; credentials are not stored in this repository.

## Concepts Practiced

- [x] Installed and verified Ansible Core.
- [x] Ran the Ansible ping module against localhost.
- [x] Created an inventory with a host group and host alias.
- [x] Ran the ping module against the inventory target.
- [x] Created and executed an Ansible YAML playbook.
- [x] Used `become: true` for privileged administration.
- [x] Used the `ansible.builtin.apt` module to ensure packages are present.
- [x] Used the `ansible.builtin.service` module to ensure SSH is started and enabled.
- [x] Re-ran the package playbook and observed `changed=0`, demonstrating idempotency.
- [x] Verified the installed command-line tools.

The SSH service task returned `ok`, confirming SSH was already running and enabled. The playbook completed without failed or unreachable tasks.

Ansible emitted an interpreter discovery warning identifying `/usr/bin/python3.14`. This was informational; the playbook completed successfully.

## Next Learning Milestones

- [ ] Gather and inspect Ansible system facts.
- [ ] Learn variables, handlers, and templates.
- [ ] Add a separate Linux managed node and configure SSH-key authentication.
- [ ] Manage the remote node through an inventory and playbooks.
- [ ] Organize reusable tasks into roles.
- [ ] Use Ansible to maintain and deploy selected homelab services.

Do not commit passwords, private SSH keys, tokens, or other secrets to this public repository.
