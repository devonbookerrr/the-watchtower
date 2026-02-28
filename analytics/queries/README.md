# Analytics - Hunting Queries

Standalone KQL for threat hunting and investigation. Not scheduled as analytic rules - run on demand.

## Planned Queries

| File                                  | Purpose                                                     |
|---------------------------------------|-------------------------------------------------------------|
| `hunt-dormant-admin-accounts.kql`     | Admin accounts with no sign-in in 90+ days                 |
| `hunt-new-oauth-consent-grants.kql`   | New OAuth app consent grants in the last 30 days            |
| `hunt-linux-outbound-connections.kql` | All unique outbound connections from the Ubuntu node        |
| `hunt-pim-activation-history.kql`     | Full PIM activation history with justifications per role    |
| `hunt-failed-mfa-by-location.kql`     | Failed MFA events grouped by country over 7 days            |

## Status: Planned
