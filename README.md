# Linux Infrastructure Operations & Incident Response Lab

## Project

This project is designed to demonstrate Linux infrastructure operations in a virtual lab. I use VMware Fusion as the hypervisor, with two Linux distributions installed: Ubuntu and CentOS Stream 9.

**Plain-language idea:** I plan to build a Linux service that runs safely. The project will help me practise troubleshooting realistic faults, use scripting and automation to reduce repetitive work, and keep evidence of how I investigate and fix problems.

**Technical idea:** I plan to run a Python web service on Ubuntu, with NGINX configured as a reverse proxy in front of it. I will use `systemd` to manage the Python service, Bash for checks and backup tasks, and Ansible to repeat the setup. I will add logging, monitoring, backup and restore checks, and incident reports. After the Ubuntu setup works, I plan to repeat the service setup and selected Linux tasks on CentOS Stream 9.

## Lab design

- **Mac:** The Git repository and project documentation live here: `/Users/david/projects/linux-infrastructure-operations-lab`.
- **VMware Fusion:** Runs the Linux virtual machines.
- **Ubuntu 24.04.5 LTS VM:** Main build and test server.
- **CentOS Stream 9 VM:** Later compatibility extension.
- **GitHub:** I plan to add a remote copy later. I will remove secrets, private IPs, machine IDs and raw logs before publishing.

The NGINX service I have already checked was present before this project. I will document it as the starting baseline, not claim that this project installed it.

## Planned project components

- **Small web service:** A Python service running under a dedicated, non-root Linux account, with a health endpoint.
- **NGINX:** Configured as a reverse proxy in front of the Python service.
- **Bash scripts:** Check disk usage and service health; back up application data and verify that it can be restored.
- **Account scripts:** Add local test users and lock lab accounts during offboarding. Preserve the user’s home directory.
- **Ansible:** Repeat the Linux setup reliably. Start with Ubuntu, then account for Ubuntu’s `apt` and CentOS’s `dnf`.
- **Monitoring and logs:** Use `systemd`, `journalctl`, NGINX logs and a lightweight health check. Keep the first version lightweight because the Ubuntu VM has 2 vCPUs and 3.8 GiB RAM.
- **Incident drills:** Practise service failure, invalid NGINX configuration, permission errors, disk pressure, DNS or network problems, and backup recovery.

## What proves each part works

I will use observed results rather than inventing claims:

- `nginx -t` confirms that the NGINX configuration syntax is valid.
- `systemctl is-active` checks whether a service is running.
- `curl` to the application’s health endpoint checks that the application responds.
- A disk test checks that the script reports when usage reaches its configured threshold.
- A restore test checks that restored data matches the backup.
- User-management checks confirm that a test account was created or locked as intended.
- Running the Ansible playbook twice checks whether the second run leaves the system unchanged.