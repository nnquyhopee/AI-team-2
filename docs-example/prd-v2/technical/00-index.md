# Technical Documentation - Index

## Berth Management PRD v2.0 - Technical Specification

---

## Documents

1. **[System Architecture](01-architecture.md)**
   - AWS infrastructure
   - Tech stack
   - Deployment model
   - Scalability

2. **[Data Model](02-data-model.md)**
   - PostgreSQL schema
   - Entity relationships
   - Indexes and partitioning

3. **[API Specification](03-api-specification.md)**
   - REST API endpoints
   - Request/response formats
   - Authentication

4. **[Integrations](04-integrations.md)**
   - WMS integration
   - Hardware APIs
   - External services

5. **[Security](05-security.md)**
   - Authentication (JWT)
   - Authorization (RBAC)
   - Multi-tenancy (RLS)

6. **[Non-Functional Requirements](06-nfr.md)**
   - Performance
   - Availability
   - Scalability
   - Security compliance

7. **[UI Requirements](07-ui-requirements.md)**
   - Design system
   - Responsive layouts
   - Accessibility

8. **[Deployment](08-deployment.md)**
   - CI/CD pipeline
   - Environment setup
   - Monitoring

---

## Quick Reference

| Aspect    | Technology                   |
| --------- | ---------------------------- |
| Frontend  | React 18, TypeScript, MUI v7 |
| Backend   | NestJS, TypeScript           |
| Database  | PostgreSQL 16                |
| Cache     | Redis 7                      |
| Cloud     | AWS (ECS, RDS, ElastiCache)  |
| Real-time | Socket.io                    |
| Queue     | BullMQ                       |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         CloudFront (CDN)                        │
└──────────────────────────────┬──────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                        Application Load Balancer                 │
│                        (WAF + Rate Limiting)                    │
└───────────────────┬─────────────────────────┬───────────────────┘
                    │                         │
     ┌──────────────▼──────────┐   ┌─────────▼──────────────┐
     │     ECS Fargate         │   │    ECS Fargate         │
     │   (API + WebSocket)     │   │   (Background Jobs)    │
     └──────────────┬──────────┘   └─────────┬──────────────┘
                    │                         │
     ┌──────────────▼─────────────────────────▼──────────────┐
     │                    VPC Private Subnet                  │
     │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
     │  │ Aurora      │  │ ElastiCache │  │ S3          │   │
     │  │ PostgreSQL  │  │ Redis       │  │ Storage     │   │
     │  └─────────────┘  └─────────────┘  └─────────────┘   │
     └────────────────────────────────────────────────────────┘
```
