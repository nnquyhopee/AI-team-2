# Berth Management System - Screen Flows

> Document này mô tả các flow màn hình chính của hệ thống Berth Management.
> Giúp người dùng hiểu được cách di chuyển giữa các màn hình và workflow của hệ thống.

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Authentication Flow](#2-authentication-flow)
3. [Main Navigation Flow](#3-main-navigation-flow)
4. [Reservation Booking Flow](#4-reservation-booking-flow)
5. [Driver Check-In Flow](#5-driver-check-in-flow)
6. [Operations Management Flow](#6-operations-management-flow)
7. [Admin Configuration Flow](#7-admin-configuration-flow)
8. [User Roles & Access](#8-user-roles--access)

---

## 1. System Overview

```mermaid
flowchart TB
    subgraph Public["Public Pages"]
        Login[Login Page]
        Register[Register Page]
        ForgotPwd[Forgot Password]
        DriverWait[Driver Waiting Screen]
        BerthDisplay[Berth Status Board]
    end

    subgraph Authenticated["Authenticated Area"]
        Dashboard[Dashboard]
        Reservations[Reservations]
        Operations[Operations]
        Warehouses[Warehouses]
        Analytics[Analytics]
        Admin[Admin Panel]
    end

    Login -->|Success| Dashboard
    Register -->|Success| Login
    Dashboard --> Reservations
    Dashboard --> Operations
    Dashboard --> Warehouses
    Dashboard --> Analytics
    Dashboard --> Admin
```

### Screens Summary

| Module       | Screens | Description                                                   |
| ------------ | ------- | ------------------------------------------------------------- |
| Auth         | 4       | Login, Register, Forgot Password, Reset Password              |
| Dashboard    | 1       | Main dashboard with KPIs and berth overview                   |
| Reservations | 8       | List, Detail, Create, Edit, Calendar, Confirmation, Approvals |
| Operations   | 7       | Check-in, Waiting Area, QR Scanner, Berth Assignment, History |
| Warehouses   | 4       | List, Detail, Berth Management, Settings                      |
| Analytics    | 2       | Overview, Utilization Heatmap                                 |
| Admin        | 10      | Org Settings, Users, Roles, Companies, Time Slots, etc.       |
| **Total**    | **~36** |                                                               |

---

## 2. Authentication Flow

```mermaid
flowchart TD
    Start([User visits app]) --> CheckAuth{Is authenticated?}

    CheckAuth -->|No| Login[Login Page]
    CheckAuth -->|Yes| Dashboard[Dashboard]

    Login --> EnterCreds[Enter Email & Password]
    EnterCreds --> Validate{Valid credentials?}

    Validate -->|No| ShowError[Show Error]
    ShowError --> EnterCreds

    Validate -->|Yes| CheckRole{Check User Role}
    CheckRole -->|org_admin| AdminDash[Admin Dashboard]
    CheckRole -->|warehouse_manager| Dashboard
    CheckRole -->|operator| OpsDash[Operations View]
    CheckRole -->|viewer| ViewOnly[View-Only Dashboard]

    Login -->|New user| Register[Register Page]
    Register --> FillForm[Fill Registration Form]
    FillForm --> SubmitReg{Submit}
    SubmitReg -->|Success| Login
    SubmitReg -->|Error| FillForm

    Login -->|Forgot?| ForgotPwd[Forgot Password]
    ForgotPwd --> EnterEmail[Enter Email]
    EnterEmail --> SendReset[Send Reset Link]
    SendReset --> CheckEmail[Check Email]
    CheckEmail --> ResetPwd[Reset Password Page]
    ResetPwd --> NewPwd[Enter New Password]
    NewPwd --> Login

    style Login fill:#e1f5fe
    style Dashboard fill:#c8e6c9
    style AdminDash fill:#fff3e0
```

### Auth Screens Detail

| Screen          | Path                     | Description               |
| --------------- | ------------------------ | ------------------------- |
| Login           | `/login`                 | Email/password login form |
| Register        | `/register`              | New user registration     |
| Forgot Password | `/forgot-password`       | Request password reset    |
| Reset Password  | `/reset-password/:token` | Set new password          |

---

## 3. Main Navigation Flow

```mermaid
flowchart LR
    subgraph Sidebar["Sidebar Navigation"]
        Nav1[Dashboard]
        Nav2[Reservations]
        Nav3[Operations]
        Nav4[Warehouses]
        Nav5[Analytics]
        Nav6[Admin]
    end

    subgraph Header["Header Actions"]
        Search[Global Search]
        Notif[Notifications]
        Profile[User Profile]
        Logout[Logout]
    end

    Nav1 --> DashPage[Dashboard Page]
    Nav2 --> ResPage[Reservations Page]
    Nav3 --> OpsPage[Operations Page]
    Nav4 --> WhPage[Warehouses Page]
    Nav5 --> AnaPage[Analytics Page]
    Nav6 --> AdminPage[Admin Page]

    Profile --> Settings[User Settings]
    Profile --> Logout
    Notif --> NotifList[Notification List]
```

### Navigation Structure

```
/
├── /login
├── /register
├── /forgot-password
├── /reset-password/:token
│
├── /_authenticated/           # Protected routes
│   ├── /dashboard            # Main dashboard
│   │
│   ├── /reservations/        # Reservations module
│   │   ├── /                 # List view
│   │   ├── /create           # Create new
│   │   ├── /schedule         # Calendar view
│   │   ├── /approvals        # Approval queue
│   │   └── /:id              # Detail view
│   │       ├── /             # View details
│   │       ├── /edit         # Edit form
│   │       └── /confirmation # Booking confirmation + QR
│   │
│   ├── /operations/          # Operations module
│   │   ├── /                 # Operations dashboard
│   │   ├── /waiting          # Waiting area
│   │   ├── /walk-in          # Quick check-in
│   │   └── /history          # Check-in history
│   │
│   ├── /warehouses/          # Warehouse module
│   │   ├── /                 # List view
│   │   └── /:id              # Detail + berth mgmt
│   │
│   ├── /analytics/           # Analytics module
│   │   ├── /                 # Overview
│   │   └── /utilization      # Heatmap
│   │
│   └── /admin/               # Admin module
│       ├── /                 # Admin dashboard
│       ├── /organization     # Org settings
│       ├── /warehouses/      # Warehouse admin
│       ├── /users/           # User management
│       ├── /roles            # Roles & permissions
│       ├── /transport-companies/
│       ├── /settings/
│       │   ├── /time-slots
│       │   └── /temperature-zones
│       └── /integrations/
│
└── /_public/                 # Public displays
    ├── /check-in/:id/waiting # Driver waiting screen
    ├── /check-out/:id/sign   # BOL signing
    └── /display/berth-status # Display board
```

---

## 4. Reservation Booking Flow

```mermaid
flowchart TD
    Start([User wants to book]) --> ResList[Reservations List]

    ResList --> CreateBtn[Click 'Create Reservation']
    CreateBtn --> Step1[Step 1: Location & Time]

    Step1 --> SelectWH[Select Warehouse]
    SelectWH --> SelectDate[Select Date]
    SelectDate --> SelectSlot[Select Time Slot]
    SelectSlot --> CheckAvail{Slot Available?}

    CheckAvail -->|No| SelectSlot
    CheckAvail -->|Yes| Step2[Step 2: Cargo Details]

    Step2 --> CargoType[Enter Cargo Type]
    CargoType --> CargoQty[Enter Quantity]
    CargoQty --> TempZone[Select Temperature Zone]
    TempZone --> Step3[Step 3: Vehicle & Driver]

    Step3 --> VehiclePlate[Enter Vehicle Plate]
    VehiclePlate --> DriverName[Enter Driver Name]
    DriverName --> DriverPhone[Enter Driver Phone]
    DriverPhone --> Step4[Step 4: Review & Submit]

    Step4 --> Review[Review All Details]
    Review --> Submit{Submit?}

    Submit -->|Back| Step1
    Submit -->|Confirm| Creating[Creating Reservation...]

    Creating --> Success{Success?}
    Success -->|Yes| Confirm[Confirmation Page]
    Success -->|No| Error[Show Error]
    Error --> Step4

    Confirm --> ShowQR[Show QR Code]
    ShowQR --> Actions{Actions}

    Actions --> Download[Download QR]
    Actions --> Print[Print QR]
    Actions --> Share[Share via Email/SMS]
    Actions --> Done[Back to List]

    style Step1 fill:#e3f2fd
    style Step2 fill:#e8f5e9
    style Step3 fill:#fff3e0
    style Step4 fill:#fce4ec
    style Confirm fill:#c8e6c9
```

### Reservation Status Flow

```mermaid
stateDiagram-v2
    [*] --> Pending: Created

    Pending --> Confirmed: Auto-approved / Manager approves
    Pending --> Cancelled: User cancels

    Confirmed --> CheckedIn: Driver arrives & checks in
    Confirmed --> NoShow: Grace period expires
    Confirmed --> Cancelled: User cancels

    CheckedIn --> AtBerth: Assigned to berth
    CheckedIn --> Waiting: No berth available

    Waiting --> AtBerth: Berth becomes available

    AtBerth --> WorkInProgress: Work starts
    WorkInProgress --> Completed: Work done

    Completed --> Departed: Vehicle leaves

    Departed --> [*]
    NoShow --> [*]
    Cancelled --> [*]
```

---

## 5. Driver Check-In Flow

```mermaid
flowchart TD
    subgraph Driver["Driver Journey"]
        Arrive([Driver Arrives])
        ShowQR[Show QR Code]
        WaitScreen[Waiting Screen]
        GoToBerth[Go to Assigned Berth]
        StartWork[Start Loading/Unloading]
        SignBOL[Sign BOL]
        Depart[Depart]
    end

    subgraph Operator["Operator Actions"]
        ScanQR[Scan QR Code]
        VerifyID[Verify Identity]
        CheckBerth{Berth Available?}
        AssignBerth[Assign Berth]
        AddToQueue[Add to Waiting Area]
        MonitorWait[Monitor Waiting Queue]
        ConfirmWork[Confirm Work Complete]
        ProcessCheckout[Process Check-out]
    end

    Arrive --> ShowQR
    ShowQR --> ScanQR
    ScanQR --> VerifyID
    VerifyID --> CheckBerth

    CheckBerth -->|Yes| AssignBerth
    CheckBerth -->|No| AddToQueue

    AddToQueue --> WaitScreen
    WaitScreen --> MonitorWait
    MonitorWait -->|Berth Free| AssignBerth

    AssignBerth --> GoToBerth
    GoToBerth --> StartWork
    StartWork --> ConfirmWork
    ConfirmWork --> SignBOL
    SignBOL --> ProcessCheckout
    ProcessCheckout --> Depart

    style ScanQR fill:#e1f5fe
    style AssignBerth fill:#c8e6c9
    style WaitScreen fill:#fff3e0
```

### Check-In Screens

| Screen           | User     | Description                           |
| ---------------- | -------- | ------------------------------------- |
| QR Scanner       | Operator | Scan driver's QR code                 |
| Verification     | Operator | Verify driver identity & vehicle      |
| Berth Assignment | Operator | Assign available berth                |
| Waiting Area     | Operator | Manage waiting queue                  |
| Driver Waiting   | Driver   | Shows queue position & estimated wait |
| BOL Signing      | Driver   | Digital signature for BOL             |

---

## 6. Operations Management Flow

```mermaid
flowchart TB
    subgraph OpsCenter["Operations Dashboard"]
        Overview[Operations Overview]
        TodayQueue[Today's Queue]
        ActiveBerths[Active Berths]
        Alerts[Alerts Panel]
    end

    subgraph CheckIn["Check-In Module"]
        QRScan[QR Scanner]
        ManualEntry[Manual Entry]
        WalkIn[Walk-In Check-In]
    end

    subgraph WaitMgmt["Waiting Management"]
        WaitList[Waiting Area List]
        QueueView[Queue View]
        AssignAction[Assign Berth Action]
    end

    subgraph BerthOps["Berth Operations"]
        BerthMap[Visual Berth Map]
        BerthStatus[Berth Status Board]
        Assignment[Assignment Interface]
    end

    subgraph History["History & Reports"]
        CheckInLog[Check-In History]
        WorkLog[Work Coordination Log]
        Reports[Operational Reports]
    end

    Overview --> TodayQueue
    Overview --> ActiveBerths
    Overview --> Alerts

    TodayQueue --> QRScan
    TodayQueue --> ManualEntry
    TodayQueue --> WalkIn

    QRScan --> WaitList
    ManualEntry --> WaitList
    WalkIn --> WaitList

    WaitList --> QueueView
    QueueView --> AssignAction
    AssignAction --> Assignment

    Assignment --> BerthMap
    BerthMap --> BerthStatus

    ActiveBerths --> BerthMap

    BerthStatus --> CheckInLog
    CheckInLog --> Reports

    style Overview fill:#e3f2fd
    style BerthMap fill:#c8e6c9
    style WaitList fill:#fff3e0
```

### Operations Screens Detail

| Screen               | Path                  | Description                             |
| -------------------- | --------------------- | --------------------------------------- |
| Operations Dashboard | `/operations`         | Overview of today's operations          |
| QR Scanner           | `/operations` (modal) | Camera-based QR scanning                |
| Waiting Area         | `/operations/waiting` | Queue management                        |
| Walk-In Check-In     | `/operations/walk-in` | Manual registration for unbooked trucks |
| Check-In History     | `/operations/history` | Historical log of check-ins             |
| Berth Map            | Dashboard widget      | Visual berth layout                     |
| Berth Assignment     | `/operations` (modal) | Assign truck to berth                   |

---

## 7. Admin Configuration Flow

```mermaid
flowchart LR
    subgraph OrgMgmt["Organization"]
        OrgDash[Org Dashboard]
        OrgSettings[Org Settings]
    end

    subgraph WarehouseMgmt["Warehouse Config"]
        WHList[Warehouse List]
        WHDetail[Warehouse Detail]
        TimeSlots[Time Slots Config]
        TempZones[Temperature Zones]
        BerthConfig[Berth Configuration]
    end

    subgraph UserMgmt["User Management"]
        UserList[User List]
        UserInvite[Invite User]
        RoleMatrix[Roles & Permissions]
    end

    subgraph PartnerMgmt["Partners"]
        CompanyList[Transport Companies]
        CompanyDetail[Company Detail]
    end

    subgraph Integration["Integrations"]
        IntegHub[Integrations Hub]
        SSOConfig[SSO Configuration]
        SyncLogs[Sync Logs]
    end

    OrgDash --> OrgSettings
    OrgDash --> WHList
    OrgDash --> UserList
    OrgDash --> CompanyList
    OrgDash --> IntegHub

    WHList --> WHDetail
    WHDetail --> TimeSlots
    WHDetail --> TempZones
    WHDetail --> BerthConfig

    UserList --> UserInvite
    UserList --> RoleMatrix

    CompanyList --> CompanyDetail

    IntegHub --> SSOConfig
    IntegHub --> SyncLogs

    style OrgDash fill:#e3f2fd
    style WHDetail fill:#c8e6c9
    style UserList fill:#fff3e0
```

### Admin Configuration Workflow

```mermaid
flowchart TD
    NewOrg([New Organization Setup])

    NewOrg --> Step1[1. Configure Org Settings]
    Step1 --> OrgName[Set Org Name & Logo]
    OrgName --> ContactInfo[Set Contact Info]

    ContactInfo --> Step2[2. Add Warehouses]
    Step2 --> CreateWH[Create Warehouse]
    CreateWH --> SetHours[Set Operating Hours]
    SetHours --> SetTimezone[Set Timezone]

    SetTimezone --> Step3[3. Configure Time Slots]
    Step3 --> GenSlots[Generate Time Slots]
    GenSlots --> CustomSlots[Customize Slots]

    CustomSlots --> Step4[4. Configure Berths]
    Step4 --> AddBerths[Add Berths]
    AddBerths --> SetTypes[Set Berth Types]
    SetTypes --> SetZones[Assign Temperature Zones]

    SetZones --> Step5[5. Add Users]
    Step5 --> InviteUsers[Invite Users]
    InviteUsers --> AssignRoles[Assign Roles]
    AssignRoles --> AssignWH[Assign Warehouses]

    AssignWH --> Step6[6. Add Transport Companies]
    Step6 --> AddCompany[Add Company]
    AddCompany --> SetContacts[Set Contacts]

    SetContacts --> Ready([System Ready!])

    style Step1 fill:#e3f2fd
    style Step2 fill:#e8f5e9
    style Step3 fill:#fff3e0
    style Step4 fill:#fce4ec
    style Step5 fill:#e1f5fe
    style Step6 fill:#f3e5f5
```

---

## 8. User Roles & Access

```mermaid
flowchart TB
    subgraph Roles["User Roles"]
        SuperAdmin[Super Admin]
        OrgAdmin[Org Admin]
        WHManager[Warehouse Manager]
        Operator[Operator]
        Viewer[Viewer]
        Driver[Driver/External]
    end

    subgraph Access["Screen Access"]
        AllAdmin[All Admin Screens]
        OrgScreens[Org Config Screens]
        WHScreens[Warehouse Screens]
        OpsScreens[Operations Screens]
        ViewScreens[View-Only Screens]
        PublicScreens[Public Screens]
    end

    SuperAdmin --> AllAdmin
    OrgAdmin --> OrgScreens
    OrgAdmin --> WHScreens
    OrgAdmin --> OpsScreens
    WHManager --> WHScreens
    WHManager --> OpsScreens
    Operator --> OpsScreens
    Viewer --> ViewScreens
    Driver --> PublicScreens
```

### Role Permissions Matrix

| Screen/Action    | Super Admin | Org Admin | WH Manager | Operator | Viewer |
| ---------------- | :---------: | :-------: | :--------: | :------: | :----: |
| **Dashboard**    |     ✅      |    ✅     |     ✅     |    ✅    |   ✅   |
| **Reservations** |
| View List        |     ✅      |    ✅     |     ✅     |    ✅    |   ✅   |
| Create           |     ✅      |    ✅     |     ✅     |    ✅    |   ❌   |
| Edit/Cancel      |     ✅      |    ✅     |     ✅     |    ✅    |   ❌   |
| Approve          |     ✅      |    ✅     |     ✅     |    ❌    |   ❌   |
| **Operations**   |
| View             |     ✅      |    ✅     |     ✅     |    ✅    |   ✅   |
| Check-In/Out     |     ✅      |    ✅     |     ✅     |    ✅    |   ❌   |
| Assign Berth     |     ✅      |    ✅     |     ✅     |    ✅    |   ❌   |
| Walk-In Override |     ✅      |    ✅     |     ✅     |    ❌    |   ❌   |
| **Warehouses**   |
| View             |     ✅      |    ✅     |     ✅     |    ✅    |   ✅   |
| Create/Edit      |     ✅      |    ✅     |     ❌     |    ❌    |   ❌   |
| Delete           |     ✅      |    ✅     |     ❌     |    ❌    |   ❌   |
| **Admin**        |
| Org Settings     |     ✅      |    ✅     |     ❌     |    ❌    |   ❌   |
| User Mgmt        |     ✅      |    ✅     |     ❌     |    ❌    |   ❌   |
| Roles            |     ✅      |    ✅     |     ❌     |    ❌    |   ❌   |
| Integrations     |     ✅      |    ✅     |     ❌     |    ❌    |   ❌   |
| **Analytics**    |
| View             |     ✅      |    ✅     |     ✅     |    ✅    |   ✅   |
| Export           |     ✅      |    ✅     |     ✅     |    ❌    |   ❌   |

---

## Quick Reference: Screen Count by Module

| Module       | Screens | Routes  |
| ------------ | :-----: | :-----: |
| Auth         |    4    |    4    |
| Dashboard    |    1    |    1    |
| Reservations |    6    |    6    |
| Operations   |    5    |    4    |
| Warehouses   |    3    |    3    |
| Analytics    |    2    |    2    |
| Admin        |   12    |   14    |
| Public       |    3    |    3    |
| **Total**    | **~36** | **~37** |

---

## Revision History

| Date       | Version | Changes                                             |
| ---------- | ------- | --------------------------------------------------- |
| 2025-12-28 | 1.0     | Initial document - all flows from MSW Strategy plan |
