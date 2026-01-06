# Feature List

[Back: User Personas](04-user-personas.md) | [Index](00-index.md) | [Next: Workflows](06-workflows.md)

---

## Feature Overview

Smart Nutrition Assistant includes **60+ features** across 7 modules.

---

## Module 1: User & Authentication (8 features)

| ID  | Feature                 | Description                       | Priority | Tier      |
| --- | ----------------------- | --------------------------------- | -------- | --------- |
| 1.1 | Email/password register | Standard registration             | Must     | All       |
| 1.2 | OAuth login             | Google, Apple Sign-In             | Must     | All       |
| 1.3 | JWT authentication      | Stateless API auth                | Must     | All       |
| 1.4 | Profile management      | CRUD operations                   | Must     | All       |
| 1.5 | Password reset          | Self-service recovery             | Must     | All       |
| 1.6 | Multi-device sync       | Session across devices            | Should   | All       |
| 1.7 | Account deletion        | GDPR compliance                   | Must     | All       |
| 1.8 | 2FA (SMS/TOTP)          | Enhanced security                 | Nice     | Premium+  |

---

## Module 2: Health & Activity Sync (9 features)

| ID  | Feature                  | Description                      | Priority | Tier     |
| --- | ------------------------ | -------------------------------- | -------- | -------- |
| 2.1 | HealthKit integration    | iOS health data sync             | Must     | All      |
| 2.2 | Google Fit integration   | Android health data sync         | Must     | All      |
| 2.3 | BMR calculation          | Mifflin-St Jeor formula          | Must     | All      |
| 2.4 | TDEE calculation         | Activity-adjusted budget         | Must     | All      |
| 2.5 | Dynamic budget updates   | Real-time calorie adjustments    | Must     | All      |
| 2.6 | Background sync (30 min) | Automatic health data refresh    | Must     | All      |
| 2.7 | Manual entry fallback    | For users without wearables      | Should   | All      |
| 2.8 | Workout detection        | Post-workout recommendations     | Should   | Premium+ |
| 2.9 | Activity logging         | Steps, calories, workouts        | Nice     | Pro      |

---

## Module 3: Discovery & Search (15 features)

| ID   | Feature                    | Description                     | Priority | Tier     |
| ---- | -------------------------- | ------------------------------- | -------- | -------- |
| 3.1  | Google Places integration  | Restaurant search API           | Must     | All      |
| 3.2  | Location-based search      | 500m-5km radius                 | Must     | All      |
| 3.3  | Contextual query generation| Budget → keyword conversion     | Must     | All      |
| 3.4  | Three-tier ranking         | Health + Sponsored + Social     | Must     | All      |
| 3.5  | Match score calculation    | Calorie + allergen alignment    | Must     | All      |
| 3.6  | Allergen filtering         | Exclude unsafe restaurants      | Must     | All      |
| 3.7  | Cuisine filtering          | By user preference              | Should   | All      |
| 3.8  | Open now filter            | Only operating restaurants      | Must     | All      |
| 3.9  | Distance filter            | Walk/drive distance             | Should   | All      |
| 3.10 | Real-time map view         | Google Maps integration         | Must     | All      |
| 3.11 | Restaurant detail view     | Menu, reviews, photos           | Must     | All      |
| 3.12 | Save favorites             | Personal collection             | Should   | All      |
| 3.13 | Price range filter         | $, $$, $$$, $$$$                | Nice     | Premium+ |
| 3.14 | Dietary labels             | Vegan, keto, paleo tags         | Nice     | Premium+ |
| 3.15 | Macro filtering            | Protein/carb/fat ratios         | Nice     | Pro      |

---

## Module 4: Behavioral AI (9 features)

| ID  | Feature                    | Description                     | Priority | Tier     |
| --- | -------------------------- | ------------------------------- | -------- | -------- |
| 4.1 | Interaction tracking       | View, dismiss, click, check-in  | Must     | All      |
| 4.2 | Dismissal pattern detect   | 3+ dismissals → allergen infer  | Must     | All      |
| 4.3 | Taste tag extraction       | NLP from reviews                | Should   | All      |
| 4.4 | Allergen confidence scoring| 80%+ threshold for prompts      | Must     | All      |
| 4.5 | Micro-interactions         | Contextual yes/no questions     | Should   | All      |
| 4.6 | Preference evolution       | Continuous learning             | Must     | All      |
| 4.7 | Cuisine affinity tracking  | Favorite cuisine types          | Should   | Premium+ |
| 4.8 | Time-based preferences     | Breakfast vs. dinner patterns   | Nice     | Premium+ |
| 4.9 | Social proof adjustment    | Personalized rating weights     | Nice     | Pro      |

---

## Module 5: Sponsorship & Revenue (6 features)

