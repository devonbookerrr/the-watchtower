# ADR-002: Logic Apps vs Azure Functions for Playbooks

**Date:** 2026 | **Status:** Accepted

## Context

Automated response playbooks need to trigger on Sentinel incidents and call Graph API and Azure APIs.

## Options Considered

1. **Azure Functions** - Flexible, code-first, any language. Native Sentinel trigger requires custom connector or manual HTTP webhook setup.
2. **Logic Apps** - Native Sentinel playbook integration. Built-in trigger, managed identity auth, no code for simple API calls.

## Decision

Logic Apps. The native Sentinel integration eliminates webhook setup overhead. The current playbook actions (disable user, revoke sessions, Teams notification) are well within Logic Apps capability without custom code.

## Consequences

- Sentinel triggers Logic Apps directly via automation rule - no custom connector needed
- Managed identity handles Graph API auth - no credential management in the playbook
- Complex conditional logic is harder in Logic Apps - acceptable for current scope
