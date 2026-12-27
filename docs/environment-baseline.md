
# Linux Infrastructure Environment Baseline

## 1. Overview

- Project: Linux Infrastructure Operations & Incident Response Lab
- Environment: Personal infrastructure lab
- Hostname: platform-dev-ubuntu-01
- Assessment date: 26 December 2026
- Purpose: Linux administration, troubleshooting, security and automation

## 2. Operating System

| Component | Configuration |
|---|---|
| Distribution | Ubuntu 24.04.5 LTS |
| Codename | Noble Numbat |
| Kernel | 6.8.0-155-generic |
| Architecture | x86_64 |

## 3. Virtualisation and Resources

| Component | Configuration |
|---|---|
| Hypervisor | VMware Fusion |
| CPU | 2 vCPUs |
| Memory | 4 GB allocated |
| Swap | 3.8 GiB |
| Virtual disk | 40 GB |
| Root filesystem | 19 GB |
| Storage management | LVM |
| Root disk utilisation | 42% |

## 4. Network Configuration

- Network interface: ens33
- IP assignment: DHCP
- Network: Private VMware network
- DNS resolver: systemd-resolved
- Default gateway: VMware virtual gateway

## 5. Security Configuration

- UFW firewall: Active
- Default incoming policy: Deny
- Default outgoing policy: Allow
- SSH port: TCP 22
- SSH access restricted to the designated management host
- SSH socket activation: Enabled and active

## 6. Service Inventory

| Service | Status | Purpose |
|---|---|---|
| SSH | Active | Remote administration |
| NGINX | Active | HTTP web service |
| Apache2 | Inactive and disabled | Alternative web server |
| systemd-resolved | Active | DNS resolution |
| systemd-networkd | Active | Network management |
| systemd-journald | Active | System logging |
| open-vm-tools | Active | VMware integration |
| cron | Active | Scheduled tasks |

## 7. System Health Assessment

| Check | Result |
|---|---|
| Failed systemd units | 0 |
| Local HTTP response | HTTP 200 OK |
| NGINX version | 1.24.0 |
| Available memory | 3.3 GiB |
| Swap utilisation | 0 bytes |
| Root disk utilisation | 42% |
| Reboot verification | Passed |

## 8. Verification Commands

- cat /etc/os-release
- uname -r
- lscpu
- free -h
- lsblk
- df -h
- ip -br addr
- ip route
- resolvectl status
- sudo ufw status verbose
- sudo ss -tulpn
- systemctl --failed --no-pager
- systemctl is-active ssh.socket
- curl -I http://127.0.0.1

## 9. Planned Improvements

- Automate system health assessments using Bash.
- Implement scheduled service monitoring.
- Automate backup and recovery verification.
- Introduce Ansible configuration management.
- Review available security updates.
- Investigate the earlier VM soft lockup separately.

## 10. Conclusion

The server passed its post-reboot service health checks.
NGINX responded successfully to local HTTP requests, SSH
remained operational, and no failed systemd units were reported.
