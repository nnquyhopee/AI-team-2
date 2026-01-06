# Deployment & DevOps

[Back: UI Requirements](07-ui-requirements.md) | [Index](00-index.md)

---

## Deployment Architecture

```
                          ┌─────────────────┐
                          │  GitHub Repo    │
                          │  (main branch)  │
                          └────────┬────────┘
                                   │ Push
                                   ▼
                          ┌─────────────────┐
                          │ GitHub Actions  │
                          │    CI/CD        │
                          └────────┬────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
             ┌──────────┐   ┌──────────┐   ┌──────────┐
             │   ECR    │   │  S3 CDN  │   │ Terraform│
             │ (Images) │   │ (Static) │   │  (Infra) │
             └────┬─────┘   └────┬─────┘   └────┬─────┘
                  │              │              │
                  ▼              ▼              ▼
             ┌─────────────────────────────────────┐
             │         AWS Production              │
             │                                     │
             │  ECS ◄── ECR Images                │
             │  CloudFront ◄── S3 Static          │
             │  Aurora, ElastiCache ◄── Terraform │
             └─────────────────────────────────────┘
```

---

## Environments

| Environment | Purpose   | URL                           | Branch     |
| ----------- | --------- | ----------------------------- | ---------- |
| Development | Local dev | localhost:3000                | feature/\* |
| Staging     | Testing   | staging.berth-managerment.com | develop    |
| Production  | Live      | app.berth-managerment.com     | main       |

### Environment Configuration

```bash
# .env.development
NODE_ENV=development
DATABASE_URL=postgresql://localhost:5432/berth-managerment_dev
REDIS_URL=redis://localhost:6379
API_URL=http://localhost:3001

# .env.staging
NODE_ENV=staging
DATABASE_URL=postgresql://staging-db.xxx.rds.amazonaws.com:5432/berth-managerment
REDIS_URL=redis://staging-cache.xxx.cache.amazonaws.com:6379
API_URL=https://staging-api.berth-managerment.com

# .env.production
NODE_ENV=production
DATABASE_URL=${AWS_SECRETS}
REDIS_URL=${AWS_SECRETS}
API_URL=https://api.berth-managerment.com
```

---

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run test:coverage
      - run: npm run build

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

  build-and-push:
    needs: [test, security-scan]
    if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-1
      - uses: aws-actions/amazon-ecr-login@v2
      - name: Build and push
        run: |
          docker build -t berth-managerment-api .
          docker tag berth-managerment-api:latest $ECR_REGISTRY/berth-managerment-api:$GITHUB_SHA
          docker push $ECR_REGISTRY/berth-managerment-api:$GITHUB_SHA

  deploy-staging:
    needs: build-and-push
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to ECS Staging
        run: |
          aws ecs update-service \
            --cluster berth-managerment-staging \
            --service berth-managerment-api \
            --force-new-deployment

  deploy-production:
    needs: build-and-push
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to ECS Production
        run: |
          aws ecs update-service \
            --cluster berth-managerment-production \
            --service berth-managerment-api \
            --force-new-deployment
      - name: Wait for deployment
        run: |
          aws ecs wait services-stable \
            --cluster berth-managerment-production \
            --services berth-managerment-api
```

### Pipeline Stages

| Stage     | Duration | Actions            |
| --------- | -------- | ------------------ |
| Checkout  | 10s      | Clone repo         |
| Install   | 30s      | npm ci             |
| Lint      | 20s      | ESLint, Prettier   |
| Test      | 2m       | Unit + integration |
| Coverage  | 30s      | Report to Codecov  |
| Security  | 1m       | Snyk scan          |
| Build     | 1m       | TypeScript compile |
| Docker    | 2m       | Build image        |
| Push      | 30s      | Push to ECR        |
| Deploy    | 5m       | ECS blue-green     |
| **Total** | **~12m** |                    |

---

## Deployment Strategy

### Blue-Green Deployment

```
                    ┌──────────────────────────────────┐
                    │       Application Load Balancer   │
                    └─────────────────┬────────────────┘
                                      │
                          ┌───────────┴───────────┐
                          │                       │
                          ▼                       ▼
                ┌─────────────────┐     ┌─────────────────┐
                │   Blue (Live)   │     │  Green (New)    │
                │   v1.2.3        │     │  v1.2.4         │
                │   ████████      │     │  ████████       │
                │   (100%)        │     │  (0%)           │
                └─────────────────┘     └─────────────────┘

After validation:

                ┌─────────────────┐     ┌─────────────────┐
                │   Blue (Old)    │     │  Green (Live)   │
                │   v1.2.3        │     │  v1.2.4         │
                │   ████████      │     │  ████████       │
                │   (0%)          │     │  (100%)         │
                └─────────────────┘     └─────────────────┘
```

### Rollback Procedure

1. **Automatic**: Failed health checks → rollback
2. **Manual**: `aws ecs update-service --task-definition previous-version`
3. **Time**: < 5 minutes

---

## Infrastructure as Code

### Terraform Structure

```
infrastructure/
├── environments/
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   └── production/
│       ├── main.tf
│       ├── variables.tf
│       └── terraform.tfvars
├── modules/
│   ├── networking/
│   │   ├── vpc.tf
│   │   ├── subnets.tf
│   │   └── security_groups.tf
│   ├── ecs/
│   │   ├── cluster.tf
│   │   ├── service.tf
│   │   └── task_definition.tf
│   ├── rds/
│   │   └── aurora.tf
│   ├── elasticache/
│   │   └── redis.tf
│   └── monitoring/
│       ├── cloudwatch.tf
│       └── alarms.tf
└── shared/
    ├── ecr.tf
    ├── route53.tf
    └── s3.tf
