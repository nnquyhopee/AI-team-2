# Smart Nutrition Assistant

> Intelligent restaurant recommendations based on real calorie burn and dietary preferences

**Version**: v1.1 | **Status**: Documentation Phase | **Last Updated**: January 3, 2026

## Quick Overview

Smart Nutrition Assistant bridges the gap between wearable fitness tracking and real-world dining. The app automatically learns user preferences (taste, allergies) and recommends nearby restaurants matching both nutritional goals and personal preferences.

### Key Features

- **Dynamic Calorie Budgeting**: Real-time budget based on Apple Health/Google Fit
- **Implicit Preference Learning**: AI learns tastes without explicit input
- **Location-Based Discovery**: Find restaurants matching nutritional goals
- **Behavioral AI**: Automatic allergen detection from patterns
- **Three-Tier Ranking**: Health match (40%) > Sponsored (5%) > Social proof (55%)
- **Privacy-First**: Location not stored, health data encrypted locally

## Quick Start

### Prerequisites

- Node.js 18+ and pnpm 9+
- Flutter 3.x and Dart SDK
- PostgreSQL 15+ and Redis 7+
- Docker & Docker Compose

### Local Development

```bash
# Install dependencies
pnpm install

# Start infrastructure
pnpm docker:up

# Setup database
pnpm migration:run && pnpm seed:dev

# Start backend
pnpm dev:backend    # http://localhost:3000

# Start mobile app
pnpm dev:mobile     # Open iOS/Android emulator
```

## Project Structure

```
smart-nutrition-assistant/
├── apps/
│   ├── mobile/              # Flutter mobile app
│   └── backend/             # NestJS API
├── packages/
│   ├── shared/              # Types, enums, constants
│   └── api-client/          # Reusable API client
├── docs/                    # Comprehensive documentation
│   ├── project-overview-pdr.md
│   ├── code-standards.md
│   ├── system-architecture.md
│   └── codebase-summary.md
└── docker/                  # Docker configuration
```

## Technology Stack

### Frontend (Mobile)
| Tech | Purpose |
|------|---------|
| **Flutter** | Cross-platform mobile framework |
| **Riverpod** | Functional state management |
| **Google Maps SDK** | Location & restaurant discovery |
| **Health Package** | Apple HealthKit/Google Fit |

### Backend
| Tech | Purpose |
|------|---------|
| **NestJS** | Scalable Node.js framework |
| **TypeScript** | Type-safe implementation |
| **PostgreSQL** | Primary database |
| **Redis** | Caching & sessions |

### Infrastructure
| Tech | Purpose |
|------|---------|
| **GCP** | Cloud hosting |
| **Cloud Run** | Serverless compute |
| **Docker** | Containerization |
| **Cloud Build** | CI/CD |

## Core Algorithms

### Daily Calorie Budget
```
BMR = 10*weight(kg) + 6.25*height(cm) - 5*age ± 5
TDEE = BMR * Activity Factor
Daily Budget = TDEE - Goal + Activity Calories (real-time)
```

### Restaurant Ranking
```
Score = 0.40 * health_match + 0.05 * sponsored + 0.55 * social_proof

health_match = 0.70 * calorie_alignment + 0.30 * allergen_safety
social_proof = (rating/5.0) * log(review_count + 1)
```

### Implicit Allergen Detection
```
Trigger: User dismisses restaurant with ingredient > 3 times
Action: Auto-enable allergen filter with confidence score
```

## API Endpoints

### Authentication
```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
GET    /api/v1/auth/me
```

### Health & Profile
```
GET    /api/v1/profile
PUT    /api/v1/profile
POST   /api/v1/health/sync-wearables
GET    /api/v1/health/daily-budget
```

### Discovery
```
GET    /api/v1/restaurants/search
GET    /api/v1/recommendations/feed
GET    /api/v1/recommendations/nearby
```

See `/docs/system-architecture.md` for full specification.

## Code Standards

### Naming Conventions
- **Files**: kebab-case (Flutter: PascalCase + Screen/Widget)
- **Variables**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- **Classes**: PascalCase
- **Functions**: camelCase

### Best Practices
- ✅ Stateless widgets (use Riverpod for state)
- ✅ 80%+ test coverage
- ✅ Parameterized database queries
- ✅ HTTPS only in production
- ✅ No hardcoded secrets
- ❌ Avoid StatefulWidget
- ❌ No console.log in production
- ❌ No SQL string concatenation

See `/docs/code-standards.md` for comprehensive guidelines.

## Development Commands

