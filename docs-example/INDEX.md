# Smart Nutrition Assistant - Documentation Index

**Project**: Smart Nutrition Assistant (Trợ lý Dinh dưỡng Di động)
**Version**: v1.1
**Status**: Documentation Complete - Ready for Implementation
**Last Updated**: January 3, 2026

---

## Quick Navigation

### For Project Managers / Business Stakeholders
Start here: [`/docs/project-overview-pdr.md`](/docs/project-overview-pdr.md)
- Executive summary of the product
- Problem statement and solution
- Business model and pricing
- Market analysis and competitive positioning
- Roadmap and success metrics

### For Developers / Technical Architects
Start here: [`/docs/system-architecture.md`](/docs/system-architecture.md)
- Technical system design
- Component architecture
- Technology stack justification
- Scalability and performance strategy
- Deployment architecture

### For Code Developers
Start here: [`/docs/code-standards.md`](/docs/code-standards.md)
- Naming conventions and code style
- Frontend (Flutter) standards
- Backend (NestJS) standards
- Database design patterns
- Testing and security guidelines

### For Project Overview
Start here: [`/README.md`](/README.md)
- Quick start guide
- Project structure
- Core algorithms
- API endpoints overview
- Development commands

---

## Complete Documentation Structure

### 1. Project Overview & PDR
**File**: `/docs/project-overview-pdr.md` (428 lines, 15 KB)

**Sections**:
- Executive Summary
- Problem Statement (4 key pain points)
- Solution Overview (3 value propositions)
- Target Users & Personas
- Business Model (3 revenue streams)
- Product Roadmap (9 sprints across 3 phases)
- Success Metrics & KPIs
- Technical Architecture Overview
- Acceptance Criteria
- Competitive Analysis
- Risk Mitigation
- Success Definition

**Best For**: Understanding what the product does and why

---

### 2. Code Standards & Guidelines
**File**: `/docs/code-standards.md` (874 lines, 21 KB)

**Sections**:
- Project Structure (monorepo layout)
- Technology Stack (decision matrix + recommendations)
- Code Style & Formatting Rules
- Naming Conventions (files, variables, APIs)
- Frontend Standards (Flutter + Riverpod)
- Backend Standards (NestJS patterns)
- Database Standards (entities, migrations, optimization)
- API Design (RESTful conventions, versioning)
- Error Handling (codes, response format)
- Testing Standards (80% coverage minimum)
- Security & Privacy Guidelines
- Git Workflow (branches, commits)
- Documentation Standards

**Best For**: Writing code that follows project conventions

---

### 3. System Architecture
**File**: `/docs/system-architecture.md` (412 lines, 9.4 KB)

**Sections**:
- Architecture Overview (system diagram)
- Components (4 layers: client, backend, data, external)
- Data Flow (4 key flows: discovery, learning, health, preferences)
- Technology Decisions (Flutter, NestJS, PostgreSQL, Redis)
- Scalability & Performance
- Security Architecture
- Deployment Architecture
- Performance Targets

**Best For**: Understanding how the system works together

---

### 4. Codebase Summary
**File**: `/docs/codebase-summary.md` (513 lines, 14 KB)

**Sections**:
- Project Overview
- Monorepo Structure
- Technology Stack (finalized)
- Core Features & Modules (7 modules)
- Database Schema (9 core tables)
- API Endpoints (24 routes)
- Development Workflow & Commands
- Code Standards & Conventions
- Key Algorithms & Formulas
- Performance & Scalability
- Deployment & DevOps
- Dependencies & Libraries
- Future Enhancements

**Best For**: Getting a comprehensive overview of the codebase

---

### 5. README
**File**: `/README.md` (275 lines)

**Sections**:
- Project Overview
- Quick Start Guide
- Project Structure
- Technology Stack
- Key Algorithms
- API Endpoints
- Code Standards Summary
- Development Commands
- Architecture Overview
- Security & Privacy
- Deployment
- Contributing
- Roadmap

