# Codebase Summary

**Project**: Smart Nutrition Assistant
**Version**: v1.1
**Status**: Pre-implementation (Documentation Phase)
**Last Updated**: January 3, 2026
**Platform**: Mobile (Flutter) + Backend (NestJS)

---

## Project Overview

Smart Nutrition Assistant is a mobile application that intelligently recommends nearby restaurants based on:
1. Real-time calorie burn tracking (from Apple Health / Google Fit)
2. Implicit preference learning (taste tags, allergens, dietary restrictions)
3. Google Maps API integration for location-based discovery
4. Three-tier ranking algorithm (health match > sponsored > social proof)

The application bridges the gap between wearable fitness tracking and real-world dining options, providing personalized, privacy-first recommendations.

---

## Architecture & Structure

### Monorepo Organization

```
smart-nutrition-assistant/
├── apps/
│   ├── mobile/          # Flutter mobile application
│   │   ├── lib/
│   │   │   ├── features/           # Feature modules
│   │   │   │   ├── auth/           # Authentication
│   │   │   │   ├── health/         # Health data sync
│   │   │   │   ├── search/         # Restaurant discovery
│   │   │   │   ├── recommendations/# AI recommendations
│   │   │   │   └── profile/        # User profile
│   │   │   ├── shared/             # Shared widgets, utilities
│   │   │   ├── services/           # API client, health services
│   │   │   └── main.dart           # App entry point
│   │   ├── test/                   # Unit & widget tests
│   │   └── pubspec.yaml            # Dependencies
│   │
│   └── backend/         # NestJS/Express API
│       ├── src/
│       │   ├── modules/            # Feature modules
│       │   │   ├── auth/           # JWT, OAuth
│       │   │   ├── users/          # User management
│       │   │   ├── restaurants/    # Restaurant data
│       │   │   ├── recommendations/# AI engine
│       │   │   ├── health/         # Health data processing
│       │   │   ├── analytics/      # Usage analytics
│       │   │   └── integration/    # Google Maps, Health APIs
│       │   ├── common/             # Shared middleware, filters
│       │   ├── config/             # Environment config
│       │   └── main.ts             # Entry point
│       ├── test/                   # Test suite
│       └── package.json            # Dependencies
│
├── packages/
│   ├── shared/          # Shared types, enums, constants
│   │   ├── src/
│   │   │   ├── types/              # TypeScript interfaces
│   │   │   ├── enums/              # Enums (UserRole, HealthGoal)
│   │   │   ├── constants/          # Constants (API paths, errors)
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   └── api-client/      # Reusable API client library
│       ├── src/
│       │   ├── client.ts           # Base HTTP client
│       │   ├── endpoints.ts        # Typed API endpoints
│       │   └── interceptors.ts     # Request/response interceptors
│       └── package.json
│
├── docker/              # Docker compose & configurations
│   ├── docker-compose.yml
│   ├── Dockerfile.backend
│   └── .env.example
│
├── docs/                # Comprehensive documentation
│   ├── project-overview-pdr.md     # Product vision & roadmap
│   ├── code-standards.md           # Code conventions
│   ├── system-architecture.md      # Technical design
│   ├── codebase-summary.md         # This file
│   ├── api-docs.md                 # API reference
│   ├── database-design.md          # Database schema
│   └── README.md                   # Documentation index
│
├── .github/workflows/  # CI/CD pipelines
│   ├── lint-test.yml
│   ├── build-deploy.yml
│   └── security-scan.yml
│
├── .env.example        # Environment variables template
├── package.json        # Monorepo root
├── pnpm-workspace.yaml # pnpm monorepo config
├── tsconfig.json       # TypeScript config
├── .prettierrc          # Code formatting
├── .eslintrc           # Linting rules
└── README.md           # Project introduction
```

---

## Technology Stack (Finalized)

### Frontend (Mobile)

