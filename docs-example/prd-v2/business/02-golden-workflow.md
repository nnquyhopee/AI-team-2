# Golden Workflow - End-to-End Process

[Back: Overview](01-overview.md) | [Index](00-index.md) | [Next: Modules](03-modules.md)

---

## The Golden Workflow

This document describes the **ideal end-to-end workflow** from booking to completion.

---

## Actors

**External Users**:

- **Shipper** (cargo owner, client)
- **Transport Company** (logistics provider)
- **Driver** (truck operator)

**Internal Users**:

- **Warehouse Manager** (operations oversight)
- **Warehouse Staff** (reception, coordination)
- **Forklift Operator** (loading/unloading)

**System Components**:

- **Booking Portal** (web app)
- **Staff Dashboard** (web app + tablet)
- **Driver Mobile** (PWA)
- **Backend System** (API, database, notifications)
- **Hardware** (gates, ANPR cameras, LED displays, handheld terminals)

---

## Phase 1: Reservation & Planning

### Day -1: Booking Reservation

**Scenario**: Transport company needs to deliver 12 pallets of electronics to warehouse on Nov 25, 9:00 AM

#### Step 1.1: Transport Company Books Slot

**Actor**: Transport Company Admin (or Driver or Shipper)

**Actions**:

1. Login to Berth Management booking portal
2. Select:
   - Warehouse: "Tokyo DC"
   - Date: Nov 25, 2025
   - Time slot: 9:00-9:30 AM
3. Fill cargo details:
   - Type: Electronics
   - **Temperature zone**: Ambient
   - **Handling notes**: Fragile, handle with care
   - Quantity: 12 pallets
   - Client: ABC Corp (shipper)
4. Upload delivery slip (PDF)
5. Enter vehicle info:
   - Type: 4-ton truck
   - Plate: Tokyo 300 あ 12-34
   - Driver: Yamada Taro
   - Phone: +81-90-1234-5678
6. **Select priority**: Normal (or High for urgent)
7. Submit reservation

**System Validation**:

- **Lead time check**: Booking must be 24+ hours ahead (configurable)
- **Peak time check**: Max 5 slots at 9:00 AM (configurable)
- **Berth availability**: 30 min slot available
- **Temperature zone match**: Berth supports ambient cargo

**System Response**:

- Generate unique reservation ID: `RES-20251125-0001`
- If `auto_confirm` = true → instant confirmation
- If `auto_confirm` = false → status = "Pending"

**Notifications**:

- Email to transport company: "Reservation created, pending confirmation"
- SMS to driver: "Booking submitted for Tokyo DC, Nov 25 9:00 AM"

---

#### Step 1.2: Warehouse Staff Reviews & Confirms

**Actor**: Warehouse Manager/Staff

**Actions**:

1. Open staff dashboard → "Pending" queue
2. See pending reservation:
   ```
   [Pending] Nov 25, 9:00-9:30 AM
   Truck: Tokyo 300 あ 12-34
   Cargo: 12 pallets electronics (Ambient)
   Handling: Fragile
   Priority: Normal
   Company: XYZ Logistics
   ```
3. Check:
   - Berth availability (system suggests Berth 3)
   - **Temperature zone match**: Berth 3 = Ambient ✓
   - Cargo staging area ready
   - Forklift operator scheduled
4. Click "Confirm Reservation"
5. Assign specific berth: "Berth 3"
6. Add internal notes: "Priority shipment, prep staging area"

**System Response**:

- Update status: Pending → Confirmed
- Assign berth (auto or manual)
- Block time slot (no double-booking)

**Notifications**:

- Email to transport company: "Reservation confirmed!"
- SMS to driver with QR code:
  ```
  ✅ Confirmed: Tokyo DC
  Nov 25, 9:00 AM
  Berth: 3
  QR code: [image]
  ```

---

#### Step 1.3: Pre-Arrival Preparation

**Actor**: Warehouse Staff

**Time**: Morning of Nov 25 (before 9:00 AM)

**Actions**:

1. Review day's schedule on tablet:

   ```
   Today: Nov 25, 2025
   8 arrivals scheduled

   ✅ 08:00 - Truck ABC-111 (Berth 1) - Checked in
   🔵 09:00 - Truck Tokyo 300 あ (Berth 3) - Scheduled [Ambient, Fragile]
   🔵 10:00 - Truck XYZ-999 (Berth 2) - Scheduled [Cold]
   ```

2. Prepare Berth 3:
   - Clear staging area
   - Notify forklift operator
   - Review delivery slip

---

### Reminder System

**Automated Notifications**:

**24 Hours Before**:

- Email reminder to transport company

**2 Hours Before**:

- SMS to driver:
  ```
  Reminder: Tokyo DC arrival in 2 hours
  Time: 9:00 AM
  Berth: 3
  QR check-in: https://navi.port/c/RES-20251125-0001
  ```

---

## Phase 2: Arrival & Check-In

