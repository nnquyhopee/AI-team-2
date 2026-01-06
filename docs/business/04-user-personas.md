# User Personas & Roles

[Back: Modules](03-modules.md) | [Index](00-index.md) | [Next: Features](05-features.md)

---

## Role Overview

Smart Nutrition Assistant serves **5 primary user roles**:

| Role                  | Organization        | Primary Goals                    | Access Level |
| --------------------- | ------------------- | -------------------------------- | ------------ |
| **Health-Conscious**  | End User            | Maintain healthy eating habits   | Personal     |
| **Fitness Enthusiast**| End User            | Optimize nutrition for training  | Personal/Pro |
| **Dietary Restricted**| End User            | Safe dining with allergies       | Personal     |
| **Restaurant Owner**  | Restaurant Business | Attract health-conscious diners  | Sponsor      |
| **Fitness Coach**     | Fitness Professional| Monitor client nutrition         | Pro (Team)   |

---
N
## Persona 1: Health-Conscious Diner

**Name**: Sarah Chen (Primary Persona)
**Age**: 32, Marketing Manager
**Location**: Tokyo, Shibuya

### Background

- Works full-time in tech company
- Eats out 4-5 times/week (lunch + some dinners)
- Uses Apple Watch for step tracking
- Goals: Maintain weight, eat healthier
- Concerns: No time for meal prep, decision fatigue

### Goals

- Discover healthy nearby restaurants quickly
- Stay within calorie budget automatically
- Avoid repetitive choices
- Find new places that match taste

### Pain Points

- Wastes 20+ min searching Google Maps + calculating calories
- Forgets dietary preferences across platforms
- Uncertain about restaurant healthiness
- Decision paralysis (too many options)

### Key Tasks

1. Check daily calorie budget (morning)
2. Search nearby healthy restaurants (lunch/dinner)
3. Review restaurant details and menu
4. Navigate to selected restaurant
5. Log meals (optional check-in)
6. Leave reviews for favorites

### User Stories

- "As health-conscious user, I want automatic calorie budget updates based on activity"
- "As health-conscious user, I need restaurant discovery in < 2 minutes"
- "As health-conscious user, I want AI to learn my taste without forms"

### Success Metrics

- Uses app 10-15 times/week
- Discovers 2-3 new restaurants/month
- Maintains weight goal
- Saves 100+ hours/year on food decisions

---

## Persona 2: Fitness Enthusiast

**Name**: Kenji Yamada (Power User)
**Age**: 28, Software Engineer + Marathon Runner
**Location**: Osaka

### Background

- Trains 5-6 days/week (running, gym)
- Tracks macros meticulously (protein focus)
- Uses Garmin watch + MyFitnessPal
- Goals: Build muscle, improve race times
- Willing to pay for premium features

### Goals

- Optimize protein intake post-workout
- Adjust eating based on training intensity
- Find meal prep-friendly restaurants
- Track nutrition trends over time

### Pain Points

- Generic recommendations don't match high protein needs
- Post-workout hunger + decision fatigue
- Can't export data for nutritionist
- No integration with training apps

### Key Tasks

1. Sync workout data from Garmin
2. Get post-workout protein-rich recommendations
3. Filter by macro ratios (high protein, low carb)
4. Export 30-day eating history
5. Share with nutritionist via API

### User Stories

- "As fitness enthusiast, I want protein-prioritized recommendations after workouts"
- "As fitness enthusiast, I need macro breakdown for each restaurant"
- "As fitness enthusiast, I want to export data for my coach"

### Pro Tier Features

- Macro filtering (protein/carb/fat ratios)
- Workout-aware recommendations
- Data export (CSV, JSON)
- API access for third-party apps
- Family sharing (2 accounts)

---

## Persona 3: Dietary Restricted User

**Name**: Lisa Tanaka (Safety-Focused)
**Age**: 26, Graphic Designer + Celiac Disease
**Location**: Kyoto

### Background

- Diagnosed celiac disease (strict gluten-free)
- Also avoids dairy (lactose intolerant)
- Anxious about cross-contamination
- Limited safe dining options
- Relies on specialized apps

### Goals

- Find safe restaurants with confidence
- Avoid manual allergy filtering
- Discover new safe options
- Reduce anxiety around dining out

### Pain Points

- Must manually check every menu for gluten
- Restaurants often lack allergy info
- Fear of accidental exposure
- Limited choices = boredom

### Key Tasks