**Best For**: Quick reference and setup instructions

---

## Key Concepts Reference

### Core Algorithms

**1. BMR Calculation (Mifflin-St Jeor)**
```
Male:   BMR = 10*W + 6.25*H - 5*A + 5
Female: BMR = 10*W + 6.25*H - 5*A - 161
```
Where W=weight(kg), H=height(cm), A=age(years)

**2. Daily Calorie Budget**
```
TDEE = BMR * Activity Factor
Daily Budget = TDEE - Goal + Activity Calories (real-time)
Updated every 30 minutes with wearable data
```

**3. Three-Tier Restaurant Ranking**
```
Score = 0.40*health_match + 0.05*sponsored + 0.55*social_proof

health_match = 0.70*calorie_alignment + 0.30*allergen_safety
social_proof = (rating/5.0) * log(review_count + 1)
```

**4. Implicit Allergen Detection**
```
Trigger: User dismisses restaurant > 3 times
Confidence = min(dismiss_count/5, 1.0) * 100%
Action: Auto-enable allergen filter if confidence > 80%
```

See `/docs/codebase-summary.md` for detailed algorithm documentation.

---

## Technology Stack at a Glance

### Frontend
- **Language**: Dart
- **Framework**: Flutter 3.x
- **State Management**: Riverpod
- **Maps**: Google Maps SDK
- **Health Data**: Apple HealthKit / Google Fit
- **Package Manager**: Pub

### Backend
- **Language**: TypeScript
- **Framework**: NestJS 10.x
- **Database**: PostgreSQL 15+
- **Cache**: Redis 7+
- **ORM**: TypeORM
- **Package Manager**: pnpm

### Infrastructure
- **Cloud**: Google Cloud Platform
- **Compute**: Cloud Run
- **Container**: Docker
- **CI/CD**: Cloud Build / GitHub Actions

See `/docs/code-standards.md` for full technology stack details.

---

## API Endpoint Summary

### Authentication (5 endpoints)
```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
GET    /api/v1/auth/me
```

### Health & Profile (4 endpoints)
```
GET    /api/v1/profile
PUT    /api/v1/profile
POST   /api/v1/health/sync-wearables
GET    /api/v1/health/daily-budget
```

### Restaurants & Discovery (4 endpoints)
```
GET    /api/v1/restaurants/search
GET    /api/v1/restaurants/:id
GET    /api/v1/restaurants/:id/nutrition
GET    /api/v1/recommendations/feed
```

### Interactions & Preferences (4 endpoints)
```
POST   /api/v1/interactions/track
GET    /api/v1/preferences/profile
PUT    /api/v1/preferences/allergies
POST   /api/v1/preferences/learn
```

### Reviews (2 endpoints)
```
POST   /api/v1/restaurants/:id/reviews
GET    /api/v1/restaurants/:id/reviews
```

### Analytics & Admin (5 endpoints)
```
GET    /api/v1/analytics/dashboard
GET    /api/v1/sponsor/:id/performance
POST   /api/v1/ab-tests/create
GET    /api/v1/ab-tests/results
```

Total: **24 API endpoints** - See `/docs/codebase-summary.md` for details.

---

## Development Workflow Quick Reference

### Local Setup
```bash
pnpm install                           # Install dependencies
pnpm docker:up                         # Start PostgreSQL + Redis
pnpm migration:run && pnpm seed:dev    # Setup database
pnpm dev:backend                       # Start API (port 3000)
pnpm dev:mobile                        # Start mobile app
```

### Code Quality
```bash
pnpm lint                              # Check linting
pnpm lint:fix                          # Auto-fix issues
pnpm format                            # Format code
pnpm type-check                        # TypeScript check
```

### Testing
```bash
pnpm test                              # Run all tests
pnpm test:watch                        # Watch mode
pnpm test:cov                          # Coverage report
```

