# Golden Workflow - End-to-End User Journey

[Back: Overview](01-overview.md) | [Index](00-index.md) | [Next: Modules](03-modules.md)

---

## The Golden Workflow

This document describes the **ideal end-to-end user journey** from first-time signup to becoming a power user with fully personalized recommendations.

---

## Actors

**Primary Users**:

- **Health-Conscious Diner** (main persona)
- **Fitness Enthusiast** (power user)
- **Dietary Restricted User** (safety-focused)

**Supporting Roles**:

- **Restaurant Owner** (sponsor)
- **Fitness Coach** (Pro tier user)

**System Components**:

- **Mobile App** (Flutter - iOS/Android)
- **Backend API** (NestJS)
- **AI Engine** (Behavioral learning)
- **External Services** (Google Maps, HealthKit, Google Fit)

---

## Phase 1: Onboarding & Setup

### Day 1, 9:00 AM: First Launch

**Scenario**: Sarah, 32, marketing manager, wants to eat healthier while maintaining her gym routine.

#### Step 1.1: Quick Profile Setup

**Actor**: Health-Conscious User (Sarah)

**Actions**:

1. Downloads app from App Store
2. Opens app → Welcome screen:
   ```
   Smart Nutrition Assistant
   "Discover healthy restaurants that match YOUR taste"

   [Sign Up with Google]
   [Sign Up with Apple]
   [Sign Up with Email]
   ```
3. Taps "Sign Up with Google"
4. Grants permissions:
   - ✅ Basic profile (name, email)
   - ✅ Location access (while using app)
5. Minimal profile setup:
   ```
   Let's set your baseline

   Height: [170] cm
   Weight: [65] kg
   Age: [32] years
   Gender: [Female]

   Goal: [Maintain weight] [Lose weight] [Gain muscle]

   [Continue]
   ```
6. Selects "Maintain weight"

**System Response**:

- Calculate BMR: `10*65 + 6.25*170 - 5*32 - 161 = 1,401 kcal`
- Set default TDEE multiplier: 1.5 (moderate activity)
- Daily budget: `1,401 * 1.5 = 2,101 kcal`

---

#### Step 1.2: Health Data Sync

**Actions**:

1. System prompts:
   ```
   Connect Apple Health?

   Get real-time calorie budget based on your actual activity

   We'll sync:
   • Steps walked today
   • Active calories burned
   • Workout sessions

   Your health data stays encrypted on your device

   [Connect Apple Health] [Skip for now]
   ```
2. Taps "Connect Apple Health"
3. iOS prompts permissions:
   - ✅ Steps
   - ✅ Active Energy
   - ✅ Workouts
4. System syncs today's data:
   ```
   Today so far:
   • 6,500 steps
   • 320 active calories

   Your budget adjusted: 2,421 kcal
   ```

**System Response**:

- Sync health data every 30 minutes (background)
- Store sync timestamp
- Update daily budget in real-time

---

#### Step 1.3: Discovery Feed Introduction

**Actions**:

1. App shows main screen:
   ```
   Good morning, Sarah! 👋

   Your Daily Budget: 2,421 kcal
   (Burned 320 from activity ✨)

   🍴 Nearby Healthy Options

   [Map View] [List View]
   ```
2. Shows 3 intro tips:
   ```
   Tip 1: We learn your taste automatically
   Tip 2: Dismiss restaurants you don't like
   Tip 3: Your location is never stored
   ```

---

## Phase 2: First Discovery Session

### Day 1, 12:30 PM: Lunch Search

#### Step 2.1: Context-Aware Search

**Actor**: Sarah (at office, 3h since breakfast)

**Actions**:

1. Opens app during lunch break
2. System detects:
   - Time: 12:30 PM (lunch time)
   - Location: Office area (Shibuya, Tokyo)
   - Remaining budget: 1,850 kcal (had breakfast)
   - Activity since morning: +120 cal

**System Processing**:

```
User context:
- Meal: Lunch (estimate 600-800 kcal)
- Location: 35.6595° N, 139.7004° E
- Radius: 500m walking distance
- Budget: 1,850 kcal remaining

Convert to keywords:
"healthy restaurants lunch Shibuya 600 calories"
```

---

#### Step 2.2: Google Places Query

**System Actions** (automated):

1. Query Google Places API:
   ```json
   {
     "query": "healthy lunch restaurants",
     "location": "35.6595,139.7004",
     "radius": 500,
     "type": "restaurant",
     "opennow": true
   }
   ```
2. Receive 20 restaurants
3. Filter out fast food chains (health score < 3)
4. Calculate match scores

---

#### Step 2.3: Three-Tier Ranking

**System Ranking Algorithm**:

