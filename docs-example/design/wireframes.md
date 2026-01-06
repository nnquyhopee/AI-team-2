# Berth Management System - Screen Wireframes

**Version**: 1.0.0
**Last Updated**: 2024-12-28

---

## Overview

Screen layouts and component specifications for key user interfaces.

---

## 1. Dashboard Layout (Desktop)

Master layout template for all dashboard screens.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Logo [240px]      Search [flex]        Notifications  User Menu  Lang      │
│                                              [Bell]     [Avatar]  [Globe]   │
├──────────────────┬──────────────────────────────────────────────────────────┤
│                  │                                                          │
│  SIDEBAR [240px] │                  MAIN CONTENT AREA                       │
│                  │                                                          │
│  ┌────────────┐  │   ┌────────────────────────────────────────────────┐    │
│  │ Dashboard  │  │   │         PAGE HEADER + ACTIONS                  │    │
│  │ Schedule   │  │   │   Title               [Primary] [Secondary]    │    │
│  │ Reserv.    │  │   └────────────────────────────────────────────────┘    │
│  │ Analytics  │  │                                                          │
│  │ Settings   │  │   ┌────────────────────────────────────────────────┐    │
│  └────────────┘  │   │                                                │    │
│                  │   │              CONTENT AREA                      │    │
│  ──────────────  │   │                                                │    │
│                  │   │   Cards, Tables, Forms, Charts                 │    │
│  [Collapse ◀]    │   │                                                │    │
│                  │   └────────────────────────────────────────────────┘    │
└──────────────────┴──────────────────────────────────────────────────────────┘
```

**Specifications**:

- Sidebar: 240px (desktop), 72px (collapsed), hidden on mobile
- Header: 64px height, sticky
- Content padding: 24px
- Max content width: 1440px (centered on xl screens)

---

## 2. Mobile Layout

```
┌─────────────────────────┐
│  ≡ Logo      🔔  👤    │  ← Header (56px)
├─────────────────────────┤
│                         │
│                         │
│     Content Area        │
│     (scrollable)        │
│                         │
│                         │
│                         │
├─────────────────────────┤
│  🏠   📅   📊   ⚙️    │  ← Bottom Nav (56px)
└─────────────────────────┘
```

**Bottom Navigation Items**:

1. Home/Dashboard
2. Schedule/Reservations
3. Analytics
4. Settings/Profile

---

## 3. Login Page

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                          [Logo - 120px]                                     │
│                                                                             │
│                    ┌──────────────────────────────┐                         │
│                    │   Welcome Back               │                         │
│                    │                              │                         │
│                    │   Email *                    │                         │
│                    │   ┌────────────────────────┐ │                         │
│                    │   │ email@example.com      │ │                         │
│                    │   └────────────────────────┘ │                         │
│                    │                              │                         │
│                    │   Password *                 │                         │
│                    │   ┌────────────────────────┐ │                         │
│                    │   │ ●●●●●●●●            👁 │ │                         │
│                    │   └────────────────────────┘ │                         │
│                    │                              │                         │
│                    │   □ Remember me   Forgot?   │                         │
│                    │                              │                         │
│                    │   ┌────────────────────────┐ │                         │
│                    │   │       Sign In          │ │                         │
│                    │   └────────────────────────┘ │                         │
│                    │                              │                         │
│                    │   Don't have an account?    │                         │
│                    │   Contact your admin        │                         │
│                    └──────────────────────────────┘                         │
│                                                                             │
│                    © 2024 Berth Management                                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Specifications**:

- Card: max-width 400px, centered
- Card padding: 32px
- Input spacing: 16px between fields
- Button: full width, 44px height

---

## 4. Daily Schedule (Warehouse Manager)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Today's Schedule              Nov 25, 2025    [◀] [Today] [▶]             │
├─────────────────────────────────────────────────────────────────────────────┤
│  Summary Cards (4 cols)                                                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐                       │
│  │    12    │ │     3    │ │     2    │ │     8    │                       │
│  │ Arrivals │ │ Pending  │ │ Progress │ │ Complete │                       │
│  │  ▲ 3%   │ │  ▼ 1    │ │  → 0    │ │  ▲ 2    │                       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘                       │
├─────────────────────────────────────────────────────────────────────────────┤
│  Filters: [All Berths ▼] [All Status ▼] [All Temp ▼]        [+ Emergency] │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  TIME     │  BERTH 1    │  BERTH 2    │  BERTH 3    │  BERTH 4           │
│  ─────────┼─────────────┼─────────────┼─────────────┼────────────         │
│  08:00    │  ┌────────┐ │             │             │                     │
│           │  │ABC-111 │ │             │             │                     │
│  08:30    │  │ ✓ Done │ │ ┌────────┐ │             │                     │
│           │  └────────┘ │ │XYZ-222 │ │             │                     │
│  09:00    │             │ │⏳ Prog │ │ ┌────────┐ │                     │
│           │             │ └────────┘ │ │TKY-300 │ │                     │
│  09:30    │             │             │ │🔵 Conf │ │                     │
│           │             │             │ └────────┘ │                     │
│  10:00    │             │             │             │ ┌────────┐          │
│           │             │             │             │ │OSK-500 │          │
│           │             │             │             │ │⏱ Pend │          │
│           │             │             │             │ └────────┘          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Reservation Card**:

- Width: fills berth column
- Height: proportional to duration
- Color: status color (10% bg, 100% left border)
- Content: plate number, status icon, driver name
- Badge: temp zone icon (❄️ for frozen, 🌡️ for chilled)
- Priority: red dot indicator

**Interactions**:

- Click card → Detail modal
- Drag card → Reschedule (if allowed)
- Right-click → Context menu

---

## 5. Real-Time Operations Dashboard (Tablet)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Live Operations Dashboard                           Last update: Now  🔄  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐             │
│  │   🟢 BERTH 1    │  │   🟡 BERTH 2    │  │   🔴 BERTH 3    │             │
│  │   Available     │  │   ABC-111 あ    │  │   XYZ-222 い    │             │
│  │                 │  │   ⏱️ 12 min     │  │   ⏱️ 35 min ⚠️  │             │
│  │                 │  │   📦 8 pallets  │  │   📦 20 pallets │             │
│  │   [Assign]      │  │   [Complete]    │  │   [Escalate]    │             │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘             │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  Incoming (Next 30 min)                                              [See All]│
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ 09:30  TKY-300 あ    XYZ Logistics     5 pallets  ❄️ Frozen          │ │
│  ├────────────────────────────────────────────────────────────────────────┤ │
│  │ 09:30  OSK-500 い    ABC Transport    12 boxes   🌡️ Chilled          │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  Waiting Area: 2 trucks                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ NGY-100 う   │  Waiting 15 min    │  [Check In]   [Assign Berth ▼]    │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Specifications**:

- Large touch targets: 44px minimum
- Auto-refresh: 5 seconds
- Berth cards: min-width 200px
- Status indicators: large, colored dots

---

## 6. Reservation List

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Reservations                                           [+ New Reservation] │
├─────────────────────────────────────────────────────────────────────────────┤
│  Tabs: [Upcoming] [Today] [Past] [All]                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│  Search: [🔍 Search by plate, company...]   [Filter ▼]   [Export CSV]      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  │ Status    │ Date/Time        │ Plate      │ Company        │ Actions   │
│  ├───────────┼──────────────────┼────────────┼────────────────┼───────────┤
│  │ 🔵 Conf   │ Nov 25, 09:00   │ TKY-300 あ │ XYZ Logistics  │ ⋯         │
│  │ 🟡 Pend   │ Nov 25, 09:30   │ OSK-500 い │ ABC Transport  │ ⋯         │
│  │ 🟢 Done   │ Nov 25, 08:00   │ ABC-111 う │ DEF Shipping   │ ⋯         │
│  │ ⚪ Canc   │ Nov 25, 10:00   │ NGY-100 え │ GHI Freight    │ ⋯         │
│  │ 🔴 NoSw   │ Nov 24, 14:00   │ FUK-200 お │ JKL Express    │ ⋯         │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│  Showing 1-20 of 156          [◀] 1 2 3 4 5 ... 8 [▶]   [20 ▼] per page   │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Table Features**:

- Sortable columns (click header)
- Row hover highlight
- Actions menu: View, Edit, Cancel, Reschedule
- Status chip with color
- Pagination: 20, 50, 100 options

---

## 7. New Reservation Form (Multi-Step)

### Step 1: Location & Time

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  New Reservation                                          [Cancel] [Next →]│
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Step 1 of 4: Location & Time                                              │
│  ━━━━━━━━━━━━━━━━●━━━━━━━━━━━○━━━━━━━━━━━○━━━━━━━━━━━○                     │
│  Location        Vehicle       Cargo         Review                        │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Warehouse *                                                        │   │
│  │  ┌───────────────────────────────────────────────────────────┐     │   │
│  │  │ Tokyo DC                                              ▼   │     │   │
│  │  └───────────────────────────────────────────────────────────┘     │   │
│  │                                                                     │   │
│  │  Date *                            Time Slot *                      │   │
│  │  ┌─────────────────────┐          ┌─────────────────────────┐     │   │
│  │  │ 2025-11-25    📅    │          │ 09:00 - 09:30       ▼   │     │   │
│  │  └─────────────────────┘          └─────────────────────────┘     │   │
│  │                                                                     │   │
│  │  ℹ️ 5 slots available at 9:00 AM                                   │   │
│  │                                                                     │   │
│  │  Temperature Zone                                                   │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐                           │   │
│  │  │ ○ Amb.  │ │ ○ Chill. │ │ ○ Frozen │                           │   │
│  │  │   🌡️    │ │   ❄️     │ │   ❄️❄️   │                           │   │
│  │  └──────────┘ └──────────┘ └──────────┘                           │   │
│  │                                                                     │   │
│  │  Priority                                                          │   │
│  │  ○ Normal   ○ High 🔴 (Emergency: contact warehouse)              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Validation**:

- Lead time check (24h notice)
- Peak time availability
- Temperature zone availability
- Inline error messages

---

## 8. Analytics Dashboard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Analytics                       Nov 2025    [Custom ▼]     [Export CSV]   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  KPI Cards                                                                  │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐               │
│  │    450    │  │    8.5    │  │    82%    │  │    87%    │               │
│  │  Trucks   │  │   min     │  │   Util.   │  │  On-time  │               │
│  │  ▲ 12%   │  │  ▼ 15%   │  │  ▲ 5%    │  │  ▲ 8%    │               │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘               │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Wait Time Trend                                     [Day] [Week] [Month]  │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                                                                        │ │
│  │  12 ─ ╭╮                                                              │ │
│  │      ╭╯ ╰──╮     ╭──╮                                                 │ │
│  │   8 ─╯     ╰─────╯  ╰───────                                          │ │
│  │   4 ─                                                                  │ │
│  │   0 ─────────────────────────────────────────────────────────         │ │
│  │       Mon   Tue   Wed   Thu   Fri   Sat   Sun                         │ │
│  │                                                                        │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
├──────────────────────────────────┬──────────────────────────────────────────┤
│  By Berth                        │  By Company                              │
│  ┌──────────────────────────────┐│  ┌──────────────────────────────────────┐│
│  │ ████████████  B1   6min     ││  │ ████████████  XYZ Log.    6min       ││
│  │ ██████████    B2   8min     ││  │ ██████████    ABC Trans.  8min       ││
│  │ ████████      B3   10min    ││  │ ████████      DEF Ship.   10min      ││
│  │ ██████        B4   12min    ││  │ ██████        GHI Frt.    12min      ││
│  └──────────────────────────────┘│  └──────────────────────────────────────┘│
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Chart Types**:

- KPIs: Stat cards with trend indicators
- Wait Time: Line chart (Recharts/ApexCharts)
- By Berth/Company: Horizontal bar charts
- Utilization: Gauge or progress rings

---

## 9. Settings Page

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Settings                                                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐                                                           │
│  │ Profile     │  ┌─────────────────────────────────────────────────────┐ │
│  │ Security    │  │  Profile Settings                                   │ │
│  │ Notif.      │  │                                                     │ │
│  │ Appearance  │  │  Avatar                                             │ │
│  │ Language    │  │  ┌────┐                                            │ │
│  │             │  │  │ 👤 │  [Change Photo]                            │ │
│  │             │  │  └────┘                                            │ │
│  │             │  │                                                     │ │
│  │             │  │  Full Name *                                        │ │
│  │             │  │  ┌─────────────────────────────────────────────┐   │ │
│  │             │  │  │ Tanaka Taro                                 │   │ │
│  │             │  │  └─────────────────────────────────────────────┘   │ │
│  │             │  │                                                     │ │
│  │             │  │  Email *                                            │ │
│  │             │  │  ┌─────────────────────────────────────────────┐   │ │
│  │             │  │  │ tanaka@example.com                          │   │ │
│  │             │  │  └─────────────────────────────────────────────┘   │ │
│  │             │  │                                                     │ │
│  │             │  │  Phone                                              │ │
│  │             │  │  ┌─────────────────────────────────────────────┐   │ │
│  │             │  │  │ +81 90-1234-5678                            │   │ │
│  │             │  │  └─────────────────────────────────────────────┘   │ │
│  │             │  │                                                     │ │
│  │             │  │                          [Cancel] [Save Changes]   │ │
│  │             │  └─────────────────────────────────────────────────────┘ │
│  └─────────────┘                                                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Navigation**:

- Tabs on left (desktop) or top (mobile)
- Active tab highlighted
- Content area scrollable

---

## 10. Driver Check-In (Mobile PWA)

```
┌─────────────────────────────┐
│                             │
│         ✅                  │
│      Checked In             │
│                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━  │
│                             │
│     Tokyo 300 あ 12-34      │
│        Yamada Taro          │
│                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━  │
│                             │
│    Please proceed to:       │
│                             │
│  ┌───────────────────────┐  │
│  │                       │  │
│  │      BERTH 3          │  │
│  │      🟢 Ready         │  │
│  │                       │  │
│  │    → Turn left        │  │
│  │    → 2nd bay          │  │
│  │                       │  │
│  └───────────────────────┘  │
│                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━  │
│                             │
│    Questions?               │
│    📞 03-1234-5678         │
│                             │
│  [🔊 Voice Directions]     │
│                             │
└─────────────────────────────┘
```

**Specifications**:

- Large text (readable while driving)
- High contrast colors
- Minimal scrolling
- Works offline (PWA cached)
- Voice guidance button

---

## Component Specifications Summary

| Component | Min Touch | Border Radius | Padding |
| --------- | --------- | ------------- | ------- |
| Button    | 44px      | 8px           | 8-16px  |
| Card      | -         | 12px          | 16px    |
| Input     | 44px      | 8px           | 10-14px |
| Chip      | 24-32px   | 8px           | 4-8px   |
| List Item | 44px      | 8px           | 12px    |
| Dialog    | -         | 16px          | 24px    |

---

## Related Documents

- [Design System](./design-system.md)
- [UI Requirements (PRD)](../prd-v2/technical/07-ui-requirements.md)
- [User Personas](../prd-v2/business/04-user-personas.md)
