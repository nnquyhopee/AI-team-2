# Non-Functional Requirements (NFR)

[Back: Security](05-security.md) | [Index](00-index.md) | [Next: UI Requirements](07-ui-requirements.md)

---

## Overview

This document defines the non-functional requirements for Berth Management, covering performance, availability, scalability, reliability, and security specifications.

---

## Performance Requirements

### Response Time

| Operation           | Target (P95) | Target (P99) | Max   |
| ------------------- | ------------ | ------------ | ----- |
| API Read            | < 200ms      | < 500ms      | 1s    |
| API Write           | < 500ms      | < 1s         | 2s    |
| Page Load (initial) | < 2s         | < 3s         | 5s    |
| Page Load (cached)  | < 500ms      | < 1s         | 2s    |
| WebSocket message   | < 100ms      | < 200ms      | 500ms |
| Search/filter       | < 500ms      | < 1s         | 2s    |
| Report generation   | < 5s         | < 10s        | 30s   |
| File upload (10MB)  | < 5s         | < 10s        | 30s   |

### Throughput

| Metric                | Target | Peak   |
| --------------------- | ------ | ------ |
| API requests/sec      | 1,000  | 5,000  |
| WebSocket connections | 10,000 | 50,000 |
| Concurrent check-ins  | 100    | 500    |
| Background jobs/min   | 1,000  | 5,000  |
| Database queries/sec  | 5,000  | 20,000 |

### Capacity

| Resource             | Standard | Enterprise |
| -------------------- | -------- | ---------- |
| Organizations        | 1,000    | 10,000     |
| Users per org        | 500      | 5,000      |
| Warehouses per org   | 50       | 500        |
| Reservations/day/org | 1,000    | 10,000     |
| Total reservations   | 100M     | 1B         |
| File storage/org     | 100GB    | 1TB        |

---

## Availability Requirements

### Uptime

| Tier         | Uptime | Downtime/month | Downtime/year |
| ------------ | ------ | -------------- | ------------- |
| Standard     | 99.5%  | 3.6 hours      | 43.8 hours    |
| Professional | 99.9%  | 43.8 min       | 8.76 hours    |
| Enterprise   | 99.95% | 21.9 min       | 4.38 hours    |

### Service Level Agreement (SLA)

**Availability Commitment**: 99.9% (monthly)

**Calculation**:

```
Availability = (Total Minutes - Downtime Minutes) / Total Minutes × 100

Monthly minutes = 43,200 (30 days)
99.9% = max 43.2 minutes downtime/month
```

**Exclusions**:

- Scheduled maintenance (with 48h notice)
- Force majeure events
- Customer-caused outages
- Third-party service failures

**Credits**:
| Availability | Credit |
|--------------|--------|
| 99.0% - 99.9% | 10% |
| 95.0% - 99.0% | 25% |
| < 95.0% | 50% |

### Maintenance Windows

| Type          | Duration  | Frequency | Notice      |
| ------------- | --------- | --------- | ----------- |
| Routine       | 30 min    | Weekly    | 48 hours    |
| Major upgrade | 2 hours   | Quarterly | 1 week      |
| Emergency     | As needed | As needed | Best effort |

**Preferred Window**: Sunday 02:00-06:00 JST

---

## Reliability Requirements

### Disaster Recovery

| Metric                         | Target                 |
| ------------------------------ | ---------------------- |
| Recovery Time Objective (RTO)  | < 1 hour               |
| Recovery Point Objective (RPO) | < 5 minutes            |
| Backup frequency               | Continuous (streaming) |
| Backup retention               | 30 days                |
| Cross-region backup            | ap-northeast-3 (Osaka) |

### Fault Tolerance

| Component           | Redundancy    | Failover Time |
| ------------------- | ------------- | ------------- |
| Application servers | Multi-AZ (2+) | < 30 seconds  |
| Database (Aurora)   | Multi-AZ      | < 30 seconds  |
| Cache (Redis)       | Cluster mode  | < 10 seconds  |
| Load balancer       | Multi-AZ      | Automatic     |
| DNS (Route 53)      | Global        | < 60 seconds  |

