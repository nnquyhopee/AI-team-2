# User Workflows & Journeys

[Back: Features](05-features.md) | [Index](00-index.md) | [Next: Success Metrics](07-success-metrics.md)

---

## Core Workflows

This document details specific user workflows. See [Golden Workflow](02-golden-workflow.md) for end-to-end process.

---

## Workflow 1: Inbound Delivery (Standard)

**Actor**: Transport Company, Driver, Warehouse Staff
**Duration**: 30-40 minutes
**Frequency**: 100+ times/day per warehouse

### Steps

**Day -1: Booking**

1. Transport company logs in
2. Navigates to "New Reservation"
3. Selects: Warehouse, Date, Time slot
4. Fills form: Cargo details, **temperature zone**, **handling notes**
5. Uploads delivery slip (PDF)
6. System validates **lead time** rules
7. System checks **peak time** limits
8. Clicks "Submit"
9. Email + SMS sent

**Day -1 to Day 0: Confirmation** 10. Warehouse manager reviews pending 11. Assigns berth (matching temperature zone) 12. Clicks "Confirm" 13. SMS with QR code sent to driver

**Day 0: Arrival & Operations** 14. Driver arrives at gate 15. Check-in (QR/ANPR/Manual) 16. Proceed to berth 17. Work start (scan QR) 18. Unloading 19. Work complete (scan QR) 20. Departure (scan exit QR)

---

## Workflow 2: Outbound Shipment (Pickup)

**Actor**: Shipper, Transport Company, Driver, Warehouse Staff
**Duration**: 35-45 minutes

### Steps

**Day -2: Shipper creates order**

1. Shipper logs in
2. Creates shipment with details
3. Assigns transport company
4. System notifies transport company

**Day -1: Transport company books** 5. Transport company receives notification 6. Books berth slot 7. Assigns driver 8. SMS with QR sent to driver

**Day 0: Loading Process**
9-16. Same as inbound (gate arrival, QR scan, berth assignment)

17. Staff opens pick list (from WMS)
18. Verifies cargo at staging area
19. **Taps "Start Loading"**
20. Forklift loads cargo
21. **Staff performs inspection**
22. **Driver confirms cargo received**
23. **Driver signs BOL digitally**
24. Staff confirms loading complete
25. Departure (scan exit QR)

**Post-departure** 26. System sends to WMS: shipment_departed 27. WMS updates inventory 28. Shipper receives tracking notification

---

## Workflow 3: Late Arrival Handling

**Actor**: Driver, Warehouse Staff
**Trigger**: Truck arrives 30+ min late

### Steps

**Scheduled: 9:00 AM, Actual: 9:45 AM**

1. Driver scans QR to check in
2. System detects: 45 min late
3. System checks warehouse settings:
   - `late_tolerance = 30 min`
   - Action: Move to waiting area OR reassign
4. Dashboard alert: "Late truck: Tokyo 300 あ"
5. Staff decision:
   - **Option A**: Assign different berth
   - **Option B**: Move to waiting area
   - **Option C**: Cancel (if policy)
6. SMS to driver with instructions
7. When berth available: notify driver
8. Normal workflow resumes

---

## Workflow 4: No-Show Auto-Cancellation

**Actor**: System (automated)
**Trigger**: Truck doesn't arrive within timeout

### Steps

**Scheduled: 9:00 AM**

1. System waits until 9:30 AM (configurable grace period)
2. No check-in detected
3. System auto-cancels reservation
4. Status: Confirmed → No Show
5. Berth freed for next booking
6. Notifications:
   - SMS to driver: "Auto-cancelled (no-show)"
   - Email to transport company: "3rd no-show this month"
   - Dashboard: "Berth 3 freed"
7. System logs no-show for analytics
8. If no-show rate >10%: Flag company for review

---

## Workflow 5: Change Request (Approval)

**Actor**: Transport Company, Warehouse Manager
**Trigger**: Need to change time/date/berth

### Steps

**Day 0, 7:00 AM (wants to change 9:00 AM slot)**

