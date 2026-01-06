# Code Review: Warehouse & Berth Modules

**Branch:** `tam-hopee/manado`
**Date:** 2025-12-26
**Reviewer:** Claude Code

---

## Summary

| Metric           | Value                    |
| ---------------- | ------------------------ |
| Overall Quality  | ✅ Good                  |
| Security         | ✅ Strong                |
| Test Coverage    | ✅ Unit tests present    |
| Code Consistency | ⚠️ Minor inconsistencies |

### What's Good

- Follows existing NestJS patterns (OrganizationModule)
- Proper multi-tenant access control (org/warehouse level)
- SQL injection prevention via parameterized queries + search sanitization
- Comprehensive DTO validation with class-validator
- RESTful API design with nested routes
- Unit tests cover happy path, validation, auth, and 404 scenarios

---

## Issues to Fix

### 🔴 High Priority

#### 1. Object.assign allows field overwriting

**Files:** `warehouse.service.ts:115-118`, `berth.service.ts:120-122`

```typescript
// Current - allows overwriting id, org_id, warehouse_id
Object.assign(warehouse, dto);
```

**Fix:**

```typescript
// warehouse.service.ts - update method
async update(id: string, dto: UpdateWarehouseDto): Promise<WarehouseResponseDto> {
  const warehouse = await this.getWarehouseWithAccessCheck(id);

  // Only update allowed fields
  const { name, code, address, latitude, longitude, timezone, status } = dto;
  if (name !== undefined) warehouse.name = name;
  if (code !== undefined) warehouse.code = code;
  if (address !== undefined) warehouse.address = address;
  if (latitude !== undefined) warehouse.latitude = latitude;
  if (longitude !== undefined) warehouse.longitude = longitude;
  if (timezone !== undefined) warehouse.timezone = timezone;
  if (status !== undefined) warehouse.status = status;

  const saved = await this.warehouseRepository.save(warehouse);
  return this.mapToResponse(saved);
}
```

```typescript
// berth.service.ts - update method
async update(id: string, dto: UpdateBerthDto): Promise<BerthResponseDto> {
  const berth = await this.getBerthWithAccessCheck(id);

  // Only update allowed fields
  const { name, code, capacity_tons, vehicle_types, temperature_zone, special_equipment, sort_order } = dto;
  if (name !== undefined) berth.name = name;
  if (code !== undefined) berth.code = code;
  if (capacity_tons !== undefined) berth.capacity_tons = capacity_tons;
  if (vehicle_types !== undefined) berth.vehicle_types = vehicle_types;
  if (temperature_zone !== undefined) berth.temperature_zone = temperature_zone;
  if (special_equipment !== undefined) berth.special_equipment = special_equipment;
  if (sort_order !== undefined) berth.sort_order = sort_order;

  const saved = await this.berthRepository.save(berth);
  return this.mapToResponse(saved);
}
```

---

### 🟡 Medium Priority

#### 2. Soft delete inconsistency

**Files:** `warehouse.service.ts:124-128`, `berth.service.ts:141-145`

Warehouse uses `status = 'deleted'`, Berth uses `status = BerthStatus.Blocked`

**Option A:** Add `deleted` to BerthStatus enum

```typescript
// In shared package - BerthStatus enum
export enum BerthStatus {
  Available = 'available',
  Occupied = 'occupied',
  Maintenance = 'maintenance',
  Blocked = 'blocked',
  Deleted = 'deleted', // Add this
}
```

Then update `berth.service.ts`:

```typescript
async delete(id: string): Promise<void> {
  const berth = await this.getBerthWithAccessCheck(id);
  berth.status = BerthStatus.Deleted;
  await this.berthRepository.save(berth);
}
```

**Option B:** Keep current behavior but document it

```typescript
/**
 * Soft delete berth by setting status to 'blocked'
 * Note: Unlike Warehouse (uses 'deleted'), Berth uses 'blocked' status
 * because blocked berths can be reactivated, while deleted items are
 * considered permanently removed from active use.
 */
async delete(id: string): Promise<void> {
  // ...
}
```

---

#### 3. Query status validation missing

**File:** `query-warehouse.dto.ts:14-15`

```typescript
// Current - no validation
@IsOptional()
@IsString()
status?: string;
```

**Fix:**

```typescript
@IsOptional()
@IsString()
@IsIn(['active', 'inactive', 'maintenance', 'deleted'], {
  message: 'Status must be active, inactive, maintenance, or deleted',
})
status?: string;
```

---

#### 4. Timezone validation is loose

**File:** `create-warehouse.dto.ts:45-48`

```typescript
// Current - only length validation
@IsOptional()
@IsString()
@MaxLength(50)
timezone?: string;
```

**Fix Option A:** Use custom validator

