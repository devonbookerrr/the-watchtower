# ADR-003: Shared Log Analytics Workspace vs Dedicated Watchtower Workspace

**Date:** 2026 | **Status:** Accepted

## Context

The Watchtower needs a Log Analytics workspace. The Fortress already has a central workspace for Azure resource diagnostics.

## Options Considered

1. **Dedicated Watchtower workspace** - Clean separation. Requires cross-workspace queries to correlate Sentinel alerts with Fortress diagnostics.
2. **Shared Fortress workspace** - All logs in one place. Simpler correlation. One billing scope.

## Decision

Shared workspace. Enabling Sentinel on the existing Fortress workspace means all Azure diagnostics, Linux agent logs, and Sentinel data are immediately available for correlation in a single query context.

## Consequences

- All log sources queryable from a single KQL context - no cross-workspace joins needed
- Single workspace for retention settings and cost management
- If separation is needed later, Sentinel can be moved to a new workspace with log forwarding