| Technology | Purpose | Version |
|-----------|---------|---------|
| **Flutter** | Cross-platform mobile framework | 3.x+ |
| **Dart** | Programming language | 3.0+ |
| **Riverpod** | State management (functional approach) | 2.x |
| **Google Maps SDK** | Location-based features | Latest |
| **Health Package** | Apple HealthKit / Google Fit integration | Latest |
| **Dio** | HTTP client with interceptors | 5.x |
| **Firebase Analytics** | User behavior tracking | Latest |
| **go_router** | Navigation and routing | 10.x |

### Backend

| Technology | Purpose | Version |
|-----------|---------|---------|
| **NestJS** | Scalable server framework | 10.x |
| **TypeScript** | Type-safe backend code | 5.x |
| **PostgreSQL** | Primary database | 15+ |
| **Redis** | Caching & session management | 7.x |
| **TypeORM** | ORM for database operations | 0.3.x |
| **Jest** | Testing framework | 29.x |
| **Passport** | Authentication middleware | 0.6.x |
| **OpenAPI** | API documentation | 3.0 |

### Infrastructure

| Technology | Purpose |
|-----------|---------|
| **Google Cloud Platform** | Cloud hosting |
| **Cloud Run** | Serverless compute |
| **Cloud SQL** | Managed PostgreSQL |
| **Memorystore** | Managed Redis |
| **Cloud Storage** | File storage (images, documents) |
| **Docker** | Containerization |
| **Cloud Build** | CI/CD automation |
| **Cloud Logging** | Log aggregation |

### Development Tools

| Tool | Purpose |
|------|---------|
| **pnpm** | Package manager for monorepo |
| **Pub** | Flutter package manager |
| **ESLint** | Code linting (TypeScript) |
| **Prettier** | Code formatting |
| **Docker Compose** | Local development environment |

---

## Core Features & Modules

### 1. Authentication Module
- Email/password registration with verification
- JWT token management (1h access, 30d refresh)
- OAuth integration (Google, Apple)
- Session management with Redis
- Password reset flow
- Multi-factor authentication (SMS/TOTP)

### 2. Health & Profile Module
- User profile management (height, weight, age, gender)
- Integration with Apple HealthKit and Google Fit
- Real-time activity data synchronization (steps, active calories)
- Dynamic calorie budget calculation (TDEE - Goal + Activity)
- Preference profile (taste tags, allergies, dietary restrictions)
- Profile analytics dashboard

### 3. Restaurant Discovery & Search
- Google Maps integration for place search
- Real-time location tracking (opt-in)
- Advanced filtering (cuisine type, price range, dietary options)
- Restaurant detail view with menu integration
- Review aggregation from Google Places
- Berth/location photos and video tours

### 4. AI Recommendation Engine
- Three-tier ranking algorithm:
  1. **Health Match** (40%): Nutritional alignment + allergen safety
  2. **Sponsored** (5%): Premium partner listings
  3. **Social Proof** (55%): Google ratings + review count
- Implicit preference learning (taste tags from reviews)
- Automatic allergen detection (from user dismissal patterns)
- Behavioral AI that improves over time
- Match score percentage display

### 5. Analytics & Reporting
- User engagement metrics
- Restaurant discovery patterns
- Recommendation accuracy tracking
- Health goal achievement rates
- Time-series analytics
- Export to CSV/PDF

### 6. Integration Hub
- Google Maps API (Places, Geocoding, Directions)
- Apple HealthKit API integration
- Google Fit API integration
- Webhook support for analytics
- File exchange (CSV/JSON)
- Rate limiting and quota management

### 7. Notification Engine
- Email notifications (account events, promotions)
- Push notifications (app recommendations)
- In-app notifications
- Notification preferences management
- Async queue processing (BullMQ)

### 8. Security & Authentication
- JWT token-based authentication
- Role-based access control (RBAC)
- PostgreSQL Row Level Security (RLS)
- Request signing for API clients
- Rate limiting per user/IP
- IP whitelist support
- Audit logging

---

## Key Components & Services

### Backend Services

