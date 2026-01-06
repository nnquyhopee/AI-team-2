# Workflows

[Back: Features](05-features.md) | [Index](00-index.md) | [Next: Success Metrics](07-success-metrics.md)

---

## Workflow Overview

This document details **8 critical workflows** with edge cases and error handling.

---

## Workflow 1: User Onboarding

### Happy Path

1. User downloads app from App Store/Play Store
2. Selects sign-up method (Google/Apple/Email)
3. Grants location permission (while using app)
4. Enters basic profile (height, weight, age, gender, goal)
5. Optionally connects Apple Health/Google Fit
6. Views intro tutorial (3 tips)
7. Sees first recommendation feed

### Edge Cases

**E1.1: User Declines Location Permission**

- System prompts manual location entry
- Shows "Enable location for better experience" reminder
- Limits radius to 5km (vs. dynamic based on walking speed)

**E1.2: User Skips Health Sync**

- System uses default TDEE calculation (no real-time adjustments)
- Periodic reminder to connect (every 7 days)
- Recommendations still work (baseline calorie budget)

**E1.3: Invalid Profile Data**

- Height < 100cm or > 250cm → Error: "Please enter valid height"
- Weight < 30kg or > 300kg → Error: "Please enter valid weight"
- Age < 13 or > 120 → Error: "Minimum age: 13"

---

## Workflow 2: Health Data Sync

### Happy Path

1. User taps "Connect Apple Health"
2. iOS shows permission dialog (Steps, Active Energy, Workouts)
3. User grants permissions
4. System fetches last 7 days of data
5. Calculates current daily budget
6. Background sync every 30 minutes
7. Notifications on budget changes (> 200 cal)

### Edge Cases

**E2.1: Permission Denied**

- System shows: "We need health access for accurate budgets"
- Offers manual entry fallback
- Disables real-time budget feature

**E2.2: No Health Data Available**

- New device, no historical data
- System uses default BMR/TDEE
- Starts collecting from today forward

**E2.3: Sync Failure (API Error)**

- Retry 3 times with exponential backoff (1s, 2s, 4s)
- If failed, use last successful sync data
- Show notification: "Health sync delayed, using last known data"

**E2.4: Excessive Activity Detection**

- User burns > 1500 cal in one session (marathon, etc.)
- System caps daily budget adjustment at +1000 cal (safety)
- Prompts: "Extreme workout detected, adjust goal?"

---

## Workflow 3: Restaurant Discovery

### Happy Path

1. User opens app (lunch time, 12:30 PM)
2. System detects: location, time, remaining budget
3. Converts to Google Places query ("healthy lunch 600 calories")
4. Fetches 20-50 restaurants
5. Filters by: allergens, distance, open now
6. Calculates match scores
7. Ranks by three-tier algorithm
8. Caches results (30 min TTL)
9. Displays map + list view

### Edge Cases

**E3.1: No Restaurants Found**

- Increase radius (500m → 1km → 2km → 5km)
- Relax filters (remove "open now" for future planning)
- Show: "No matches found. Showing nearby options."

**E3.2: Google Places API Failure**

- Retry 2 times
- Fallback to cached results (last successful query)
- Show notification: "Search delayed, showing recent results"

**E3.3: All Restaurants Filtered (Allergens)**

- Show: "All nearby restaurants filtered by dietary restrictions"
- Offer: "View anyway" option (with warnings)
- Suggest: "Expand search radius to 5km"

**E3.4: Low Match Scores (< 50%)**

- System detects poor alignment
- Prompt: "Adjust your calorie goal for better matches?"
- Offer: "Cheat meal mode" (disable health filters temporarily)

---

## Workflow 4: Behavioral Learning (Allergen Detection)

### Happy Path

1. User views "Italian Bistro" (pasta-heavy menu)
2. User closes without saving/clicking (dismissal logged)
3. Pattern detected after 3rd Italian dismissal
4. System infers: Possible gluten allergy (confidence: 85%)
5. Micro-interaction prompt: "Do you avoid gluten?"
6. User taps "Yes, filter gluten"
7. System updates allergen filters
8. Invalidates cache
9. Future recommendations exclude gluten

### Edge Cases

