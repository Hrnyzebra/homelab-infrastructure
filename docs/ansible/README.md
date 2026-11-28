# Ansible Lab

## Purpose

Ansible is the homelab's configuration-management and automation tool. It manages Linux systems from a central control node. The lab currently has two SSH-managed hosts: the Ubuntu Server VM and the physical Raspberry Pi.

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
    ├── prepare-managed-hosts.yml
    ├── deploy-host-info.yml
    └── system-info.yml
└── templates/
    └── host-info.j2
```

## Inventory and SSH Configuration

The current inventory is:

```ini
[linux_servers]
ubuntu-server ansible_host=192.168.50.65 ansible_user=tetchy ansible_connection=ssh ansible_ssh_private_key_file=/home/tetchy/.ssh/ansible_ed25519 ansible_become_exe=/usr/bin/sudo.ws ansible_python_interpreter=/usr/bin/python3.14

[raspberry_pi]
zebzypi ansible_host=192.168.50.135 ansible_user=tetchy ansible_connection=ssh ansible_ssh_private_key_file=/home/tetchy/.ssh/ansible_ed25519 ansible_python_interpreter=/usr/bin/python3.13
```

The `linux_servers` group currently contains `ubuntu-server`. The `raspberry_pi` group contains `zebzypi`. Both hosts use the same dedicated Ed25519 SSH key pair; the private key remains only on the Ansible control node and is not stored in this repository. The public key was installed for the `tetchy` account on each managed host. Direct SSH tests confirmed key-based login without entering the account password.

The Ubuntu host uses the explicit become executable `/usr/bin/sudo.ws` because Ubuntu's sudo-rs password prompt caused Ansible privilege escalation to time out. This setting is scoped to the Ubuntu inventory entry and does not change Ubuntu's system-wide sudo configuration. The Pi does not currently have a become executable override.

Python interpreters are pinned per host to avoid Ansible interpreter discovery warnings:
- Ubuntu Server: `/usr/bin/python3.14`
- Raspberry Pi: `/usr/bin/python3.13`

Both hosts were tested together with:

```bash
ansible all -i inventory/hosts.ini -m ping
```

Both returned `SUCCESS` and `pong`.

## Administration Playbook

The playbook `playbooks/install-tree.yml` currently targets the `linux_servers` group:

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

This is a read-only playbook. It uses the `ansible_facts` dictionary syntax.

## Multi-Host Preparation Playbook

The playbook `playbooks/prepare-managed-hosts.yml` targets `all` hosts and creates a directory and host-specific information file under the `tetchy` home directory:

```yaml
---
- name: Prepare Ansible managed hosts
  hosts: all

  tasks:
    - name: Create Ansible managed directory
      ansible.builtin.file:
        path: /home/tetchy/ansible-managed
        state: directory
        mode: '0755'

    - name: Create a host information file
      ansible.builtin.copy:
        dest: /home/tetchy/ansible-managed/README.txt
        content: |
          Managed by Ansible
          Inventory name: {{ inventory_hostname }}
          Hostname: {{ ansible_facts['hostname'] }}
          Operating system: {{ ansible_facts['distribution'] }}
          Version: {{ ansible_facts['distribution_version'] }}
        mode: '0644'
```

Run it with:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/prepare-managed-hosts.yml
```

The playbook completed successfully on both hosts. Each host received its own `/home/tetchy/ansible-managed/README.txt` file populated with that host's inventory name, hostname, OS distribution, and version. The recap showed three successful tasks and two changes per host.

The files were then inspected remotely with:

```bash
ansible all -i inventory/hosts.ini -m command -a "cat /home/tetchy/ansible-managed/README.txt"
```

The results confirmed:
- `ubuntu-server`: Ubuntu 26.04.
- `zebzypi`: Debian 13.7 (Trixie).

The Ansible `command` module reports `CHANGED` by default because it cannot infer whether an arbitrary command changed system state. In this case, `cat` was used only to read the files.

## Concepts Practiced