1. **Auth Service**
   - Handles user registration, login, token refresh
   - OAuth provider integration
   - Session management
   - Files: `src/modules/auth/*`

2. **User Service**
   - Profile CRUD operations
   - Preference management
   - Health data integration
   - Files: `src/modules/users/*`

3. **Restaurant Service**
   - Google Places integration
   - Restaurant data caching
   - Menu and review aggregation
   - Files: `src/modules/restaurants/*`

4. **Recommendation Service**
   - AI ranking algorithm implementation
   - Preference-based filtering
   - Real-time scoring
   - Files: `src/modules/recommendations/*`

5. **Health Service**
   - Wearable data synchronization
   - Calorie budget calculation
   - Activity analytics
   - Files: `src/modules/health/*`

6. **Analytics Service**
   - Usage tracking
   - Performance metrics
   - Business intelligence queries
   - Files: `src/modules/analytics/*`

### Frontend Features (Flutter)

1. **Auth Feature**
   - Login/Register screens
   - OAuth flow
   - Session management
   - Path: `lib/features/auth/`

2. **Health Feature**
   - Health data sync
   - Daily budget display
   - Activity tracking
   - Path: `lib/features/health/`

3. **Search Feature**
   - Restaurant search UI
   - Filters and sorting
   - Map integration
   - Path: `lib/features/search/`

4. **Recommendations Feature**
   - Personalized feed
   - Restaurant detail view
   - Booking/review options
   - Path: `lib/features/recommendations/`

5. **Profile Feature**
   - User profile management
   - Preferences editor
   - Health goals
   - Path: `lib/features/profile/`

---

## Database Schema (PostgreSQL)

### Core Tables

**users**
- id (UUID, PK)
- email (unique)
- password_hash (bcrypt)
- first_name, last_name
- height, weight, age, gender
- created_at, updated_at

**user_preferences**
- id (UUID, PK)
- user_id (FK)
- taste_tags (JSON array)
- allergens (JSON array)
- dietary_restrictions (JSON array)
- health_goals (JSON)

**restaurants**
- id (UUID, PK)
- google_place_id (unique, indexed)
- name, address, phone
- lat, lng (PostGIS point)
- rating, review_count
- photo_urls (JSON array)
- updated_at

**user_activities** (for health tracking)
- id (UUID, PK)
- user_id (FK, indexed)
- date (indexed)
- steps, active_calories, distance
- synced_from (HealthKit/GoogleFit)

**recommendations_history**
- id (UUID, PK)
- user_id (FK, indexed)
- restaurant_id (FK)
- score, health_match, sponsored, social_proof
- dismissed, clicked, booked
- created_at (indexed)

---

## API Endpoints Overview

### Authentication
```
POST   /api/v1/auth/register              # Register
POST   /api/v1/auth/login                 # Login
POST   /api/v1/auth/refresh               # Refresh token
POST   /api/v1/auth/logout                # Logout
GET    /api/v1/auth/me                    # Current user
POST   /api/v1/auth/password-reset        # Password reset
```

### Health & Profile
```
GET    /api/v1/profile                    # Get profile
PUT    /api/v1/profile                    # Update profile
GET    /api/v1/profile/preferences        # Get preferences
PUT    /api/v1/profile/preferences        # Update preferences
POST   /api/v1/health/sync-wearables      # Sync activity data
GET    /api/v1/health/daily-budget        # Calorie budget
GET    /api/v1/health/history             # Activity history
```

### Discovery
```
GET    /api/v1/restaurants/search         # Search restaurants
GET    /api/v1/restaurants/:id            # Get restaurant details
GET    /api/v1/restaurants/:id/menu       # Get menu
GET    /api/v1/restaurants/:id/reviews    # Get reviews
GET    /api/v1/recommendations/feed       # Personalized recommendations
GET    /api/v1/recommendations/nearby     # Nearby restaurants
```

### Analytics
```
GET    /api/v1/analytics/engagement       # User engagement
GET    /api/v1/analytics/recommendations  # Recommendation stats
GET    /api/v1/analytics/restaurants      # Restaurant performance
```

