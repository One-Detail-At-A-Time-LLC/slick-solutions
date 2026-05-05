# Artifact Set: Convex Schema + Appointment/Availability/AI/Calendar/Notification APIs (v1)

## 1) Convex Schema

### 1.1 Global conventions
- **Primary key**: `_id` (Convex document id).
- **Tenant partition key**: `tenantId` (`string`) is **required on every multi-tenant table**.
- **Timestamps**: `createdAt`/`updatedAt` are Unix epoch milliseconds (`number`), required unless noted.
- **Soft delete**: `deletedAt?: number` optional; records with `deletedAt` are excluded from default list APIs.
- **Actor tracking**: `createdByUserId?: Id<"users">`, `updatedByUserId?: Id<"users">` optional.
- **Referential integrity**: enforced at application layer on write; see §1.5.

### 1.2 Enum sets (explicit)
- `AppointmentStatus` = `"draft" | "scheduled" | "confirmed" | "checked_in" | "in_progress" | "completed" | "canceled" | "no_show"`.
- `AppointmentType` = `"consultation" | "follow_up" | "procedure" | "virtual" | "onsite"`.
- `AppointmentCancellationSource` = `"patient" | "provider" | "system"`.
- `NotificationChannel` = `"email" | "sms" | "push" | "webhook" | "in_app"`.
- `NotificationStatus` = `"queued" | "sent" | "delivered" | "failed" | "suppressed"`.
- `ReminderType` = `"initial" | "follow_up" | "last_call"`.
- `CalendarProvider` = `"google" | "microsoft" | "apple" | "ical" | "internal"`.
- `CalendarSyncStatus` = `"active" | "paused" | "error" | "disconnected"`.
- `AvailabilityRuleType` = `"weekly" | "date_override" | "blackout"`.
- `AISuggestionStatus` = `"pending" | "generated" | "accepted" | "rejected" | "expired"`.
- `CommunicationLocale` = `"en-US" | "es-US" | "fr-CA"`.

### 1.3 Tables/collections

#### `tenants`
- **Fields**
  - `name: string` required
  - `slug: string` required (globally unique)
  - `timezone: string` required (IANA TZ, e.g., `America/New_York`)
  - `defaultLocale: CommunicationLocale` required
  - `status: "active" | "suspended" | "archived"` required
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_slug` on `slug` (unique at app layer)
  - `by_status` on `status`
- **Partition strategy**
  - root table; no `tenantId`

#### `users`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `email: string` required
  - `phone?: string` optional
  - `role: "admin" | "scheduler" | "provider" | "staff"` required
  - `displayName: string` required
  - `isActive: boolean` required
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_email` on `(tenantId, email)` (unique at app layer)
  - `by_tenant_role` on `(tenantId, role)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `patients`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `externalRef?: string` optional
  - `firstName: string` required
  - `lastName: string` required
  - `email?: string` optional
  - `phone?: string` optional
  - `dateOfBirth?: string` optional (ISO `YYYY-MM-DD`)
  - `locale: CommunicationLocale` required
  - `timezone?: string` optional
  - `consent: { sms: boolean; email: boolean; push: boolean }` required
  - `createdAt: number` required
  - `updatedAt: number` required
  - `deletedAt?: number` optional
- **Indexes**
  - `by_tenant_externalRef` on `(tenantId, externalRef)`
  - `by_tenant_name` on `(tenantId, lastName, firstName)`
  - `by_tenant_phone` on `(tenantId, phone)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `providers`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `userId?: Id<"users">` optional
  - `displayName: string` required
  - `specialty?: string` optional
  - `timezone: string` required
  - `isBookable: boolean` required
  - `calendarIntegrationId?: Id<"calendarIntegrations">` optional
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_displayName` on `(tenantId, displayName)`
  - `by_tenant_bookable` on `(tenantId, isBookable)`
  - `by_tenant_userId` on `(tenantId, userId)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `locations`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `name: string` required
  - `timezone: string` required
  - `address?: { line1: string; line2?: string; city: string; state: string; postalCode: string; country: string }` optional
  - `isActive: boolean` required
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_name` on `(tenantId, name)`
  - `by_tenant_active` on `(tenantId, isActive)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `availabilityRules`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `providerId: Id<"providers">` required
  - `locationId?: Id<"locations">` optional
  - `ruleType: AvailabilityRuleType` required
  - `dayOfWeek?: 0|1|2|3|4|5|6` optional (required for `weekly`)
  - `date?: string` optional (required for `date_override`/`blackout`, ISO `YYYY-MM-DD`)
  - `startMinute: number` required (0-1439)
  - `endMinute: number` required (1-1440)
  - `capacity: number` required (>=1)
  - `slotDurationMinutes: number` required
  - `effectiveFrom?: number` optional
  - `effectiveTo?: number` optional
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_provider` on `(tenantId, providerId)`
  - `by_tenant_provider_day` on `(tenantId, providerId, dayOfWeek)`
  - `by_tenant_provider_date` on `(tenantId, providerId, date)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `appointments`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `patientId: Id<"patients">` required
  - `providerId: Id<"providers">` required
  - `locationId?: Id<"locations">` optional
  - `type: AppointmentType` required
  - `status: AppointmentStatus` required
  - `startAt: number` required
  - `endAt: number` required
  - `timezone: string` required
  - `reason?: string` optional
  - `notes?: string` optional
  - `rescheduledFromAppointmentId?: Id<"appointments">` optional
  - `cancellation?: { source: AppointmentCancellationSource; reason?: string; canceledAt: number; canceledByUserId?: Id<"users"> }` optional
  - `confirmedAt?: number` optional
  - `confirmationChannel?: NotificationChannel` optional
  - `createdAt: number` required
  - `updatedAt: number` required
  - `deletedAt?: number` optional