1. Set allergies (gluten, dairy) in profile
2. AI learns from dismissal patterns
3. Verify restaurant safety (reviews, tags)
4. Save safe favorites
5. Get alerts for new safe options nearby

### User Stories

- "As dietary restricted user, I want automatic allergen filtering"
- "As dietary restricted user, I need confidence in restaurant safety"
- "As dietary restricted user, I want AI to learn my restrictions without asking"

### Safety Features

- Implicit allergen detection (3+ dismissals)
- Explicit allergen filters (profile settings)
- Cross-contamination warnings
- Safe favorites collection
- Community reviews (allergen-focused)

---

## Persona 4: Restaurant Owner

**Name**: Takeshi Sato (Sponsor)
**Age**: 45, Owner of "Green Bowl Cafe"
**Location**: Tokyo, Roppongi

### Background

- Owns healthy salad bar restaurant
- Wants to attract office workers
- Competes with 20+ nearby restaurants
- Budget: $300/month for marketing
- Tech-savvy (uses Google Ads)

### Goals

- Increase lunch-hour traffic
- Attract health-conscious customers
- Measure campaign effectiveness
- Highlight new menu items

### Pain Points

- Google Ads expensive, low conversion
- Can't target health-conscious niche
- No analytics on customer profiles
- Inventory waste from unpredictable demand

### Key Tasks

1. Create sponsor account
2. Submit menu with calorie info
3. Set campaign (lunch promotions)
4. Monitor analytics (impressions, clicks, check-ins)
5. A/B test promotions
6. Adjust budget based on ROI

### User Stories

- "As restaurant owner, I want to target users seeking my cuisine type"
- "As restaurant owner, I need analytics on customer demographics"
- "As restaurant owner, I want ROI-positive marketing"

### Sponsor Portal

- Self-service campaign setup
- Analytics dashboard (impressions, CTR, check-ins)
- Menu data submission
- Promotional integration (discounts, specials)
- A/B testing tools
- Revenue share tracking

---

## Persona 5: Fitness Coach

**Name**: Mike Rodriguez (Pro User)
**Age**: 35, Certified Nutritionist + Personal Trainer
**Location**: San Francisco

### Background

- Manages 15 clients
- Provides meal plans and coaching
- Uses multiple tracking tools
- Goals: Monitor client adherence
- Willing to pay $50-100/month for tools

### Goals

- Monitor client dining patterns
- Provide personalized recommendations
- Track nutrition adherence
- Integrate with coaching platform

### Pain Points

- Clients forget to log meals
- Can't monitor real-time behavior
- No automated recommendations for clients
- Manual report generation

### Key Tasks

1. Create team account (coach + clients)
2. Set client goals and restrictions
3. Monitor client restaurant selections
4. Review 30-day adherence reports
5. Export data for client meetings
6. API integration with coaching platform

### User Stories

- "As fitness coach, I want team accounts for my clients"
- "As fitness coach, I need automated adherence reports"
- "As fitness coach, I want API access for my coaching app"

### Pro Team Features

- Team accounts (1 coach + 10 clients)
- Client monitoring dashboard
- Automated adherence reports
- API access (read client data)
- White-label options (custom branding)
- Priority support

---

## Role Interaction Matrix

| From / To            | Health-Conscious | Fitness Enth. | Dietary Rest. | Restaurant | Coach |
| -------------------- | ---------------- | ------------- | ------------- | ---------- | ----- |
| **Health-Conscious** | -                | Shares tips   | Shares safety | Visits     | N/A   |
| **Fitness Enth.**    | Influences       | -             | Shares macros | Visits     | Hires |
| **Dietary Rest.**    | Shares allergen  | N/A           | -             | Reviews    | N/A   |
| **Restaurant**       | Targets          | Targets       | Caters to     | -          | N/A   |
| **Coach**            | N/A              | Trains        | Advises       | N/A        | -     |

---

## User Distribution (Typical)

**Per 10,000 Active Users**:

- Health-Conscious Diners: 7,000 (70%)
- Fitness Enthusiasts: 1,500 (15%)
- Dietary Restricted: 1,000 (10%)
- Restaurant Owners: 400 (4%)
- Fitness Coaches: 100 (1%)

**Conversion to Premium**:

- Free users: 8,500 (85%)
- Premium users: 1,200 (12%)
- Pro users: 300 (3%)

---

[Back: Modules](03-modules.md) | [Index](00-index.md) | [Next: Features](05-features.md)
