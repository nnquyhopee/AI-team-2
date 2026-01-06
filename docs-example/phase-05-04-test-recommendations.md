# Phase 05-04: Schedule Approval - Test Recommendations

**Status**: Execution Complete ✅
**Date**: 2025-12-30
**Test Run**: 22 tests passed, 0 failed

---

## Overview

Auto-confirm and approval request tests execute successfully. This document outlines additional test cases needed to achieve comprehensive coverage of approval workflows.

---

## Priority 1: Critical Missing Tests

### Test Suite 1: requiresCancellationApproval Tests
**File**: `apps/api/src/reservation/services/reservations.service.approval.spec.ts` (NEW)

**Purpose**: Verify cancellation approval rules are correctly applied

**Test Cases**:

1. **Time Boundary Tests**
   ```
   Scenario: Reservation scheduled 1 hour 59 minutes from now
   Expected: requiresCancellationApproval() returns true

   Scenario: Reservation scheduled exactly 2 hours from now
   Expected: requiresCancellationApproval() returns true

   Scenario: Reservation scheduled 2 hours 1 minute from now
   Expected: requiresCancellationApproval() returns false

   Scenario: Reservation scheduled 30 minutes from now
   Expected: requiresCancellationApproval() returns true
   ```

2. **Reservation Status Tests**
   ```
   Scenario: Cancel Pending reservation within 2h
   Expected: requiresApproval = true

   Scenario: Cancel Confirmed reservation within 2h
   Expected: requiresApproval = true

   Scenario: Cancel Arrived reservation within 2h
   Expected: requiresApproval = false (cannot cancel)

   Scenario: Cancel Departed reservation within 2h
   Expected: requiresApproval = false (cannot cancel)

   Scenario: Cancel Cancelled reservation
   Expected: requiresApproval = false (already cancelled)
   ```

3. **Approval Request Creation**
   ```
   Scenario: Non-warehouse-manager cancels within 2h
   Expected:
     - ApprovalService.createApprovalRequest called
     - ApprovalRequestType = Cancellation
     - Original status preserved
     - Reservation NOT persisted as cancelled

   Scenario: Warehouse-manager cancels within 2h
   Expected:
     - No approval request created
     - Reservation immediately cancelled
     - cancelled_by = userId
     - cancelled_at = now
   ```

4. **Edge Cases**
   ```
   Scenario: Reservation time exactly midnight
   Expected: Time calculation works correctly across date boundaries

   Scenario: Timezone handling
   Expected: Time calculation uses consistent timezone
   ```

---

### Test Suite 2: requiresChangeApproval Tests
**File**: `apps/api/src/reservation/services/reservations.service.approval.spec.ts` (NEW - add to same file as above)

**Purpose**: Verify change approval rules work for different change types

**Test Cases**:

1. **Reschedule Tests (Time/Date Changes)**
   ```
   Scenario: Change scheduled_date within 2h of current scheduled time
   Expected:
     - requiresApproval = true
     - requestType = Reschedule
     - originalData contains original date/times
     - requestedData contains new date/times

   Scenario: Change scheduled_date beyond 2h
   Expected: requiresApproval = false

   Scenario: Change scheduled_start_time only within 2h
   Expected:
     - requiresApproval = true
     - requestType = Reschedule

   Scenario: Change multiple time fields simultaneously
   Expected:
     - requiresApproval = true
     - All changes captured in originalData/requestedData
   ```

2. **Berth Change Tests**
   ```
   Scenario: Change berth_id within 2h of scheduled time
   Expected:
     - requiresApproval = true
     - requestType = BerthChange
     - originalData.berth_id = old value
     - requestedData.berth_id = new value

   Scenario: Change berth_id beyond 2h
   Expected: requiresApproval = false

   Scenario: Change berth_id to undefined (release berth)
   Expected:
     - This should NOT trigger approval (no new berth selected)
     - Requires separate test for release logic
   ```

3. **Priority Change Tests**
   ```
   Scenario: Change priority within 2h
   Expected:
     - requiresApproval = true
     - requestType = PriorityChange
     - originalData.priority = old value
     - requestedData.priority = new value

   Scenario: Change priority beyond 2h
   Expected: requiresApproval = false
   ```

4. **No-Change Scenarios**
   ```
   Scenario: Update other fields (notes, cargo_type, etc.) within 2h
   Expected: requiresApproval = false (non-critical changes)

   Scenario: No fields changed in update DTO
   Expected: requiresApproval = false
   ```

5. **Multi-Field Changes**
   ```
   Scenario: Change date AND berth simultaneously
   Expected:
     - requiresApproval = true
     - requestType = Reschedule (time takes precedence)

   Scenario: Change date AND priority simultaneously
   Expected:
     - requiresApproval = true
     - requestType = Reschedule (time takes precedence)
   ```

