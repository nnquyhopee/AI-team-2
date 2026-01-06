# System Modules

[Back: Golden Workflow](02-golden-workflow.md) | [Index](00-index.md) | [Next: User Personas](04-user-personas.md)

---

## Module Overview

Smart Nutrition Assistant is organized into **6 core modules**:

| #   | Module                  | Description                    | Key Features                            |
| --- | ----------------------- | ------------------------------ | --------------------------------------- |
| 1   | User & Authentication   | User management, auth          | Registration, JWT, OAuth, profiles      |
| 2   | Health & Activity Sync  | Wearable integration           | HealthKit/Fit sync, BMR calc, budgets   |
| 3   | Discovery & Search      | Restaurant recommendations     | Google Places API, ranking, filtering   |
| 4   | Behavioral AI           | Preference learning            | Pattern detection, allergen inference   |
| 5   | Sponsorship & Revenue   | Monetization                   | Subscriptions, restaurant partnerships  |
| 6   | Analytics & Reporting   | Insights                       | User metrics, restaurant performance    |

---

## Module 1: User & Authentication

### Purpose

Manage user accounts, authentication, and basic profile data.

### Entities

```
User
├── Profile (height, weight, age, gender, goal)
├── Health Stats (BMR, TDEE, daily budget)
├── Preferences (explicit settings)
└── Subscription (free/premium/pro)
```

### Features

| Feature                 | Description                       |
| ----------------------- | --------------------------------- |
| Email/password register | Standard sign-up                  |
| OAuth login             | Google, Apple Sign-In             |
| JWT token auth          | Stateless API authentication      |
| Profile CRUD            | Create, read, update, delete      |
| Password reset          | Self-service recovery             |
| Session management      | Multi-device support              |
| Account deletion        | GDPR compliance                   |
| 2FA (optional)          | SMS/TOTP for security             |

### Endpoints

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/auth/logout
GET    /api/v1/auth/me
PUT    /api/v1/profile
DELETE /api/v1/profile
```

---

## Module 2: Health & Activity Sync

### Purpose

Synchronize wearable health data and calculate dynamic calorie budgets.

### Data Flow

```
Apple Health / Google Fit
   ↓ (every 30 min)
Sync Service
   ↓
Calculate Daily Budget
   ↓
Update User Profile
   ↓
Invalidate Cache
```

### Features

| Feature                    | Description                          |
| -------------------------- | ------------------------------------ |
| HealthKit integration      | iOS health data sync                 |
| Google Fit integration     | Android health data sync             |
| BMR calculation            | Mifflin-St Jeor formula              |
| TDEE calculation           | Activity multiplier (1.2-1.9)        |
| Dynamic budget             | TDEE + activity calories - goal      |
| Background sync            | Every 30 minutes (configurable)      |
| Manual entry fallback      | For users without wearables          |
| Workout detection          | Post-workout protein recommendations |
| Activity logging           | Steps, calories, workouts            |

### Formulas

**BMR (Basal Metabolic Rate)**:

```
Men: BMR = 10*weight(kg) + 6.25*height(cm) - 5*age + 5
Women: BMR = 10*weight(kg) + 6.25*height(cm) - 5*age - 161
```

**TDEE (Total Daily Energy Expenditure)**:

```
TDEE = BMR * Activity Factor

Activity Factors:
- Sedentary (1.2): Little/no exercise
- Lightly active (1.375): 1-3 days/week
- Moderately active (1.5): 3-5 days/week
- Very active (1.725): 6-7 days/week
- Extra active (1.9): Physical job + training
```

**Daily Calorie Budget**:

```
Budget = TDEE - Deficit + Activity Calories (real-time)

For weight loss: Deficit = 500 kcal/day (1 lb/week)
For weight gain: Surplus = 500 kcal/day (1 lb/week)
For maintenance: Deficit = 0
```

---

## Module 3: Discovery & Search

### Purpose

Find and rank restaurants based on user context and preferences.

### Search Flow

```
User Opens App
   ↓
Detect Context (location, time, remaining budget)
   ↓
Convert to Google Places Query
   ↓
Fetch Restaurants (20-50 results)
   ↓
Apply Filters (allergens, distance, open now)
   ↓
Calculate Match Scores
   ↓
Apply Three-Tier Ranking
   ↓
Cache Results (30 min)
   ↓
Display to User
```

### Features

| Feature                       | Description                       |
| ----------------------------- | --------------------------------- |
| Google Places API integration | Restaurant search                 |
| Location-based search         | Within 500m-5km radius            |
| Contextual query generation   | Budget → keyword conversion       |
| Three-tier ranking            | Health + Sponsored + Social proof |
| Match score calculation       | Calorie alignment + safety        |
| Allergen filtering            | Exclude unsafe restaurants        |
| Cuisine filtering             | By preference                     |
| Open now filter               | Only open restaurants             |
| Distance filter               | Walking/driving distance          |
| Real-time map view            | Google Maps integration           |
| Restaurant detail view        | Menu, reviews, photos             |
| Save favorite restaurants     | Personal collection               |

### Three-Tier Ranking Algorithm

```python
def calculate_final_score(restaurant, user):
    # 1. Health Match Score (70%)
    calorie_match = calculate_calorie_alignment(
        restaurant.menu_items,
        user.remaining_budget
    )
    allergen_safety = check_allergen_conflicts(
        restaurant.ingredients,
        user.allergens
    )
    health_score = 0.70 * calorie_match + 0.30 * allergen_safety

    # 2. Sponsored Score (5%)
    sponsored_score = 1.0 if restaurant.is_sponsored else 0.0

    # 3. Social Proof (25%)
    rating_score = restaurant.rating / 5.0
    review_score = log(restaurant.review_count + 1) / 10
    social_score = rating_score * review_score

    # Final weighted score
    final_score = (
        0.70 * health_score +
        0.05 * sponsored_score +
        0.25 * social_score
    )

    return final_score * 100  # Display as percentage
