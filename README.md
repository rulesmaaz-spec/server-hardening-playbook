# Ansible Server Hardening Role

A production-grade Ansible role that hardens Ubuntu servers according to security best practices.

## What This Role Does
- ✅ Updates all packages and enables unattended upgrades.
- ✅ Installs and configures UFW (default deny incoming).
- ✅ Disables SSH root login.
- ✅ Disables SSH password authentication (enforces key-based auth).
- ✅ Installs and configures Fail2Ban to block brute-force attacks.

## Variables
| Variable | Default | Description |
|----------|---------|-------------|
| `ssh_port` | `22` | The port SSH listens on |
| `allow_root_login` | `"no"` | Allow root login via SSH |
| `allow_password_auth` | `"no"` | Allow password login via SSH |
| `allowed_tcp_ports` | `[22, 80, 443]` | Ports allowed through the firewall |

## Usage
```yaml
- hosts: webservers
  become: yes
  roles:
    - role: ansible-hardening-role
      vars:
        ssh_port: 2222
