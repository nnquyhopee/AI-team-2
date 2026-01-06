# Berth Management Wireframes

Interactive HTML/JS prototypes for Berth Management Warehouse Berth Management System.

## Screens

### 1. Driver Mobile (PWA)

**File**: `01-driver-mobile.html`
**Target**: Mobile (375x812px)
**User**: Truck drivers

**Features**:

- QR code scanner simulation
- Reservation confirmation
- Check-in flow
- Berth assignment display
- Work progress tracking
- Completion summary

**Flow**:

1. Scan QR code (simulated)
2. View reservation details
3. Confirm check-in
4. Navigate to assigned berth
5. Track work in progress
6. View completion summary

### 2. Staff Tablet Dashboard

**File**: `02-staff-tablet.html`
**Target**: Tablet (768-1024px)
**User**: Warehouse staff

**Features**:

- Real-time reservation list
- Auto-refresh (5s countdown)
- Status filtering (All/Scheduled/Active/Completed)
- Quick actions (Assign berth, Complete work)
- Live timers for in-progress work
- Quick check-in button
- Today's statistics

**Interactive Elements**:

- Click status filter tabs to filter reservations
- Live countdown timer (resets every 5 seconds)
- Live work duration timers for in-progress reservations
- Action buttons (View, Edit, Assign Berth, Complete)

### 3. Manager Desktop Calendar

**File**: `03-manager-desktop.html`
**Target**: Desktop (>1024px)
**User**: Warehouse managers

**Features**:

- Calendar view with time slots
- Berth-by-time grid layout
- Color-coded reservations (Inbound/Outbound/Completed)
- Click empty slots to create reservations
- Click reservations to view details
- Date navigation (Previous/Today/Next)
- Bulk confirm action
- KPI summary cards

**Interactive Elements**:

- Click reservation blocks to view details
- Click empty cells to create new reservations
- Date navigation buttons
- Bulk confirm button
- New reservation button

### 4. Analytics Dashboard

**File**: `04-analytics-dashboard.html`
**Target**: Desktop (>1024px)
**User**: Managers & Admins

**Features**:

- 4 KPI cards (Wait Time, Work Duration, Utilization, On-Time Rate)
- Wait Time by Hour chart (Bar + Line combo)
- Daily Throughput chart (Line)
- Work Duration Distribution chart (Bar)
- Inbound vs Outbound chart (Doughnut)
- Berth Utilization Heatmap (interactive grid)
- Period selector (Today/Last 7 Days/Last 30 Days/Custom)
- Export to PDF/CSV/PNG

**Charts** (using Chart.js):

- Interactive charts with hover tooltips
- Real-time data visualization
- Color-coded for clarity

## How to Use

1. **Open the wireframes**:
   - Start with `index.html` to see all available screens
   - Or open individual HTML files directly in a web browser

2. **No server required**:
   - All wireframes are static HTML/CSS/JS
   - No build process or dependencies needed
   - Just open in browser and interact

3. **Interactive features**:
   - All buttons and interactions show alerts explaining what would happen in the real app
   - Timers and counters update in real-time
   - Charts are fully interactive (hover for tooltips)

4. **Best viewed on**:
   - Chrome, Firefox, Safari, Edge (latest versions)
   - Mobile screen: Use Chrome DevTools Device Mode for `01-driver-mobile.html`
   - Tablet: Resize browser to 768-1024px for `02-staff-tablet.html`
   - Desktop: Full screen for `03-manager-desktop.html` and `04-analytics-dashboard.html`

## Tech Stack

- **HTML5**: Structure
- **CSS3**: Styling with gradients, transitions, animations
- **Vanilla JavaScript**: Interactivity, timers, filtering
- **Chart.js 4.4.0**: Analytics charts (loaded from CDN)

## Design System

- **Colors**:
  - Primary: `#1976d2` (Blue)
  - Success: `#4caf50` (Green)
  - Warning: `#ff9800` (Orange)
  - Info: `#00bcd4` (Cyan)
- **Typography**: Inter (system fallback to -apple-system, BlinkMacSystemFont, Segoe UI)
- **Shadows**: Layered box-shadows for depth
- **Transitions**: 0.3s ease for smooth interactions
- **Border Radius**: 8-20px for modern, friendly look

## Next Steps

After reviewing wireframes:

1. Adjust UI/UX based on feedback
2. Create high-fidelity mockups in Figma (optional)
3. Start implementing with React + MUI v7
4. Integrate with backend API (see `/docs/api/openapi.yaml`)

## Notes

- All data is **mock data** for demonstration
- Timers and auto-refresh are **simulated**
- Real app will fetch data from API endpoints
- Real QR scanning requires camera permission and QR library
- Charts will be populated with real analytics data
