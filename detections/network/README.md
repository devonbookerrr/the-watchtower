# Detections - Network

Custom analytic rules targeting traffic anomalies at the hub firewall and NSG level.

## Data Sources Required

- Azure Firewall diagnostic logs forwarded to Log Analytics
- Microsoft Threat Intelligence connector

## Rules

| File                    | Rule Name                              | MITRE | Severity |
|-------------------------|----------------------------------------|-------|----------|
| `port-scan.yaml`        | Port Scan Detected from External IP    | T1046 | Medium   |
| `outbound-bad-ip.yaml`  | Outbound Traffic to Known Malicious IP | T1071 | High     |

## Status: Planned
