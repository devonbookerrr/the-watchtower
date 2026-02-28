# Playbooks

Automated response Logic Apps deployed as ARM templates and triggered by Sentinel automation rules.

## Playbooks

| File                          | Name                  | Trigger                        | Action                              |
|-------------------------------|-----------------------|--------------------------------|-------------------------------------|
| `disable-entra-user.json`     | Disable Entra User    | High severity identity incident| Disable account via Graph API       |
| `revoke-user-sessions.json`   | Revoke User Sessions  | MFA fatigue or impossible travel| Revoke all refresh tokens via Graph |
| `notify-soc-teams.json`       | Notify SOC via Teams  | Any High or Critical incident  | Post adaptive card to Teams channel |

## Permissions Required

Each playbook uses a managed identity with the minimum Graph API permissions needed.

| Playbook              | Permission Required   |
|-----------------------|-----------------------|
| Disable Entra User    | User.ReadWrite.All    |
| Revoke User Sessions  | User.ReadWrite.All    |
| Notify SOC via Teams  | Teams webhook only    |

## Status: Planned
