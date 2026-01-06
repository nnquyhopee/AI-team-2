# User Flow Diagrams

**Project**: Smart Nutrition Assistant
**Version**: 1.1
**Date**: 2026-01-06
**Updated**: Added Flow 6 - AI Food Scanning & Logging

---

## Flow 1: First-Time Onboarding

**Duration**: 3-4 minutes
**Goal**: Get user to first restaurant recommendation

```
┌─────────────────────┐
│   Welcome Screen    │ (1.1)
│                     │
│  Value Proposition  │
│  Auth Options       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Sign Up (OAuth)   │ (1.3)
│                     │
│  Google/Apple ID    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Profile Setup      │ (1.4)
│                     │
│  Height, Weight,    │
│  Age, Gender, Goal  │
│                     │
│  BMR Calculated:    │
│  2,101 kcal/day     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Health Permission   │ (1.5)
│                     │
│  Apple Health /     │
│  Google Fit         │
│                     │
│  [Connect] [Skip]   │
└──────┬──────────────┘
       │
       ├──[Connect]────►  iOS/Android Permission Dialog
       │                         │
       │                         ▼
       │                  Sync Complete ✓
       │                         │
       ├─────────────────────────┘
       │
       ▼
┌─────────────────────┐
│ Location Permission │ (1.6)
│                     │
│  Location Access    │
│                     │
│  [Allow] [Manual]   │
└──────┬──────────────┘
       │
       ├──[Allow]──────►  iOS/Android Permission Dialog
       │                         │
       │                         ▼
       │                  Location Granted ✓
       │                         │
       ├─────────────────────────┘
       │
       ▼
┌─────────────────────┐
│ Onboarding Tips     │ (1.7)
│                     │
│  3-slide Tutorial   │
│  • Auto Learning    │
│  • Privacy First    │
│  • Easy Filtering   │
│                     │
│  [Next] [Skip]      │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ Onboarding Complete │ (1.8)
│                     │
│  Success! 🎉        │
│  Profile Summary    │
│                     │
│  [Start Discovery]  │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│   Home Feed         │ (2.1)
│                     │
│  Daily Budget:      │
│  2,101 kcal         │
│                     │
│  Nearby Restaurants │
│  (First Load)       │
└─────────────────────┘
```

**Key Decisions:**
- Skip Health → Static budget (no real-time updates)
- Skip Location → Manual location entry
- Skip Tutorial → Jump straight to Home Feed

**Edge Cases:**
- Email Sign Up → Add password setup step
- Invalid Profile Data → Show validation errors inline
- Permission Denied → Show explanation + manual fallback

---

## Flow 2: Restaurant Discovery & Selection

**Duration**: 2 minutes
**Goal**: Select and navigate to restaurant

```
┌─────────────────────┐
│   Home Feed         │ (2.1)
│                     │
│  Daily Budget Bar   │
│  2,421 kcal         │
│                     │
│  [Map] [List] ✓     │
│                     │
│  Restaurant Cards:  │
│  ├─ Green Salad Bar │ 92% Match
│  ├─ Healthy Ramen   │ 78% Match
│  └─ Fresh Poke Bowl │ 85% Match
└────┬────────┬───────┘
     │        │
     │        └─[Tap Map]──►┌─────────────────┐
     │                       │   Map View      │ (2.2)
     │                       │                 │
     │                       │  Google Maps    │
     │                       │  + Markers      │
     │                       │                 │
     │                       │  Bottom Sheet:  │
     │                       │  Restaurant List│
     │                       └────────┬────────┘
     │                                │
     │                       [Tap Restaurant]
     │                                │
     └─[Tap Restaurant Card]─────────┘
                    │
                    ▼
┌─────────────────────────────────┐
│   Restaurant Detail             │ (2.4)
│                                 │
│  ┌─────────────────────────┐   │
│  │   Restaurant Image      │   │
│  │   (With Match Score)    │   │
│  └─────────────────────────┘   │
│                                 │
│  Green Salad Bar                │
│  ⭐ 4.5 (1,200) • 300m • $$    │
│                                 │
│  🥗 Salad Bar • 🌱 Healthy      │
│  ✓ Gluten-free                  │
│                                 │
│  📍 300m • 4 min walk           │
│  ⏰ Open until 8 PM             │
│                                 │
│  Popular Items:                 │
│  ├─ Chicken Caesar (520 kcal)  │
│  ├─ Quinoa Bowl (680 kcal)     │
│  └─ Avocado Toast (450 kcal)   │
│                                 │
│  Recent Reviews:                │
│  "Fresh ingredients..."         │
│  "Perfect for lunch..."         │
│                                 │
│  [Navigate] [Save] [Call]       │
└────┬──────────────┬─────────────┘
     │              │
     │              └─[Save]──────►  Added to Favorites ✓
     │                              Back to detail view
     │
     ▼
┌─────────────────────┐
│  Navigation Started │ (2.6)
│                     │
│  Opens Google Maps  │
│  with directions    │
└─────────────────────┘
     │
     ▼
┌─────────────────────┐
│   User Arrives      │
│   at Restaurant     │
└─────────────────────┘
     │
     ▼
┌─────────────────────┐
│   Check-in Prompt   │ (2.7)
│   (Optional)        │
│                     │
│  "Did you visit?"   │
│  [Yes] [No] [Later] │
└─────────────────────┘
     │
     └──[Yes]──►  Logged interaction ✓
                  Update recommendations
```

