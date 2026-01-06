# User Personas & Roles

[Back: Modules](03-modules.md) | [Index](00-index.md) | [Next: Features](05-features.md)

---

## Role Overview

Berth Management serves **7 primary user roles** across different organizations:

| Role                  | Organization              | Primary Goals                        | Access Level     |
| --------------------- | ------------------------- | ------------------------------------ | ---------------- |
| **Super Admin**       | Berth Management Platform | Manage all orgs, system config       | Full access      |
| **Org Admin**         | Warehouse Operator        | Manage warehouses, users, billing    | Org-wide         |
| **Warehouse Manager** | Warehouse Operator        | Optimize operations, view analytics  | Warehouse-level  |
| **Warehouse Staff**   | Warehouse Operator        | Coordinate arrivals, check-in trucks | Daily operations |
| **Transport Admin**   | Transport Company         | Manage fleet, book for drivers       | Company-wide     |
| **Driver**            | Transport Company         | Self-service booking, check-in/out   | Own reservations |
| **Shipper**           | Shipper/Client            | Track shipments, book deliveries     | Own shipments    |

---

## Persona 1: Super Admin

**Name**: Alex (Platform Administrator)
**Organization**: Berth Management SaaS Platform
**Age**: 35, Tech Lead

### Background

- Manages Berth Management platform infrastructure
- Oversees 50+ customer organizations
- Responds to escalated technical issues
- Monitors system health 24/7

### Goals

- Ensure 99.9% uptime
- Onboard new customers smoothly
- Identify and fix bugs quickly
- Scale infrastructure as customers grow

### Key Tasks

1. Create new organization accounts
2. Manage feature flags (enable/disable features)
3. Monitor system metrics (CPU, memory, DB load)
4. Review audit logs for security issues
5. Perform database backups/restores

### User Stories

- "As super admin, I want to create a new organization with custom subdomain"
- "As super admin, I need to view all organizations' health metrics"
- "As super admin, I must access any org's data (with audit trail) to debug issues"

---

## Persona 2: Org Admin

**Name**: Sarah (Operations Director)
**Organization**: ABC Logistics (Warehouse Operator)
**Age**: 42, 10 years in logistics

### Background

- Manages 5 warehouse locations (Tokyo, Osaka, Nagoya, Fukuoka, Sapporo)
- Team: 50 staff across locations
- Responsible for P&L, operational KPIs
- Reports to CEO

### Goals

- Reduce truck waiting times by 40%
- Increase berth utilization to 85%
- Standardize processes across locations
- Justify ROI on Berth Management investment

### Pain Points

- Each warehouse has different processes (chaos)
- Cannot compare performance across locations
- Manual coordination wastes time
- No data to prove improvements

### Key Tasks

1. Configure warehouses (berths, settings, operating hours)
2. Invite and assign warehouse managers
3. Review cross-location analytics
4. Adjust settings per location
5. Manage subscription billing
6. Generate monthly performance reports

### User Stories

- "As org admin, I want to see all 5 warehouses on one dashboard"
- "As org admin, I need to standardize berth assignment rules"
- "As org admin, I must prove 40% wait time reduction for budget approval"

### Success Metrics

- Avg wait time: <10 min (vs. 45 min before)
- Berth utilization: 85%+ (vs. 60% before)
- Staff efficiency: +30%
- NPS from transport companies: >40

---

## Persona 3: Warehouse Manager

**Name**: Kenji (Site Manager)
**Organization**: ABC Logistics - Tokyo DC
**Age**: 38, 15 years in warehousing

### Background

- Manages single warehouse (Tokyo DC)
- Team: 10 staff, 5 forklift operators
- Handles 100 trucks/day
- Responsible for daily operations

### Goals

- Smooth daily operations (no chaos)
- Optimize berth allocation
- Keep drivers happy (reduce complaints)
- Meet SLAs (95% on-time unloading)

### Pain Points

- Unpredictable truck arrivals
- Staff can't prepare if don't know what's coming
- Drivers complain about long waits
- Hard to prove improvements to HQ

### Key Tasks