```
For each restaurant:

1. Health Match Score (70%):
   - Calorie alignment: Has menu items 500-800 kcal (lunch range)
   - Allergen safety: No conflicts (user has no allergies yet)
   - Cuisine health score: Salad bar (9/10), Ramen (6/10)

   Health Score = 0.70 * calorie_match + 0.30 * cuisine_health

2. Sponsored Score (5%):
   - Is sponsored partner? (No for most)
   - If yes, boost by 5%

3. Social Proof (25%):
   - Google rating: 4.5/5.0 = 0.90
   - Review count: log(1200 + 1) = 7.09
   - Social Score = (rating/5.0) * log(reviews + 1) / 10

Final Score = 0.70*health + 0.05*sponsored + 0.25*social
```

**Result Display**:

```
🥗 Green Salad Bar
★ 4.5 (1,200 reviews) • 300m away
Match Score: 92% 🎯

Fresh salads, grain bowls
Est: 500-700 kcal

[View Menu] [Navigate]

---

🍜 Healthy Ramen House
★ 4.3 (850 reviews) • 450m away
Match Score: 78%

Low-calorie ramen options
Est: 600-800 kcal

[View Menu] [Navigate]
```

---

#### Step 2.4: Restaurant Selection

**Actions**:

1. Sarah taps "Green Salad Bar"
2. Sees detail view:
   ```
   Green Salad Bar
   ★ 4.5 (1,200 reviews)

   📍 300m • 4 min walk
   💰 $$

   🥗 Cuisine: Salad Bar, Healthy
   ⏰ Open until 8 PM

   Popular items:
   • Chicken Caesar Salad (520 kcal)
   • Quinoa Power Bowl (680 kcal)
   • Avocado Toast (450 kcal)

   Recent Reviews:
   "Fresh ingredients, generous portions"
   "Perfect for healthy lunch breaks"

   [Navigate] [Save]
   ```
3. Taps "Navigate" → Opens Google Maps

**System Tracking**:

- Log event: `restaurant_viewed`
- Store interaction: `user_id, restaurant_id, timestamp, action: viewed`

---

## Phase 3: Behavioral Learning

### Day 1-7: Pattern Detection

#### Step 3.1: Dismissal Pattern Tracking

**Scenario**: Sarah dismisses several Italian restaurants

**User Actions (over 3 days)**:

1. Day 1: Views "Pizza Paradise" → closes without saving
2. Day 2: Views "Pasta House" → closes without saving
3. Day 3: Views "Italian Bistro" → closes without saving
4. Day 4: Views "Trattoria Roma" → closes without saving

**System Detection**:

```
Pattern detected:
- Cuisine: Italian
- Dismissals: 4 consecutive
- Common allergen: Gluten (pasta, pizza)
- Confidence: 85%

Trigger: Display micro-interaction
```

**Micro-Interaction**:

```
We noticed you skip Italian restaurants 🤔

Do you avoid gluten?

[Yes, filter gluten] [No, just not in the mood]
```

**User Response**: Taps "Yes, filter gluten"

**System Actions**:

1. Add to `user_allergies` table:
   ```sql
   INSERT INTO user_allergies (user_id, allergen, detected_at, confidence)
   VALUES ('sarah_123', 'gluten', NOW(), 0.85)
   ```
2. Update future recommendations (exclude gluten-containing items)
3. Invalidate cache
4. Show confirmation:
   ```
   ✅ Gluten filtered

   We'll avoid restaurants with gluten-heavy menus
   You can change this anytime in Settings
   ```

---

#### Step 3.2: Taste Tag Detection

**Scenario**: Sarah consistently likes spicy food

**Review Analysis**:

```
Day 3: Leaves review for Thai restaurant
"Love the spicy green curry! Perfect heat level 🌶️"

Day 5: Review for Mexican restaurant
"The spicy salsa was amazing"

Day 8: Review for Indian restaurant
"Great spice balance"
```

**System NLP Processing**:

```
Sentiment analysis:
- "spicy" mentioned 3 times (positive context)
- "love", "amazing", "great" (positive sentiment)
- Taste tag: SPICY (confidence: 90%)

Action: Update user taste profile
```

**Taste Profile Update**:

```json
{
  "user_id": "sarah_123",
  "taste_preferences": {
    "spicy": 0.90,
    "sweet": 0.30,
    "salty": 0.50,
    "sour": 0.40
  }
}
```

**Future Recommendations Adjusted**:

- Boost Thai, Mexican, Indian restaurants
- Prioritize menu items with "spicy" tags
- Lower ranking for bland/mild options

---

## Phase 4: Power User Journey

### Week 2: Fully Personalized Experience

#### Step 4.1: Post-Workout Recommendation

**Scenario**: Sarah finishes gym session

**Context**:

- Time: 7:30 PM (post-workout)
- Activity: Just burned 450 calories (1-hour HIIT class)
- Daily budget: 2,421 + 450 = 2,871 kcal
- Consumed so far: 1,600 kcal
- Remaining: 1,271 kcal

