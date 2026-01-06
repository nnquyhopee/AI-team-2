# Glossary & Terminology

[Back: Success Metrics](07-success-metrics.md) | [Index](00-index.md)

---

## Core Terms

| Term | Japanese | Definition |
|------|----------|------------|
| **Berth** | バース | Loading dock where trucks park for loading/unloading |
| **Berth Management** | バース管理 | System for scheduling and managing loading dock usage |
| **Check-in** | 受付 | Process of registering truck arrival at warehouse |
| **Check-out** | 退場 | Process of recording truck departure |
| **Reservation** | 予約 | Scheduled time slot for truck at berth |
| **Time Slot** | 時間枠 | Available booking period (e.g., 30 min window) |
| **Gate** | ゲート | Warehouse entry/exit point |
| **Waiting Area** | 待機場所 | Designated area for trucks waiting for berth |

---

## Actors & Roles

| Term | Japanese | Definition |
|------|----------|------------|
| **Warehouse Operator** | 倉庫運営者 | Company that operates the warehouse facility |
| **Transport Company** | 運送会社 | Logistics company that owns trucks and employs drivers |
| **Dispatcher** | 配車担当 | Person who schedules trucks and assigns drivers |
| **Driver** | ドライバー | Person who drives the truck |
| **Shipper** | 荷主 | Cargo owner / client |
| **Consignee** | 届け先 | Recipient of the cargo |
| **Forklift Operator** | フォークリフトオペレータ | Person who loads/unloads cargo |

---

## Cargo & Operations

| Term | Japanese | Definition |
|------|----------|------------|
| **Inbound** | 入荷 | Cargo arriving at warehouse (delivery) |
| **Outbound** | 出荷 | Cargo leaving warehouse (pickup/shipment) |
| **Cross-docking** | クロスドッキング | Direct transfer from inbound to outbound without storage |
| **Staging Area** | ステージングエリア | Temporary cargo holding area |
| **Pick List** | ピッキングリスト | List of items to be loaded for outbound shipment |
| **BOL** | 運送状 | Bill of Lading - shipping document |
| **Delivery Slip** | 納品書 | Document listing cargo contents |
| **Temperature Zone** | 温度帯 | Cargo temperature category (cold/ambient/frozen) |
| **Handling Notes** | 取扱注意 | Special cargo handling instructions |

---

## Status & Workflow

| Term | Japanese | Definition |
|------|----------|------------|
| **Scheduled** | 予約済 | Reservation created, awaiting arrival |
| **Pending** | 承認待ち | Awaiting warehouse confirmation |
| **Confirmed** | 確定 | Reservation approved by warehouse |
| **Arrived at Gate** | ゲート到着 | Truck checked in at warehouse entrance |
| **At Berth** | バース到着 | Truck parked at assigned loading dock |
| **Work in Progress** | 作業中 | Loading/unloading in progress |
| **Work Completed** | 作業完了 | Loading/unloading finished |
| **Departed** | 退場 | Truck has left the warehouse |
| **Cancelled** | キャンセル | Reservation cancelled |
| **No-Show** | 未到着 | Truck did not arrive within timeout |

---

## Time Metrics

| Term | Japanese | Definition |
|------|----------|------------|
| **Wait Time** | 待ち時間 | Time from gate arrival to work start |
| **Work Duration** | 作業時間 | Time from work start to work end |
| **Total Stay** | 滞在時間 | Total time from arrival to departure |
| **Lead Time** | リードタイム | Required advance booking notice |
| **Grace Period** | 猶予時間 | Tolerance for early/late arrival |
| **Peak Time** | ピーク時間 | High-demand period (e.g., 8-12 AM) |

---

## Hardware & Integration

| Term | Japanese | Definition |
|------|----------|------------|
| **ANPR** | 車番認識 | Automatic Number Plate Recognition camera |
| **Gate Barrier** | ゲートバリア | Automated entry/exit barrier |
| **LED Display** | LED表示器 | Electronic display for driver directions |
| **Digital Signage** | デジタルサイネージ | Large electronic display for queue status |
| **Handheld Terminal** | ハンディ端末 | Portable device for staff check-in |
| **QR Code** | QRコード | Quick Response code for check-in |
| **WMS** | 倉庫管理システム | Warehouse Management System |
| **TMS** | 輸配送管理システム | Transportation Management System |

---

## System Terms

| Term | Definition |
|------|------------|
| **Multi-tenant** | Single system serving multiple organizations with data isolation |
| **RLS** | Row-Level Security - database-level access control |
| **JWT** | JSON Web Token - authentication token format |
| **RBAC** | Role-Based Access Control |
| **WebSocket** | Real-time bidirectional communication protocol |
| **PWA** | Progressive Web App - mobile-capable web application |
| **API** | Application Programming Interface |
| **Webhook** | HTTP callback for event notifications |

---

## Booking Features

| Term | Japanese | Definition |
|------|----------|------------|
| **Auto-confirm** | 自動確認 | Reservations confirmed without manual approval |
| **Manual confirm** | 手動確認 | Reservations require warehouse approval |
| **Peak Control** | ピーク制御 | Limiting slots during high-demand periods |
| **Emergency Slot** | 緊急対応枠 | Reserved slots for urgent bookings |
| **Priority Level** | 優先度 | Booking priority (high/normal/low) |
| **Approval Workflow** | 承認フロー | Process for approving changes/cancellations |

---

## Analytics Terms

| Term | Definition |
|------|------------|
| **Berth Utilization** | Percentage of time berths are occupied |
| **On-time Rate** | Percentage of trucks arriving within scheduled window |
| **No-show Rate** | Percentage of confirmed reservations that didn't arrive |
| **Throughput** | Total trucks/cargo processed per time period |
| **Bottleneck** | Process point causing delays |
| **KPI** | Key Performance Indicator |
| **NPS** | Net Promoter Score - customer satisfaction metric |

---

## Abbreviations

| Abbr | Full Form | Japanese |
|------|-----------|----------|
| **BOL** | Bill of Lading | 運送状 |
| **DC** | Distribution Center | 物流センター |
| **ETA** | Estimated Time of Arrival | 到着予定時刻 |
| **ETD** | Estimated Time of Departure | 出発予定時刻 |
| **JIT** | Just-In-Time | ジャストインタイム |
| **POD** | Proof of Delivery | 配送証明 |
| **SKU** | Stock Keeping Unit | 在庫管理単位 |
| **SLA** | Service Level Agreement | サービスレベル契約 |
| **SMS** | Short Message Service | ショートメッセージ |
| **SSO** | Single Sign-On | シングルサインオン |
| **2FA** | Two-Factor Authentication | 二要素認証 |

---

## Vehicle Types

| Type | Japanese | Capacity |
|------|----------|----------|
| **2t** | 2トン | 2 ton truck |
| **4t** | 4トン | 4 ton truck |
| **10t** | 10トン | 10 ton truck |
| **Container** | コンテナ | Container trailer |
| **Refrigerated** | 冷凍・冷蔵車 | Temperature-controlled truck |

---

## Temperature Zones

| Zone | Japanese | Temperature |
|------|----------|-------------|
| **Ambient** | 常温 | Room temperature |
| **Chilled** | 冷蔵 | 0-10°C |
| **Frozen** | 冷凍 | Below 0°C |

---

[Back: Success Metrics](07-success-metrics.md) | [Index](00-index.md)
