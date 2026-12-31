# Linux Infrastructure Operations & Incident Response Lab

I'm building this lab to get better at running Linux servers: finding out why things break, fixing them, securing them and automating the repetitive jobs.

It runs on VMware Fusion on my Mac, which also holds the Git repository and notes. Ubuntu is my main server, and I plan to use CentOS Stream 9 to test the same tasks on a second distribution.

**Where it's up to:** I've documented the starting setup and resolved two Linux incidents covering web server conflicts and locale configuration. Bash automation, monitoring and CentOS testing come next.

## Ubuntu server

| Component | Details |
|---|---|
| OS | Ubuntu 24.04.5 LTS (x86_64) |
| Kernel | 6.8.0-155-generic |
| Resources | 2 vCPUs, 4 GB RAM, 40 GB disk (LVM) |
| Network | Private VMware network, UFW firewall |

NGINX was already installed before I started, so I recorded it as part of the baseline.

## Done so far

### Environment baseline
I recorded the server's resources, storage, network, firewall rules and running services. I also checked SSH access, listening ports and that the firewall only allows SSH from approved sources.

[Read the baseline](docs/environment-baseline.md)

### INC-001: Apache and NGINX fighting over port 80
During a health check, I found that Apache2 wouldn't start. Using `systemctl`, `journalctl` and `ss`, I traced it to NGINX already listening on port 80.

I kept NGINX as the web server and disabled Apache2, which wasn't needed. After a reboot, NGINX was still running and returning HTTP 200, with no failed units. Closed on 26 December 2026.

[Incident report](incidents/INC-001-apache-nginx-port-conflict.md) · [Evidence](evidence/INC-001-apache-nginx-port-conflict/)

### INC-002: Linux Locale Configuration Failure

While practising Bash scripting on my CoderCo Ubuntu server, I encountered a locale warning caused by a missing `en_US.UTF-8` locale.

I identified the cause using `locale` and `locale -a`, generated the missing locale using `locale-gen`, and independently reproduced and validated the solution on my project Ubuntu server.

Closed on 30 December 2026, with successful follow-up verification on 31 December 2026.

[Incident report](incidents/INC-002-linux-locale-configuration.md) · [Evidence](evidence/INC-002-linux-locale-configuration/)



## Next
- A small Python app with a health endpoint, running as a non-root user behind NGINX
- Bash scripts for disk checks, service checks, backups and restore tests
- Scripts to create test accounts and lock them at offboarding
- Ansible to repeat the setup with `apt` and `dnf`
- Simple monitoring using `systemd`, `journalctl` and NGINX logs
- More incident drills: bad config, permissions, storage, DNS and backup recovery

## A note on publishing
This is a personal lab, not a production system. I check files and screenshots for passwords, keys, IPs, machine IDs and sensitive logs before publishing them.