**E4.1: False Positive (User Doesn't Have Allergy)**

- User taps "No, just not in the mood"
- System logs: "Not allergen, preference only"
- Decreases cuisine confidence (Italian = 0.3)
- Continues monitoring other patterns

**E4.2: Multiple Allergens Detected Simultaneously**

- User dismisses gluten AND dairy restaurants
- System shows: "Do you avoid gluten AND dairy?"
- Options: "Gluten only", "Dairy only", "Both", "Neither"

**E4.3: Conflict with Explicit Allergen**

- User already set "No gluten" in profile
- System detects dismissal pattern for dairy
- Adds dairy without prompting (confidence > 90%)
- Shows notification: "Dairy added to allergen list"

---

## Workflow 5: Post-Workout Recommendation

### Happy Path

1. Apple Health logs: "HIIT workout, 60 min, 450 cal burned"
2. System syncs within 30 minutes
3. Detects: workout completed < 2h ago
4. Adjusts daily budget: +450 cal
5. Sends push notification: "Great workout! Protein-rich options nearby"
6. Boosts protein-rich restaurants in ranking
7. Shows special section: "Post-Workout Recovery"

### Edge Cases

**E5.1: Workout During Non-Meal Hours (3 AM)**

- System logs workout but delays notification
- Sends at next meal time (7 AM breakfast)
- Notification: "Yesterday's workout earned you +450 cal today!"

**E5.2: Multiple Workouts Same Day**

- Morning run (300 cal) + Evening gym (500 cal)
- System aggregates: +800 cal total
- Caps daily adjustment at +1000 cal (safety limit)

**E5.3: User Already Ate Post-Workout Meal**

- System detects workout 2h ago, but user checked into restaurant 1h ago
- Skips post-workout notification (already addressed)
- Adjusts budget for next meal

---

## Workflow 6: Subscription Upgrade

### Happy Path

1. User hits 10 recommendation limit (free tier)
2. App shows: "Daily limit reached. Upgrade for unlimited?"
3. User taps "View Plans"
4. Compares Premium ($2.99) vs. Pro ($9.99)
5. Selects Premium → Stripe checkout
6. Enters payment details
7. Subscription activated instantly
8. Unlimited recommendations unlocked

### Edge Cases

**E6.1: Payment Failure**

- Stripe returns error: "Card declined"
- Show error: "Payment failed. Check card details."
- Offer: "Try different card" or "Use Apple Pay"
- Log failed attempt (fraud detection)

**E6.2: Subscription Already Active (Race Condition)**

- User taps upgrade button twice quickly
- System checks: existing active subscription
- Show: "You're already subscribed!"
- Redirect to account settings

**E6.3: Downgrade Request (Premium → Free)**

- User cancels subscription
- System schedules downgrade at billing cycle end
- Show: "Subscription ends Jan 15. You'll switch to Free tier."
- Sends reminder 3 days before downgrade

---

## Workflow 7: Restaurant Sponsorship Activation

### Happy Path

1. Restaurant owner registers sponsor account
2. Submits restaurant details (name, address, Google Place ID)
3. Uploads menu with calorie info (CSV/JSON)
4. Selects campaign (Featured placement, $299/month)
5. Sets target audience (health-conscious, within 2km)
6. Enters payment info (Stripe)
7. Campaign goes live within 24h (manual review)
8. Appears in user feeds with "SPONSORED" badge

### Edge Cases

**E7.1: Invalid Google Place ID**

- System cannot verify restaurant
- Show error: "Restaurant not found. Check Place ID."
- Offer: "Search by name and address"

**E7.2: Missing Calorie Information**

- Menu uploaded but no calorie data
- System rejects: "Calorie info required for health-focused campaigns"
- Offer: "Use our calorie estimation tool"

**E7.3: Campaign Underperforming (CTR < 1%)**

- System detects low engagement after 7 days
- Sends email: "Campaign underperforming. Adjust targeting?"
- Suggests: "Expand radius to 5km" or "Adjust cuisine tags"

---

## Workflow 8: Data Export (Pro Feature)

### Happy Path

1. Pro user opens Settings → "Export Data"
2. Selects date range (last 30 days)
3. Chooses format: CSV
4. System generates report:
   - Restaurant visits
   - Calorie consumption
   - Health metrics
5. Downloads CSV (2 MB file)
6. User opens in Excel for analysis

### Edge Cases

**E8.1: Large Date Range (> 365 days)**

- System warns: "Large export may take 2-3 minutes"
- Generates in background
- Sends email with download link when ready

**E8.2: No Data Available**

- User just signed up, no history
- Show: "No data available yet. Export after your first restaurant visit."

**E8.3: Export Quota Exceeded (5 exports/month for Pro)**

- User hits limit
- Show: "Export limit reached (5/month). Resets on Feb 1."
- Offer: "Upgrade to Enterprise for unlimited exports"

---

[Back: Features](05-features.md) | [Index](00-index.md) | [Next: Success Metrics](07-success-metrics.md)