### Data Durability

| Storage | Durability            |
| ------- | --------------------- |
| S3      | 99.999999999% (11 9s) |
| Aurora  | 99.99%                |
| Backups | 99.999999999% (S3)    |

---

## Scalability Requirements

### Horizontal Scaling

| Component            | Min | Default | Max | Scale Trigger      |
| -------------------- | --- | ------- | --- | ------------------ |
| API containers       | 2   | 4       | 20  | CPU > 70%          |
| WebSocket containers | 2   | 4       | 20  | Connections > 1000 |
| Worker containers    | 1   | 2       | 10  | Queue > 100        |

### Vertical Scaling

| Component         | Size            | Can Scale To      |
| ----------------- | --------------- | ----------------- |
| Database (Aurora) | db.r6g.large    | db.r6g.16xlarge   |
| Redis             | cache.r6g.large | cache.r6g.4xlarge |
| ECS tasks         | 1 vCPU, 2GB     | 4 vCPU, 8GB       |

### Database Scaling

| Strategy           | When                 | Implementation   |
| ------------------ | -------------------- | ---------------- |
| Read replicas      | Read-heavy analytics | Add 1-3 replicas |
| Connection pooling | Connection limits    | PgBouncer        |
| Table partitioning | > 10M reservations   | By month         |
| Sharding           | Multi-region         | By organization  |

---

## Security Requirements

### Authentication

| Requirement      | Specification                     |
| ---------------- | --------------------------------- |
| Password hashing | bcrypt (12 rounds)                |
| Token algorithm  | RS256 (RSA)                       |
| Token expiry     | 1 hour (access), 7 days (refresh) |
| Session timeout  | 24 hours inactivity               |
| MFA support      | TOTP, SMS                         |
| Account lockout  | 5 failures, 15 min lock           |

### Authorization

| Requirement       | Specification        |
| ----------------- | -------------------- |
| Access control    | RBAC (7 roles)       |
| Data isolation    | PostgreSQL RLS       |
| API authorization | JWT + permissions    |
| Audit logging     | All write operations |

### Encryption

| Data State   | Algorithm | Key Size |
| ------------ | --------- | -------- |
| At rest (DB) | AES-256   | 256-bit  |
| At rest (S3) | AES-256   | 256-bit  |
| In transit   | TLS 1.3   | 256-bit  |
| Backups      | AES-256   | 256-bit  |

### Compliance

| Standard     | Requirement              |
| ------------ | ------------------------ |
| OWASP Top 10 | Full compliance          |
| GDPR         | Data handling procedures |
| SOC 2        | Planned (Year 2)         |
| ISO 27001    | Planned (Year 2)         |

---

## Monitoring Requirements

### Metrics Collection

| Metric Type    | Granularity | Retention |
| -------------- | ----------- | --------- |
| Infrastructure | 1 minute    | 15 days   |
| Application    | 1 minute    | 30 days   |
| Business       | 15 minutes  | 1 year    |
| Logs           | Real-time   | 30 days   |
| Traces         | Real-time   | 7 days    |

### Alerting Thresholds

| Metric              | Warning | Critical |
| ------------------- | ------- | -------- |
| CPU utilization     | > 70%   | > 90%    |
| Memory utilization  | > 75%   | > 90%    |
| Disk utilization    | > 70%   | > 85%    |
| Response time (P95) | > 500ms | > 1s     |
| Error rate          | > 1%    | > 5%     |
| Queue depth         | > 50    | > 100    |
| DB connections      | > 80%   | > 95%    |

### Alert Response

| Severity      | Response Time | Escalation |
| ------------- | ------------- | ---------- |
| Critical (P1) | 15 min        | Immediate  |
| Major (P2)    | 1 hour        | 4 hours    |
| Minor (P3)    | 4 hours       | 24 hours   |
| Low (P4)      | 24 hours      | Roadmap    |

---

## Operational Requirements

### Deployment