**Parallel Actions:**
- **Heart Icon**: Save to favorites (any time)
- **Filter Button**: Adjust search criteria
- **Search Button**: Manual keyword search

**Alternative Paths:**
- **Empty Results** → Expand radius or relax filters
- **Network Error** → Show cached results + retry button
- **All Filtered** → Suggest "View Anyway" or expand search

---

## Flow 3: Behavioral Learning - Allergen Detection

**Duration**: 30 seconds
**Goal**: Implicit allergen learning

```
       DAY 1-3: User Interactions

┌─────────────────────┐
│   Home Feed         │
│                     │
│  Restaurant Cards   │
│  ├─ Italian Bistro  │
│  ├─ Pizza Paradise  │
│  └─ Pasta House     │
└──────────┬──────────┘
           │
           ├──[User views "Italian Bistro"]
           │  Dismisses without action
           │  Log: view_dismissed (cuisine: Italian, ingredient: Gluten)
           │
           ├──[User views "Pizza Paradise"]
           │  Dismisses without action
           │  Log: view_dismissed (cuisine: Italian, ingredient: Gluten)
           │
           └──[User views "Pasta House"]
              Dismisses without action
              Log: view_dismissed (cuisine: Italian, ingredient: Gluten)

           ▼
    ┌─────────────────┐
    │  AI Processing  │
    │                 │
    │  Pattern:       │
    │  - 3+ dismissals│
    │  - Cuisine: IT  │
    │  - Common: Gluten
    │                 │
    │  Confidence: 85%│
    │  → Trigger prompt
    └────────┬────────┘
             │
             ▼
┌─────────────────────────────────────┐
│   Micro-Interaction Prompt          │ (3.1)
│                                     │
│  We noticed you skip Italian        │
│  restaurants 🤔                     │
│                                     │
│  Do you avoid gluten?               │
│                                     │
│  [Yes, filter gluten]               │
│  [No, just not in the mood]        │
└────┬─────────────────────┬──────────┘
     │                     │
     │                     └─[No]──►  Decrease Italian affinity
     │                               Continue monitoring
     │                               No filter applied
     │
     └──[Yes]
        │
        ▼
┌─────────────────────┐
│  Allergen Added     │
│                     │
│  INSERT INTO        │
│  user_allergies:    │
│  - allergen: gluten │
│  - confidence: 0.85 │
│  - detected_at: NOW │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────┐
│   Confirmation Screen               │ (3.2)
│                                     │
│  ✅ Gluten filtered                 │
│                                     │
│  We'll avoid restaurants with       │
│  gluten-heavy menus                 │
│                                     │
│  You can change this anytime        │
│  in Settings                        │
│                                     │
│  [Got it]                           │
└──────────┬──────────────────────────┘
           │
           ▼
┌─────────────────────┐
│   Home Feed         │ (2.1 - Updated)
│                     │
│  Active Filters:    │
│  ✓ Gluten-free      │
│                     │
│  Restaurant Cards:  │
│  ├─ Green Salad Bar │ 92% Match ✓
│  ├─ Fresh Poke Bowl │ 85% Match ✓
│  └─ Thai Kitchen    │ 80% Match
│                     │
│  (Italian removed)  │
└─────────────────────┘
```