- **Indexes**
  - `by_tenant_startAt` on `(tenantId, startAt)`
  - `by_tenant_provider_startAt` on `(tenantId, providerId, startAt)`
  - `by_tenant_patient_startAt` on `(tenantId, patientId, startAt)`
  - `by_tenant_status_startAt` on `(tenantId, status, startAt)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `calendarIntegrations`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `providerId?: Id<"providers">` optional
  - `provider: CalendarProvider` required
  - `externalCalendarId: string` required
  - `syncStatus: CalendarSyncStatus` required
  - `lastSyncedAt?: number` optional
  - `lastError?: string` optional
  - `credentialsRef: string` required (secret manager reference)
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_provider` on `(tenantId, provider)`
  - `by_tenant_externalCalendarId` on `(tenantId, externalCalendarId)`
  - `by_tenant_syncStatus` on `(tenantId, syncStatus)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `notifications`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `appointmentId?: Id<"appointments">` optional
  - `patientId?: Id<"patients">` optional
  - `channel: NotificationChannel` required
  - `templateKey: string` required
  - `payload: Record<string, unknown>` required
  - `status: NotificationStatus` required
  - `scheduledFor?: number` optional
  - `sentAt?: number` optional
  - `providerMessageId?: string` optional
  - `failureCode?: string` optional
  - `failureMessage?: string` optional
  - `idempotencyKey: string` required
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_status_scheduledFor` on `(tenantId, status, scheduledFor)`
  - `by_tenant_appointment` on `(tenantId, appointmentId)`
  - `by_tenant_idempotencyKey` on `(tenantId, idempotencyKey)` (unique at app layer)
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `reminders`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `appointmentId: Id<"appointments">` required
  - `type: ReminderType` required
  - `sendAt: number` required
  - `channel: NotificationChannel` required
  - `status: "pending" | "sent" | "canceled" | "failed"` required
  - `notificationId?: Id<"notifications">` optional
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_appointment` on `(tenantId, appointmentId)`
  - `by_tenant_sendAt_status` on `(tenantId, sendAt, status)`
- **Partition strategy**
  - hard partitioned by `tenantId`

#### `aiSuggestions`
- **Fields**
  - `tenantId: Id<"tenants">` required
  - `appointmentId?: Id<"appointments">` optional
  - `patientId?: Id<"patients">` optional
  - `providerId?: Id<"providers">` optional
  - `suggestionType: "next_best_slot" | "follow_up_window" | "message_copy"` required
  - `input: Record<string, unknown>` required
  - `output?: Record<string, unknown>` optional
  - `status: AISuggestionStatus` required
  - `model: string` required
  - `expiresAt?: number` optional
  - `acceptedAt?: number` optional
  - `rejectedAt?: number` optional
  - `createdAt: number` required
  - `updatedAt: number` required
- **Indexes**
  - `by_tenant_status` on `(tenantId, status)`
  - `by_tenant_appointment` on `(tenantId, appointmentId)`
  - `by_tenant_createdAt` on `(tenantId, createdAt)`
- **Partition strategy**
  - hard partitioned by `tenantId`

### 1.4 Tenant scoping strategy
- Every query/mutation must include authenticated `tenantId` context.
- All indexed access paths begin with `tenantId` for tenant-bound tables.
- Cross-tenant operations are forbidden except platform admin functions on `tenants` table.
- Tenant mismatch between auth context and resource `tenantId` returns `403 TENANT_SCOPE_VIOLATION`.

### 1.5 Referential constraints conventions (app-level)
- FK naming convention: `<entity>NameId` (`patientId`, `providerId`, etc.).
- Write-time checks required for all FK fields:
  1. target row exists,
  2. target row has same `tenantId` (except `tenantId` itself),
  3. target row not soft-deleted when applicable.
- Delete behavior conventions:
  - `patients/providers/locations`: **restrict-delete** when future appointments exist.
  - `appointments`: soft-delete only; dependent reminders/notifications preserved for audit.
  - `calendarIntegrations`: allow delete if sync disconnected; does not delete appointments.
- Update behavior:
  - FK re-pointing requires full validation and audit event.
- Background integrity job (daily): reports dangling references and marks incidents.

### 1.6 Migration/version notes
- **Schema versioning field**: optional `schemaVersion?: number` on documents touched by migrations.
- **Migration policy**
  - backward-compatible additive changes first (new optional fields),
  - dual-write period for renamed fields,
  - read-fallback for old/new fields,
  - finalize with backfill and legacy-field removal in major version.
- **Current baseline**: `schemaVersion = 1`.
- **Planned v2 examples**
  - split `reason` into codified `reasonCode` + free-text `reasonText`,
  - introduce normalized `contactPoints` for patients,
  - add `notificationAttempts` child collection for retry telemetry.

---

## 2) API Definitions

### 2.1 Cross-cutting API rules
- **Version prefix**: `/api/v1/...`.
- **Auth**: Bearer JWT required for all endpoints except inbound provider webhooks.
- **Tenant context**: derived from JWT claim `tenant_id`; request body/query tenant overrides are ignored.
- **Idempotency**: mutating endpoints accept `Idempotency-Key` header; replay within 24h returns original response.
- **Error envelope**:
```json
{ "error": { "code": "STRING_CODE", "message": "Human readable", "details": {} } }
```
- **Common error codes**
  - `400 VALIDATION_ERROR`
  - `401 UNAUTHORIZED`
  - `403 TENANT_SCOPE_VIOLATION`
  - `404 NOT_FOUND`
  - `409 CONFLICT`
  - `422 BUSINESS_RULE_VIOLATION`
  - `429 RATE_LIMITED`
  - `500 INTERNAL_ERROR`

### 2.2 Appointment APIs

#### `POST /api/v1/appointments:create`
- **Auth**: roles `admin|scheduler|staff`
- **Idempotency**: required header for external clients; optional internal.
- **Request**
```json
{
  "patientId": "pat_123",
  "providerId": "prov_456",
  "locationId": "loc_789",
  "type": "consultation",
  "startAt": 1770003600000,
  "endAt": 1770005400000,
  "timezone": "America/Los_Angeles",
  "reason": "Annual checkup",
  "notes": "Needs wheelchair access"
}
```
- **Response 201**
```json
{ "appointmentId": "appt_001", "status": "scheduled", "version": 1 }
```

#### `POST /api/v1/appointments:reschedule`
- **Auth**: roles `admin|scheduler|staff`
- **Request**
```json
{
  "appointmentId": "appt_001",
  "newStartAt": 1770007200000,
  "newEndAt": 1770009000000,
  "reason": "Patient requested later time"
}
```
- **Response 200**
```json
{ "appointmentId": "appt_001", "status": "scheduled", "rescheduled": true }
```
- **Conflict behavior**: returns `409 CONFLICT` if slot no longer available.

#### `POST /api/v1/appointments:cancel`
- **Auth**: roles `admin|scheduler|staff`
- **Request**
```json
{
  "appointmentId": "appt_001",
  "source": "patient",
  "reason": "Feeling better"
}
```
- **Response 200**
```json
{ "appointmentId": "appt_001", "status": "canceled" }
```
- **Idempotency**: repeated cancel of already canceled appointment returns 200 with unchanged payload.

#### `POST /api/v1/appointments:confirm`
- **Auth**: roles `admin|scheduler|staff|patient_portal`
- **Request**
```json
{
  "appointmentId": "appt_001",
  "channel": "sms"
}
```
- **Response 200**
```json
{ "appointmentId": "appt_001", "status": "confirmed", "confirmedAt": 1770000000000 }
```

#### `GET /api/v1/appointments:list`
- **Auth**: roles `admin|scheduler|staff|provider`
- **Query contract**
  - `cursor` (opaque, optional)
  - `limit` (1-100, default 25)
  - `sortBy` = `startAt|createdAt` (default `startAt`)
  - `sortDir` = `asc|desc` (default `asc`)
  - filters: `status[]`, `providerId`, `patientId`, `from`, `to`, `includeDeleted=false`
- **Response 200**
```json
{
  "items": [{ "appointmentId": "appt_001", "status": "scheduled", "startAt": 1770003600000 }],
  "page": { "nextCursor": "opaque_cursor", "hasMore": true, "limit": 25 }
}
```

### 2.3 Availability APIs

#### `POST /api/v1/availabilityRules:upsert`
- **Auth**: roles `admin|scheduler`
- **Request**
```json
{
  "providerId": "prov_456",
  "ruleType": "weekly",
  "dayOfWeek": 2,
  "startMinute": 540,
  "endMinute": 1020,
  "capacity": 1,
  "slotDurationMinutes": 30
}
```
- **Response 200**
```json
{ "ruleId": "avr_001", "upserted": true }
```

#### `GET /api/v1/availability:search`
- **Auth**: roles `admin|scheduler|staff|patient_portal`
- **Query**: `providerId`, `dateFrom`, `dateTo`, `durationMinutes`, `locationId?`, `timezone?`
- **Response 200**
```json
{ "slots": [{ "startAt": 1770003600000, "endAt": 1770005400000, "providerId": "prov_456" }] }
```

### 2.4 AI suggestion APIs

#### `POST /api/v1/aiSuggestions:generate`
- **Auth**: roles `admin|scheduler|staff`
- **Request (sample)**
```json
{
  "suggestionType": "next_best_slot",
  "appointmentId": "appt_001",
  "patientId": "pat_123",
  "providerId": "prov_456",
  "constraints": {
    "preferredTimes": ["morning"],
    "maxDaysOut": 14,
    "channels": ["sms", "email"]
  }
}
```
- **Response 202**
```json
{ "suggestionId": "ais_001", "status": "pending" }
```

#### `GET /api/v1/aiSuggestions:list`
- **Auth**: roles `admin|scheduler|staff`
- **Pagination/filter/sort**
  - `cursor`, `limit` (1-100)
  - `status[]`, `suggestionType`, `appointmentId`
  - `sortBy=createdAt`, `sortDir=desc|asc`
- **Response**
```json
{ "items": [{ "suggestionId": "ais_001", "status": "generated" }], "page": { "nextCursor": null, "hasMore": false, "limit": 25 } }
```

### 2.5 Calendar APIs

#### `POST /api/v1/calendarIntegrations:connect`
- **Auth**: roles `admin`
- **Request**
```json
{ "provider": "google", "externalCalendarId": "primary", "oauthCode": "auth_code" }
```
- **Response 201**
```json
{ "integrationId": "cal_001", "syncStatus": "active" }
```

#### `POST /api/v1/calendar:sync`
- **Auth**: roles `admin|scheduler`
- **Idempotency**: optional; duplicate sync requests coalesce by `(tenantId, integrationId, 5m window)`.
- **Request**
```json
{ "integrationId": "cal_001", "fullSync": false }
```
- **Response 202**
```json
{ "jobId": "job_123", "accepted": true }
```

### 2.6 Notification APIs

#### `POST /api/v1/notifications:sendReminder`
- **Auth**: roles `admin|scheduler|system`
- **Request (reminder sample)**
```json
{
  "appointmentId": "appt_001",
  "type": "initial",
  "channel": "sms",
  "sendAt": 1769917200000,
  "templateKey": "appointment_reminder_v1"
}
```
- **Response 202**
```json
{ "reminderId": "rem_001", "notificationStatus": "queued" }
```

#### `GET /api/v1/notifications:list`
- **Auth**: roles `admin|scheduler|staff`
- **Query**
  - `cursor`, `limit`
  - filters: `status[]`, `channel[]`, `appointmentId`, `from`, `to`
  - sort: `sortBy=scheduledFor|createdAt`, `sortDir=asc|desc`
- **Response**
```json
{ "items": [{ "notificationId": "not_001", "status": "sent", "channel": "sms" }], "page": { "nextCursor": null, "hasMore": false, "limit": 25 } }
```

### 2.7 Versioning/deprecation/backward compatibility
- **Current API version**: `v1` (URI versioning).
- **Minor changes allowed in v1**
  - add optional request fields,
  - add response fields,
  - add non-breaking enum members with documented defaults.
- **Breaking changes** require `v2`.
- **Deprecation policy**
  - announce at least 90 days before removal,
  - emit `Deprecation` and `Sunset` headers,
  - provide migration guide with examples.
- **Backward-compat rules**
  - never repurpose existing field semantics,
  - preserve old behavior until sunset date,
  - provide compatibility shims for renamed fields during transition.
