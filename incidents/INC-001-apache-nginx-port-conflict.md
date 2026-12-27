# INC-001 — Apache and NGINX Port Conflict

## 1. Incident Overview

| Attribute | Details |
|---|---|
| Incident ID | INC-001 |
| Project | Linux Infrastructure Operations & Incident Response Lab |
| Environment | Personal Linux infrastructure lab |
| Date identified | 17 December 2026 |
| Remediation verified | 18 December 2026 |
| Operating system | Ubuntu 24.04.5 LTS |
| Hostname | platform-dev-ubuntu-01 |
| Virtualisation | VMware Fusion |
| Affected service | Apache2 |
| Incident category | Service availability and configuration conflict |
| Status | Resolved and Closed |
| Closure date | 26 December 2026 |

## 2. Incident Description

During a routine Linux system health assessment, Apache2 was identified as a failed systemd service.

Further investigation revealed that Apache2 and NGINX were both configured to use TCP port 80. NGINX was already listening on the port, preventing Apache2 from starting successfully.

## 3. Impact Assessment

- Apache2 was unable to start.
- The system reported a failed systemd service.
- Both web servers were configured to start automatically, creating a potential recurring configuration conflict.
- NGINX remained operational and responded successfully to local HTTP requests.
- No production systems or external customers were affected because this was a personal lab environment.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Ubuntu 24.04 LTS | Linux operating system |
| VMware Fusion | Virtualisation environment |
| systemctl | Service management and health checks |
| journalctl | System and service log analysis |
| ss | Network socket and port investigation |
| curl | HTTP service verification |
| grep | Filtering configuration files and logs |
| apache2ctl | Apache configuration inspection |
| nginx | Web server configuration validation |
| UFW | Host-based firewall |
| Git and GitHub | Version control and documentation |

## 5. Investigation and Diagnosis

### 5.1 Identify failed services

Command:

`systemctl --failed --no-pager`

The initial assessment identified Apache2 as a failed systemd service.

### 5.2 Investigate Apache service status

Commands:

`systemctl status apache2 --no-pager -l`

`sudo journalctl -u apache2 -n 30 --no-pager`

The Apache logs reported:

- Address already in use.
- Failure to bind to IPv4 and IPv6 addresses on port 80.
- No available listening sockets.

These messages indicated a network port conflict.

### 5.3 Identify port ownership

Command:

`sudo ss -tulpn`

The investigation confirmed that NGINX was already listening on TCP port 80.

### 5.4 Check service startup configuration

Command:

`systemctl is-enabled nginx apache2`

Both NGINX and Apache2 were enabled to start automatically.

### 5.5 Review Apache configuration and dependencies

Commands:

`ls -l /etc/apache2/sites-enabled/`

`sudo apache2ctl -S`

`systemctl list-dependencies --reverse apache2.service`

The inspection identified the default Apache virtual host and no additional reverse dependencies in the displayed systemd dependency list.

No required Apache workload was identified within the lab.

## 6. Root Cause Analysis

The root cause was a conflicting web server configuration.

Both Apache2 and NGINX were configured to listen on TCP port 80. NGINX had successfully acquired the port, preventing Apache2 from binding to the same listening addresses.

The Apache ServerName warning was also observed but was not the primary cause of the service failure.

## 7. Remediation

NGINX was retained as the primary web server for the lab.

The unnecessary Apache2 service was disabled and stopped.

Commands:

`sudo systemctl disable --now apache2`

`sudo systemctl reset-failed apache2`

The NGINX configuration was validated using:

`sudo nginx -t`

The configuration syntax test completed successfully.

## 8. Post-Remediation Verification

| Verification | Result |
|---|---|
| NGINX startup configuration | Enabled |
| Apache2 startup configuration | Disabled |
| NGINX service status | Active |
| Apache2 service status | Inactive |
| Failed systemd units | 0 |
| NGINX configuration test | Successful |
| Local HTTP response | HTTP 200 OK |
| Reboot verification | Pending | Passed — 26 December 2026 |

Verification commands:

`systemctl is-enabled nginx apache2`

`systemctl is-active nginx apache2`

`systemctl --failed --no-pager`

`sudo ss -ltnp 'sport = :80'`

`curl -I http://127.0.0.1`

The results confirmed that NGINX remained operational and the failed Apache2 service condition had been cleared.

## 9. Supporting Evidence

- [Linux environment](../evidence/INC-001-apache-nginx-port-conflict/01-linux-environment.png)
- [Apache failure logs](../evidence/INC-001-apache-nginx-port-conflict/02-apache-failure-logs.png)
- [Port 80 investigation](../evidence/INC-001-apache-nginx-port-conflict/03-port-80-investigation.png)
- [Service status](../evidence/INC-001-apache-nginx-port-conflict/04-service-status.png)
- [NGINX configuration validation](../evidence/INC-001-apache-nginx-port-conflict/05-nginx-validation.png)
- [Incident recovery](../evidence/INC-001-apache-nginx-port-conflict/06-incident-recovery.png)

- [Post-reboot verification](../evidence/INC-001-apache-nginx-port-conflict/07-post-reboot-http-verification.png)
- [SSH socket verification](../evidence/INC-001-apache-nginx-port-conflict/08-ssh-socket-verification.png)
    

## 10. Lessons Learned

- Multiple services cannot independently bind to the same IP address and TCP port under normal web server configurations.
- An enabled service is not necessarily an active service.
- System logs provide essential evidence for identifying root causes.
- Service dependencies and workload requirements should be reviewed before disabling services.
- Configuration validation and post-remediation testing are essential.
- Incident documentation supports knowledge sharing and future troubleshooting.

## 11. Preventive Actions

- Review listening ports before deploying additional web services.
- Maintain an inventory of enabled systemd services.
- Implement automated service health checks using Bash and systemd timers.
- Document web server configurations and service dependencies.
- Reboot verification completed successfully on 26 December 2026.
- Consider configuring NGINX as a reverse proxy for Apache on a separate backend port in a future lab exercise.

## 12. Final Outcome

The Apache2 service failure was successfully remediated. NGINX remained active, the system reported zero failed systemd units, and local HTTP requests returned HTTP 200 OK.

This incident demonstrated practical Linux administration, network troubleshooting, root-cause analysis, incident ownership and technical documentation.

Post-reboot verification confirmed that NGINX remained active, Apache2 remained disabled and inactive, zero failed systemd units were reported, and local HTTP requests returned HTTP 200 OK.

The incident was resolved and closed on 26 December 2026.