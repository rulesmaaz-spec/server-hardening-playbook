# Server Hardening with Ansible

![Ansible](https://img.shields.io/badge/Automation-Ansible-EE0000?logo=ansible&logoColor=white)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu%20LTS-E95420?logo=ubuntu&logoColor=white)
![UFW](https://img.shields.io/badge/Firewall-UFW-blue)
![Fail2Ban](https://img.shields.io/badge/Intrusion%20prevention-Fail2Ban-orange)
![Idempotent](https://img.shields.io/badge/Re--run-changed%3D0-brightgreen)

An Ansible role that takes a freshly launched Ubuntu server and applies a baseline security configuration in one command: system updates, a deny-by-default firewall, locked-down SSH and brute-force protection. The role is written to be **safe** (it will not lock you out of your own server), **idempotent** (running it twice changes nothing the second time) and **testable** (dry-run mode shows exactly what it would change).

**Result:** on a new AWS EC2 instance, the first run applied 10 changes and the second run applied **0**. Afterward, root login and password login are rejected, UFW is active with a default-deny policy and Fail2Ban is watching the SSH service.

---

## Table of Contents

1. [What it hardens](#what-it-hardens)
2. [How a run works](#how-a-run-works)
3. [Safety features](#safety-features)
4. [Project structure](#project-structure)
5. [Configuration variables](#configuration-variables)
6. [Usage](#usage)
7. [Verification](#verification)
8. [Proof of work](#proof-of-works)
9. [Design decisions](#design-decisions)
10. [Limitations and roadmap](#limitations-and-roadmap)

---

## What it hardens

| Area | What the role does | Tag |
|---|---|---|
| **Pre-flight** | Confirms an `authorized_keys` file with content exists before password login is disabled | `preflight` |
| **Updates** | Refreshes the apt cache, applies a full upgrade and enables unattended security upgrades | `updates` |
| **Firewall** | Installs UFW, sets default deny incoming and allow outgoing, opens only the configured TCP ports, then enables it | `firewall` |
| **SSH** | Disables root login and password authentication, limits auth attempts to 3, turns off X11 forwarding, requires key authentication | `ssh` |
| **Fail2Ban** | Installs Fail2Ban and configures the `sshd` jail with a ban time, find window and retry limit | `fail2ban` |

Each area has its own tag, so you can apply just one (for example `--tags firewall`).

---

## How a run works

```mermaid
flowchart TD
    A[ansible-playbook harden.yml] --> B[Gather facts]
    B --> C{Pre-flight:<br/>authorized_keys exists<br/>and is not empty?}
    C -->|No| X[Stop: refusing to continue<br/>nothing changed]
    C -->|Yes| D[Update apt cache<br/>upgrade, unattended-upgrades]
    D --> E[UFW: default deny in, allow out<br/>allow 22, 80, 443]
    E --> F[Always allow SSH port<br/>lockout guard]
    F --> G[Enable UFW]
    G --> H[Write SSH drop-in<br/>00-hardening.conf]
    H --> I{sshd -t<br/>config valid?}
    I -->|No| R[Remove drop-in, fail<br/>sshd NOT restarted]
    I -->|Yes| J[Install Fail2Ban<br/>write sshd jail]
    J --> K[Handlers: restart SSH and Fail2Ban<br/>only if something changed]
    K --> L[Server hardened]
```

---

## Safety features

Hardening SSH is risky because a mistake can lock out of a remote server. The role has several guards against that:

- **Pre-flight key check.** Before password authentication is disabled, an `assert` task fails the run if the connecting user's `authorized_keys` is missing or empty. The error message explains why.
- **Firewall lockout guard.** The SSH port is always allowed in UFW, in addition to the configured port list, and ports are opened before UFW is enabled.
- **Config validation.** The SSH settings are written to a drop-in file and checked with `sshd -t` before anything is restarted.
- **Automatic rollback.** If validation fails, a `rescue` block removes the bad drop-in file and fails with a clear message. sshd is never restarted with a broken config.
- **Drop-in file instead of editing `sshd_config`.** Settings live in `/etc/ssh/sshd_config.d/00-hardening.conf`, so the distribution's main file is untouched and the change is easy to review or remove.
- **Handlers.** SSH and Fail2Ban restart only when their configuration actually changed.
- **Check mode support.** `--check --diff` previews every change before it is made.
- **Gated full upgrade.** The package upgrade can be turned off with one variable (`hardening_full_upgrade`).

---

## Project structure

```
.
├── ansible.cfg                  # roles_path, Python interpreter discovery
├── inventory                    # Target hosts and connection settings
├── requirements.yml             # Ansible collections (community.general, ansible.posix)
├── playbooks/
│   └── harden.yml               # Applies the hardening role to the webservers group
└── roles/
    └── hardening/
        ├── defaults/main.yml    # Tunable variables
        ├── handlers/main.yml    # Restart SSH, restart Fail2Ban
        ├── meta/main.yml        # Role metadata
        ├── tasks/main.yml       # All the hardening tasks
        ├── templates/
        │   ├── auto-upgrade.j2      # Unattended-upgrades settings
        │   ├── hardening-conf.j2    # SSH drop-in
        │   └── jail.local.j2        # Fail2Ban sshd jail
        └── vars/main.yml
```

---

## Configuration variables

All settings are in `roles/hardening/defaults/main.yml` and can be overridden in the inventory or with `-e`.

| Variable | Default | Purpose |
|---|---|---|
| `ssh_port` | `22` | SSH port, also used for the firewall guard and the Fail2Ban jail |
| `allow_root_login` | `"no"` | Value of `PermitRootLogin` |
| `allow_password_auth` | `"no"` | Value of `PasswordAuthentication` |
| `allowed_tcp_ports` | `[22, 80, 443]` | TCP ports opened in UFW |
| `ssh_max_auth_tries` | `3` | Value of `MaxAuthTries` |
| `ssh_x11_forwarding` | `"no"` | Value of `X11Forwarding` |
| `fail2ban_bantime` | `3600` | Ban duration in seconds |
| `fail2ban_findtime` | `600` | Window in seconds in which failures are counted |
| `fail2ban_maxretry` | `3` | Failures allowed before a ban |
| `hardening_full_upgrade` | `true` | Run a full package upgrade |
| `fail2ban_ignore_ips` | set per environment | IPs that are never banned (for example your admin address) |

---

## Usage

### Prerequisites
- Ansible 2.15 or newer on the control machine
- A target Ubuntu server reachable over SSH with a key, and a user with `sudo`
- That user's `~/.ssh/authorized_keys` must contain your public key

### 1. Install the required collections

```bash
ansible-galaxy collection install -r requirements.yml
```

### 2. Configure the inventory

```ini
[webservers]
web01 ansible_host=<SERVER_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/<your-key>.pem
```

### 3. Check, preview, then apply

```bash
# Syntax check
ansible-playbook -i inventory playbooks/harden.yml --syntax-check

# Dry run: show what would change without changing anything
ansible-playbook -i inventory playbooks/harden.yml --check --diff

# Apply
ansible-playbook -i inventory playbooks/harden.yml

# Apply only one area
ansible-playbook -i inventory playbooks/harden.yml --tags firewall
```

### 4. Prove it is idempotent

Run the playbook a second time. The recap should show `changed=0`.

> **Note on dry runs:** in `--check` mode, apt does not really refresh its package lists, so installing a package that is not yet in the local cache (such as Fail2Ban on a brand-new server) can fail in the dry run even though the real run succeeds. This is a known limitation of check mode with package installs, not a bug in the role.

---

## Verification

After a run, connect to the server and confirm the effective settings:

```bash
# SSH: effective configuration
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|maxauthtries|^port '

# Firewall
sudo ufw status verbose

# Fail2Ban
sudo fail2ban-client status sshd
```

And test refusal from the outside:

```bash
ssh -i <key>.pem root@<SERVER_IP>                     # must be denied
ssh -o PubkeyAuthentication=no \
    -o PreferredAuthentications=password ubuntu@<SERVER_IP>   # must be denied
```

---

## Proof of works

**1. Collections installed**

![Requirements](docs/1_ansible-requirements.png)

**2. Syntax check passed**

![Syntax check](docs/2_lint-check.png)

**3. Dry run with `--check --diff`: shows the exact changes that would be made (the SSH drop-in, the auto-upgrade file and others)**

![Dry run part 1](docs/3.1_dry-run.png)

![Dry run part 2](docs/3.2_dry-run.png)

![Dry run part 3](docs/3.3_dry-run.png)

The dry run stopped at the Fail2Ban install because check mode does not refresh the apt cache (see the note above). The real run installed it without problems.

**4. Real run: 21 tasks ok, 10 changed, 0 failed**

![Run part 1](docs/4.1_run-playbook.png)

![Run part 2](docs/4.2_run-playbook.png)

**5. Logging in to the hardened server with the key still works**

![Key login](docs/5_provisional-ssh.png)

**6. Effective configuration on the server: root login off, password auth off, max tries 3, UFW active with default deny, Fail2Ban jail running**

![Configuration check](docs/6_check-configuration.png)

**7. Refusal test: root login and password login are both denied**

![Refusal test](docs/7_verify-refusal-works.png)

**8. Idempotency: the second run reports `changed=0`**

![Re-run part 1](docs/8_rerun-proof-of-idempotency.png)

![Re-run part 2](docs/8.1_rerun-proof-of-idempotency.png)

| Run | ok | changed | failed | skipped |
|---|---|---|---|---|
| First run (fresh server) | 21 | 10 | 0 | 0 |
| Second run | 18 | **0** | 0 | 1 |

On the second run the SSH validation task is skipped because it only runs when the drop-in changed, and no handlers run because nothing changed.

---

## Design decisions

**Why a role instead of one long playbook?** A role is reusable and has a standard layout (tasks, templates, defaults, handlers). The playbook is only a few lines, and the same role can target any host group.

**Why templates and variables?** Ports, ban times and SSH options can change per environment without editing tasks. Hardening settings are data, not code.

**Why an SSH drop-in file?** Changes stay isolated in one file that is easy to audit, test with `sshd -t` and remove.

**Why validate before restarting?** A broken `sshd_config` plus a restart means a lost server. Validation first and rollback on failure make the change safe to run remotely.

**Why handlers?** Services restart only when needed, which keeps re-runs quiet and avoids needless connection drops.

**Why tags?** Each area (`updates`, `firewall`, `ssh`, `fail2ban`) can be applied or tested on its own.

**Why Fail2Ban on top of key-only SSH?** Key-only login already blocks password guessing. Fail2Ban adds protection against noisy scanners and brute-force attempts and keeps logs cleaner.

---

## Flaws

This is a baseline, not a full CIS benchmark implementation. Planned improvements:

- [ ] Restrict SSH in UFW to known networks, or use `ufw limit` for rate limiting, instead of allowing port 22 from anywhere
- [ ] More SSH settings: `AllowUsers`, `ClientAliveInterval`, `LogLevel`, a login banner and a modern cipher and MAC list
- [ ] Kernel and network hardening through `sysctl` (for example disabling IP forwarding and ICMP redirects)
- [ ] Audit logging with `auditd`
- [ ] Automated tests with Molecule in a container, run in GitHub Actions together with `ansible-lint`
- [ ] Ansible Vault or an external store for any secrets
- [ ] Dynamic inventory for AWS instead of a static file
- [ ] Support for multiple Ubuntu versions in a test matrix

---

## Author

**Mohammad Maaz**
GitHub: [@rulesmaaz-spec](https://github.com/rulesmaaz-spec)
