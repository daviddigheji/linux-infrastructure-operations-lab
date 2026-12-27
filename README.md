```markdown
# Linux Infrastructure Operations & Incident Response Lab

## About

I built this lab to practise running Linux infrastructure. It runs on VMware Fusion with two virtual machines, Ubuntu and CentOS Stream 9.

The goal is to run a Linux service safely, then use it to practise fixing realistic faults, automate repetitive jobs and keep a record of how I investigate problems.

I'm planning a Python web service on Ubuntu with NGINX in front of it as a reverse proxy. `systemd` will manage the service, Bash will handle checks and backups, and Ansible will make the setup repeatable. I'll also add logging, monitoring, restore tests and incident reports. Once it works on Ubuntu, I'll repeat the setup and some of the Linux tasks on CentOS.

## Lab setup

- **Mac:** holds the Git repository and documentation
- **VMware Fusion:** runs the virtual machines
- **Ubuntu 24.04.5 LTS:** main build and test server
- **CentOS Stream 9:** used later to check compatibility

NGINX was already installed on the server before I started, so I've recorded it as the starting point rather than part of this project.

## What I plan to build

- **Web service:** a small Python app with a health endpoint, running under its own non-root account
- **Reverse proxy:** NGINX in front of the app
- **Bash scripts:** disk usage and service health checks, plus backups with restore testing
- **Account scripts:** add local test users, and lock lab accounts at offboarding while keeping their home directories
- **Ansible:** repeatable setup, starting with Ubuntu (`apt`) and then CentOS (`dnf`)
- **Monitoring and logs:** `systemd`, `journalctl`, NGINX logs and a simple health check, kept light because the Ubuntu VM has 2 vCPUs and 3.8 GiB of RAM
- **Incident drills:** service failures, broken NGINX config, permission errors, full disks, DNS or network faults, and recovery from backup

## How I'll check it works

I'll only report results I've actually seen.

| Check | What it shows |
|---|---|
| `nginx -t` | The NGINX config syntax is valid |
| `systemctl is-active` | The service is running |
| `curl` on the health endpoint | The app is responding |
| Disk test | The script warns at the set threshold |
| Restore test | Restored data matches the backup |
| User checks | Test accounts were created or locked correctly |
| Running the Ansible playbook twice | The second run changes nothing |

## Publishing note

I remove secrets, private IPs, machine IDs and raw logs before pushing anything here.
```

I left out your local folder path, as it shows your username. I also wrote "I built this lab" in the opening; change it to "I'm building" if it's still in progress, which the rest suggests. No rewrite can guarantee passing an AI detector, but adding a line or two about why you started it, or something that broke along the way, will make it sound most like you.