6. **Approval Request Creation**
   ```
   Scenario: Non-warehouse-manager reschedules within 2h
   Expected:
     - ApprovalService.createApprovalRequest called
     - ApprovalRequestType = Reschedule
     - Original reservation dates preserved
     - Reservation NOT updated yet

   Scenario: Warehouse-manager reschedules within 2h
   Expected:
     - No approval request created
     - Reservation immediately updated
   ```

---

## Priority 2: Integration Tests

### Test Suite 3: Approval Request Lifecycle
**File**: `apps/api/src/reservation/services/approval.service.integration.spec.ts` (NEW)

**Purpose**: Test full approval workflow with real repository interactions

**Test Cases**:

1. **Create → Approve Flow**
   ```
   1. Create approval request for reschedule
   2. Verify ApprovalRequest saved with Pending status
   3. Approve the request
   4. Verify ApprovalRequest status changed to Approved
   5. Verify Reservation dates updated
   6. Verify audit fields set (resolved_by, resolved_at)
   ```

2. **Create → Reject Flow**
   ```
   1. Create approval request for cancellation
   2. Verify ApprovalRequest saved with Pending status
   3. Reject the request
   4. Verify ApprovalRequest status changed to Rejected
   5. Verify Reservation NOT cancelled
   6. Verify rejection reason stored
   ```

3. **Duplicate Prevention**
   ```
   1. Create approval request for reservation X
   2. Attempt to create second approval request for same reservation
   3. Verify error thrown (already a pending approval)
   4. Verify first request still exists
   ```

4. **Status Transitions**
   ```
   Scenario: Attempt to approve already-approved request
   Expected: Error thrown (only Pending can be approved)

   Scenario: Attempt to approve rejected request
   Expected: Error thrown (only Pending can be approved)

   Scenario: Approve twice same request
   Expected: Error on second approval
   ```

---

### Test Suite 4: Update with Approval Workflow
**File**: `apps/api/src/reservation/services/reservations.service.update-approval.spec.ts` (NEW)

**Purpose**: Test update method integration with approval service

**Test Cases**:

1. **Update Flow for Non-Warehouse-Manager**
   ```
   1. Driver/Shipper attempts to reschedule within 2h
   2. Verify ApprovalService.createApprovalRequest called
   3. Verify response returns created approval request ID
   4. Verify Reservation dates NOT changed
   5. Verify status still Pending/Confirmed (not updated)
   ```

2. **Update Flow for Warehouse Manager**
   ```
   1. Warehouse manager reschedules within 2h
   2. Verify ApprovalService.createApprovalRequest NOT called
   3. Verify Reservation dates immediately updated
   4. Verify response returns updated reservation
   5. Verify updated_at timestamp set
   ```

3. **Permission Validation**
   ```
   Scenario: User without warehouse access attempts update
   Expected: ForbiddenException thrown

   Scenario: Warehouse manager of different warehouse updates
   Expected: ForbiddenException thrown (different warehouse)
   ```

---

### Test Suite 5: Cancel with Approval Workflow
**File**: `apps/api/src/reservation/services/reservations.service.cancel-approval.spec.ts` (NEW)

**Purpose**: Test cancel method integration with approval service

**Test Cases**:

1. **Cancel Flow for Non-Warehouse-Manager (Within 2h)**
   ```
   1. Driver attempts to cancel within 2h
   2. Verify ApprovalService.createApprovalRequest called
   3. Verify ApprovalRequestType = Cancellation
   4. Verify Reservation NOT cancelled (cancelled_at still null)
   5. Verify response includes approval request ID
   ```

2. **Cancel Flow for Warehouse Manager (Within 2h)**
   ```
   1. Warehouse manager cancels within 2h
   2. Verify ApprovalService.createApprovalRequest NOT called
   3. Verify Reservation immediately cancelled
   4. Verify cancelled_by = userId
   5. Verify cancelled_at set to now
   ```

3. **Cancel Flow Beyond 2h**
   ```
   1. Any user cancels beyond 2h
   2. Verify Reservation immediately cancelled
   3. Verify cancelled_at and cancelled_by set
   4. Verify no approval request created
   ```

4. **Cancel Error Cases**
   ```
   Scenario: Cancel already-cancelled reservation
   Expected: BadRequestException thrown

   Scenario: Cancel departed reservation
   Expected: BadRequestException thrown

   Scenario: Cancel without reason
   Expected: Reason can be null, no error
   ```

---

## Priority 3: Query and Filtering Tests

### Test Suite 6: Approval Request Query Filters
**File**: `apps/api/src/reservation/services/approval.service.spec.ts` (EXPAND existing)

**Test Cases**:

1. **Status Filter**
   ```
   Query: { status: ApprovalStatus.Pending }
   Expected: Only Pending approvals returned

   Query: { status: ApprovalStatus.Approved }
   Expected: Only Approved approvals returned

   Query: { status: ApprovalStatus.Rejected }
   Expected: Only Rejected approvals returned
   ```