1. Transport company logs in
2. Navigates to "My Reservations"
3. Finds reservation, clicks "Request Change"
4. Selects new time: 2:00 PM
5. Enters reason: "Driver scheduling conflict"
6. Submits request

**Approval Process** 7. System creates approval request 8. Warehouse manager receives notification:

```
📋 Change Request
Reservation: RES-20251125-0001
Current: 9:00 AM → Requested: 2:00 PM
Reason: Driver scheduling conflict

[Approve] [Reject]
```

9. Manager reviews:
   - Is 2:00 PM slot available?
   - Are there conflicts?
10. Manager clicks "Approve" or "Reject"
11. If rejected: Add reason

**Notifications** 12. SMS to transport company: "Change approved/rejected" 13. SMS to driver: Updated time 14. Dashboard: Updated schedule

---

## Workflow 6: Emergency Slot Request

**Actor**: Transport Admin
**Trigger**: Urgent delivery, no regular slots available

### Steps

1. Transport admin logs in
2. Sees no slots available at desired time
3. Clicks "Request Emergency Slot"
4. System checks:
   - `emergency_slots_count = 2`
   - Available emergency slots remaining
5. If available:
   - Creates high-priority reservation
   - Bypasses lead time rules
   - Warehouse manager notified
6. If not available:
   - Shows message: "No emergency slots remaining"
   - Suggests alternative times

**Approval** (if required) 7. Warehouse manager reviews 8. Approves/rejects 9. Notifications sent

---

## Workflow 7: Cancellation Request (Approval)

**Actor**: Transport Company, Warehouse Manager
**Trigger**: Need to cancel < 2 hours before slot

### Steps

**Day 0, 7:00 AM (cancelling 9:00 AM slot)**

1. Transport company clicks "Cancel"
2. System detects: < 2h notice (within cancellation policy)
3. Creates cancellation request (requires approval)
4. Selects reason: "Vehicle breakdown"
5. Submits request

**If > 2h notice**: Auto-cancel, no approval needed

**If < 2h notice** (policy configurable) 6. Warehouse manager reviews:

```
📋 Cancellation Request
Time: 9:00 AM (in 2 hours)
Reason: Vehicle breakdown

Policy: < 2h cancellations require approval
Penalty: May apply

[Approve] [Reject]
```

7. Manager decision
8. Notifications sent
9. Berth freed if approved

---

## Workflow 8: Multi-Warehouse Monitoring

**Actor**: Org Admin
**Context**: Managing 5 warehouses

### Steps

**Morning Review (8:00 AM)**

1. Org admin logs in
2. Lands on cross-location dashboard:

   ```
   🌍 All Locations - Nov 25, 2025

   📍 Tokyo DC: 8 trucks, 5 min wait ✅
   📍 Osaka DC: 12 trucks, 6 min wait ✅
   📍 Nagoya DC: 9 trucks, 18 min wait ⚠️
   📍 Fukuoka DC: 10 trucks, 7 min wait
   📍 Sapporo DC: 8 trucks, 4 min wait ✅
   ```

3. Notices: Nagoya has high wait time
4. Clicks "Nagoya DC" to drill down
5. Views analytics:
   - Berth 2 slow (40 min avg)
   - Staff shortage (only 2 assigned)
6. Action: Calls Nagoya manager
7. Adjusts resources
8. Next day: Wait time drops

---

## Workflow 9: Driver Self-Service Booking

**Actor**: Driver (independent, no dispatch office)

### Steps

**Day -1**

1. Driver receives call from client
2. Opens Berth Management mobile (PWA)
3. Logs in (driver credentials)
4. Taps "New Booking"
5. Fills form:
   - Warehouse: Tokyo DC
   - Date: Tomorrow
   - Time: 9:00 AM
   - Cargo: 5 pallets
   - **Temperature**: Ambient
   - **Handling**: Standard
   - My truck: Tokyo 300 あ
6. Uploads photo of delivery slip (camera)
7. Submits
8. Receives confirmation SMS

**Day 0**
9-26. Same as standard inbound workflow

---

## Workflow 10: Staff Manual Override

**Actor**: Warehouse Staff
**Trigger**: System missed check-in, driver forgot to scan