```

---

## Module 4: Behavioral AI

### Purpose

Learn user preferences implicitly through interaction patterns.

### Learning Mechanisms

**1. Dismissal Pattern Detection**

```
Track: user_interactions (viewed, dismissed, selected)

If (cuisine == "Italian" AND dismiss_count >= 3):
    Infer: Possible gluten allergy
    Confidence: 80-90%
    Action: Show micro-interaction prompt
```

**2. Taste Tag Extraction**

```
Analyze: user reviews, ratings

NLP sentiment analysis:
- "too salty" → Taste: low salt preference
- "love spicy" → Taste: high spice preference
- "too sweet" → Taste: low sweet preference

Update taste profile (0.0 - 1.0 scale)
```

**3. Preference Reinforcement**

```
Track: clicked restaurants, check-ins

If (cuisine == "Thai" AND click_rate > 50%):
    Boost: Thai restaurants in future recommendations
```

### Features

| Feature                  | Description                           |
| ------------------------ | ------------------------------------- |
| Interaction tracking     | View, dismiss, click, check-in        |
| Dismissal pattern detect | 3+ dismissals → allergen inference    |
| Taste tag extraction     | NLP from reviews                      |
| Allergen confidence      | 80%+ confidence threshold             |
| Micro-interactions       | Contextual yes/no questions           |
| Preference evolution     | Continuous learning over time         |
| Cuisine affinity         | Track favorite cuisine types          |
| Time-based preferences   | Breakfast vs. dinner patterns         |
| Social proof weighting   | Adjust based on user's review history |

---

## Module 5: Sponsorship & Revenue

### Purpose

Monetize through subscriptions and restaurant partnerships.

### Subscription Tiers

| Tier     | Price/Month | Features                          |
| -------- | ----------- | --------------------------------- |
| Free     | $0          | 10 recommendations/day, no ads    |
| Premium  | $2.99       | Unlimited, sponsored results      |
| Pro      | $9.99       | Team sharing, export, API access  |

### Sponsorship Model

**Restaurant Partnership Packages**:

| Package    | Price/Month | Features                          |
| ---------- | ----------- | --------------------------------- |
| Basic      | $99         | Featured badge, priority ranking  |
| Standard   | $299        | + Campaign analytics, promotions  |
| Premium    | $499        | + Menu data enrichment, insights  |

### Features

| Feature                  | Description                       |
| ------------------------ | --------------------------------- |
| Stripe integration       | Payment processing                |
| Subscription management  | Upgrade, downgrade, cancel        |
| Restaurant admin portal  | Sponsor self-service              |
| Campaign analytics       | Impressions, clicks, conversions  |
| Promotional integration  | Special offers, discounts         |
| Revenue share tracking   | Affiliate model                   |
| Referral program         | User acquisition incentive        |

---

## Module 6: Analytics & Reporting

### Purpose

Track performance metrics and provide insights.

### User Metrics

| Metric                  | Description                    |
| ----------------------- | ------------------------------ |
| Daily Active Users      | Unique users per day           |
| Session duration        | Avg time in app                |
| Recommendation CTR      | Click-through rate             |
| User retention          | D1, D7, D30 retention          |
| Conversion rate         | Free → Premium                 |
| Churn rate              | Subscription cancellations     |

### Restaurant Metrics

| Metric                  | Description                    |
| ----------------------- | ------------------------------ |
| Impressions             | Times shown in feed            |
| Clicks                  | Detail view opens              |
| Check-ins               | User visits (GPS verification) |
| Match score avg         | Average match quality          |
| Sponsorship ROI         | Revenue vs. investment         |

### Features

| Feature                  | Description                       |
| ------------------------ | --------------------------------- |
| User dashboard           | Personal stats                    |
| Restaurant dashboard     | Sponsor analytics                 |
| Admin dashboard          | System-wide metrics               |
| Export reports           | CSV, PDF, JSON                    |
| A/B testing framework    | Experiment management             |
| Cohort analysis          | User segmentation                 |

---

## Module Interactions

```
                    ┌─────────────────┐
                    │ 1. User &       │
                    │ Authentication  │
                    └────────┬────────┘
                             │ Manages
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│ 2. Health &   │   │ 3. Discovery  │   │ 4. Behavioral │
│ Activity Sync │──▶│ & Search      │◀──│ AI            │
└───────────────┘   └───────┬───────┘   └───────┬───────┘
                             │                    │
                             ▼                    ▼
                    ┌───────────────┐   ┌───────────────┐
                    │ 5. Sponsorship│   │ 6. Analytics  │
                    │ & Revenue     │   │ & Reporting   │
                    └───────────────┘   └───────────────┘
```

---

[Back: Golden Workflow](02-golden-workflow.md) | [Index](00-index.md) | [Next: User Personas](04-user-personas.md)
