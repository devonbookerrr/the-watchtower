# ADR-001: YAML Rule Format vs ARM JSON

**Date:** 2026 | **Status:** Accepted

## Context

Analytic rules need to be stored in version control in a format that is reviewable and maintainable.

## Options Considered

1. **ARM JSON export** - Direct portal export. Verbose and hard to diff. Accurate deployment representation.
2. **YAML with custom schema** - Human readable, easy to review in PRs, maps clearly to Sentinel rule properties. Requires conversion before deployment.
3. **Bicep** - Supports Sentinel rules but tooling is immature and documentation is sparse.

## Decision

YAML modeled on the Microsoft Sentinel GitHub community repository format. Conversion to ARM JSON for deployment is handled by a script in `infrastructure/`.

## Consequences

- Rules are readable and reviewable without decoding ARM JSON
- Requires a YAML-to-ARM conversion step in the deployment process
- Consistent with the format used by the broader Sentinel community