### Steps

**Driver arrived but didn't scan QR**

1. Driver walks to reception
2. Staff opens tablet
3. Sees: Truck shows "Scheduled" (not "Arrived")
4. Clicks "Manual Check-In"
5. Enters plate: "Tokyo 300 あ"
6. System finds reservation
7. Clicks "Check In Now"
8. System:
   - Records arrival time
   - Updates status
   - Shows berth assignment
9. Staff tells driver: "Berth 3, over there"
10. Dashboard updates in realtime

---

## Workflow 11: Batch Confirmation

**Actor**: Warehouse Manager
**Context**: 20 pending reservations for tomorrow

### Steps

**End of Day (5:00 PM)**

1. Manager opens "Pending Reservations"
2. Sees 20 bookings for tomorrow
3. Reviews each (cargo type, vehicle, **temperature zone**)
4. Filters by temperature zone:
   - Cold storage: 5 reservations → Berths 1-2
   - Ambient: 15 reservations → Berths 3-10
5. Selects 15 standard reservations
6. Clicks "Bulk Confirm"
7. Manually assigns 5 special:
   - Cold storage → Berth 1 (refrigerated)
   - Hazmat → Berth 7 (isolated)
   - Oversized → Berth 10 (large)
8. System sends 20 confirmation SMS/emails
9. Tomorrow's schedule locked

---

## Workflow 12: Exception Reporting

**Actor**: Warehouse Staff, Forklift Operator
**Trigger**: Cargo damaged during unloading

### Steps

**During Unloading**

1. Forklift operator notices: Boxes crushed
2. Stops work
3. Opens tablet
4. Clicks "Report Exception"
5. Selects reservation
6. Exception type: "Cargo damage"
7. Takes photo with tablet camera
8. Adds note: "3 boxes damaged, water exposure"
9. Submits report
10. System:
    - Flags reservation with ⚠️
    - Notifies warehouse manager
    - Notifies transport company
    - Pauses work timer
11. Manager reviews photo
12. Decides: Accept (partial) or reject
13. Exception logged for claims

---

## Workflow 13: Priority Handling

**Actor**: Warehouse Manager
**Trigger**: High-priority shipment arrives

### Steps

1. System detects high-priority reservation arriving
2. Dashboard shows priority badge: 🔴 HIGH
3. Staff alerted: "Priority truck incoming"
4. If berth occupied by normal-priority:
   - System suggests: "Move [normal] to waiting?"
   - Manager approves
   - Normal-priority driver notified
5. High-priority truck proceeds directly to berth
6. Expedited processing
7. Priority metrics tracked separately

---

## Workflow 14: Temperature Zone Assignment

**Actor**: Warehouse Staff, System
**Trigger**: Cold storage cargo booking

### Steps

**During Booking**

1. Transport company selects: Temperature = Cold
2. System filters berths: Only shows cold-capable berths
3. Assigns Berth 1 (cold zone)

**During Check-in**

1. System verifies: Berth 1 = Cold zone ✓
2. Staff sees temperature badge: ❄️ COLD
3. If berth mismatch: System alerts

**During Unloading**

1. Time limit enforced (cold cargo max 30 min at berth)
2. Alert if exceeds: "Cold cargo at berth 35 min!"

---

## Error Scenarios

### Scenario 1: QR Code Won't Scan

**Solution**: Manual check-in by staff (Workflow 10)

### Scenario 2: Network Down

**Solution**: Offline queue - actions stored locally, synced when online

### Scenario 3: Double Booking (Bug)

**Solution**: Staff reassigns berth manually, escalates to support

### Scenario 4: Driver Lost in Warehouse

**Solution**:

- Driver calls phone number from SMS
- **Digital signage** shows directions
- **Voice guidance** at entry points

### Scenario 5: ANPR Fails to Read Plate

**Solution**:

- Falls back to manual check-in
- Staff uses handheld terminal
- System logs ANPR failure for maintenance

---

[Back: Features](05-features.md) | [Index](00-index.md) | [Next: Success Metrics](07-success-metrics.md)