**System Actions:**
1. **Invalidate cache** → Force new restaurant query
2. **Update ranking** → Exclude gluten-containing items
3. **Filter future results** → Apply to all searches
4. **User profile updated** → Persistent across sessions

**Edge Cases:**
- **False Positive** → User can remove in Settings
- **Multiple Allergens** → Detect and prompt separately
- **Conflict with Explicit** → Auto-add without prompt if confidence > 90%

---

## Flow 4: Subscription Upgrade

**Duration**: 2 minutes
**Goal**: Convert free user to premium

```
┌─────────────────────┐
│   Home Feed         │ (Free Tier)
│                     │
│  Daily Searches:    │
│  10/10 used         │
│                     │
│  [View More Results]│
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────┐
│   Paywall Modal                     │ (4.1)
│                                     │
│  🔒 Daily Limit Reached             │
│                                     │
│  You've used all 10 free searches   │
│  today. Upgrade for unlimited!      │
│                                     │
│  ✨ Premium Features:               │
│  • Unlimited recommendations        │
│  • Post-workout suggestions         │
│  • Advanced filters                 │
│  • Ad-free experience               │
│                                     │
│  [View Plans] [Maybe Later]         │
└────┬────────────────────┬───────────┘
     │                    │
     │                    └─[Maybe Later]──► Back to Home Feed
     │                                      (No more searches today)
     │
     └──[View Plans]
        │
        ▼
┌─────────────────────────────────────────────────────┐
│   Subscription Plans                                │ (4.2)
│                                                     │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐
│  │   FREE         │  │   PREMIUM      │  │   PRO         │
│  │                │  │                │  │               │
│  │  $0/month      │  │  $2.99/month   │  │  $9.99/month  │
│  │                │  │                │  │               │
│  │  • 10/day      │  │  • Unlimited   │  │  • All Premium│
│  │  • Basic filters│  │  • Workout AI  │  │  • Team (6)   │
│  │  • Ads shown   │  │  • Advanced    │  │  • Data Export│
│  │                │  │  • Ad-free     │  │  • API Access │
│  │  [Current]     │  │  [Upgrade] ✓   │  │  [Upgrade]    │
│  └────────────────┘  └────────────────┘  └───────────────┘
│                                                     │
│  💡 Most users choose Premium                      │
│                                                     │
│  [Continue with FREE] [Upgrade to Premium]         │
└────┬────────────────────────────────────┬──────────┘
     │                                    │
     │                                    └──[Continue Free]
     │                                       Back to paywall
     │
     └──[Upgrade to Premium]
        │
        ▼
┌─────────────────────────────────────┐
│   Payment Flow                      │ (4.3)
│                                     │
│  Stripe Checkout                    │
│  ┌───────────────────────────────┐ │
│  │ Card Number                   │ │
│  │ [1234 5678 9012 3456]        │ │
│  │                               │ │
│  │ Expiry        CVV             │ │
│  │ [12/26]      [123]           │ │
│  │                               │ │
│  │ Name on Card                  │ │
│  │ [Sarah Johnson]              │ │
│  └───────────────────────────────┘ │
│                                     │
│  Billing: $2.99/month               │
│  (Cancel anytime)                   │
│                                     │
│  [Subscribe Now]                    │
└────┬────────────────────────────────┘
     │
     ├──[Payment Success]
     │  │
     │  ▼
     │  ┌─────────────────────┐
     │  │  Payment Success    │ (4.4)
     │  │                     │
     │  │  Welcome to Premium!│
     │  │  🎉                 │
     │  │                     │
     │  │  Your benefits:     │
     │  │  ✓ Unlimited access │
     │  │  ✓ Workout AI       │
     │  │  ✓ Advanced filters │
     │  │                     │
     │  │  [Start Exploring]  │
     │  └──────────┬──────────┘
     │             │
     │             ▼
     │  ┌─────────────────────┐
     │  │   Home Feed         │ (2.1 - Premium)
     │  │                     │
     │  │  💎 Premium Active  │
     │  │  Unlimited searches │
     │  │                     │
     │  │  Restaurant Cards   │
     │  │  (No limit)         │
     │  └─────────────────────┘
     │
     └──[Payment Failed]
        │
        ▼
        ┌─────────────────────┐
        │  Payment Failed     │
        │                     │
        │  ⚠️ Card Declined   │
        │                     │
        │  Please try:        │
        │  • Different card   │
        │  • Apple/Google Pay │
        │                     │
        │  [Try Again] [Cancel]
        └─────────────────────┘
```