### Day 0, 8:55 AM: Truck Arrives

#### Step 2.1: Gate Check-In

**Method Options**:

1. **QR Scan** (Driver scans QR on phone)
2. **ANPR Camera** (Automatic plate recognition)
3. **Handheld Terminal** (Staff scans at gate)
4. **Manual Entry** (Staff types plate number)

**QR Flow**:

1. Driver stops at gate
2. Sees poster: "Scan QR to Check In"
3. Scans QR code
4. Landing page shows:

   ```
   ✅ Reservation Found

   Truck: Tokyo 300 あ 12-34
   Driver: Yamada Taro
   Scheduled: 9:00 AM (You're early! 5 min)

   [Confirm Check-In]
   ```

5. Taps "Confirm Check-In"

**ANPR Flow**:

1. Driver approaches gate
2. ANPR camera reads plate: "Tokyo 300 あ 12-34"
3. System matches to reservation
4. Gate barrier opens automatically
5. **LED display shows**: "Tokyo 300 → Berth 3"
6. **Voice guidance** (optional): "Please proceed to Berth 3"

**System Response**:

- Record `gate_arrival_time: 2025-11-25 08:55:00`
- Update status: Confirmed → Arrived at Gate
- Check early/late (5 min early = OK)

**Notifications**:

- SMS to driver: "Please proceed to Berth 3 → Turn left, 2nd bay"
- Dashboard alert: "🚛 Truck Arrived - Tokyo 300 あ"
- Forklift operator notification: "Incoming Berth 3, 12 pallets"

---

#### Step 2.2: Berth Arrival

**Actions**:

1. Driver follows directions to Berth 3
2. Parks truck

**System Tracking** (with hardware):

- ANPR at berth reads plate
- Auto-log: `berth_arrival_time: 08:57:00`
- Status: Arrived at Gate → At Berth

**Without hardware**:

- Driver scans QR at berth
- Or: Staff manually marks "At Berth"

---

## Phase 3: Cargo Operations (Inbound)

### Step 3.1: Work Start

**Actor**: Driver OR Forklift Operator

**Actions**:

1. Scan QR at berth: "Start Work"
2. System logs: `work_start_time: 08:58:00`
3. Status: At Berth → Work in Progress

**Dashboard Update**:

```
Berth 3: 🟡 Work in Progress
Truck: Tokyo 300 あ
Started: 8:58 AM
Duration: 0 min
Cargo: 12 pallets [Ambient] [Fragile]
```

---

### Step 3.2: Unloading

**Actors**: Forklift Operator + Driver

**Actions**:

1. Forklift operator opens truck
2. Unloads 12 pallets (one by one)
3. Stages pallets in designated area
4. Driver assists, inspects cargo

**Time**: 22 minutes

---

### Step 3.3: Work Completion

**Actions**:

1. Scan QR: "Complete Work"
2. System logs: `work_end_time: 09:20:00`
3. Status: Work in Progress → Work Completed

**System Calculations**:

```
Wait time = work_start - gate_arrival = 3 min
Work duration = work_end - work_start = 22 min
Total stay = work_end - gate_arrival = 25 min
```

---

## Phase 3B: Outbound Loading (Alternative Flow)

> **Outbound shipment flow** where trucks pick up cargo from warehouse.

### Step 3B.1: Staff Opens Pick List

**Actor**: Warehouse Staff

**Actions**:

1. Open tablet → "Work Coordination"
2. See outbound reservation
3. Tap "View Pick List"
4. System fetches from WMS:
   ```json
   {
     "shipment_id": "WMS-OUT-9876",
     "staging_location": "STAGE-05",
     "items": [
       { "sku": "BOX-A", "quantity": 30, "location": "A-12-03" },
       { "sku": "BOX-B", "quantity": 20, "location": "A-14-01" }
     ],
     "total_weight_kg": 1250,
     "temperature_zone": "ambient",
     "handling_notes": "Handle with care - fragile"
   }
   ```

---

### Step 3B.2: Verify Cargo at Staging

**Actions**:

1. Walk to STAGE-05 with tablet
2. Verify cargo present:
   - ✅ 30 boxes BOX-A
   - ✅ 20 boxes BOX-B
3. Optional: Scan barcode for traceability
4. Tap "Start Loading"
5. System logs: `loading_start_time: 09:05:00`

---

### Step 3B.3: Forklift Loading

**Duration**: 12-18 minutes

**Actions**:

1. Forklift loads boxes onto truck
2. Staff monitors progress
3. Optional: Scan each item for tracking

---

### Step 3B.4: Cargo Inspection

**Actor**: Warehouse Staff

**Actions**:

1. Staff performs final cargo inspection:
   - ✅ Quantity matches
   - ✅ No visible damage
   - ✅ Proper securing
2. Tap "Inspection Complete"
3. System logs: `inspection_time: 09:20:00`

---