| ID  | Feature                  | Description                     | Priority | Tier        |
| --- | ------------------------ | ------------------------------- | -------- | ----------- |
| 5.1 | Stripe integration       | Payment processing              | Must     | Premium+    |
| 5.2 | Subscription management  | Upgrade, downgrade, cancel      | Must     | Premium+    |
| 5.3 | Restaurant admin portal  | Sponsor self-service            | Must     | Sponsor     |
| 5.4 | Campaign analytics       | Impressions, clicks, conversions| Should   | Sponsor     |
| 5.5 | Promotional integration  | Special offers, discounts       | Should   | Sponsor     |
| 5.6 | Referral program         | User acquisition incentive      | Nice     | All         |

---

## Module 6: Analytics & Reporting (6 features)

| ID  | Feature                  | Description                     | Priority | Tier     |
| --- | ------------------------ | ------------------------------- | -------- | -------- |
| 6.1 | User dashboard           | Personal stats                  | Should   | Premium+ |
| 6.2 | Restaurant dashboard     | Sponsor analytics               | Must     | Sponsor  |
| 6.3 | Admin dashboard          | System-wide metrics             | Must     | Admin    |
| 6.4 | Export reports (CSV/PDF) | Data download                   | Should   | Pro      |
| 6.5 | A/B testing framework    | Experiment management           | Nice     | Admin    |
| 6.6 | Cohort analysis          | User segmentation               | Nice     | Admin    |

---

## Module 7: AI Smart Menu Scanner (10 features) 🆕

| ID   | Feature                    | Description                                      | Priority | Tier     |
| ---- | -------------------------- | ------------------------------------------------ | -------- | -------- |
| 7.1  | Food recognition camera    | AI-powered food detection via camera             | Must     | All      |
| 7.2  | Photo import               | Scan food from gallery photos                    | Must     | All      |
| 7.3  | AI food classification     | HuggingFace ViT model (nateraw/food)            | Must     | All      |
| 7.4  | Nutrition estimation       | Auto-estimate calories from detected food        | Must     | All      |
| 7.5  | Portion size adjustment    | User-adjustable serving sizes                    | Must     | All      |
| 7.6  | Meal logging               | One-tap log detected food to daily intake        | Must     | All      |
| 7.7  | Budget impact display      | Show remaining calories after logging            | Must     | All      |
| 7.8  | AI alternatives            | Suggest lower-calorie alternatives               | Should   | Premium+ |
| 7.9  | Menu text scanning (OCR)   | Extract menu items from photos                   | Should   | Premium+ |
| 7.10 | Barcode scanning           | Scan packaged food barcodes for nutrition        | Nice     | Pro      |

**AI Technology Stack**:
- **Food Recognition**: `nateraw/food` (HuggingFace) - 100+ food categories
- **Inference**: ~100ms on-device (optimized for mobile)
- **Database**: USDA FoodData Central + custom Vietnamese food database
- **Privacy**: All processing done on-device, no images uploaded

**User Flow**: Camera → Capture → AI Detection → Results → Adjust Portion → Log Meal → Confirmation

---

## Feature Matrix by Tier

### Free Tier (10 recommendations/day)

- ✅ Basic authentication (1.1-1.7)
- ✅ Health sync (2.1-2.7)
- ✅ Discovery (3.1-3.12 except premium)
- ✅ Behavioral AI (4.1-4.6)
- ✅ **AI Scanner basic** (7.1-7.7) - Food recognition & logging
- ❌ Advanced filters
- ❌ Data export
- ❌ API access

### Premium Tier ($2.99/month)

- ✅ All Free features
- ✅ Unlimited recommendations
- ✅ Sponsored results
- ✅ Workout detection (2.8)
- ✅ Advanced cuisine filters (3.13-3.14)
- ✅ Cuisine affinity (4.7-4.8)
- ✅ User dashboard (6.1)
- ✅ **AI alternatives suggestions** (7.8)
- ✅ **Menu text scanning** (7.9)
- ❌ Team sharing
- ❌ API access

### Pro Tier ($9.99/month)

- ✅ All Premium features
- ✅ Activity logging (2.9)
- ✅ Macro filtering (3.15)
- ✅ Social proof adjustment (4.9)
- ✅ Team sharing (1 + 5 members)
- ✅ Export reports (6.4)
- ✅ **Barcode scanning** (7.10)
- ✅ API access (read-only)
- ✅ White-label option

---

## Priority Legend

- **Must**: Core functionality, MVP requirement
- **Should**: Important for user experience, Phase 2
- **Nice**: Enhancement, Phase 3+

---

[Back: User Personas](04-user-personas.md) | [Index](00-index.md) | [Next: Workflows](06-workflows.md)