**Key Features:**
- **Clear Value Prop** → Show specific benefits
- **Social Proof** → "Most users choose Premium"
- **Easy Cancellation** → "Cancel anytime" (builds trust)
- **Secure Payment** → Stripe PCI-compliant checkout

**Alternative Flows:**
- **Already Subscribed** → Redirect to account settings
- **Cancel Subscription** → Downgrade at billing cycle end
- **Failed Renewal** → Grace period (7 days) before downgrade

---

## Flow 5: Post-Workout Recommendation

**Duration**: 1 minute
**Goal**: Timely protein-rich recommendation

```
  BACKGROUND: Apple Health / Google Fit

┌─────────────────────┐
│  Workout Detected   │
│                     │
│  Type: HIIT         │
│  Duration: 60 min   │
│  Calories: 450      │
│  Time: 7:30 PM      │
└──────────┬──────────┘
           │
           ▼ (Within 30 minutes)
┌─────────────────────┐
│  System Processing  │
│                     │
│  IF:                │
│  - Workout < 2h ago │
│  - Meal time        │
│  - Premium user     │
│  THEN: Send notification
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────┐
│   Push Notification                 │
│                                     │
│  🏋️ Great workout! Burned 450 cal  │
│                                     │
│  Your dinner budget: 1,271 kcal     │
│                                     │
│  🥩 Protein-rich restaurants nearby:│
│  • Grilled Chicken House (95%)     │
│  • Fresh Poke Bowl (92%)            │
│                                     │
│  [View Recommendations]             │
└────┬────────────────────────────────┘
     │
     └──[Tap Notification]
        │
        ▼
┌─────────────────────────────────────┐
│   Post-Workout Feed                 │ (3.5)
│                                     │
│  💪 Post-Workout Recovery           │
│                                     │
│  Your budget: 1,271 kcal            │
│  (Earned 450 from workout)          │
│                                     │
│  🥩 High-Protein Options:           │
│                                     │
│  ┌──────────────────────────────┐  │
│  │ Grilled Chicken House        │  │
│  │ ⭐ 4.7 • 500m                │  │
│  │ Match: 95% 🎯                │  │
│  │ Est: 700-900 kcal            │  │
│  │ 🍗 High-protein • 35g protein│  │
│  │ [View Menu]                  │  │
│  └──────────────────────────────┘  │
│                                     │
│  ┌──────────────────────────────┐  │
│  │ Fresh Poke Bowl              │  │
│  │ ⭐ 4.6 • 600m                │  │
│  │ Match: 92% 🎯                │  │
│  │ Est: 650-850 kcal            │  │
│  │ 🍣 High-protein • 30g protein│  │
│  │ [View Menu]                  │  │
│  └──────────────────────────────┘  │
│                                     │
│  [Show All Nearby]                  │
└────┬────────────────────────────────┘
     │
     └──[Tap Restaurant]──► Restaurant Detail (2.4)
                            Normal flow continues
```

**Timing Logic:**
- **Workout Detection** → Within 30 min of workout end
- **Meal Time Check** → Only during meal windows (11am-2pm, 5pm-9pm)
- **User Preference** → Honor notification settings
- **Frequency Limit** → Max 1 post-workout notification per day

