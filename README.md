# Ansible Linux Server Security Hardening & Automation

[![Ansible Version](https://img.shields.io/badge/ansible->=2.15.0-blue.svg)](https://www.ansible.com/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Automated infrastructure management and CIS security hardening playbooks for enterprise Linux servers. Maintained by **Atul Vyas**.

## Architecture & Roles
- **`roles/common`**: Installs baseline packages (`curl`, `htop`, `chrony`) and updates repository caches.
- **`roles/security`**: Enforces SSH hardening (root login disabled, mandatory key auth), configures UFW firewall, Fail2ban intrusion prevention, and kernel `sysctl` security parameters.
- **`roles/nginx`**: Provisions Nginx reverse proxy with security headers (`X-Frame-Options`, `X-XSS-Protection`).

## Deployment Execution
```bash
# Dry-run Syntax Check
ansible-playbook site.yml --syntax-check

# Dry-run Execution (Check Mode)
ansible-playbook site.yml -i inventory/hosts.ini --check --diff

# Execute Full Playbook Provisioning
ansible-playbook site.yml -i inventory/hosts.ini --ask-vault-pass
```
