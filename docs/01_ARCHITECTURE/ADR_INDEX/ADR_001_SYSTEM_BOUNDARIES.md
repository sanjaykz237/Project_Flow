# ADR-001: System Boundaries

## Status
Accepted

## Context
Project Flow (AI-OS) consists of core platform services, AI orchestration, data services, user interfaces, and integrations with external providers. Clear system boundaries are required to improve security, ownership, maintainability, and independent evolution.

## Decision
The platform boundary ends at the API Gateway and Integration Layer. External systems interact only through documented APIs, MCP integrations, webhooks, or messaging interfaces. Internal services communicate through authenticated service-to-service channels.

## Consequences
- Stronger security isolation
- Clear ownership of platform capabilities
- Easier scaling and maintenance
- Controlled integration surface