### Step 3B.5: Driver Confirms & Signs BOL

**Actor**: Driver

**Actions**:

1. Driver inspects cargo on truck
2. Checks:
   - ✅ Quantity: 50 boxes
   - ✅ No damage
   - ✅ Properly secured
3. Taps "Confirm Cargo Received"
4. System generates BOL:

   ```
   BOL #: BOL-20251125-0042
   Date: November 25, 2025

   SHIPPER: ABC Corp
   CONSIGNEE: Tokyo Retail Inc.
   CARRIER: XYZ Logistics
   TRUCK: Tokyo 300 あ 12-34

   CARGO:
   • 30 boxes: BOX-A Electronics
   • 20 boxes: BOX-B Cables
   Total: 50 boxes / 1,250 kg

   PICKUP: Tokyo DC, Berth 5, 09:23
   ```

5. Driver signs digitally (touchscreen)
6. System saves signature + timestamp

**Notifications**:

- SMS to driver with BOL PDF link
- Email to transport company
- System stores in "Delivery Receipts"

---

### Step 3B.6: Loading Complete

**Actions**:

1. Staff taps "Loading Complete"
2. System logs: `loading_end_time: 09:23:00`
3. Status: Loading → Ready to Depart

---

## Phase 4: Departure & Analytics

### Step 4.1: Exit Check-Out

**Actions**:

1. Driver approaches exit gate
2. Scans exit QR (or ANPR auto-detects)
3. System logs: `departure_time: 09:30:00`
4. Status: Work Completed → Departed

**Notifications**:

- SMS to driver:
  ```
  ✅ Thank you!
  Your trip summary:
  - Arrival: 8:55 AM
  - Work: 22 min
  - Total stay: 27 min
  ```
- Email to transport company: Summary

---

### Step 4.2: WMS Sync (Outbound)

**System Actions** (automated):

```json
POST /wms/webhooks/shipment-departed
{
  "event": "shipment_departed",
  "shipment_id": "WMS-OUT-9876",
  "truck_plate": "Tokyo 300 あ 12-34",
  "departed_at": "2025-11-25T09:30:00Z",
  "bol_number": "BOL-20251125-0042",
  "items_shipped": [
    {"sku": "BOX-A", "quantity": 30},
    {"sku": "BOX-B", "quantity": 20}
  ]
}
```

**WMS Actions**:

- Deducts inventory
- Marks shipment "In Transit"

**Shipper Notification**:

```
📦 Shipment Departed

Your shipment is now en route!
Carrier: XYZ Logistics
Truck: Tokyo 300 あ 12-34
BOL: BOL-20251125-0042
Departed: 9:30 AM

[Track Shipment] [Download BOL]
```

---

## Alternative Flows

### Alt 1: Driver Without Smartphone

1. Driver walks to reception desk
2. Staff opens "Quick Check-In"
3. Enters plate: "Tokyo 300 あ"
4. System finds reservation
5. Staff prints ticket: "Go to Berth 3"

---

### Alt 2: Late Arrival (30+ Min)

1. Driver scans QR (40 min late)
2. System checks `late_tolerance = 30 min`
3. Berth 3 occupied by next truck
4. Dashboard alert:

   ```
   ⚠️ Late Arrival: Tokyo 300 あ
   Scheduled: 9:00 AM | Actual: 9:40 AM
   Berth 3: Occupied

   [Move to Waiting] [Assign Berth 5] [Cancel]
   ```

5. Staff decision: Move to waiting area or reassign

---

### Alt 3: Change Request (Approval Workflow)

1. Transport company requests time change
2. System creates approval request
3. Warehouse manager sees notification:

   ```
   📋 Change Request
   From: 9:00 AM → 2:00 PM
   Reason: Driver scheduling conflict

   [Approve] [Reject]
   ```

4. Manager approves/rejects
5. Notifications sent to all parties

---

### Alt 4: Emergency Slot Request

1. Transport admin requests emergency slot
2. System checks `emergency_slots_count = 2`
3. If slot available:
   - Mark as emergency booking
   - Priority: High
   - Bypass lead time rules
4. Warehouse manager notified

---

### Alt 5: No-Show Auto-Cancel

1. System waits 30 min (configurable)
2. At 9:30 AM: No check-in detected
3. Auto-cancel reservation
4. Status: Confirmed → No Show
5. Notifications:
   - SMS: "Auto-cancelled (no-show)"
   - Email: "3rd no-show this month ⚠️"

---

## Success Indicators

**Quantitative**:

- Check-in time: <10 seconds
- Wait time: <5 minutes
- Work duration: Within ±20% of estimate
- Total stay: <30 minutes
- On-time rate: >85%
- No-show rate: <5%

**Qualitative**:

- Driver satisfaction: NPS >40
- Staff training: <5 min to learn
- Zero manual phone calls

---

[Back: Overview](01-overview.md) | [Index](00-index.md) | [Next: Modules](03-modules.md)
