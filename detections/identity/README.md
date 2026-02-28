# Detections - Identity

Custom analytic rules targeting credential-based attacks and privilege abuse in Entra ID and M365.

## Data Sources Required

- Microsoft Entra ID connector (SigninLogs, AuditLogs, AADNonInteractiveUserSignInLogs)
- Microsoft 365 Defender connector (OfficeActivity)

## Rules

| File                                 | Rule Name                              | MITRE   | Severity |
|--------------------------------------|----------------------------------------|---------|----------|
| `impossible-travel.yaml`             | Impossible Travel Sign-In              | T1078   | High     |
| `mfa-fatigue.yaml`                   | MFA Fatigue - Repeated MFA Prompts     | T1621   | High     |
| `legacy-auth-signin.yaml`            | Legacy Authentication Sign-In Attempt  | T1078.4 | Medium   |
| `privileged-role-outside-pim.yaml`   | Privileged Role Assigned Outside PIM   | T1098   | High     |
| `ca-policy-modified.yaml`            | Conditional Access Policy Modified     | T1556   | High     |

## Status: Planned
