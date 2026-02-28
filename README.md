# The Watchtower

An Azure Sentinel detection lab with custom analytic rules mapped to MITRE ATT&CK. Identity-focused and Linux-focused detections, automated response playbooks via Logic Apps, and investigation workbooks built from real SOC experience.

This is not a collection of out-of-the-box rules. Every detection in this repo was written from scratch, mapped to a specific technique, and validated against a known-bad scenario. The Watchtower monitors The Fortress - the same M365, Azure, and Linux environment documented in the companion repository.

---

## Detection Philosophy

A detection that fires on everything is useless. A detection that never fires is worse. Every rule in this repo is evaluated against three questions before it gets committed:

1. What specific attacker behavior does this detect, and what is the MITRE technique?
2. What is the expected false positive rate in a normal environment, and how is it reduced?
3. What does an analyst need to investigate this alert - and does the rule surface that context automatically?

Rules that cannot answer all three questions do not get merged.

---

## Repository Structure

```
the-watchtower/
├── detections/              Custom analytic rules by domain
│   ├── identity/            Entra ID and M365 identity-based detections
│   ├── linux/               Ubuntu Server host-based detections
│   └── network/             Network-layer and Azure Firewall detections
├── playbooks/               Automated response via Logic Apps
│   ├── logic-apps/          ARM templates for each playbook
│   └── templates/           Reusable playbook components
├── workbooks/               Investigation and monitoring workbooks
├── analytics/               Supporting KQL queries and functions
│   ├── queries/             Standalone KQL for hunting and investigation
│   └── functions/           Saved KQL functions for reuse across rules
├── infrastructure/          Sentinel workspace deployment
│   ├── bicep/               Bicep templates for workspace and connectors
│   └── sentinel-config/     Data connector and settings configuration
└── docs/                    Architecture and decision records
    ├── architecture/
    └── decisions/
```

---

## Detection Coverage

### Identity Detections

These rules target credential-based attacks and privilege abuse in Entra ID and M365. Data source is the Microsoft Sentinel Entra ID connector pulling SigninLogs, AuditLogs, and IdentityProtectionLogs.

| Rule Name                          | MITRE Technique                        | Severity | Status  |
|------------------------------------|----------------------------------------|----------|---------|
| Impossible Travel Sign-In          | T1078 - Valid Accounts                 | High     | Planned |
| MFA Fatigue - Repeated MFA Prompts | T1621 - MFA Request Generation         | High     | Planned |
| Legacy Auth Sign-In Attempt        | T1078.004 - Cloud Accounts             | Medium   | Planned |
| Privileged Role Assigned Outside PIM | T1098 - Account Manipulation         | High     | Planned |
| Bulk User Account Deletion         | T1531 - Account Access Removal         | High     | Planned |
| New Admin Account Created          | T1136 - Create Account                 | Medium   | Planned |
| Guest Account Added to Privileged Group | T1098.003 - Additional Cloud Roles | High   | Planned |
| PIM Role Activated Outside Business Hours | T1078 - Valid Accounts          | Medium   | Planned |
| Sign-In From Anonymizing Proxy     | T1090 - Proxy                          | Medium   | Planned |
| Conditional Access Policy Modified | T1556 - Modify Authentication Process  | High     | Planned |

### Linux Detections

These rules target host-based attacker behavior on the Ubuntu Server node. Data source is the Azure Monitor Agent shipping Syslog and Auditd events to Log Analytics.

| Rule Name                          | MITRE Technique                        | Severity | Status  |
|------------------------------------|----------------------------------------|----------|---------|
| SSH Brute Force - Failed Logins    | T1110.001 - Password Guessing          | Medium   | Planned |
| SSH Login from New Source IP       | T1078 - Valid Accounts                 | Medium   | Planned |
| Cron Job Created or Modified       | T1053.003 - Cron                       | Medium   | Planned |
| Sudo Privilege Escalation          | T1548.003 - Sudo and Sudo Caching      | High     | Planned |
| New Local User Account Created     | T1136.001 - Local Account              | High     | Planned |
| SUID Binary Executed               | T1548.001 - Setuid and Setgid          | High     | Planned |
| Outbound Connection on Rare Port   | T1041 - Exfiltration Over C2 Channel   | Medium   | Planned |
| MySQL Auth Failure Spike           | T1110 - Brute Force                    | Medium   | Planned |
| File Modified in /etc              | T1565.001 - Stored Data Manipulation   | High     | Planned |
| AIDE Integrity Check Failure       | T1036 - Masquerading                   | High     | Planned |

### Network Detections

These rules target traffic anomalies at the hub firewall and NSG level. Data source is Azure Firewall logs and NSG flow logs forwarded to Log Analytics.

| Rule Name                           | MITRE Technique                       | Severity | Status  |
|-------------------------------------|---------------------------------------|----------|---------|
| Port Scan Detected from External IP | T1046 - Network Service Discovery     | Medium   | Planned |
| Denied Traffic Spike from Single IP | T1499 - Endpoint Denial of Service    | Medium   | Planned |
| Spoke-to-Spoke Traffic Bypass Attempt | T1599 - Network Boundary Bridging   | High     | Planned |
| Outbound Traffic to Known Bad IP    | T1071 - Application Layer Protocol    | High     | Planned |

---

## Rule Format

Every detection is written in KQL and stored as a `.yaml` file following the Microsoft Sentinel analytic rule schema. This allows rules to be deployed via ARM template or Bicep without manual portal configuration.