1. Review daily schedule (morning)
2. Confirm pending reservations (manual approval mode)
3. Assign berths to incoming trucks
4. Monitor realtime dashboard (truck arrivals, delays)
5. Reassign berths if needed (emergency)
6. Review daily analytics (end of day)
7. **Approve/reject change requests**
8. **Manage peak time limits**
9. **Handle emergency slot requests**

### User Stories

- "As warehouse manager, I want to see today's schedule at 7 AM"
- "As warehouse manager, I need real-time alerts for late trucks"
- "As warehouse manager, I must assign berths based on cargo type (cold storage vs. dry)"
- "As warehouse manager, I want to approve/reject reschedule requests"

### Daily Routine

- **7:00 AM**: Review today's schedule, assign staff
- **8:00 AM**: Monitor dashboard, handle arrivals
- **12:00 PM**: Quick lunch, check for delays
- **2:00 PM**: Reassign berths if bottlenecks
- **5:00 PM**: Review day's metrics, plan tomorrow
- **6:00 PM**: Handover to night shift

---

## Persona 4: Warehouse Staff

**Name**: Yuki (Reception Coordinator)
**Organization**: ABC Logistics - Tokyo DC
**Age**: 28, 3 years in logistics

### Background

- Frontline staff at warehouse reception desk
- Checks in trucks (QR or manual)
- Coordinates with forklift operators
- Monitors tablet dashboard during shift

### Goals

- Check in trucks quickly (<30 sec)
- Guide drivers to correct berth
- Communicate with forklift operators
- Handle exceptions (early/late arrivals)

### Pain Points

- Drivers without smartphones (manual check-in)
- Language barriers (English/Japanese)
- Unexpected arrivals (no reservation)
- Tablet app too complex (too many buttons)

### Key Tasks

1. Monitor arriving trucks (tablet dashboard)
2. Manual check-in for drivers without QR
3. Call forklift operators when truck arrives
4. Reassign berths if original occupied
5. Move trucks to waiting area (if needed)
6. Update notes (cargo damage, delays)
7. **Perform cargo inspection (outbound)**
8. **Use handheld terminal for mobile check-in**

### User Stories

- "As warehouse staff, I want large touch targets on tablet for gloved operation"
- "As warehouse staff, I need voice input for plate numbers"
- "As warehouse staff, I must see driver phone number to call if lost"
- "As warehouse staff, I want to scan cargo for inspection before departure"

---

## Persona 5: Transport Company Admin

**Name**: Tanaka-san (Fleet Manager)
**Organization**: XYZ Logistics (Transport Company)
**Age**: 45, 20 years in trucking

### Background

- Manages fleet of 50 trucks
- Coordinates 30 drivers
- Books 200+ deliveries/week across 10 warehouses
- Responsible for on-time delivery SLAs

### Goals

- Minimize driver idle time (cost savings)
- Optimize routes (fuel efficiency)
- Meet client SLAs (95% on-time)
- Reduce driver complaints (quality of life)

### Pain Points

- Calling each warehouse to book slots (time waste)
- Drivers wait 1-2 hours unpredictably
- Cannot plan routes without confirmed times
- No visibility into driver status

### Key Tasks

1. Book reservations for multiple drivers (batch)
2. Review upcoming week's schedule
3. Assign drivers to reservations
4. Monitor driver check-ins (live tracking)
5. Reschedule if client changes plans
6. Review performance metrics (on-time rate)
7. **Request emergency slots when urgent**
8. **Set priority for high-value shipments**

### User Stories

- "As transport admin, I want to bulk-upload 50 reservations via CSV"
- "As transport admin, I need to see all my drivers' locations"
- "As transport admin, I must receive SMS if driver delayed"
- "As transport admin, I want to request emergency slots for urgent deliveries"

### Success Metrics

- Driver idle time: <15 min avg (vs. 60 min before)
- On-time delivery: 95%+ (vs. 80% before)
- Fuel savings: 10% (optimized routes)
- Driver satisfaction: NPS >50

---

## Persona 6: Driver

**Name**: Yamada Taro (Truck Driver)
**Organization**: XYZ Logistics (Transport Company)
**Age**: 52, 25 years driving experience

### Background