### Database
```bash
pnpm migration:create                  # Create migration
pnpm migration:run                     # Run migrations
pnpm migration:revert                  # Rollback
```

See `/README.md` for more development commands.

---

## Database Tables Reference

| Table | Purpose | Key Fields |
|-------|---------|-----------|
| `users` | User accounts | email, password_hash, health_profile |
| `user_allergies` | Dietary restrictions | user_id, allergen, confidence |
| `user_taste_preferences` | Flavor preferences | user_id, taste_tag, score |
| `user_health_sync` | Activity tracking | user_id, activity_calories, steps |
| `restaurants` | Google Places cache | google_place_id, name, rating |
| `restaurant_menus` | Nutrition info | restaurant_id, menu_item, calories |
| `user_interactions` | Behavior tracking | user_id, restaurant_id, action |
| `sponsorships` | Ad campaigns | restaurant_id, tier, budget |
| `reviews` | User feedback | user_id, restaurant_id, rating |

See `/docs/system-architecture.md` for database optimization details.

---

## Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| API Response (P95) | < 300ms | Caching, indexing, read replicas |
| Search Latency | < 500ms | Redis, geospatial queries |
| Ranking Time | < 200ms | Batch processing, pre-computed |
| App Startup | < 2s | Lazy loading, code splitting |
| System Uptime | 99.8% | Multi-region, monitoring |

---

## Compliance & Security

### Data Protection
- TLS 1.2+ for all transit
- AES-256 for health data
- Bcrypt 12-rounds for passwords
- Location never stored permanently

### Privacy
- GDPR & CCPA compliant
- 12-month data retention
- User consent for health APIs
- Encrypted local storage

### API Security
- Input validation on all endpoints
- Parameterized database queries
- CORS policy enforcement
- Rate limiting (100 req/min)

---

## Unresolved Questions

**None** - All project specifications from the original Vietnamese document have been fully documented and organized.

---

## Document Maintenance

### Last Updates
- **2026-01-03**: Initial documentation creation from specification
- **Version**: v1.1

### Update Schedule
- Review quarterly or after major feature additions
- Update after significant architectural changes
- Maintain consistency with actual codebase

### Contributing to Documentation
1. Make changes in relevant doc file
2. Update last modified date
3. Ensure cross-references are valid
4. Run formatting check (see `/docs/code-standards.md`)

---

## Related Files

- **Setup Instructions**: See `/README.md`
- **Contributing Guidelines**: See `/README.md`
- **Detailed Architecture**: See `/docs/system-architecture.md`
- **Code Conventions**: See `/docs/code-standards.md`
- **Business Roadmap**: See `/docs/project-overview-pdr.md`

---

## Quick Links for Each Role

### For Project Leads
- Business overview: `/docs/project-overview-pdr.md`
- Technical roadmap: `/docs/codebase-summary.md`
- Success metrics: `/docs/project-overview-pdr.md#success-metrics--kpis`

### For Backend Engineers
- API specification: `/docs/codebase-summary.md#api-endpoints-main-routes`
- Code standards: `/docs/code-standards.md#backend-standards`
- Database design: `/docs/codebase-summary.md#database-schema-high-level`

### For Mobile Engineers
- Frontend standards: `/docs/code-standards.md#frontend-standards`
- Architecture: `/docs/system-architecture.md`
- Quick start: `/README.md#quick-start`

### For DevOps Engineers
- Deployment: `/docs/system-architecture.md#deployment-architecture`
- Performance: `/docs/system-architecture.md#scalability--performance`
- Infrastructure: `/docs/code-standards.md#technology-stack`

### For QA Engineers
- Testing standards: `/docs/code-standards.md#testing-standards`
- API endpoints: `/docs/codebase-summary.md#api-endpoints-main-routes`
- Performance targets: `/docs/system-architecture.md#scalability--performance`

---

**Documentation Status**: ✅ Complete and ready for implementation

**Total Documentation**: 2,502 lines across 5 primary documents