---

## Dependencies & Integrations

### External APIs
- **Google Maps API**: Places search, geocoding, directions
- **Apple HealthKit**: iOS health data
- **Google Fit**: Android health data
- **Google Analytics**: User behavior tracking
- **Firebase**: Push notifications, analytics
- **SendGrid/Twilio**: Email and SMS

### Internal Dependencies
- Shared types package (`@smart-nutrition/shared`)
- API client package (`@smart-nutrition/api-client`)
- Common utilities (logging, error handling)

---

## Development & Build

### Build Artifacts

**Backend**
- Docker image: `gcr.io/[PROJECT]/smart-nutrition-api`
- Format: Multi-stage Docker build
- Size target: < 500MB

**Mobile**
- iOS: Compiled to .ipa
- Android: Compiled to .apk/.aab
- Sizes: iOS ~150MB, Android ~100MB

### CI/CD Pipeline

```
Git Push
  ↓
GitHub Actions (Lint, Type-check)
  ↓
Jest Tests (80%+ coverage)
  ↓
Security Scan (Snyk, OWASP)
  ↓
Build Docker Image
  ↓
Push to Container Registry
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

---

## Performance Metrics

### Target Performance

| Metric | Target | Notes |
|--------|--------|-------|
| API Response (P95) | < 300ms | Including network latency |
| Search Latency | < 500ms | Restaurant search |
| App Startup | < 2s | Cold start |
| System Uptime | 99.8% | 4.38 hours/month downtime allowed |
| Database Query | < 100ms | Optimized queries |
| Cache Hit Rate | > 80% | Redis caching |

### Scalability Strategy

- **Horizontal Scaling**: Stateless services behind load balancer
- **Caching Tiers**: Redis for hot data, CDN for static assets
- **Read Replicas**: PostgreSQL read replicas for analytics
- **Connection Pooling**: PgBouncer for database efficiency
- **Rate Limiting**: Per-user and per-IP quotas

---

## Security Standards

### Data Protection
- **Encryption in Transit**: TLS 1.2+
- **Encryption at Rest**: AES-256 (cloud storage)
- **Password Hashing**: Bcrypt with 12 rounds
- **Token Security**: JWT with 1h expiry, secure refresh
- **Location Data**: Never stored permanently

### Security Practices
- **OWASP Top 10 Compliance**: SQL injection, XSS, CSRF protection
- **Audit Logging**: All user actions logged
- **API Security**: Rate limiting, request signing
- **Dependency Scanning**: Regular security updates
- **GDPR/CCPA Ready**: Data privacy compliance

---

## Development Workflow

### Local Development

```bash
# Install dependencies
pnpm install

# Start infrastructure
pnpm docker:up

# Run migrations
pnpm migration:run
pnpm seed:dev

# Start services
pnpm dev:backend    # http://localhost:3000
pnpm dev:mobile     # Mobile emulator
```

### Testing

```bash
pnpm test           # All tests
pnpm test:watch     # Watch mode
pnpm test:cov       # Coverage report
```

### Code Quality

```bash
pnpm lint           # ESLint
pnpm format         # Prettier
pnpm type-check     # TypeScript
```

---

## Next Steps & Roadmap

### Phase 1: Foundation (Current)
- [x] Complete project documentation
- [x] Finalize technology stack
- [ ] Setup monorepo structure
- [ ] Create backend scaffolds
- [ ] Create mobile app scaffolds

### Phase 2: Core Implementation
- [ ] Authentication system
- [ ] Health data integration
- [ ] Restaurant discovery
- [ ] Behavioral AI engine

### Phase 3: Enhancement
- [ ] Admin dashboard
- [ ] Advanced analytics
- [ ] Performance optimization

### Phase 4: Scale & Monetization
- [ ] Multi-region deployment
- [ ] Sponsorship system
- [ ] Advanced recommendation models

---

**Last Updated**: January 3, 2026 | **Status**: Pre-implementation
**Next Review**: January 17, 2026