```bash
# Code quality
pnpm lint              # Run linters
pnpm lint:fix          # Auto-fix issues
pnpm format            # Format code
pnpm type-check        # TypeScript check

# Testing
pnpm test              # Run all tests
pnpm test:watch        # Watch mode
pnpm test:cov          # Coverage report

# Database
pnpm migration:create  # Create migration
pnpm migration:run     # Run migrations
pnpm seed:dev          # Populate test data

# Build
pnpm build             # Build all apps
pnpm build:backend     # Build API only
pnpm build:mobile      # Build mobile only

# Docker
pnpm docker:up         # Start containers
pnpm docker:down       # Stop containers
```

## Architecture Overview

```
Mobile App (Flutter) ──┐
Admin Dashboard (Web)──┤
                       ├──→ API Gateway (Load Balancer)
                       │
                       └──→ Auth Service
                           ├─→ Restaurant Service
                           ├─→ Health Service
                           └─→ Behavioral AI Service
                               │
                               ├─→ Redis (Cache)
                               └─→ PostgreSQL (Database)
                                   │
                                   └─→ Google Maps API
                                       Apple Health / Google Fit
                                       Cloud Storage
```

**Performance Targets**:
- API Response (P95): < 300ms
- Search Latency: < 500ms
- App Startup: < 2s
- System Uptime: 99.8%

See `/docs/system-architecture.md` for detailed architecture.

## Security & Privacy

### Data Protection
- **Encryption**: TLS 1.2+ (transit), AES-256 (at rest)
- **Passwords**: Bcrypt 12-rounds
- **Tokens**: JWT with 1h expiry, 30d refresh
- **Location**: Never stored permanently

### Compliance
- **GDPR & CCPA Ready**: Comprehensive privacy policy
- **Data Retention**: 12 months (user can request deletion)
- **Consent**: Explicit opt-in for health data
- **Audit Logging**: All user actions logged

## Deployment

### Environments

**Development**: Docker Compose (local)

**Staging**: GCP Cloud Run + Cloud SQL + Memorystore

**Production**:
- Cloud Load Balancer + Cloud Armor
- Cloud Run (multi-region, auto-scaling)
- Cloud SQL (Primary + Read Replicas)
- Memorystore Redis Cluster

### CI/CD Pipeline

```
Git Push
  ↓
GitHub Actions (Lint, Test)
  ↓
Cloud Build (Docker image)
  ↓
Deploy to Staging
  ↓
Integration Tests
  ↓
[Manual Approval]
  ↓
Deploy to Production
  ↓
Smoke Tests
```

## Performance & Scalability

**Caching Strategy**:
- Google Places results: 24h (Redis)
- User preferences: 1h (Redis)
- Daily budget: 30m (Redis)
- Static assets: CDN with 24h TTL

**Database Optimization**:
- Indexes on frequently queried columns
- Read replicas for analytics
- Connection pooling with PgBouncer
- PostGIS for geospatial queries

**Horizontal Scaling**:
- Stateless services behind load balancer
- Shared Redis cluster
- PostgreSQL with read replicas

## Documentation

| File | Purpose |
|------|---------|
| `/docs/project-overview-pdr.md` | Product vision, business model, roadmap |
| `/docs/code-standards.md` | Naming conventions, code organization |
| `/docs/system-architecture.md` | Technical design, deployment, scaling |
| `/docs/codebase-summary.md` | Project structure and modules |

## Contributing

1. Create feature branch: `git checkout -b feature/user-auth`
2. Follow code standards (see `/docs/code-standards.md`)
3. Write tests (80%+ coverage required)
4. Run `pnpm lint:fix && pnpm test`
5. Submit PR with clear description

## Roadmap

### Phase 1: Foundation (Current)
- [x] Project documentation
- [x] Tech stack finalization
- [ ] Monorepo setup
- [ ] Backend API scaffold
- [ ] Mobile app scaffold

### Phase 2: Core Features
- [ ] Authentication system
- [ ] Health data sync
- [ ] Restaurant discovery
- [ ] Behavioral learning

### Phase 3: Monetization
- [ ] Subscription system
- [ ] Restaurant sponsorships
- [ ] Admin dashboard

### Phase 4: Scale & Intelligence
- [ ] Advanced AI recommendations
- [ ] Real-time features
- [ ] Multi-region deployment

## License

Proprietary - Contact team for licensing inquiries.

## Support

- **Documentation**: See `/docs/` directory
- **Architecture Questions**: See `/docs/system-architecture.md`
- **Code Standards**: See `/docs/code-standards.md`
- **Issues**: Use GitHub Issues
- **Contact**: Product team

---

**Last Updated**: January 3, 2026 | **Version**: v1.1 | **Lines**: 284