| Requirement          | Specification |
| -------------------- | ------------- |
| Deployment frequency | Multiple/day  |
| Deployment method    | Blue-green    |
| Rollback time        | < 5 minutes   |
| Zero-downtime        | Required      |
| Feature flags        | Supported     |

### Backup & Recovery

| Requirement            | Specification                   |
| ---------------------- | ------------------------------- |
| Backup type            | Continuous (Aurora), Daily (S3) |
| Point-in-time recovery | 35 days                         |
| Backup testing         | Monthly                         |
| Recovery testing       | Quarterly                       |
| Backup encryption      | AES-256                         |

### Logging

| Log Type    | Destination         | Retention |
| ----------- | ------------------- | --------- |
| Application | CloudWatch          | 30 days   |
| Access      | CloudWatch          | 90 days   |
| Audit       | CloudWatch + S3     | 1 year    |
| Error       | CloudWatch + Sentry | 30 days   |

---

## Network Requirements

### Latency

| Route             | Target | Max  |
| ----------------- | ------ | ---- |
| User → CloudFront | < 20ms | 50ms |
| CloudFront → ALB  | < 5ms  | 20ms |
| ALB → App         | < 1ms  | 5ms  |
| App → DB          | < 2ms  | 10ms |
| App → Redis       | < 1ms  | 5ms  |

### Bandwidth

| Component   | Minimum   | Burst     |
| ----------- | --------- | --------- |
| ALB         | 1 Gbps    | 10 Gbps   |
| NAT Gateway | 5 Gbps    | 45 Gbps   |
| S3 Transfer | Unlimited | Unlimited |

### DNS

| Requirement     | Specification          |
| --------------- | ---------------------- |
| TTL             | 60 seconds             |
| Failover        | Route 53 health checks |
| Latency routing | Enabled                |

---

## Browser & Device Support

### Browsers

| Browser       | Minimum Version |
| ------------- | --------------- |
| Chrome        | Last 2 versions |
| Firefox       | Last 2 versions |
| Safari        | Last 2 versions |
| Edge          | Last 2 versions |
| Mobile Safari | iOS 14+         |
| Chrome Mobile | Android 10+     |

### Devices

| Device              | Support   |
| ------------------- | --------- |
| Desktop (1920×1080) | Full      |
| Laptop (1366×768)   | Full      |
| Tablet (768×1024)   | Full      |
| Mobile (375×667)    | Optimized |

### Offline Support

| Feature        | Offline Capability |
| -------------- | ------------------ |
| View schedule  | Cached             |
| Check-in       | Queue & sync       |
| Submit forms   | Queue & sync       |
| View analytics | Cached (stale)     |

---

## Internationalization

### Languages

| Language | Code | Status       |
| -------- | ---- | ------------ |
| Japanese | ja   | Primary      |
| English  | en   | Full support |

### Localization

| Element          | Localized |
| ---------------- | --------- |
| UI text          | Yes       |
| Error messages   | Yes       |
| Email templates  | Yes       |
| SMS templates    | Yes       |
| PDF reports      | Yes       |
| Date/time format | Yes       |
| Currency         | Yes       |

### Timezone

| Requirement     | Specification    |
| --------------- | ---------------- |
| Default         | Asia/Tokyo (JST) |
| User preference | Supported        |
| Display         | Local + UTC      |
| Storage         | UTC              |

---

## API Requirements

### Rate Limits

| Endpoint Category   | Rate Limit |
| ------------------- | ---------- |
| Authentication      | 10/min     |
| Read operations     | 100/min    |
| Write operations    | 50/min     |
| Bulk operations     | 10/min     |
| File upload         | 10/min     |
| Webhooks (incoming) | 1000/min   |

### API Versioning

| Requirement            | Specification  |
| ---------------------- | -------------- |
| Version format         | `/v1/`, `/v2/` |
| Deprecation notice     | 6 months       |
| Backward compatibility | Minor versions |
| Breaking changes       | Major versions |

---

[Back: Security](05-security.md) | [Index](00-index.md) | [Next: UI Requirements](07-ui-requirements.md)
