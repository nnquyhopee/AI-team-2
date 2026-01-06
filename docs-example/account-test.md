# Test Accounts

Test accounts for development and QA testing. All accounts use the same password.

**Password for all accounts**: `password123`

---

## Account Overview

| Role              | Email                      | Organization       | Access Level         |
| ----------------- | -------------------------- | ------------------ | -------------------- |
| Super Admin       | superadmin@hopee.vn        | Hopee Logistics    | Full platform access |
| Org Admin         | orgadmin@hopee.vn          | Hopee Logistics    | Org-wide management  |
| Warehouse Manager | manager@hopee.vn           | Hopee Logistics    | Warehouse operations |
| Warehouse Staff   | staff@hopee.vn             | Hopee Logistics    | Daily operations     |
| Transport Admin   | transport@fasttransport.vn | Fast Transport Co. | Fleet management     |
| Driver            | driver@fasttransport.vn    | Fast Transport Co. | Self-service         |
| Shipper           | shipper@abc-electronics.vn | ABC Electronics    | Shipment tracking    |

---

## Detailed Account Information

### 1. Super Admin

- **Email**: `superadmin@hopee.vn`
- **Name**: Alex Platform Admin
- **Role**: `super_admin`
- **Organization**: Hopee Logistics (Warehouse Operator)
- **Persona**: Platform Administrator managing Berth Management SaaS infrastructure

**Permissions**:

- Full access to all organizations
- System configuration and feature flags
- User management across all orgs
- Audit log access
- All modules and features

**Use Cases**:

- Create new organization accounts
- Monitor system health metrics
- Debug cross-org issues
- Manage feature rollouts

---

### 2. Org Admin

- **Email**: `orgadmin@hopee.vn`
- **Name**: Sarah Operations Director
- **Role**: `org_admin`
- **Organization**: Hopee Logistics (Warehouse Operator)
- **Persona**: Operations Director managing multiple warehouse locations

**Permissions**:

- Full access within own organization
- Warehouse CRUD operations
- User management within org
- Cross-location analytics
- Billing management

**Use Cases**:

- Configure warehouses and settings
- Invite and assign warehouse managers
- Review performance across locations
- Generate monthly reports

---

### 3. Warehouse Manager

- **Email**: `manager@hopee.vn`
- **Name**: Kenji Site Manager
- **Role**: `warehouse_manager`
- **Organization**: Hopee Logistics (Warehouse Operator)
- **Persona**: Site Manager responsible for daily warehouse operations

**Permissions**:

- Assigned warehouse(s) operations
- Reservation approvals
- Work coordination
- Analytics (assigned locations)
- Staff management (view only)

**Use Cases**:

- Review and approve reservations
- Monitor real-time dashboard
- Assign berths and workers
- Handle change/cancellation requests
- Review daily analytics

**Operations Center Tabs**:

- Check-in
- Berth Assignment (includes Waiting Area)
- Work Coordination
- History

---

### 4. Warehouse Staff

- **Email**: `staff@hopee.vn`
- **Name**: Yuki Reception Staff
- **Role**: `staff`
- **Organization**: Hopee Logistics (Warehouse Operator)
- **Persona**: Reception Coordinator handling daily check-ins

**Permissions**:

- Check-in/out operations
- Berth assignment
- Manual override
- Exception reporting
- View reservations

**Use Cases**:

- QR/manual check-in for drivers
- Assign berths to arriving trucks
- Handle late arrivals
- Report cargo exceptions
- Move trucks to waiting area

**Operations Center Tabs**:

- Check-in (primary)
- Berth Assignment (primary) - includes Waiting Area

---

### 5. Transport Admin

- **Email**: `transport@fasttransport.vn`
- **Name**: Tanaka Fleet Manager
- **Role**: `transport_admin`
- **Organization**: Fast Transport Co. (Transport Company)
- **Persona**: Fleet Manager coordinating 50+ trucks and drivers

**Permissions**:

- Own company's reservations
- Driver management
- Company analytics
- Booking management
- Emergency slot requests

**Use Cases**:

- Create batch reservations
- Assign drivers to slots
- Track driver check-ins
- Request schedule changes
- Review performance metrics

**Operations Center Access**: View cargo status by clicking on reservations in Reservations module

---

### 6. Driver

- **Email**: `driver@fasttransport.vn`
- **Name**: Yamada Taro Driver
- **Role**: `driver`
- **Organization**: Fast Transport Co. (Transport Company)
- **Persona**: Experienced truck driver handling deliveries

**Permissions**:

- Own reservations only
- Self-service check-in
- View assigned berth
- Basic status updates

**Use Cases**:

- Receive QR code via SMS
- Self-service check-in at gate
- View berth directions
- Mark work start/end
- Sign BOL digitally

**Operations Center Access**: Limited (QR scan landing page only)

---

### 7. Shipper

- **Email**: `shipper@abc-electronics.vn`
- **Name**: Lisa Chen Procurement
- **Role**: `shipper`
- **Organization**: ABC Electronics (Shipper/Client)
- **Persona**: Procurement Manager tracking inbound shipments

**Permissions**:

- Own shipments tracking
- Delivery receipts download
- Status notifications
- BOL documents access

**Use Cases**:

- Track shipment status
- Receive arrival notifications
- Download signed BOLs
- View delivery history

**Operations Center Access**: View shipment status by clicking on reservations in Reservations module

---

## Legacy Account

For backwards compatibility:

- **Email**: `admin@hopee.vn`
- **Role**: `super_admin`
- **Note**: Use `superadmin@hopee.vn` for new testing

---

## Organizations

| ID       | Name               | Type               | Contact Email                |
| -------- | ------------------ | ------------------ | ---------------------------- |
| org-0001 | Hopee Logistics    | warehouse_operator | admin@hopee.vn               |
| org-0002 | Fast Transport Co. | transport_company  | admin@fasttransport.vn       |
| org-0003 | ABC Electronics    | shipper            | logistics@abc-electronics.vn |

---

## Testing Checklist

### Operations Center Testing

| Role            | Check-in | Berth Assignment | Work Coordination | History |
| --------------- | -------- | ---------------- | ----------------- | ------- |
| Super Admin     | Yes      | Yes              | Yes               | Yes     |
| Org Admin       | Yes      | Yes              | Yes               | Yes     |
| WH Manager      | Yes      | Yes              | Yes               | Yes     |
| Staff           | Yes      | Yes              | No                | No      |
| Transport Admin | No       | No               | No                | No      |
| Driver          | No       | No               | No                | No      |
| Shipper         | No       | No               | No                | No      |

**Note**: Cargo Tracking is accessed by clicking on reservation items in Work Coordination or History pages (not a separate tab).

### Quick Test Workflow

1. Login as `staff@hopee.vn` to test basic check-in flow
2. Login as `manager@hopee.vn` to test full operations
3. Login as `transport@fasttransport.vn` to test cargo tracking
4. Login as `driver@fasttransport.vn` to verify limited access
5. Login as `shipper@abc-electronics.vn` to test shipment tracking
