# UI/UX Requirements

[Back: NFR](06-nfr.md) | [Index](00-index.md) | [Next: Deployment](08-deployment.md)

---

## Design Principles

1. **Clarity**: Information hierarchy clear at first glance
2. **Efficiency**: Common tasks in 3 clicks or less
3. **Consistency**: Same patterns across all screens
4. **Responsiveness**: Works on all device sizes
5. **Accessibility**: WCAG 2.1 AA compliant

---

## Design System

### Colors

**Primary Palette**:
| Color | Hex | Usage |
|-------|-----|-------|
| Primary | #1976D2 | Buttons, links, headers |
| Primary Dark | #1565C0 | Hover states |
| Primary Light | #42A5F5 | Backgrounds |

**Status Colors**:
| Status | Color | Hex |
|--------|-------|-----|
| Success | Green | #4CAF50 |
| Warning | Orange | #FF9800 |
| Error | Red | #F44336 |
| Info | Blue | #2196F3 |

**Reservation Status Colors**:
| Status | Color | Hex |
|--------|-------|-----|
| Pending | Yellow | #FFC107 |
| Confirmed | Blue | #2196F3 |
| Arrived | Teal | #009688 |
| In Progress | Orange | #FF9800 |
| Completed | Green | #4CAF50 |
| Cancelled | Gray | #9E9E9E |
| No-Show | Red | #F44336 |

**Temperature Zone Colors**:
| Zone | Color | Hex |
|------|-------|-----|
| Ambient | Green | #4CAF50 |
| Chilled | Blue | #2196F3 |
| Frozen | Purple | #9C27B0 |

### Typography

| Element | Font | Size | Weight |
|---------|------|------|--------|
| H1 | Roboto | 32px | 500 |
| H2 | Roboto | 24px | 500 |
| H3 | Roboto | 20px | 500 |
| Body | Roboto | 16px | 400 |
| Small | Roboto | 14px | 400 |
| Caption | Roboto | 12px | 400 |

**Japanese**: Noto Sans JP (fallback)

### Spacing

| Size | Value | Usage |
|------|-------|-------|
| xs | 4px | Tight spacing |
| sm | 8px | Related elements |
| md | 16px | Component padding |
| lg | 24px | Section spacing |
| xl | 32px | Major sections |

### Components

**Buttons**:
- Primary: Filled, rounded corners (4px)
- Secondary: Outlined
- Text: No background
- Icon: Circular

**Cards**:
- Shadow: 0 2px 4px rgba(0,0,0,0.1)
- Border radius: 8px
- Padding: 16px

**Tables**:
- Striped rows (alternating background)
- Sticky header
- Sortable columns
- Pagination: 20, 50, 100 rows

**Forms**:
- Label above input
- Validation inline
- Required fields marked with *
- Error messages below input

---

## Screen Layouts

### Dashboard Layout

```
┌─────────────────────────────────────────────────────────────┐
│  Logo    Search          Notifications  User Menu  Lang    │
├──────────┬──────────────────────────────────────────────────┤
│          │                                                  │
│  Sidebar │              Main Content Area                   │
│          │                                                  │
│  - Home  │   ┌─────────────────────────────────────────┐   │
│  - Sched │   │         Page Header + Actions           │   │
│  - Reserv│   └─────────────────────────────────────────┘   │
│  - Analyt│   ┌─────────────────────────────────────────┐   │
│  - Settin│   │                                         │   │
│          │   │             Content Area                │   │
│          │   │                                         │   │
│          │   └─────────────────────────────────────────┘   │
└──────────┴──────────────────────────────────────────────────┘
```

### Mobile Layout

```
┌───────────────────────┐
│ ≡  Logo   🔔  👤     │
├───────────────────────┤
│                       │
│    Content Area       │
│                       │
│                       │
│                       │
├───────────────────────┤
│ 🏠  📅  📊  ⚙️       │
└───────────────────────┘
```

---

## Key Screens

### 1. Daily Schedule (Warehouse Manager)

