# Smart Nutrition Assistant

> Intelligent restaurant recommendations based on real calorie burn and dietary preferences

**Version**: v1.1 | **Status**: Documentation Phase | **Last Updated**: December 23, 2025

## Overview

Smart Nutrition Assistant is a mobile application that bridges the gap between wearable fitness tracking and real-world dining options. The app automatically learns user preferences (taste, allergies) through behavioral analysis and recommends nearby restaurants that match both nutritional goals and individual preferences.

### Core Features

- **Dynamic Calorie Budgeting**: Real-time calorie budget based on Apple Health / Google Fit activity data
- **Implicit Preference Learning**: AI learns taste preferences without explicit user input
- **Location-Based Discovery**: Find restaurants matching nutritional goals near current location
- **Behavioral AI**: Automatic allergen detection from user interaction patterns
- **Three-Tier Ranking**: Health match (40%) > Sponsored (5%) > Social proof (55%)
- **Privacy-First**: Location data not stored, health data encrypted locally

## Quick Start

### Prerequisites

- Node.js 18+ and pnpm 9+
- Flutter 3.x and Dart SDK
- PostgreSQL 15+ and Redis 7+
- Docker & Docker Compose (for local development)

### Local Development Setup

```bash
# 1. Install dependencies
pnpm install

# 2. Start infrastructure (PostgreSQL, Redis)
pnpm docker:up

# 3. Setup database
pnpm migration:run && pnpm seed:dev

# 4. Start backend API
pnpm dev:backend    # http://localhost:3000

# 5. Start mobile app
pnpm dev:mobile     # Open iOS/Android emulator
```

## Project Structure

```
smart-nutrition-assistant/
├── apps/
│   ├── mobile/              # Flutter mobile app
│   │   ├── lib/             # Dart source code
│   │   ├── test/            # Unit & widget tests
│   │   └── pubspec.yaml     # Dependencies
│   │
│   └── backend/             # NestJS API
│       ├── src/
│       │   ├── modules/     # Feature modules
│       │   ├── common/      # Shared utilities
│       │   └── config/      # Configuration
│       └── package.json
│
├── packages/
│   ├── shared/              # Types, enums, constants
│   └── api-client/          # Reusable API client
│
├── docs/                    # Comprehensive documentation
│   ├── project-overview-pdr.md    # Product vision & roadmap
│   ├── code-standards.md          # Code conventions
│   ├── system-architecture.md     # Technical design
│   ├── codebase-summary.md        # This structure
│   └── README.md                  # This file
│
└── docker/                  # Docker configuration
```

## Technology Stack

### Frontend (Mobile)

| Tech | Purpose |
|------|---------|
| **Flutter** | Cross-platform mobile framework |
| **Riverpod** | Functional state management |
| **Google Maps SDK** | Location & restaurant discovery |
| **Health Package** | Apple HealthKit / Google Fit integration |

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
| **Google Cloud Platform** | Production hosting |
| **Cloud Run** | Serverless compute |
| **Docker** | Containerization |
| **Cloud Build** | CI/CD automation |

## Key Algorithms

### 1. Daily Calorie Budget

```
BMR (Mifflin-St Jeor) = 10*weight(kg) + 6.25*height(cm) - 5*age ± 5
TDEE = BMR * Activity Factor
Daily Budget = TDEE - Goal + Activity Calories (real-time)
```

### 2. Three-Tier Restaurant Ranking

```
Score = 0.40 * health_match + 0.05 * sponsored + 0.55 * social_proof

health_match = 0.70 * calorie_alignment + 0.30 * allergen_safety
social_proof = (rating/5.0) * log(review_count + 1)
```

### 3. Implicit Allergen Detection

```
Trigger: User dismisses restaurant with ingredient > 3 times
Action: Auto-enable allergen filter with confidence score
```

## API Endpoints

### Authentication

```
POST   /api/v1/auth/register          # Register new user
POST   /api/v1/auth/login             # Login
POST   /api/v1/auth/refresh           # Refresh token
GET    /api/v1/auth/me                # Current user
```

### Health & Profile

```
GET    /api/v1/profile                # User profile
PUT    /api/v1/profile                # Update profile
POST   /api/v1/health/sync-wearables  # Sync activity
GET    /api/v1/health/daily-budget    # Calorie budget
```

### Discovery

```
GET    /api/v1/restaurants/search     # Search restaurants
GET    /api/v1/recommendations/feed   # Personalized recommendations
```

See `/docs/system-architecture.md` for full API specification.

## Code Standards

### Naming Conventions

- **Files**: kebab-case (Flutter: PascalCase + Screen/Widget suffix)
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
- ❌ Avoid StatefulWidget (use providers)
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

Performance Targets:
- API Response (P95): < 300ms
- Search Latency: < 500ms
- App Startup: < 2s
- System Uptime: 99.8%

See `/docs/system-architecture.md` for detailed architecture.

## Security & Privacy

### Data Protection

- **Encryption**: TLS 1.2+ (transit), AES-256 (at rest)
- **Passwords**: Bcrypt 12-rounds
- **Tokens**: JWT with 1h expiry, 30d refresh token
- **Location**: Never stored permanently

### Privacy

- **Compliance**: GDPR & CCPA ready
- **Data Retention**: 12 months (user can request deletion)
- **Transparency**: Clear data handling in privacy policy
- **Consent**: Explicit opt-in for health data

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
| `/docs/README.md` | Documentation index |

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

## Contact & Support

- **Team**: Product team
- **Docs**: See `/docs/` directory
- **Issues**: Use GitHub Issues
- **Architecture Questions**: See `/docs/system-architecture.md`

---

**Last Updated**: December 23, 2025 | **Version**: v1.1