2. **Type Filter**
   ```
   Query: { request_type: ApprovalRequestType.Reschedule }
   Expected: Only Reschedule requests returned

   Query: { request_type: ApprovalRequestType.Cancellation }
   Expected: Only Cancellation requests returned
   ```

3. **Reservation Filter**
   ```
   Query: { reservation_id: 'xyz' }
   Expected: Only approvals for that reservation returned
   ```

4. **Date Range Filter**
   ```
   Query: { created_from: '2025-01-01', created_to: '2025-01-31' }
   Expected: Only approvals created in date range
   ```

5. **Pagination**
   ```
   Query: { page: 1, limit: 10 }
   Expected: 10 results in first page

   Query: { page: 2, limit: 10 }
   Expected: Results 11-20 returned

   Query: { page: 999, limit: 10 }
   Expected: Empty results (no 999th page)
   ```

6. **Sorting**
   ```
   Query: { sortBy: 'requested_at', sortOrder: 'desc' }
   Expected: Results sorted by request date, newest first

   Query: { sortBy: 'created_at', sortOrder: 'asc' }
   Expected: Results sorted by creation, oldest first
   ```

---

## Priority 4: Edge Cases and Error Handling

### Test Suite 7: Edge Cases
**File**: `apps/api/src/reservation/services/reservations.service.edge-cases.spec.ts` (NEW)

**Test Cases**:

1. **Timezone Edge Cases**
   ```
   Scenario: Reservation crosses midnight
   Scheduled: 2025-01-01 23:30:00 → 2025-01-02 00:30:00
   Expected: Time calculation works correctly
   ```

2. **DST (Daylight Saving Time) Handling**
   ```
   Scenario: Request crosses DST boundary
   Expected: Time calculation remains accurate
   ```

3. **Concurrent Approval Requests**
   ```
   Scenario: Two users simultaneously create approval for same reservation
   Expected: One succeeds, other gets "already pending" error
   ```

4. **Approval After Cancellation**
   ```
   Scenario: Approval pending, user cancels via another path
   Expected: Reservation marked cancelled, approval becomes orphaned
   ```

5. **Change Type Conflicts**
   ```
   Scenario: Pending approval for reschedule, user attempts berth change
   Expected: Error (only one pending approval allowed)
   ```

---

## Testing Strategy Summary

### Phase 1: Add Missing Approval Tests (1-2 days)
- Add `requiresCancellationApproval` tests
- Add `requiresChangeApproval` tests
- Estimated: 30-40 tests

### Phase 2: Integration Tests (2-3 days)
- Add approval lifecycle tests
- Add update/cancel with approval workflow tests
- Estimated: 25-30 tests

### Phase 3: Query and Filtering (1 day)
- Expand approval query tests
- Add filter and pagination tests
- Estimated: 15-20 tests

### Phase 4: Edge Cases (1 day)
- Add timezone and concurrency tests
- Add error scenario tests
- Estimated: 10-15 tests

**Total New Tests**: ~100 tests to reach 80%+ coverage

---

## Code Locations Reference

### ReservationsService Methods
- `create()`: Line 72-194 ✅ Tested
- `update()`: Line 308-406 ⚠️ Partially tested (missing approval flow)
- `cancel()`: Line 652-761 ⚠️ Partially tested (missing approval flow)
- `confirm()`: Line 567-642 ❌ Not tested
- `delete()`: Line 523-560 ❌ Not tested
- `findAll()`: Line 199-330 ⚠️ Partially tested

### Approval Methods
- `requiresCancellationApproval()`: Line 1169-1187 ⚠️ Implicit testing only
- `requiresChangeApproval()`: Line 1095-1162 ⚠️ Implicit testing only
- `validateWarehouseAccess()`: Line 1067-1085 ❌ Not tested
- `combineDateAndTime()`: Line 1189-1195 ❌ Not tested

### ApprovalService Methods
- `createApprovalRequest()`: ✅ Tested
- `approveRequest()`: ✅ Tested
- `rejectRequest()`: ✅ Tested
- `getApprovalRequests()`: ⚠️ Basic test only

---

## Coverage Targets

| Component | Current | Target | Gap |
|-----------|---------|--------|-----|
| approval.service.ts | 77.43% | 85%+ | 8% |
| reservations.service.ts | 18.35% | 70%+ | 52% |
| Approval workflows | ~20% | 80%+ | 60% |
| **Overall Reservation Module** | **~30%** | **80%+** | **50%** |

---

## Next Steps

1. ✅ Current: Execute auto-confirm tests (DONE)
2. 🔲 Implement requiresCancellationApproval tests (2-3 hours)
3. 🔲 Implement requiresChangeApproval tests (2-3 hours)
4. 🔲 Implement approval lifecycle integration tests (4-5 hours)
5. 🔲 Implement update/cancel with approval tests (4-5 hours)
6. 🔲 Expand query filter tests (2-3 hours)
7. 🔲 Add edge case and error tests (2-3 hours)