**Purpose**: View and manage today's reservations

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  Today's Schedule          Nov 25, 2025    [◀] [▶] [Today] │
├─────────────────────────────────────────────────────────────┤
│  Summary: 12 Arrivals | 3 Pending | 2 In Progress | 8 Done │
├─────────────────────────────────────────────────────────────┤
│  Filters: [All Berths ▼] [All Status ▼] [All Temp ▼]       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Time    Berth 1      Berth 2      Berth 3      Berth 4    │
│  ─────   ─────────    ─────────    ─────────    ─────────  │
│  08:00   ┌───────┐                                         │
│          │ABC-111│                                         │
│  08:30   │✓ Done │    ┌───────┐                           │
│          └───────┘    │XYZ-222│                           │
│  09:00               │⏳ Prog │    ┌───────┐              │
│                      └───────┘    │TKY-300│              │
│  09:30                            │🔵 Conf│              │
│                                   └───────┘              │
└─────────────────────────────────────────────────────────────┘
```

**Features**:
- Drag-drop rescheduling
- Click card for details
- Color-coded by status
- Temperature zone badges (❄️ 🌡️)
- Priority indicators (🔴 High)

### 2. Real-time Dashboard (Warehouse Staff)

**Purpose**: Monitor live operations on tablet

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  Live Operations Dashboard               Last update: Now   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ 🟢 Berth 1  │  │ 🟡 Berth 2  │  │ 🔴 Berth 3  │     │
│  │ Available   │  │ ABC-111     │  │ XYZ-222     │     │
│  │             │  │ 12 min ⏱️   │  │ 35 min ⚠️  │     │
│  │             │  │ 8 pallets   │  │ 20 pallets  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Incoming (Next 30 min)                                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ 09:30  TKY-300 あ  │  XYZ Logistics  │ 5 pallets ❄️ │  │
│  │ 09:30  OSK-500 い  │  ABC Transport  │ 12 boxes 🌡️  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  Waiting Area: 2 trucks                                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ NGY-100 う  │ Waiting 15 min │ [Assign Berth]       │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

**Features**:
- Large touch targets (min 44×44px)
- Auto-refresh every 5 seconds
- Alert sounds for arrivals
- Quick actions (check-in, assign)

### 3. Booking Form (Transport Company)

**Purpose**: Create new reservation

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  New Reservation                              [Cancel] [→] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Step 1 of 4: Location & Time                              │
│  ━━━━━━━━━━━━━━━●━━━━━━━○━━━━━━━○━━━━━━━○                  │
│                                                             │
│  Warehouse *                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Tokyo DC                                        ▼   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  Date *                        Time Slot *                 │
│  ┌──────────────────┐         ┌──────────────────────┐    │
│  │ 2025-11-25   📅  │         │ 09:00 - 09:30    ▼  │    │
│  └──────────────────┘         └──────────────────────┘    │
│                                                             │
│  ℹ️ 5 slots available at 9:00 AM                          │
│                                                             │
│  Temperature Zone                                          │
│  ○ Ambient  ○ Chilled ❄️  ○ Frozen ❄️❄️                   │
│                                                             │
│  Priority                                                  │
│  ○ Normal  ○ High 🔴  (Emergency: contact warehouse)      │
│                                                             │
│                                          [Continue →]      │
└─────────────────────────────────────────────────────────────┘
```

**Validation**:
- Lead time check (24h notice)
- Peak time availability
- Temperature zone availability
- Inline error messages

### 4. Driver Check-in (Mobile)

**Purpose**: QR scan landing page

**Layout**:
```
┌───────────────────────┐
│                       │
│     ✅ Checked In     │
│                       │
│  ━━━━━━━━━━━━━━━━━━  │
│                       │
│  Tokyo 300 あ 12-34   │
│  Yamada Taro          │
│                       │
│  ━━━━━━━━━━━━━━━━━━  │
│                       │
│  Please proceed to:   │
│                       │
│  ┌─────────────────┐  │
│  │                 │  │
│  │    BERTH 3      │  │
│  │                 │  │
│  │   → Turn left   │  │
│  │   → 2nd bay     │  │
│  └─────────────────┘  │
│                       │
│  ━━━━━━━━━━━━━━━━━━  │
│                       │
│  Questions?           │
│  📞 03-1234-5678      │
│                       │
└───────────────────────┘
```

**Features**:
- Large text (readable while driving)
- High contrast
- Minimal scrolling
- Works offline (cached)
- **Voice Guidance**: Text-to-speech navigation instructions

### 5. Analytics Dashboard (Manager)

**Purpose**: View performance metrics

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  Analytics                  Nov 2025         [Export CSV]  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐       │
│  │   450   │  │  8.5    │  │  82%    │  │  87%    │       │
│  │ Trucks  │  │ min     │  │ Util.   │  │ On-time │       │
│  │ ▲ 12%   │  │ ▼ 15%   │  │ ▲ 5%    │  │ ▲ 8%    │       │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘       │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Wait Time Trend                    [Day] [Week] [Month]   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │     ╭╮                                              │   │
│  │  ╭──╯ ╰──╮    ╭──╮                                 │   │
│  │ ─╯       ╰────╯  ╰─────────────                    │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  By Berth                    By Company                    │
│  ┌────────────────────┐     ┌────────────────────────┐    │
│  │ ████████ B1  6min  │     │ ████████ XYZ  6min     │    │
│  │ ██████   B2  8min  │     │ ██████   ABC  8min     │    │
│  │ ████     B3  12min │     │ ████     DEF  12min    │    │
│  └────────────────────┘     └────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 6. Approval Queue (Manager)

**Purpose**: Review and approve/reject change requests

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  Pending Approvals (3)                                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ⏱️ Time Change Request                              │   │
│  │ ───────────────────────────────────────────────────  │   │
│  │ RES-20251125-0042  │  XYZ Logistics                 │   │
│  │                                                      │   │
│  │ Original: Nov 25, 9:00 AM                           │   │
│  │ Requested: Nov 25, 2:00 PM                          │   │
│  │ Reason: Driver scheduling conflict                  │   │
│  │                                                      │   │
│  │ Submitted: 10 min ago                               │   │
│  │                                                      │   │
│  │ ✓ 2:00 PM slot available                            │   │
│  │                                                      │   │
│  │ [Reject]                              [Approve ✓]   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Accessibility Requirements

### WCAG 2.1 AA Compliance

| Requirement | Implementation |
|-------------|----------------|
| Color contrast | Min 4.5:1 ratio |
| Focus indicators | Visible outline |
| Keyboard navigation | Full support |
| Screen reader | ARIA labels |
| Text scaling | Up to 200% |
| Motion | Reduce motion option |

### Touch Targets

| Device | Minimum Size |
|--------|--------------|
| Mobile | 44×44px |
| Tablet | 44×44px |
| Desktop | 32×32px |

---

## Responsive Breakpoints

| Breakpoint | Width | Layout |
|------------|-------|--------|
| Mobile | < 600px | Single column |
| Tablet | 600-1024px | Compact sidebar |
| Desktop | > 1024px | Full sidebar |

---

[Back: NFR](06-nfr.md) | [Index](00-index.md) | [Next: Deployment](08-deployment.md)
