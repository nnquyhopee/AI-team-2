# Glossary

[Back: Success Metrics](07-success-metrics.md) | [Index](00-index.md)

---

## Product Terminology

### A

**Active Calories**
Energy burned through physical activity (exercise, movement), excluding BMR. Tracked by wearables (Apple Watch, Garmin, etc.).

**Allergen Confidence Score**
System-calculated probability (0-100%) that user has specific food allergy, based on behavioral patterns.

**ARPU (Average Revenue Per User)**
Total revenue divided by total users in a period. Key SaaS metric.

---

### B

**Behavioral AI**
Machine learning system that learns user preferences implicitly through interaction patterns (views, dismissals, clicks).

**BMR (Basal Metabolic Rate)**
Minimum calories body burns at rest. Calculated using Mifflin-St Jeor formula based on height, weight, age, gender.

---

### C

**Calorie Budget**
Dynamic daily calorie target calculated as: TDEE - Goal Deficit + Activity Calories (real-time).

**Cheat Meal Mode**
Temporary override that disables health filters, showing all restaurants regardless of calorie alignment. Used for special occasions.

**Contextual Search**
AI-driven query generation that converts user context (time, location, budget, preferences) into Google Places search keywords.

**CTR (Click-Through Rate)**
Percentage of users who click on a restaurant after seeing it in recommendations. Target: > 25%.

---

### D

**Daily Budget**
See "Calorie Budget"

**Dismissal Pattern**
User behavior of viewing then closing restaurants without interaction. System tracks to infer preferences/allergies (threshold: 3+ dismissals).

**Dynamic Budget**
Real-time calorie target that adjusts based on actual activity throughout the day (synced from wearables every 30 min).

---

### E

**Explicit Allergen**
Allergen manually specified by user in profile settings (vs. implicit detection from behavior).

---

### F

**Freemium Model**
Business model offering free tier with limited features, premium tiers ($2.99-9.99/month) with full access.

---

### G

**Google Places API**
Google Maps service providing restaurant data (name, location, reviews, photos, hours). Core data source for recommendations.

**Google Fit**
Android health tracking platform, equivalent to Apple Health. Syncs steps, calories, workouts.

---

### H

**Health Sync**
Background process (every 30 min) that fetches wearable data (steps, calories, workouts) to update daily budget.

**HealthKit (Apple Health)**
iOS health data framework providing access to step count, active calories, workouts. Requires user permission.

---

### I

**Implicit Learning**
AI technique that infers user preferences from behavior without explicit input (no forms/surveys). Core product differentiator.

---

### L

**LTV (Lifetime Value)**
Total revenue expected from a user over their lifetime. Calculated as: Avg retention (months) × ARPU.

**LTV:CAC Ratio**
Lifetime Value divided by Customer Acquisition Cost. Target: > 50:1 for healthy SaaS.

---

### M

**Match Score**
Percentage (0-100%) showing how well restaurant aligns with user's health goals and preferences. Displayed next to each restaurant.

**Micro-Interaction**
Contextual yes/no question shown at optimal moments to confirm AI predictions (e.g., "Do you avoid gluten?"). Keeps user in control.

**Mifflin-St Jeor Formula**
Scientific formula for calculating BMR:
- Men: 10×weight + 6.25×height - 5×age + 5
- Women: 10×weight + 6.25×height - 5×age - 161

---

### N

**NPS (Net Promoter Score)**
User satisfaction metric (0-100) measuring likelihood to recommend product. Target: > 50 (excellent).

---

### P

**Post-Workout Recommendation**
Feature that detects recent workouts (< 2h ago) and prioritizes protein-rich restaurants for muscle recovery.

---

### R

**Ranking Algorithm (Three-Tier)**
Core recommendation logic:
1. Health Match (70%): Calorie alignment + allergen safety
2. Sponsored (5%): Premium partner boost
3. Social Proof (25%): Google rating × log(review count)

---

### S

**Sponsored Restaurant**
Premium partner paying $99-499/month for featured placement. Clearly labeled "SPONSORED", still filtered by health criteria.

**Session**
Single app usage period from open to close. Target: 4-8 min duration, 3-5 restaurants viewed.

---

### T

**Taste Tag**
Flavor attribute (spicy, sweet, salty, sour) extracted from user reviews using NLP sentiment analysis.

**TDEE (Total Daily Energy Expenditure)**
Total calories burned in a day: BMR × Activity Factor (1.2-1.9 based on lifestyle).

**Three-Tier Ranking**
See "Ranking Algorithm"

---

### W

**Wearable**
Device tracking health metrics: Apple Watch, Garmin, Fitbit, Samsung Galaxy Watch. Syncs via HealthKit/Google Fit.

**Workout Detection**
System feature identifying recent exercise sessions (< 2h) from health data to trigger post-workout recommendations.

---

## Business Terminology

### CAC (Customer Acquisition Cost)
Average cost to acquire one paying user (marketing + sales costs / new customers). Target: < $0.80.

### Churn Rate
Percentage of subscribers canceling per month. Lower is better.

### MRR (Monthly Recurring Revenue)
Predictable monthly income from subscriptions. Key SaaS financial metric.

### ARR (Annual Recurring Revenue)
MRR × 12. Used for annual planning and investor reporting.

---

## Technical Terminology

### API Response Time (P95)
95th percentile response time (95% of requests faster than this). Target: < 300ms.

### Cache Hit Rate
Percentage of requests served from cache (vs. database/API). Target: > 80% (Redis).

### Redis
In-memory database used for caching Google Places results, user preferences, daily budgets. TTL: 30min-24h.

### PostgreSQL
Primary relational database storing users, interactions, restaurants, allergies, preferences.

### JWT (JSON Web Token)
Stateless authentication token (1h expiry). Secure API access without server-side sessions.

---

## Abbreviations

| Abbreviation | Full Term |
|--------------|-----------|
| API | Application Programming Interface |
| BMR | Basal Metabolic Rate |
| CAC | Customer Acquisition Cost |
| CTR | Click-Through Rate |
| DAU | Daily Active Users |
| GDPR | General Data Protection Regulation |
| GPS | Global Positioning System |
| MAU | Monthly Active Users |
| NLP | Natural Language Processing |
| NPS | Net Promoter Score |
| RBAC | Role-Based Access Control |
| SaaS | Software as a Service |
| SDK | Software Development Kit |
| SSL/TLS | Secure Sockets Layer / Transport Layer Security |
| TDEE | Total Daily Energy Expenditure |
| TTL | Time To Live (cache expiration) |
| UI/UX | User Interface / User Experience |

---

## Domain-Specific Terms

### Nutrition & Health

**Macros (Macronutrients)**
Protein, carbohydrates, fats. Pro tier users can filter by macro ratios.

**Calorie Deficit**
Consuming fewer calories than TDEE to lose weight. Typical: 500 kcal/day = 1 lb/week loss.

**Calorie Surplus**
Consuming more calories than TDEE to gain weight/muscle. Typical: 500 kcal/day = 1 lb/week gain.

**Cross-Contamination**
Allergen exposure during food preparation (e.g., gluten-free food touching surfaces with gluten). Critical concern for celiac users.

---

### Restaurant Industry

**Google Place ID**
Unique identifier for restaurants in Google Maps database. Used for API queries and sponsorship verification.

**Cuisine Type**
Restaurant category: Italian, Thai, Mexican, Japanese, American, etc. Used for preference learning.

**Price Range**
Restaurant cost level: $ (cheap), $$ (moderate), $$$ (expensive), $$$$ (very expensive).

---

[Back: Success Metrics](07-success-metrics.md) | [Index](00-index.md)