```

### Key Resources

```hcl
# ECS Service
resource "aws_ecs_service" "api" {
  name            = "berth-managerment-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = var.api_desired_count

  deployment_configuration {
    maximum_percent         = 200
    minimum_healthy_percent = 100
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.api.arn
    container_name   = "api"
    container_port   = 3000
  }
}

# Aurora PostgreSQL
resource "aws_rds_cluster" "main" {
  cluster_identifier      = "berth-managerment-${var.environment}"
  engine                  = "aurora-postgresql"
  engine_version          = "16.1"
  database_name           = "berth-managerment"
  master_username         = "berth-managerment_admin"
  master_password         = data.aws_secretsmanager_secret_version.db_password.secret_string
  backup_retention_period = 35
  preferred_backup_window = "03:00-04:00"
  storage_encrypted       = true
  kms_key_id              = aws_kms_key.database.arn

  vpc_security_group_ids = [aws_security_group.database.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
}
```

---

## Monitoring & Observability

### CloudWatch Dashboards

**Operations Dashboard**:

- Request count
- Error rate
- Response time (P50, P95, P99)
- Active connections

**Infrastructure Dashboard**:

- CPU utilization
- Memory utilization
- Database connections
- Redis memory

**Business Dashboard**:

- Reservations created
- Check-ins performed
- No-show rate
- Queue depth

### Alarms

| Alarm                | Threshold | Action          |
| -------------------- | --------- | --------------- |
| API Error Rate       | > 5%      | PagerDuty P1    |
| Response Time P95    | > 1s      | PagerDuty P2    |
| CPU Utilization      | > 80%     | Auto-scale + P3 |
| Memory Utilization   | > 85%     | Auto-scale + P3 |
| Database Connections | > 90%     | P2 alert        |
| Queue Depth          | > 100     | P2 alert        |

### Logging

```typescript
// Structured logging format
{
  "timestamp": "2025-11-25T09:00:00.000Z",
  "level": "info",
  "service": "berth-managerment-api",
  "version": "1.2.4",
  "request_id": "uuid",
  "user_id": "uuid",
  "org_id": "uuid",
  "action": "reservation.created",
  "duration_ms": 45,
  "metadata": {
    "reservation_id": "uuid",
    "warehouse_id": "uuid"
  }
}
```

### Distributed Tracing (X-Ray)

```
[Client] ──► [ALB] ──► [API] ──► [Database]
                         │
                         ├──► [Redis]
                         │
                         └──► [External API]
```

---

## Database Migrations

### Migration Strategy

```bash
# Generate migration
npm run migration:generate -- -n AddTemperatureZone

# Run migrations (staging)
npm run migration:run -- --connection staging

# Run migrations (production)
npm run migration:run -- --connection production

# Rollback
npm run migration:revert
```

### Migration Best Practices

1. **Additive only**: Never remove columns in same release
2. **Non-blocking**: Use `CREATE INDEX CONCURRENTLY`
3. **Backfill separately**: Large data migrations in background
4. **Test in staging**: Always test with production-like data

---

## Secrets Management

### AWS Secrets Manager

```bash
# Secrets structure
berth-managerment/production/database     # DB credentials
berth-managerment/production/redis        # Redis credentials
berth-managerment/production/jwt          # JWT signing keys
berth-managerment/production/twilio       # SMS API keys
berth-managerment/production/sendgrid     # Email API keys
berth-managerment/production/wms          # WMS integration keys
```

### Rotation

| Secret            | Rotation Period |
| ----------------- | --------------- |
| Database password | 90 days         |
| JWT signing key   | 180 days        |
| API keys          | On-demand       |

---

## Disaster Recovery

### Backup Schedule

| Component       | Frequency  | Retention | Location       |
| --------------- | ---------- | --------- | -------------- |
| Aurora          | Continuous | 35 days   | ap-northeast-1 |
| Aurora Snapshot | Daily      | 30 days   | ap-northeast-3 |
| S3              | Real-time  | Versioned | Cross-region   |
| Redis           | Hourly     | 24 hours  | Same region    |

### Recovery Procedures

**Database Recovery**:

```bash
# Point-in-time recovery
aws rds restore-db-cluster-to-point-in-time \
  --source-db-cluster-identifier berth-managerment-production \
  --db-cluster-identifier berth-managerment-recovery \
  --restore-to-time 2025-11-25T09:00:00Z
```

**Full Region Failover**:

1. Promote Aurora replica in ap-northeast-3
2. Update Route 53 to point to new region
3. Deploy application to new region
4. Verify functionality

---

## Release Checklist

### Pre-Deployment

- [ ] All tests passing
- [ ] Security scan clean
- [ ] Database migrations tested
- [ ] Feature flags configured
- [ ] Rollback plan documented

### Deployment

- [ ] Deploy to staging
- [ ] Run smoke tests
- [ ] Monitor for 30 min
- [ ] Deploy to production
- [ ] Monitor for 1 hour

### Post-Deployment

- [ ] Verify key metrics
- [ ] Check error rates
- [ ] Update release notes
- [ ] Notify stakeholders

---

[Back: UI Requirements](07-ui-requirements.md) | [Index](00-index.md)
