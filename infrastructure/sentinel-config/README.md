# Infrastructure - Sentinel Configuration

Data connector configuration and Sentinel workspace settings.

## Data Connectors

| Connector                  | Data Types                                             | Status  |
|----------------------------|--------------------------------------------------------|---------|
| Microsoft Entra ID         | SigninLogs, AuditLogs, AADNonInteractiveUserSignInLogs | Planned |
| Microsoft 365 Defender     | OfficeActivity, EmailEvents, DeviceEvents              | Planned |
| Azure Activity             | AzureActivity                                          | Planned |
| Azure Monitor Agent        | Syslog, AuditdLinux                                    | Planned |
| Azure Firewall             | AzureDiagnostics (firewall category)                   | Planned |
| Defender for Cloud         | SecurityAlert, SecurityRecommendation                  | Planned |

## Rule Deployment

All analytic rules in `detections/` are deployed via ARM template or Sentinel REST API. No rules are manually configured in the portal.

## Status: Planned