- Drives 4-ton truck
- 5-10 deliveries/day
- Covers Tokyo-Osaka-Nagoya route
- Prefers simple, straightforward tools

### Goals

- No wasted time waiting
- Clear directions to berth
- Predictable schedule (plan breaks)
- Avoid manual paperwork

### Pain Points

- Waiting 1+ hour at warehouses (unpaid time)
- Getting lost in large warehouses
- Signing multiple paper forms
- Uncertainty about wait times

### Key Tasks

1. Receive SMS with reservation details (day before)
2. Scan QR code to check in (arrival)
3. Follow SMS directions to berth
4. Scan QR to mark work start
5. Assist with unloading (if needed)
6. Scan QR to mark work end
7. Check out at gate (departure)
8. **Sign BOL digitally (outbound pickup)**

### User Stories

- "As driver, I want to scan QR with my camera app (no special app needed)"
- "As driver, I need SMS directions to berth"
- "As driver, I must see my work duration for pay logging"
- "As driver, I want to sign BOL on my phone (no paper)"

### Tech Comfort Level

- Basic: Can use SMS, camera, maps
- Not comfortable with: Complex apps, forms

---

## Persona 7: Shipper (Cargo Owner)

**Name**: Lisa Chen (Procurement Manager)
**Organization**: ABC Electronics (Shipper/Client)
**Age**: 35, 8 years in supply chain

### Background

- Manages inbound shipments for manufacturing plant
- 50+ shipments/week from suppliers
- Coordinates with 10 transport companies
- Responsible for JIT (just-in-time) delivery

### Goals

- On-time delivery (manufacturing line depends on it)
- Visibility into shipment status
- Reduce delivery failures
- Compliance with delivery windows

### Pain Points

- No visibility after cargo leaves supplier
- Transport companies don't communicate delays
- Factory stops if materials late (costly)
- Manual follow-ups via phone/email

### Key Tasks

1. Create shipment booking (optional)
2. Assign transport company to shipment
3. Track shipment status (en route, arrived, unloaded)
4. Receive notifications (arrived, delayed)
5. Download delivery receipts (proof of delivery)
6. **Download signed BOL for invoicing**

### User Stories

- "As shipper, I want realtime shipment tracking"
- "As shipper, I need instant alerts for delays"
- "As shipper, I must download delivery receipts for invoice processing"
- "As shipper, I want digital BOL with driver signature"

### Success Metrics

- On-time delivery: 98%+ (vs. 85% before)
- Factory downtime: <1 hour/month (vs. 8 hours before)
- Manual follow-ups: 90% reduction

---

## Role Interaction Matrix

| From / To           | Super Admin | Org Admin  | WH Manager  | Staff     | Transport Admin | Driver    | Shipper      |
| ------------------- | ----------- | ---------- | ----------- | --------- | --------------- | --------- | ------------ |
| **Super Admin**     | -           | Manages    | Views       | Views     | Views           | Views     | Views        |
| **Org Admin**       | Support     | -          | Manages     | Views     | Partners        | N/A       | Partners     |
| **WH Manager**      | Escalates   | Reports to | -           | Manages   | Coordinates     | Assists   | Communicates |
| **Staff**           | N/A         | N/A        | Reports to  | -         | Checks in       | Checks in | N/A          |
| **Transport Admin** | Support     | Negotiates | Coordinates | N/A       | -               | Assigns   | Serves       |
| **Driver**          | N/A         | N/A        | Asks help   | Interacts | Reports to      | -         | N/A          |
| **Shipper**         | Support     | Negotiates | N/A         | N/A       | Hires           | N/A       | -            |

---

## Role Distribution (Typical Deployment)

**Warehouse with 20 berths, 100 trucks/day:**

- 1 Org Admin (HQ)
- 1 Warehouse Manager
- 4 Warehouse Staff (2 shifts)
- 10 Forklift Operators (not directly using system)
- 30 Transport Companies (partners)
- 200 Drivers (regular visitors)
- 50 Shippers (clients)

**User Licenses**: ~250 active users per warehouse

---

[Back: Modules](03-modules.md) | [Index](00-index.md) | [Next: Features](05-features.md)