```typescript
import { registerDecorator, ValidationOptions } from 'class-validator';

export function IsValidTimezone(validationOptions?: ValidationOptions) {
  return function (object: object, propertyName: string) {
    registerDecorator({
      name: 'isValidTimezone',
      target: object.constructor,
      propertyName: propertyName,
      options: validationOptions,
      validator: {
        validate(value: any) {
          if (!value) return true;
          try {
            Intl.DateTimeFormat(undefined, { timeZone: value });
            return true;
          } catch {
            return false;
          }
        },
        defaultMessage() {
          return 'Invalid timezone. Use IANA format (e.g., Asia/Tokyo)';
        },
      },
    });
  };
}
```

Then in DTO:

```typescript
@IsOptional()
@IsString()
@IsValidTimezone()
timezone?: string;
```

**Fix Option B:** Whitelist common timezones

```typescript
const VALID_TIMEZONES = [
  'Asia/Tokyo', 'Asia/Ho_Chi_Minh', 'Asia/Singapore', 'Asia/Shanghai',
  'UTC', 'America/New_York', 'Europe/London',
  // Add more as needed
];

@IsOptional()
@IsIn(VALID_TIMEZONES, { message: 'Invalid timezone' })
timezone?: string;
```

---

### 🟢 Low Priority (Optional)

#### 5. Remove status from UpdateBerthDto

Since there's a dedicated PATCH endpoint for status updates, consider removing status from PUT update.

**File:** `update-berth.dto.ts`

- Current: Status can be updated via both PUT `/berths/:id` and PATCH `/berths/:id/status`
- Suggestion: Keep status updates only via PATCH for clearer API semantics

#### 6. Test script has hardcoded credentials

**File:** `scripts/test-warehouse-berth-api.sh:121-122`

```bash
# Current
{"email":"superadmin@berth-managerment.com","password":"Admin123!"}
```

**Fix:**

```bash
# Use environment variables
ADMIN_EMAIL="${ADMIN_EMAIL:-superadmin@berth-managerment.com}"
ADMIN_PASSWORD="${ADMIN_PASSWORD:-Admin123!}"

local login_response
login_response=$(curl -s -X POST "$API_URL/auth/login" \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"$ADMIN_EMAIL\",\"password\":\"$ADMIN_PASSWORD\"}")
```

#### 7. Controller path documentation

**Files:** `warehouse.controller.ts:29`, `berth.controller.ts:31`

Empty `@Controller()` decorator - routes are defined at method level. This is valid but consider adding a comment:

```typescript
/**
 * Warehouse controller with mixed route patterns:
 * - Nested: POST/GET /organizations/:orgId/warehouses
 * - Flat: GET/PUT/DELETE /warehouses/:id
 */
@Controller()
export class WarehouseController {
```

---

## Questions for Author

Please clarify before merging:

### Q1: Soft delete strategy

Which approach do you prefer for berth deletion?

- [ ] **A:** Add `Deleted` status to BerthStatus enum (consistent with Warehouse)
- [ ] **B:** Keep `Blocked` status (document the difference)

### Q2: OrgAdmin warehouse access

Current behavior: OrgAdmins need explicit warehouse assignment via `hasWarehouseAccess()`.

Is this intentional, or should OrgAdmins have implicit access to all warehouses in their org?

- [ ] **A:** Keep current (explicit assignment required)
- [ ] **B:** OrgAdmins should access all org warehouses automatically

### Q3: Timezone validation

Which validation approach?

- [ ] **A:** Use Intl.DateTimeFormat validator (accepts all IANA timezones)
- [ ] **B:** Whitelist specific timezones
- [ ] **C:** Keep current (string with max length only)

---

## Checklist Before Merge

- [ ] Fix Object.assign vulnerability (High Priority #1)
- [ ] Decide on soft delete consistency (Medium Priority #2)
- [ ] Add query status validation (Medium Priority #3)
- [ ] Answer questions above
- [ ] Run tests: `pnpm test apps/api`
- [ ] Manual API testing with test script

---

## Files Changed

```
apps/api/src/app.module.ts           # Module imports
apps/api/src/warehouse/              # New module
  ├── warehouse.module.ts
  ├── warehouse.controller.ts
  ├── warehouse.service.ts
  ├── warehouse.service.spec.ts
  └── dto/
      ├── index.ts
      ├── create-warehouse.dto.ts
      ├── update-warehouse.dto.ts
      ├── query-warehouse.dto.ts
      └── warehouse-response.dto.ts
apps/api/src/berth/                  # New module
  ├── berth.module.ts
  ├── berth.controller.ts
  ├── berth.service.ts
  ├── berth.service.spec.ts
  └── dto/
      ├── index.ts
      ├── create-berth.dto.ts
      ├── update-berth.dto.ts
      ├── query-berth.dto.ts
      └── berth-response.dto.ts
scripts/test-warehouse-berth-api.sh  # Test script
```
