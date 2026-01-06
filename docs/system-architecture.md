# System Architecture

**Project**: Smart Nutrition Assistant
**Version**: v1.1
**Last Updated**: December 23, 2025

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Components](#components)
3. [Data Flow](#data-flow)
4. [Technology Decisions](#technology-decisions)
5. [Scalability & Performance](#scalability--performance)
6. [Security Architecture](#security-architecture)
7. [Deployment Architecture](#deployment-architecture)

---

## Architecture Overview

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
├──────────────────┬──────────────────────┬───────────────────────┤
│ Mobile App (iOS) │   Mobile App (Android) │  Admin Dashboard     │
│   (Flutter)      │      (Flutter)        │   (Web - React)      │
└────────┬─────────┴──────────┬───────────┴──────────┬────────────┘
         │                    │                      │
         └────────────────────┼──────────────────────┘
                              │
                    ┌─────────▼──────────┐
                    │   API Gateway      │
                    │  (Load Balancer)   │
                    └─────────┬──────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
    ┌────▼────┐          ┌────▼────┐         ┌────▼────┐
    │ Auth    │          │Business │         │ Third-  │
    │Service  │          │Services │         │ Party   │
    │         │          │         │         │Services │
    └────┬────┘          └────┬────┘         └────┬────┘
         │                    │                    │
    ┌────▼────────────────────▼────────────────────▼────┐
    │           CACHING LAYER (Redis)                   │
    └────┬────────────────────────────────────────────┘
         │
    ┌────▼────────────────────────────────────────────┐
    │         DATABASE (PostgreSQL)                   │
    │  (Users, Restaurants, Reviews, Preferences)    │
    └─────────────────────────────────────────────────┘
         │
    ┌────▼──────────────────────────────────────────┐
    │  EXTERNAL SERVICES                            │
    ├─────────────────────────────────────────────┤
    │ • Google Maps API                            │
    │ • Apple HealthKit / Google Fit API           │
    │ • Cloud Storage (Profile pics, menu photos)  │
    │ • Firebase Analytics                         │
    │ • Email/SMS Service (Twilio)                │
    └──────────────────────────────────────────────┘
```

---

## Components

### 1. Client Layer

#### Mobile App (Flutter)
- User authentication and session management
- Real-time location tracking
- Health data synchronization
- Restaurant discovery and filtering
- Offline mode with cached data
- Push notifications

#### Admin Dashboard (Web)
- Restaurant sponsor account management
- Campaign analytics
- User moderation
- System health monitoring

### 2. Backend Services

#### Auth Service
- JWT token management
- User registration/login
- OAuth integration (Google, Apple)

**Endpoints**:
```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
GET    /api/v1/auth/me
```

#### Health & Profile Service
- BMR calculation (Mifflin-St Jeor formula)
- Daily calorie budget computation
- Wearable data synchronization

**Formula**:
```
BMR = 10*weight(kg) + 6.25*height(cm) - 5*age(y) ± 5
TDEE = BMR * Activity Factor
Daily Budget = TDEE - Deficit + Activity Calories (today)
```

#### Restaurant Service
- Google Places API integration
- Restaurant search and filtering
- Three-tier ranking algorithm
- Sponsorship management

#### Behavioral AI Service
- User interaction tracking
- Taste profile inference
- Allergen detection
- Preference learning

#### Analytics Service
- User behavior metrics
- Restaurant performance analytics
- A/B testing framework

### 3. Data Layer

#### PostgreSQL Database

**Core Tables**:
- `users`: Basic profile (email, password, health stats)
- `user_allergies`: Explicit and implicit allergies
- `user_taste_preferences`: Flavor profiles
- `user_health_sync`: Daily activity tracking
- `restaurants`: Google Places cache
- `user_interactions`: Behavioral events
- `sponsorships`: Restaurant partnerships
- `reviews`: User feedback

#### Redis Cache

**Cache Keys**:
- Google Places results (24h TTL)
- User preferences (1h TTL)
- Daily calorie budget (30m TTL)
- Recommendation feed (30m TTL)

### 4. External Integrations

- **Google Maps API**: Place search, geocoding
- **Apple HealthKit / Google Fit**: Activity sync
- **Cloud Storage**: Images, menus
- **Firebase Analytics**: User behavior tracking

---

## Data Flow

### 1. Discovery Flow

```
User Opens App → Fetch Location → Fetch Calorie Budget
→ Convert Budget to Keywords → Query Google Places API
→ Apply Allergen Filters → Calculate Match Scores
→ Apply Three-Tier Ranking → Cache Results → Display Map
```

### 2. Learning Flow

```
User Views Restaurant → Log Event → Check Dismiss Pattern
→ If > 3 dismissals for allergen → Enable Filter
→ Invalidate Cache → Update Preferences
```

---

## Technology Stack (Recommended)

| Component | Technology | Reason |
|-----------|-----------|--------|
| Mobile | Flutter | Single language, better performance |
| Backend | NestJS + TypeScript | Type safety, scalability |
| Database | PostgreSQL 15+ | Complex queries, reliability |
| Cache | Redis 7+ | Geospatial queries, performance |
| Cloud | Google Cloud Platform | Close to Google APIs |
| State Management | Riverpod | Functional, testable |

---

## Scalability & Performance

### Horizontal Scaling
- Stateless services behind load balancer
- Shared Redis cluster
- PostgreSQL read replicas

### Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| API Response (P95) | < 300ms | Caching, indexing |
| Search Latency | < 500ms | Redis geospatial |
| Recommendation Ranking | < 200ms | Batch processing |
| App Startup | < 2s | Lazy loading |

### Database Optimization
- Indexes on frequently queried columns
- Read replicas for heavy analytical queries
- Connection pooling with PgBouncer
- Geo-spatial queries with PostGIS

---

## Security Architecture

### Authentication & Authorization
- JWT with 1h access token, 30d refresh token
- RBAC (User, RestaurantAdmin, Sponsor, Moderator)
- Rate limiting (100 req/min per user)

### Data Protection
- TLS 1.2+ for all transit
- AES-256 for health data
- Bcrypt 12-rounds for passwords
- Location data never stored permanently

### Privacy Compliance
- GDPR & CCPA ready
- 12-month data retention
- User consent for health data
- Encrypted local storage

### API Security
- Input validation on all endpoints
- Parameterized queries (no SQL injection)
- CORS policy enforcement
- API key restrictions for third-party services

---

## Deployment

### Environments

**Development**:
- Docker Compose (PostgreSQL, Redis, Backend)

**Staging**:
- GCP Cloud Run (Backend)
- Cloud SQL (PostgreSQL)
- Memorystore (Redis)

**Production**:
- GCP Cloud Load Balancer → Cloud Armor → Cloud Run
- Cloud SQL (Primary + Read Replicas)
- Memorystore (Redis Cluster)
- Cloud Storage (CDN via CloudFlare)
- Cloud Monitoring & Logging

### CI/CD Pipeline

```
GitHub Code Push
  ↓
GitHub Actions (Test, Lint, Build)
  ↓
Cloud Build (Docker image)
  ↓
Deploy to Staging (Cloud Run)
  ↓
Integration Tests
  ↓
Manual Approval
  ↓
Deploy to Production
  ↓
Smoke Tests
```

---

## References

- [Google Cloud Architecture](https://cloud.google.com/architecture)
- [PostgreSQL Best Practices](https://wiki.postgresql.org/wiki/Performance_Optimization)
- [NestJS Documentation](https://docs.nestjs.com)
- [Flutter Architecture](https://flutter.dev/docs/development/architecture)
- [GDPR Compliance Guide](https://gdpr-info.eu/)
