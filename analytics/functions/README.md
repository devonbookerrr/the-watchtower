# Analytics - KQL Saved Functions

Reusable KQL functions referenced across multiple detection rules. Update once, all referencing rules benefit.

## Functions

| File                         | Function                | Purpose                                              |
|------------------------------|-------------------------|------------------------------------------------------|
| `fn_KnownVPNRanges.kql`      | `fn_KnownVPNRanges()`   | Known VPN/egress IPs excluded from behavioral rules  |
| `fn_PrivilegedRoles.kql`     | `fn_PrivilegedRoles()`  | Entra ID roles treated as privileged for alerting    |
| `fn_ServiceAccounts.kql`     | `fn_ServiceAccounts()`  | Service account UPNs excluded from behavioral rules  |
| `fn_BusinessHours.kql`       | `fn_BusinessHours()`    | Boolean for whether a timestamp is in business hours |

## Deployment

Functions are saved in the Log Analytics workspace. Once saved, they are callable by name in any KQL query or analytic rule within the same workspace.

## Status: Planned