```yaml
# detections/identity/impossible-travel.yaml
name: Impossible Travel Sign-In
description: >
  Detects sign-ins from two geographically distant locations within a time
  window that makes physical travel impossible. Filters known VPN egress IPs
  and service accounts to reduce false positives.
severity: High
status: Planned
mitre:
  tactic: Initial Access
  technique: T1078
  subtechnique: T1078.004
requiredDataConnectors:
  - connectorId: AzureActiveDirectory
    dataTypes:
      - SigninLogs
queryFrequency: 1h
queryPeriod: 2h
query: |
  // TODO: Implement KQL query
triggerOperator: gt
triggerThreshold: 0
suppressionDuration: 5h
suppressionEnabled: false
```

---

## Playbooks

Automated response playbooks are built as Logic Apps and deployed via ARM template. Each playbook is triggered by a Sentinel incident and performs a defined response action.

| Playbook                          | Trigger                            | Action                                            | Status  |
|-----------------------------------|------------------------------------|---------------------------------------------------|---------|
| Disable-EntraUser                 | High severity identity incident    | Disable user account via Graph API                | Planned |
| Revoke-UserSessions               | MFA fatigue or impossible travel   | Revoke all refresh tokens via Graph API           | Planned |
| Notify-SOC-Teams                  | Any High or Critical incident      | Post incident summary to Teams channel            | Planned |
| Block-IP-Firewall                 | Outbound traffic to known bad IP   | Add deny rule to Azure Firewall policy            | Planned |
| Require-MFA-Reauthentication      | Suspicious sign-in                 | Trigger Conditional Access session control        | Planned |
| Capture-Linux-Snapshot            | High severity Linux incident       | Snapshot the Ubuntu VM disk for forensics         | Planned |

---

## Workbooks

Investigation workbooks built on Log Analytics for monitoring and alert triage. Each workbook is parameterized by time range and can be scoped to a specific user, host, or IP.

| Workbook                   | Purpose                                                                 | Status  |
|----------------------------|-------------------------------------------------------------------------|---------|
| Identity Risk Overview     | Sign-in risk scores, failed MFA, impossible travel events over time     | Planned |
| Privileged Access Activity | PIM activations, role assignments, admin actions in audit log           | Planned |
| Linux Host Activity        | SSH logins, sudo usage, cron changes, file integrity events             | Planned |
| Incident Response Timeline | Chronological view of all events related to a specific incident         | Planned |
| Detection Coverage Map     | MITRE ATT&CK matrix showing which techniques have active detections     | Planned |

---

## Data Sources

| Connector                        | Data Tables                                              | Status  |
|----------------------------------|----------------------------------------------------------|---------|
| Microsoft Entra ID               | SigninLogs, AuditLogs, AADNonInteractiveUserSignInLogs   | Planned |
| Microsoft 365 Defender           | OfficeActivity, EmailEvents, DeviceEvents                | Planned |
| Azure Activity                   | AzureActivity                                            | Planned |
| Azure Monitor Agent (Linux)      | Syslog, AuditdLinux                                      | Planned |
| Azure Firewall                   | AzureDiagnostics (firewall category)                     | Planned |
| Microsoft Defender for Cloud     | SecurityAlert, SecurityRecommendation                    | Planned |

---

## Infrastructure

The Sentinel workspace is deployed via Bicep. Data connectors are configured via Bicep and the Sentinel REST API. Workspace retention is set to 90 days hot, 180 days total.

| Component                       | Status  |
|---------------------------------|---------|
| Log Analytics Workspace         | Planned |
| Microsoft Sentinel enabled      | Planned |
| Entra ID connector              | Planned |
| Azure Monitor Agent (Linux)     | Planned |
| Azure Firewall log forwarding   | Planned |
| M365 Defender connector         | Planned |
| Analytic rules deployed via ARM | Planned |

---

## Analytics - KQL

Saved KQL functions in `analytics/functions/` are reused across multiple detection rules to reduce duplication and keep rule queries readable.

| Function                      | Purpose                                                          |
|-------------------------------|------------------------------------------------------------------|
| `fn_KnownVPNRanges()`         | Returns known VPN and corporate egress IP ranges for exclusion   |
| `fn_PrivilegedRoles()`        | Returns list of Entra ID roles treated as privileged for alerting|
| `fn_ServiceAccounts()`        | Returns list of service accounts excluded from behavioral rules  |
| `fn_BusinessHours()`          | Returns boolean for whether a timestamp falls in business hours  |

---

## Architectural Decision Records

| ADR                                    | Decision                                                     |
|----------------------------------------|--------------------------------------------------------------|
| ADR-001 - YAML Rule Format             | Store rules as YAML over ARM JSON for readability            |
| ADR-002 - Logic Apps over Azure Functions | Logic Apps for playbooks due to native Sentinel integration|
| ADR-003 - Shared Log Analytics Workspace | Single workspace shared with The Fortress over separate     |

---

## Build Status

| Component                        | Status  |
|----------------------------------|---------|
| Sentinel Workspace               | Planned |
| Data Connectors                  | Planned |
| Identity Detections (10 rules)   | Planned |
| Linux Detections (10 rules)      | Planned |
| Network Detections (4 rules)     | Planned |
| Response Playbooks (6)           | Planned |
| Investigation Workbooks (5)      | Planned |
| KQL Saved Functions              | Planned |
| Bicep IaC Deployment             | Planned |

---

## Related Projects

- [The Fortress](https://github.com/devonbookerr) - The M365 + Azure + Linux environment The Watchtower monitors
- [M365 Security Assessment Engine](https://github.com/devonbookerr) - Security posture scoring tool that feeds findings into the same Log Analytics workspace

---

*Built by [Devon Booker](https://linkedin.com/in/devonbookerr) - Security Analyst at Arctic Wolf Networks*
