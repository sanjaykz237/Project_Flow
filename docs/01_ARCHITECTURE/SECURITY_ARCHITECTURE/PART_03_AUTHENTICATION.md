# Security Architecture - Part 03: Authentication

## Purpose
This document defines authentication mechanisms for users, services, APIs, and automation.

## Supported Methods
- OAuth 2.0
- OpenID Connect
- JWT
- MFA
- API Keys (where appropriate)
- Mutual TLS for service-to-service communication

## Authentication Flow
Client -> Identity Provider -> Token Validation -> API Gateway -> Services