**Edge Cases:**
- **Workout at 3 AM** → Delay notification to breakfast (7 AM)
- **Multiple Workouts** → Aggregate calories, single notification
- **Already Ate** → Skip notification if check-in detected < 2h ago
- **Premium Feature** → Free users see in-app prompt only

---

## Flow 6: AI Food Scanning & Logging 🆕

**Duration**: 1-2 minutes
**Goal**: Scan food, get nutrition info, log meal

```
┌─────────────────────┐
│   Home Feed         │ (2.1)
│                     │
│  [Scan Button]      │
│  Bottom right FAB   │
└──────────┬──────────┘
           │
           └──[Tap Scan Button]
              │
              ▼
┌─────────────────────────────────────┐
│   Smart Menu Scanner                │ (5.1)
│                                     │
│  ┌──────────────────────────────┐  │
│  │   Camera Viewfinder          │  │
│  │                              │  │
│  │   [AI Ready - Waiting...]    │  │
│  │                              │  │
│  │   Point camera at food       │  │
│  └──────────────────────────────┘  │
│                                     │
│  Mode: [Food] [Menu] [Barcode]     │
│                                     │
│  Budget: 1,247 cal remaining       │
│                                     │
│  [Gallery] [📸 Capture] [History]  │
└────┬───────────────────────────────┘
     │
     ├──[Capture Photo]
     │  │
     │  ▼
     │  ┌─────────────────────┐
     │  │  AI Processing      │
     │  │                     │
     │  │  🤖 Analyzing...    │
     │  │  Using nateraw/food │
     │  │  (HuggingFace)      │
     │  │                     │
     │  │  ~100ms inference   │
     │  └──────────┬──────────┘
     │             │
     │             ▼
     │  ┌─────────────────────────────────────┐
     │  │   Scanner Results                   │ (5.2)
     │  │                                     │
     │  │  ✅ Detected: Pho Bo (92%)         │
     │  │                                     │
     │  │  ┌───────────────────────────────┐ │
     │  │  │ Estimated Nutrition            │ │
     │  │  │                                │ │
     │  │  │ 450 kcal                      │ │
     │  │  │ per serving (regular bowl)    │ │
     │  │  │                                │ │
     │  │  │ [-] 1 serving [+]             │ │
     │  │  └───────────────────────────────┘ │
     │  │                                     │
     │  │  Budget Impact:                     │
     │  │  1,247 - 450 = 797 cal remaining   │
     │  │                                     │
     │  │  Macros:                            │
     │  │  🥖 Carbs: 45g                      │
     │  │  🥩 Protein: 28g                    │
     │  │  🥑 Fat: 12g                        │
     │  │                                     │
     │  │  💡 AI Alternatives: (Premium)     │
     │  │  • Chicken Salad (-130 cal)        │
     │  │  • Pho Ga (-70 cal)                │
     │  │                                     │
     │  │  [Cancel] [✓ Log Meal]             │
     │  └────┬────────────────────┬──────────┘
     │       │                    │
     │       │                    └─[Cancel]──► Back to Scanner
     │       │
     │       └──[Log Meal]
     │          │
     │          ▼
     │  ┌─────────────────────────────────────┐
     │  │   Meal Logged Confirmation          │ (5.3)
     │  │                                     │
     │  │  ✅ Meal Logged!                    │
     │  │  🎉 Confetti Animation              │
     │  │                                     │
     │  │  Pho Bo - 450 cal                   │
     │  │  Lunch • 12:45 PM                   │
     │  │                                     │
     │  │  Budget Update:                     │
     │  │  1,247 → 797 cal remaining          │
     │  │                                     │
     │  │  🔥 7-day logging streak!           │
     │  │                                     │
     │  │  🤖 AI Insight:                     │
     │  │  "Great protein choice! Consider   │
     │  │   a lighter dinner (350-500 cal)"  │
     │  │                                     │
     │  │  [Back to Home] [Scan Another]     │
     │  └────┬─────────────────────┬─────────┘
     │       │                     │
     │       │                     └─[Scan Another]──► Scanner (5.1)
     │       │
     │       └──[Back to Home]
     │          │
     │          ▼
     │  ┌─────────────────────┐
     │  │   Home Feed         │ (2.1 - Updated)
     │  │                     │
     │  │  Budget: 797 cal    │ (Updated from 1,247)
     │  │  Consumed: 1,304 cal│ (Updated)
     │  │                     │
     │  │  "Your lunch was    │
     │  │   logged ✓"         │
     │  └─────────────────────┘
     │
     └──[Gallery Import]
        │
        ▼
        ┌─────────────────────┐
        │  Photo Gallery      │ (System)
        │                     │
        │  Select food photo  │
        └──────────┬──────────┘
                   │
                   └──► AI Processing → Results (same flow)
```