**System Processing**:

```
Workout detected:
- Type: High-intensity (HIIT)
- Duration: 60 min
- Calories: 450

Recommendation strategy:
- Priority: Protein-rich (muscle recovery)
- Calorie target: 700-900 kcal (dinner + post-workout)
- Cuisine: High-protein options
- Time: Quick preparation (user likely hungry)
```

**Notification**:

```
🏋️ Great workout! Burned 450 cal

Your dinner budget: 1,271 kcal

🥩 Protein-rich restaurants nearby:

• Grilled Chicken House (Match: 95%)
• Healthy Poke Bowl (Match: 92%)
• Fresh Fish Market (Match: 89%)

[View Recommendations]
```

---

#### Step 4.2: Sponsored Result (Filtered by Health)

**Sponsored Restaurant**: "Fresh Poke Bowl" (premium partner)

**Display**:

```
🥗 Fresh Poke Bowl 💎 SPONSORED
★ 4.6 (2,100 reviews) • 600m away
Match Score: 92% 🎯

High-protein poke bowls
Est: 650-850 kcal • Gluten-free ✓

Today's Special:
20% off Salmon Poke Bowl 🍣

[View Menu] [Navigate]
```

**Transparency**:

- Clear "SPONSORED" label
- Still filtered by health criteria (gluten-free ✓)
- Match score calculated same way (92% genuine)
- Ranked within algorithm (not forced to top)

---

## Phase 5: Advanced Features (Pro Tier)

### Month 2: Sarah Upgrades to Pro

#### Step 5.1: Family Sharing

**Actions**:

1. Sarah invites husband (John) to shared account
2. John connects his Apple Health
3. Both see combined recommendations
4. System tracks:
   ```
   Family group: sarah_123 (owner), john_456 (member)

   Sarah's preferences:
   - Allergens: Gluten
   - Taste: Spicy (high), Sweet (low)

   John's preferences:
   - Allergens: Dairy
   - Taste: Salty (high), Sour (med)

   Combined filters:
   - Exclude: Gluten AND Dairy
   - Boost: Restaurants with diverse taste options
   ```

---

#### Step 5.2: Data Export (for Nutritionist)

**Actions**:

1. Sarah visits nutritionist
2. Exports 30-day eating history:
   ```
   [Settings] → [Pro Features] → [Export Data]

   Select format:
   • CSV (for Excel)
   • PDF (for printing)
   • JSON (for apps)
   ```
3. Downloads CSV:
   ```csv
   Date,Restaurant,Calories,Cuisine,Health_Score
   2025-01-01,Green Salad Bar,680,Salad,9.2
   2025-01-01,Thai Spice Kitchen,850,Thai,8.5
   2025-01-02,Fresh Poke Bowl,720,Poke,9.0
   ...
   ```

---

## Alternative Flows

### Alt 1: No Health Data Sync

**Scenario**: User skips Apple Health connection

1. System uses default TDEE calculation
2. Budget static (no real-time adjustments)
3. Recommendations still work (based on baseline)
4. Periodic reminder:
   ```
   Connect Apple Health for real-time budget?
   Get more accurate recommendations

   [Connect] [Not now]
   ```

---

### Alt 2: Limited Location Permission

**Scenario**: User denies location access

1. App prompts manual location entry:
   ```
   Enter your location
   [Tokyo, Shibuya]

   Or enable location access for automatic search
   ```
2. Recommendations based on entered location
3. No real-time updates

---

### Alt 3: No Allergies or Dietary Restrictions

**Scenario**: User has no detected patterns

1. System relies on social proof + health score
2. Shows diverse cuisine types
3. Continues learning from interactions
4. No filters applied (widest selection)

---

### Alt 4: Emergency Cheat Meal Request

**Scenario**: User wants to override health filters

**Actions**:

1. User taps "I want comfort food today"
2. System shows:
   ```
   Cheat meal mode activated 🍕

   Showing all restaurants (no calorie filters)

   Your budget: 1,200 kcal

   [Return to healthy mode]
   ```
3. Displays full range of options
4. Logs as "cheat day" (excluded from pattern learning)

---

## Success Indicators

**Quantitative**:

- Discovery time: < 2 min (vs. 15-30 min manual)
- Recommendation CTR: > 25%
- User retention (D7): > 60%
- User retention (D30): > 40%
- Sessions per week: 3-5 (lunch + dinner searches)
- Match score accuracy: > 80% satisfaction

**Qualitative**:

- User NPS: > 50
- "It just gets me" feedback
- Reduced decision fatigue
- Confidence in food safety (allergens)
- Discovery of new restaurants

---

[Back: Overview](01-overview.md) | [Index](00-index.md) | [Next: Modules](03-modules.md)
