# AuditFlow Architecture (overview)

This document summarizes the high-level architecture:

- Microservices: engagements, tabs, reviews, attachments, events, auth
- Data: SQL Server for metadata, Azure Blob Storage for attachments, Azure Service Bus for messaging
- Real-time: SSE or SignalR via EventsService
- Security: OAuth2/ST S + JWT with role claims (Auditor, Co-Auditor, Reviewer, Viewer)

See the PRD for detailed requirements. This repo contains project scaffolding and infra templates.