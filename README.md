# Ansible Server Hardening

Ansible playbook for baseline Linux server security hardening.

## What it does

- Updates all packages
- Installs security tools (fail2ban, ufw, unattended-upgrades)
- Hardens SSH configuration (disables root login, password auth)
- Configures firewall (UFW)
- Enables automatic security updates

## Usage

```bash
# Run against single host
ansible-playbook -i "host.example.com," hardening.yml

# Run against inventory
ansible-playbook -i inventory.ini hardening.yml

# Check mode (dry run)
ansible-playbook -i inventory.ini hardening.yml --check
```

## Requirements

- Ansible 2.9+
- Target: Ubuntu/Debian servers
- SSH key-based access already configured

⚠️ **Warning:** Test in non-production first! This disables password authentication.

## Customization

Edit variables in playbook:
```yaml
vars:
  ssh_port: 22
  allowed_users: []
```

Perfect for initial server setup! 🔒
