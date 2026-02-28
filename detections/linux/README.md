# Detections - Linux

Custom analytic rules targeting host-based attacker behavior on the Ubuntu Server node.

## Data Sources Required

- Azure Monitor Agent connector (Syslog, AuditdLinux)
- Auditd configured with CIS-recommended ruleset on the Ubuntu node

## Rules

| File                          | Rule Name                         | MITRE     | Severity |
|-------------------------------|-----------------------------------|-----------|----------|
| `ssh-brute-force.yaml`        | SSH Brute Force - Failed Login Spike | T1110.001 | Medium |
| `cron-persistence.yaml`       | Cron Job Created or Modified      | T1053.003 | Medium   |
| `sudo-escalation.yaml`        | Sudo Privilege Escalation         | T1548.003 | High     |
| `new-local-user.yaml`         | New Local User Account Created    | T1136.001 | High     |
| `aide-integrity-failure.yaml` | AIDE File Integrity Check Failure | T1036     | High     |

## Status: Planned
