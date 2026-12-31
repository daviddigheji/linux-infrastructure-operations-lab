# INC-002 — Linux Locale Configuration Failure
## 1. Incident Overview

| Attribute | Details |
|---|---|
| Incident ID | INC-002 |
| Date identified | 30 December 2026 |
| Original incident server | coderco-linux-01 |
| Original operating system | Ubuntu 24.04.3 LTS |
| Validation server | platform-dev-ubuntu-01 |
| Validation operating system | Ubuntu 24.04.5 LTS |
| Environment | VMware Fusion |
| Remote access | SSH |
| Affected component | Bash and system locale configuration |
| Incident category | Operating system configuration |
| Status | Resolved and closed |
| Closure date | 30 December 2026 |

## 2. Incident Description

While practising Bash scripting on Ubuntu, I encountered a locale warning when executing a simple greeting script.

```bash
./greet.sh
```

The system returned:

```text
/bin/bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
Hello World
```

The script executed successfully, but the warning indicated an inconsistent operating system locale configuration.

## 3. Impact Assessment

- Bash generated locale warnings during script execution.
- Locale-dependent functions such as sorting, currency formatting and language settings could behave unexpectedly.
- The greeting script remained functional.
- No production systems or external customers were affected.

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Ubuntu 24.04.3 LTS | Operating system |
| VMware Fusion | Virtualisation |
| Bash | Script execution |
| Zsh | Interactive shell |
| SSH | Remote server administration |
| Vim | Script editing |
| locale | Locale configuration investigation |
| locale-gen | Locale generation |
| grep | Configuration file inspection |

## 5. Investigation and Diagnosis

### 5.1 Examine the current locale

```bash
locale
```

The default system language was configured as British English:

```text
LANG=en_GB.UTF-8
```

However, the global locale override was configured as American English:

```text
LC_ALL=en_US.UTF-8
```

### 5.2 Examine installed locales

```bash
locale -a
```

The available locales were:

```text
C
C.utf8
POSIX
en_GB.utf8
```

This confirmed that the requested American English locale was unavailable.

### 5.3 Apply temporary remediation

```bash
unset LC_ALL
./greet.sh
```

The script executed without warnings. However, further investigation using `locale` revealed that individual locale categories still referenced American English.

### 5.4 Investigate configuration files

```bash
grep -n 'LC_ALL' ~/.zshrc ~/.bashrc ~/.profile /etc/environment /etc/default/locale 2>/dev/null
```

No matching configuration was returned from the files searched.

### 5.5 Verify the operating environment

```bash
cat /etc/os-release
echo "$SSH_CONNECTION"
```

The results confirmed that the system was running Ubuntu 24.04.3 LTS and was being administered through SSH.

## 6. Root-Cause Analysis

The root cause was a mismatch between the requested locale settings and the locales installed on the Ubuntu server.

The environment requested `en_US.UTF-8`, but only the British English UTF-8 locale was available.

SSH locale forwarding was identified as a possible source of the conflicting settings, but this was not conclusively verified.

The issue was unrelated to Bash script permissions after the script's shebang had been corrected.

## 7. Remediation

I generated the missing American English locale while retaining British English as the default system language.

```bash
sudo locale-gen en_US.UTF-8
```

The operation completed successfully:

```text
Generating locales (this might take a while)...
  en_US.UTF-8... done
Generation complete.
```

## 8. Post-Remediation Verification

```bash
locale -a
locale
./greet.sh
```

| Verification | Result |
|---|---|
| British English locale available | Passed |
| American English locale available | Passed |
| Locale configuration warnings | None observed |
| Bash script execution | Successful |
| Expected script output | Hello World |
| SSH reconnection verification | Passed |

## 9. Supporting Evidence

- [05 - CoderCo SSH reconnection verification](../evidence/INC-002-linux-locale-configuration/05-coderco-ssh-reconnection-verification.png)
- [06 - Platform server locale baseline](../evidence/INC-002-linux-locale-configuration/06-platform-server-locale-baseline.png)
- [07 - Controlled locale failure](../evidence/INC-002-linux-locale-configuration/07-controlled-locale-failure.png)
- [08 - Platform server locale remediation](../evidence/INC-002-linux-locale-configuration/08-platform-server-locale-remediation.png)
- [09 - Platform server remediation verification](../evidence/INC-002-linux-locale-configuration/09-platform-server-remediation-verification.png)

## 10. Lessons Learned

- Environment variables influence application and shell behaviour.
- `LC_ALL` overrides individual locale settings.
- A script can execute successfully while still reporting operating system configuration warnings.
- Troubleshooting should distinguish application errors from environmental configuration problems.
- Temporary remediation should be followed by a persistent configuration fix and verification.

## 11. Preventive Actions

- Include locale validation in Linux server baseline assessments.
- Verify required locales when provisioning new servers.
- Review SSH client and server locale-forwarding configurations.
- Consider managing required locale packages and configuration through Ansible in future infrastructure automation.

## 12. Final Outcome

The original locale configuration issue on `coderco-linux-01` was resolved by generating the missing `en_US.UTF-8` locale.

The issue was subsequently reproduced in a controlled test on `platform-dev-ubuntu-01`, where the same remediation was successfully applied.

Both Ubuntu environments produced the expected output without locale warnings.

Follow-up verification on 31 December 2026 confirmed that the remediation remained effective on the project server.

No production systems were affected.

**Incident status:** Resolved and closed.
