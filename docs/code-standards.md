# Code Standards & Development Guidelines

**Project**: Smart Nutrition Assistant
**Version**: v1.1
**Last Updated**: December 23, 2025

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Technology Stack](#technology-stack)
3. [Code Style & Formatting](#code-style--formatting)
4. [Naming Conventions](#naming-conventions)
5. [Frontend Standards](#frontend-standards)
6. [Backend Standards](#backend-standards)
7. [Database Standards](#database-standards)
8. [API Design](#api-design)
9. [Error Handling](#error-handling)
10. [Testing Standards](#testing-standards)
11. [Security & Privacy](#security--privacy)
12. [Git Workflow](#git-workflow)
13. [Documentation](#documentation)

---

## Project Structure

### Monorepo Layout

```
smart-nutrition-assistant/
├── apps/
│   ├── mobile/                 # Flutter/React Native app
│   │   ├── lib/               # Source code
│   │   ├── assets/            # Images, fonts, configs
│   │   ├── test/              # Unit and widget tests
│   │   └── pubspec.yaml        # Dependencies (Flutter)
│   │
│   └── backend/               # Node.js / Firebase backend
│       ├── src/
│       │   ├── modules/       # Feature modules
│       │   ├── common/        # Shared utilities
│       │   ├── config/        # Configuration
│       │   └── main.ts        # Entry point
│       ├── tests/             # Test suite
│       └── package.json       # Dependencies
│
├── packages/
│   ├── shared/                # Shared types, enums, constants
│   │   ├── src/
│   │   │   ├── types/
│   │   │   ├── enums/
│   │   │   ├── constants/
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   └── api-client/            # API client library
│       ├── src/
│       └── package.json
│
├── docs/                      # Documentation
│   ├── project-overview-pdr.md
│   ├── code-standards.md
│   ├── system-architecture.md
│   ├── api-docs.md
│   ├── database-design.md
│   └── codebase-summary.md
│
├── docker/                    # Docker configurations
├── .github/workflows/         # CI/CD pipelines
└── README.md

```

---

## Technology Stack

### Decision Matrix

| Layer | Option 1 | Option 2 | Notes |
|-------|----------|----------|-------|
| **Mobile Framework** | Flutter | React Native | Flutter recommended: better performance, single language |
| **Backend Framework** | Node.js (Express) | Firebase | Node.js for control, Firebase for quick MVP |
| **Database** | PostgreSQL | Firestore | PostgreSQL for complex queries, Firestore for rapid dev |
| **Cache** | Redis | Memcached | Redis for richer data structures |
| **Cloud Platform** | Google Cloud | AWS | GCP closer to Google APIs |
| **Language** | TypeScript/Dart | JavaScript | Type safety critical for AI/behavioral logic |
| **Package Manager** | pnpm | npm | pnpm for monorepo efficiency |

### Finalized Stack (Recommended)

**Frontend (Mobile)**
- Language: Dart
- Framework: Flutter 3.x
- State Management: Riverpod (functional, testable)
- Maps: Google Maps SDK for Flutter
- Health APIs: Health (package for Apple HealthKit / Google Fit)
- HTTP Client: Dio with interceptors
- Analytics: Firebase Analytics
- Package Manager: Pub

**Backend**
- Language: TypeScript
- Framework: Express.js or NestJS
- Runtime: Node.js 18+
- Package Manager: pnpm
- Database: PostgreSQL 15+
- Cache: Redis 7+
- ORM: TypeORM or Prisma
- API Documentation: OpenAPI 3.0

**Infrastructure**
- Cloud: Google Cloud Platform
- Container: Docker
- Orchestration: Cloud Run / AppEngine
- CI/CD: Cloud Build / GitHub Actions
- Monitoring: Cloud Logging + Cloud Monitoring

---

## Code Style & Formatting

### Formatting Rules

**Line Length**: 100 characters (mobile-friendly)

**Indentation**: 2 spaces (consistent across all languages)

**Quotes**: Single quotes in Dart/TypeScript (except in templates)

**Semicolons**: Required (except Dart where optional)

**Trailing Commas**: Yes (improves diffs)

### Linting & Formatting

**Dart (Flutter)**
```bash
dart format lib test                 # Auto-format
dart analyze                         # Lint check
```

**TypeScript (Backend)**
```bash
pnpm lint                            # ESLint check
pnpm format                          # Prettier format
pnpm type-check                      # TypeScript check
```

### Pre-commit Hooks

Use Husky + lint-staged:

```bash
pnpm prepare                         # Setup hooks
# On commit: lint-staged runs linters on changed files
```

---

## Naming Conventions

### File Naming

| Entity Type | Convention | Example |
|-------------|-----------|---------|
| Screens (Flutter) | PascalCase + `Screen` suffix | `RestaurantDetailScreen` |
| Widgets | PascalCase | `RestaurantCard`, `BerthStatus` |
| Services | camelCase + `.service.ts` | `nutritionService.ts` |
| Models | PascalCase | `User`, `Restaurant`, `Reservation` |
| DTOs | PascalCase + `Dto` suffix | `CreateReservationDto` |
| Enums | PascalCase | `ReservationStatus`, `AllergenType` |
| Tests | Source + `.test.ts` or `.spec.ts` | `nutritionService.test.ts` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES`, `API_BASE_URL` |

### Variable & Function Naming

| Type | Convention | Example |
|------|-----------|---------|
| Variables | camelCase | `currentUser`, `matchScore` |
| Constants | UPPER_SNAKE_CASE | `MIN_CALORIE_BUDGET`, `MAX_DISTANCE_KM` |
| Functions | camelCase | `calculateBMR()`, `fetchRestaurants()` |
| Classes | PascalCase | `UserService`, `NutritionCalculator` |
| Interfaces | PascalCase (with `I` prefix optional) | `IUserRepository` or `UserRepository` |
| Private members | `_` prefix (Dart) / `#` (TypeScript) | `_privateMethod()`, `#privateField` |
| Booleans | `is/has` prefix | `isActive`, `hasAllergy`, `canAccess` |
| Getters/Setters | Noun (no `get/set` in name) | `get age()`, `set location()` |

### API Naming

**Endpoints**
```
GET    /api/v1/users/:id
POST   /api/v1/users
PUT    /api/v1/users/:id
DELETE /api/v1/users/:id
GET    /api/v1/restaurants/search
POST   /api/v1/recommendations/generate
```

**Request/Response Fields**: camelCase
```json
{
  "userId": "user-123",
  "matchScore": 0.95,
  "isSponsored": false,
  "createdAt": "2025-12-23T10:30:00Z"
}
```

---

## Frontend Standards

### Project Structure (Flutter)

```
lib/
├── main.dart                    # App entry point
├── config/
│   ├── routes.dart             # Route definitions
│   ├── theme.dart              # Theme configuration
│   └── constants.dart          # App constants
├── models/                      # Data models
│   ├── user.dart
│   ├── restaurant.dart
│   └── [entity].dart
├── providers/                   # State management (Riverpod)
│   ├── auth_provider.dart
│   ├── restaurant_provider.dart
│   └── [feature]_provider.dart
├── screens/                     # Pages/Screens
│   ├── auth/
│   │   ├── login_screen.dart
│   │   └── register_screen.dart
│   ├── discovery/
│   │   ├── discovery_screen.dart
│   │   ├── restaurant_detail_screen.dart
│   │   └── map_screen.dart
│   ├── profile/
│   │   └── profile_screen.dart
│   └── [feature]/
├── widgets/                     # Reusable widgets
│   ├── common/
│   │   ├── app_bar.dart
│   │   └── bottom_nav.dart
│   ├── restaurant/
│   │   ├── restaurant_card.dart
│   │   └── match_score_badge.dart
│   └── [feature]_widgets.dart
├── services/                    # Business logic
│   ├── auth_service.dart
│   ├── restaurant_service.dart
│   ├── health_sync_service.dart
│   └── [feature]_service.dart
├── utils/
│   ├── validators.dart
│   ├── formatters.dart
│   └── helpers.dart
└── network/
    ├── api_client.dart         # HTTP client with interceptors
    ├── api_endpoints.dart
    └── models/                 # API response models
```

### State Management (Riverpod)

**Provider Pattern**:

```dart
// User state provider
final userProvider = StateNotifierProvider<UserNotifier, User?>((ref) {
  return UserNotifier();
});

// Read-only computed provider
final userAgeProvider = Provider<int>((ref) {
  final user = ref.watch(userProvider);
  return user?.calculateAge() ?? 0;
});

// Async provider (for API calls)
final restaurantsProvider = FutureProvider.autoDispose<List<Restaurant>>((ref) {
  final location = ref.watch(currentLocationProvider);
  return ref.watch(restaurantServiceProvider).fetchNearby(location);
});

// Family modifier for parameterized providers
final restaurantDetailProvider = FutureProvider.family<Restaurant, String>((ref, id) {
  return ref.watch(restaurantServiceProvider).fetchById(id);
});
```

### Widget Best Practices

**Avoid StatefulWidget when possible**. Use Riverpod instead:

```dart
// Good: Using Riverpod
Widget build(BuildContext context, WidgetRef ref) {
  final user = ref.watch(userProvider);
  return Text(user?.name ?? 'Guest');
}

// Avoid: StatefulWidget
class _MyState extends State<MyWidget> {
  late User user;
  // Manual state management...
}
```

**Composition over Inheritance**:

```dart
// Good: Extract to separate widget
class RestaurantCard extends StatelessWidget {
  final Restaurant restaurant;
  const RestaurantCard(this.restaurant);

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Column(
        children: [
          RestaurantImage(restaurant.imageUrl),
          RestaurantInfo(restaurant),
          MatchScoreBadge(restaurant.matchScore),
        ],
      ),
    );
  }
}

// Avoid: Massive single widget
```

### Error Handling

```dart
// Frontend error handling
final restaurantsProvider = FutureProvider.autoDispose<List<Restaurant>>((ref) async {
  try {
    final location = ref.watch(currentLocationProvider);
    return await ref.watch(restaurantServiceProvider).fetchNearby(location);
  } on LocationServiceException catch (e) {
    // Handle gracefully, show user-friendly message
    throw 'Could not access your location. Please enable location services.';
  } on ApiException catch (e) {
    ref.read(errorNotifierProvider).setError(e.message);
    return [];  // Return empty list or cached data
  }
});
```

---

## Backend Standards

### Module Structure (Express/NestJS)

**Feature Module Pattern**:

```typescript
// src/modules/restaurants/restaurants.module.ts
export class RestaurantsModule {
  // Exports service for other modules
}

// src/modules/restaurants/restaurants.controller.ts
@Controller('restaurants')
export class RestaurantsController {
  constructor(private readonly service: RestaurantsService) {}

  @Get('/search')
  async search(@Query() params: SearchParams) {
    return await this.service.search(params);
  }
}

// src/modules/restaurants/restaurants.service.ts
@Injectable()
export class RestaurantsService {
  constructor(
    @InjectRepository(Restaurant) private repo: Repository<Restaurant>,
    private mapsService: GoogleMapsService,
  ) {}

  async search(params: SearchParams): Promise<Restaurant[]> {
    // Implementation
  }
}
```

### Middleware & Guards

**Authentication Guard**:

```typescript
@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private jwtService: JwtService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const token = request.headers.authorization?.split(' ')[1];

    if (!token) return false;

    try {
      request.user = this.jwtService.verify(token);
      return true;
    } catch {
      return false;
    }
  }
}
```

**Error Filter**:

```typescript
@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();

    if (exception instanceof ValidationException) {
      return response.status(400).json({
        success: false,
        error: exception.message,
        details: exception.details,
      });
    }

    return response.status(500).json({
      success: false,
      error: 'Internal server error',
    });
  }
}
```

### API Response Format

**Standard Responses**:

```typescript
// Success
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}

// Error
{
  "success": false,
  "error": {
    "code": "INVALID_LOCATION",
    "message": "User location not available",
    "details": { ... }
  }
}
```

---

## Database Standards

### Entity/Model Naming

- Tables: `snake_case` (e.g., `users`, `restaurant_reviews`)
- Columns: `snake_case` (e.g., `user_id`, `created_at`)
- Primary Keys: `id` (always)
- Foreign Keys: `{entity}_id` (e.g., `user_id`, `restaurant_id`)
- Timestamps: `created_at`, `updated_at`, `deleted_at` (for soft deletes)

### Entity Definition (TypeORM/Prisma)

```typescript
// TypeORM
@Entity('users')
export class User extends BaseEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'varchar', length: 255, unique: true })
  email: string;

  @Column({ type: 'decimal', precision: 5, scale: 2 })
  height: number;  // cm

  @Column({ type: 'decimal', precision: 5, scale: 2 })
  weight: number;  // kg

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;

  @DeleteDateColumn()
  deletedAt: Date | null;

  @OneToMany(() => Reservation, res => res.user)
  reservations: Reservation[];
}
```

### Migrations

**Naming**: `{TIMESTAMP}_{description}.ts`

```typescript
// 20251223100000_create_users_table.ts
export class CreateUsersTable implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.createTable(
      new Table({
        name: 'users',
        columns: [
          {
            name: 'id',
            type: 'int',
            isPrimary: true,
            isGenerated: true,
          },
          {
            name: 'email',
            type: 'varchar',
            isUnique: true,
          },
          {
            name: 'created_at',
            type: 'timestamp',
            default: 'CURRENT_TIMESTAMP',
          },
        ],
      })
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.dropTable('users');
  }
}
```

### Query Performance

**Indexes**: Create indexes on:
- Foreign keys
- Frequently filtered columns (status, created_at)
- Join columns

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_restaurants_location ON restaurants(latitude, longitude);
CREATE INDEX idx_reservations_user_id_created_at ON reservations(user_id, created_at DESC);
```

---

## API Design

### RESTful Conventions

| Method | Endpoint | Action | Status |
|--------|----------|--------|--------|
| GET | `/users/:id` | Fetch one | 200 OK, 404 Not Found |
| GET | `/users` | List all | 200 OK |
| POST | `/users` | Create | 201 Created |
| PUT | `/users/:id` | Replace | 200 OK |
| PATCH | `/users/:id` | Partial update | 200 OK |
| DELETE | `/users/:id` | Delete | 204 No Content |

### Filtering & Pagination

```
GET /restaurants?
  page=1
  limit=20
  sortBy=matchScore
  sortOrder=desc
  cuisineType=vietnamese
  minRating=4.0
  maxDistance=5
```

### Versioning

All endpoints prefixed with `/api/v1/` for future compatibility.

### Rate Limiting

- Default: 100 requests per minute per user
- Health endpoints: 1000 requests per minute
- Maps API: Follow Google's limits

---

## Error Handling

### Standard Error Codes

| Code | Status | Meaning |
|------|--------|---------|
| INVALID_INPUT | 400 | Request body validation failed |
| UNAUTHORIZED | 401 | Missing/invalid authentication |
| FORBIDDEN | 403 | User lacks required permissions |
| NOT_FOUND | 404 | Resource doesn't exist |
| CONFLICT | 409 | Resource already exists or state conflict |
| TOO_MANY_REQUESTS | 429 | Rate limit exceeded |
| INTERNAL_ERROR | 500 | Server-side error |

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Email is required and must be valid",
    "details": {
      "field": "email",
      "constraint": "isEmail",
      "value": "invalid-email"
    }
  }
}
```

---

## Testing Standards

### Coverage Requirements

- **Minimum**: 80% code coverage
- **Critical paths** (health calc, recommendations): 95% coverage
- **API endpoints**: 100% coverage

### Test Structure

```typescript
describe('RestaurantService', () => {
  let service: RestaurantService;
  let mockRepo: Repository<Restaurant>;

  beforeEach(async () => {
    // Setup mocks
  });

  describe('search', () => {
    it('should return restaurants within 5km', async () => {
      const params = { latitude: 10.7, longitude: 106.6, maxDistance: 5 };
      const result = await service.search(params);
      expect(result).toHaveLength(3);
    });

    it('should filter by calorie range', async () => {
      // Test case...
    });
  });
});
```

### Test Naming

Pattern: `should {behavior} {when condition}`

```typescript
it('should return empty list when no restaurants match criteria', async () => {
  // Arrange
  const params = { cuisineType: 'nonexistent' };

  // Act
  const result = await service.search(params);

  // Assert
  expect(result).toEqual([]);
});
```

---

## Security & Privacy

### Data Protection

- **Encryption**:
  - In transit: TLS 1.2+ (HTTPS only)
  - At rest: AES-256 for sensitive data (health info)
  - Passwords: Bcrypt with min 12 rounds

- **Access Control**:
  - JWT tokens with 1-hour expiry
  - Refresh tokens with 30-day expiry
  - Rate limiting on auth endpoints

### Privacy Standards

- **Data Minimization**: Only collect essential health data
- **Consent**: Explicit opt-in for health data access
- **Retention**: Delete data after 12 months (GDPR/CCPA compliant)
- **Anonymization**: Never log sensitive data
- **Location**: Not stored permanently (query-time only)

### Code Security

- **No secrets in code**: Use environment variables
- **Input validation**: Validate all API inputs
- **SQL Injection**: Use parameterized queries
- **XSS Prevention**: Sanitize user input in frontend
- **CORS**: Restrict to known domains

---

## Git Workflow

### Branch Strategy

```
main (production)
  ↓ (PR from release/)
release/ (staging)
  ↓ (PR from feature/)
feature/ (development)
  ↓ (merge to release when ready)
```

### Branch Naming

- Feature: `feature/user-authentication`
- Bugfix: `bugfix/location-not-working`
- Hotfix: `hotfix/critical-api-error`
- Release: `release/v1.1.0`

### Commit Messages

Follow Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`

**Examples**:
```
feat(health): implement dynamic calorie budget calculation
fix(maps): resolve location permission denial handling
docs(readme): add setup instructions for flutter
test(restaurant): add tests for match score calculation
chore(deps): update google-maps package to v2.0.0
```

### Commit Size

- Commits should be atomic and focused
- Max 100 chars for subject line
- Each commit should compile and pass tests

---

## Documentation

### Code Comments

**Avoid obvious comments**:

```dart
// Bad: States the obvious
int age = 2025 - birthYear;  // Subtract birth year from current year

// Good: Explains WHY
int age = 2025 - birthYear;  // Age used for BMR calculation per WHO standards
```

**Document complex logic**:

```typescript
/**
 * Calculate Three-Tier Restaurant Ranking
 *
 * Priority 1: Health Match Score (40% weight)
 *   - Calorie alignment with user budget
 *   - Allergen safety check
 * Priority 2: Sponsored (5% weight)
 *   - Premium partner listings only if safe
 * Priority 3: Social Proof (55% weight)
 *   - Google rating * user review count
 *
 * @param restaurants - Filtered restaurant list
 * @param user - Current user with health profile
 * @returns Ranked restaurant list
 */
function rankRestaurants(restaurants: Restaurant[], user: User): Restaurant[] {
  // Implementation...
}
```

### README Structure

- Project overview
- Quick start guide
- Tech stack summary
- Contributing guidelines
- License

### API Documentation

Use OpenAPI 3.0 with Swagger UI:

```yaml
openapi: 3.0.0
info:
  title: Smart Nutrition Assistant API
  version: 1.0.0

paths:
  /restaurants/search:
    get:
      summary: Search restaurants
      parameters:
        - name: latitude
          in: query
          required: true
          schema:
            type: number
      responses:
        200:
          description: List of restaurants
```

---

## Review Checklist

Before submitting code for review:

- [ ] Code follows naming conventions
- [ ] No hardcoded secrets or API keys
- [ ] Error handling implemented
- [ ] Tests written (80%+ coverage)
- [ ] Linting passes
- [ ] Documentation updated
- [ ] Commit message follows conventions
- [ ] Database migrations included (if applicable)
- [ ] Performance implications considered
- [ ] No console.log statements in production code

---

## References

- [Dart Effective Dart Guide](https://dart.dev/guides/language/effective-dart)
- [Google Maps API Documentation](https://developers.google.com/maps)
- [PostgreSQL Best Practices](https://wiki.postgresql.org/wiki/Performance_Optimization)
- [RESTful API Design](https://restfulapi.net/)
- [GDPR Compliance](https://gdpr-info.eu/)
