# Ansible Security

An Ansible role for setting up a basic security policy on Linux VPS hosts. This is a standalone demo based on my own server provisioning playbook, with host-specific configuration kept private.

The idea is to keep the network exposed only where necessary, require public key authentication and ban repeated failed SSH attempts. These are separate layers of protection, not a complete server security policy.

## What it does

### SSH

The role adds an optional public key to an existing administrative account, without replacing other keys or changing sudo permissions. It installs an OpenSSH drop-in which disables root login and password-based authentication.

Before reloading the daemon, it checks the complete SSH configuration, including whether the expected settings take effect. A fresh key-based SSH connection (without reusing Ansible's connection) must work before firewall changes begin. If SSH validation or the new connection fails, the role attempts to restore its previous drop-in. Recovery still depends on the original connection being available.

### Firewall and Fail2ban

UFW allows SSH on the existing port and any additional TCP ports you specify. Incoming traffic is denied by default and outgoing traffic is allowed. The role requires IPv6 to be enabled in UFW, even on an IPv4-only host.

Fail2ban uses the systemd journal to monitor SSH authentication attempts and adds temporary bans through UFW. Access is checked again after both services are configured.

This part is opt-in. Existing firewall rules are retained, so removing a port from the list does not remove an existing allow rule. Turning the firewall option off skips those tasks rather than disabling an already configured firewall or Fail2ban.

## Usage

This example targets Debian 12/13 and Ubuntu 24.04 LTS with systemd, a standard OpenSSH server configuration and an existing non-root account with sudo access. It is designed for a fresh VPS, not a host with custom SSH Match blocks, container networking or an existing complex firewall policy.

The controller needs Ansible, an OpenSSH client and the collections in `requirements.yml`. A direct key-based connection must already work, with the server host key verified in your local known_hosts file. The access check does not use SSH client configuration or jump hosts. If your private key has a passphrase, load it into ssh-agent first.

```sh
ansible-galaxy collection install -r requirements.yml
cp inventories/hosts.example.ini inventories/hosts.ini
```

Change the inventory to match your VM. The example uses a reserved hostname and port 2222 (set the port to whichever one sshd is already listening on). The role never moves SSH to another port, creates a sudo user or reads your private key into Ansible variables. Keep your actual inventory and credentials out of Git.

| Variable | Default |
| --- | --- |
| `vps_hardening_admin_public_key_file` | Empty (optional controller-side public key file) |
| `vps_hardening_manage_firewall` | `false` |
| `vps_hardening_allowed_tcp_ports` | `[]` |

Start on a disposable VM with console access and a snapshot. Keep an existing administrative SSH session open. First review the SSH changes:

```sh
ansible-playbook -i inventories/hosts.ini playbooks/vps.yml --check --diff
ansible-playbook -i inventories/hosts.ini playbooks/vps.yml
```

Add `--ask-become-pass` if sudo requires a password. After confirming the new SSH login works, enable the network policy (in this example, HTTPS is the only additional public service):

```sh
ansible-playbook -i inventories/hosts.ini playbooks/vps.yml \
  -e '{"vps_hardening_manage_firewall":true,"vps_hardening_allowed_tcp_ports":[443]}' --check --diff

ansible-playbook -i inventories/hosts.ini playbooks/vps.yml \
  -e '{"vps_hardening_manage_firewall":true,"vps_hardening_allowed_tcp_ports":[443]}'
```

Check mode does not reload services or verify new SSH connections. On a fresh install it also cannot preview UFW and Fail2ban configuration until their packages are present.

Keep the console available: a successful SSH check cannot guarantee that every client or service will remain accessible. Review existing UFW rules, provider firewalls and IPv6 connectivity before enabling it. There is no automatic firewall rollback. If access is lost, use the console to restore the previous firewall and SSH configuration. Verify the final rules with `sudo ufw status verbose`, the jail with `sudo fail2ban-client status sshd` and test a separate SSH connection.

## Development

From the repository root:

```sh
ansible-playbook -i inventories/hosts.example.ini playbooks/vps.yml --syntax-check
yamllint .
ansible-lint
```

These static checks do not replace testing on each target distribution.