- [x] Installed and verified Ansible Core.
- [x] Ran the Ansible ping module against localhost.
- [x] Created inventory groups and host aliases.
- [x] Created and executed Ansible YAML playbooks.
- [x] Used `become: true` for privileged administration on Ubuntu.
- [x] Used the `ansible.builtin.apt` module to ensure packages are present.
- [x] Used a YAML variable to define the desired package list.
- [x] Used the `ansible.builtin.service` module to ensure SSH is started and enabled.
- [x] Re-ran a playbook and observed `changed=0`, demonstrating idempotency.
- [x] Gathered system facts and printed a custom system report.
- [x] Created a dedicated Ed25519 SSH key pair for Ansible.
- [x] Configured key-based SSH authentication to Ubuntu and the Raspberry Pi.
- [x] Configured host-specific Python interpreter paths.
- [x] Successfully ran the Ansible ping module against both hosts in one command.
- [x] Successfully ran a read-only system information playbook over SSH.
- [x] Successfully created host-specific files on both computers with one playbook.
- [x] Verified the different operating systems reported by the two hosts.



## Templates and Handlers

A reusable Jinja2 template was created at `templates/host-info.j2`:

```jinja2
HOMELAB SERVER INFORMATION
==========================

Managed by Ansible

Inventory Name: {{ inventory_hostname }}
Hostname: {{ ansible_facts['hostname'] }}
Operating System: {{ ansible_facts['distribution'] }}
OS Version: {{ ansible_facts['distribution_version'] }}
OS Family: {{ ansible_facts['os_family'] }}
Python Version: {{ ansible_facts['python_version'] }}
Management Status: Automatically managed by Ansible
```

The playbook `playbooks/deploy-host-info.yml` deploys the template to both managed hosts:

```yaml
---
- name: Deploy customized host information
  hosts: all

  tasks:
    - name: Generate host information file
      ansible.builtin.template:
        src: ../templates/host-info.j2
        dest: /home/tetchy/ansible-managed/host-info.txt
        owner: tetchy
        group: tetchy
        mode: '0644'
      notify: Report template update

  handlers:
    - name: Report template update
      ansible.builtin.debug:
        msg: "Configuration updated on {{ inventory_hostname }}"
```

The template was deployed successfully to both hosts. The generated files contained host-specific values:
- Ubuntu: hostname `ubuntu-server`, Ubuntu 26.04, Python 3.14.4.
- Raspberry Pi: hostname `zebzypi`, Debian 13.7, Python 3.13.5.

A deliberate change was added to the template to demonstrate handler behavior. On the first deployment after the change, both hosts reported a changed template and the handler ran on both. On a subsequent run, both hosts reported `changed=0` and the handler did not run.

This demonstrates:
- Jinja2 templates use variables and Ansible facts to generate host-specific files.
- The `template` module detects differences between the source template and destination file.
- A `notify` directive queues a named handler when the task changes a file.
- Handlers run only when notified by a changed task; they do not run on an unchanged deployment.

The handler used in this exercise prints a debug message to demonstrate the trigger behavior. It does not restart or modify a system service.

## Additional Concepts Practiced

- [x] Created and deployed a Jinja2 template to multiple hosts.
- [x] Used Ansible facts and `inventory_hostname` to generate host-specific content.
- [x] Used the `ansible.builtin.template` module with explicit ownership and file permissions.
- [x] Created a handler and connected it to a task with `notify`.
- [x] Verified that a template change triggered the handler on both hosts.
- [x] Re-ran the unchanged playbook and verified the handler did not run.

## Next Learning Milestones

- [x] Add a second managed machine: the physical Raspberry Pi.
- [x] Learn Jinja2 templates and Ansible handlers.
- [ ] Learn conditionals, loops, and tags.
- [ ] Organize reusable tasks into Ansible roles.
- [ ] Automate safe package and OS maintenance across both hosts.
- [ ] Use Ansible to maintain and deploy selected homelab services.
- [ ] Develop a backup and recovery playbook for appropriate services.

Do not commit passwords, private SSH keys, tokens, or other secrets to this public repository.