**AI Technology**:
- **Model**: `nateraw/food` (HuggingFace ViT)
- **Inference**: ~100ms on-device
- **Confidence**: Show % accuracy (90%+ = green)
- **Database**: USDA + Vietnamese food database
- **Privacy**: On-device processing, no images uploaded

**Scan Modes**:
1. **Food Mode**: Direct food recognition from camera
2. **Menu Mode**: OCR to extract menu text (Premium)
3. **Barcode Mode**: Scan packaged food barcodes (Pro)

**Edge Cases**:
- **Low Confidence (<70%)**: Prompt user to confirm/correct
- **Multiple Foods**: Show list, user selects one
- **Not Food**: Show "No food detected, try again"
- **Dark/Blurry**: Suggest better lighting/focus
- **Unknown Food**: Allow manual entry fallback

**Gamification**:
- **Logging Streak**: Track consecutive days of logging
- **Badges**: "First Scan", "Week Warrior", "Calorie Master"
- **Insights**: AI provides personalized tips after logging

---

## Navigation Structure

```
Bottom Tab Bar (Always Visible)

┌────────────┬────────────┬────────────┬────────────┐
│    Home    │    Map     │   Saved    │  Profile   │
│     🏠     │     📍     │     ❤️     │     👤     │
└─────┬──────┴─────┬──────┴─────┬──────┴─────┬──────┘
      │            │            │            │
      ▼            ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│Home Feed │ │Map View  │ │ Saved    │ │ Profile  │
│          │ │          │ │ Favorites│ │ Overview │
│Daily     │ │Google    │ │          │ │          │
│Budget    │ │Maps      │ │Collection│ │ Health   │
│          │ │          │ │          │ │ Stats    │
│Restaurant│ │Markers   │ │Restaurant│ │          │
│Cards     │ │          │ │List      │ │ Settings │
└──────────┘ └──────────┘ └──────────┘ └─────┬────┘
                                              │
                                              ▼
                                        ┌──────────┐
                                        │ Settings │
                                        │          │
                                        │ Account  │
                                        │ Prefs    │
                                        │ About    │
                                        └──────────┘
```

**Top-Level Screens** (No back button):
- Home Feed (2.1)
- Map View (2.2)
- Saved Favorites (2.9)
- Profile (2.10)

**Drill-Down Screens** (With back button):
- Restaurant Detail (2.4)
- Settings (2.11)
- Search/Filter (2.8)
- Subscription Plans (4.2)

---

## Summary Statistics

| Flow | Screens | Steps | Avg Duration | Success Rate Target |
|------|---------|-------|--------------|---------------------|
| Onboarding | 7 | 8 | 3-4 min | >80% completion |
| Discovery | 3-4 | 4-6 | 2 min | >25% CTR |
| Allergen Detection | 2 | 3 | 30 sec | >70% accept AI prompt |
| Subscription | 3 | 4 | 2 min | >10% conversion (free→premium) |
| Post-Workout | 2 | 2 | 1 min | >30% engagement (premium) |
| **AI Food Scanner** | 3 | 4-5 | 1-2 min | >60% successful log |

---

**Next Steps:**
1. Validate flows with usability testing
2. Measure actual durations with analytics
3. Identify drop-off points in funnels
4. A/B test subscription messaging
5. Optimize allergen detection confidence threshold

---

**Version**: 1.0
**Created**: 2026-01-06
**Author**: Wireframe Design Team
