# Meal plans: signals and API

The interfaces behind the plan, schedule, meal, template, sharing and privacy stories of [User stories: meal planning](meal-planning.md): FT-MP-004, 006, 012, 013, 014, 015 and 016. Part of cynthus issue 107, written under issue 108. The suggestion stories are in [Meal suggestion: signals and API](meal-suggestion-interfaces.md) and the vote stories in [Meal votes: signals and API](meal-vote-interfaces.md).

## How to read this document

- Built means a class in cynthus-shared v0.22.0 (`cynthus.messaging.component.meal`, documented in `docs/cynthus/messaging/component/meal/plan.md` and `schedule.md` of that repository) and a row of the [Signal Catalog](../../signals/signal-catalog.md) or the [meal plans design](../meal-plans.md). The meal module that would answer these calls is not built (cynthus-core issues 252 to 260), so every API call here is a target.
- Proposed means it exists nowhere yet. Proposed items are written so the owner can accept, change or drop them.
- The API follows the pattern of the Core API (`docs/cynthus-core-api.md`): a call checks the token and the permission, publishes `public.meal.plan.requested` and acknowledges at once; the answer is the `public.meal.plan.responded` payload and arrives on the websocket `/ws/{correlation_id}` as one `final` frame, because none of these calls streams.
- Identifiers, dates and sentences in examples are illustrations. Error sentences are plain sentences that a page can show unchanged.
- Dates on the wire are `YYYY-MM-DD` UTC dates; times of day are `HH:MM`.
- Examples use these people: Jack owns the workspace, Jill owns the plan "Weekday lunches", Sam is a member with no role on it.

## Findings that need a decision

- The catalog still lists `internal.meal.plan.recurrence_due` (FT-MP-016) and describes recurring series; revision 2 of the design withdrew both. Story "See the dates a plan produces" replaces them with a derived read. Already part of cynthus issue 121 (reconcile documentation discrepancies).
- The catalog consumers of the vote signals differ from cynthus-shared; see the vote document. Also for issue 121.
- Proposed operations that are not in the built `operation` list of `public.meal.plan.requested`: `list_configurations`, `occurrences`, `add_meal`, `get_meal`, `update_meal`, `remove_meal` and `set_meal_recipes`. Each needs a value added to the payload class.
- Meals inside a plan have no fact signals. Proposed: `public.meal.entry.created`, `.updated` and `.deleted`, published by `cynthus-meal`. This belongs to the narrowed cynthus-core issue 130 and is proposed here only so the stories have an interface.
- Templates and plan members have shared event classes (`meal_plan_member_*`) but no public fact signal. Template changes and member changes travel only as requests and responses, and members as the `access_*` facts. Proposed: no new template signals.
- Each access decision is also a decision signal (`public.decision.event_request.*`, cynthus-shared issues 186 to 188). Their exact names and payloads are not verified here and are not documented in this file.
- `public.meal.recipes.associated` (FT-MP-006) is published by `cynthus-core-api` in the catalog, but the meal module owns the meals after revision 2. Proposed: the publisher becomes `cynthus-meal`. Open for the owner.
- The access-request signals carry `event_request_id` beside `request_id`; the stories treat both as ids of the same request.
- Dates: the plan facts carry `start_date` and `end_date` as dates. The design and the class agree from schema 3.

## Signals list

Built, plan facts, published by `cynthus-meal`:

- `public.meal.plan.created`, `.updated`, `.deleted` (schema 3 describes a plan by cadence and schedule count)
- `public.meal.schedule.created`, `.updated`, `.deleted` (schema 1)

Built, requests and answers:

- `public.meal.plan.requested`: published by `cynthus-core-api`; the operations are listed below
- `public.meal.plan.responded`: published by `cynthus-meal`, same correlation id

Built, access:

- `public.meal.plan.access_requested`, `.access_answered`, `.access_changed`, `.access_revoked`
- `internal.meal.plan.access_expiry_due`: the Scheduler's daily tick

Built, recipes:

- `public.meal.recipes.associated`: the full set of recipes of one meal

Proposed:

- `public.meal.entry.created`, `.updated` and `.deleted`: the facts of meals inside a schedule

Reserved for the invitations sequence and not built: `public.meal.plan_invitation.sent`, `.answered`, `.cancelled`, `public.meal.meal_invitation.sent`, `.answered` and `.cancelled`.

Withdrawn and still in the catalog: `internal.meal.plan.recurrence_due`.

The operations of `public.meal.plan.requested`: built are `create`, `get`, `list`, `update`, `delete`, `template_create`, `template_get`, `template_list`, `template_update`, `template_delete`, `template_from_plan`, `plan_from_template`, `access_request`, `access_answer`, `access_change`, `access_revoke`, `access_leave`, `members_list`, `create_schedule`, `get_schedule`, `list_schedules`, `update_schedule` and `delete_schedule`; proposed are the seven in the findings.

## Producer and consumer matrix

By signal:

- `public.meal.plan.created, .updated, .deleted`
  - Producer: cynthus-meal.
  - Consumers: cynthus-analysis, cynthus-scheduler, cynthus-audit.
- `public.meal.schedule.created, .updated, .deleted`
  - Producer: cynthus-meal.
  - Consumers: cynthus-analysis, cynthus-scheduler, cynthus-audit.
- `public.meal.plan.requested`
  - Producer: cynthus-core-api.
  - Consumers: cynthus-meal, cynthus-audit.
- `public.meal.plan.responded`
  - Producer: cynthus-meal.
  - Consumers: cynthus-core-api, cynthus-audit.
- `public.meal.plan.access_requested, .access_answered, .access_changed, .access_revoked`
  - Producer: cynthus-meal.
  - Consumers: cynthus-core-api, cynthus-notification, cynthus-audit.
- `internal.meal.plan.access_expiry_due`
  - Producer: cynthus-scheduler.
  - Consumers: cynthus-meal.
- `public.meal.recipes.associated`
  - Producer: cynthus-core-api (catalog); cynthus-meal (proposed).
  - Consumers: cynthus-recipe, cynthus-analysis, cynthus-audit.
- `public.meal.entry.created, .updated, .deleted (proposed)`
  - Producer: cynthus-meal.
  - Consumers: cynthus-analysis, cynthus-scheduler, cynthus-audit.
- `public.decision.event_request.* (one per access decision)`
  - Producer: cynthus-meal.
  - Consumers: see ADR-013 and cynthus-shared issues 186 to 188.

By service:

- `cynthus-core-api`: produces `plan.requested`, `recipes.associated` (catalog); consumes `plan.responded`, the access facts.
- `cynthus-meal`: produces the plan, schedule and access facts, `plan.responded`, the decision signals, the proposed entry facts; consumes `plan.requested`, `access_expiry_due`.
- `cynthus-scheduler`: produces `access_expiry_due`; consumes the plan and schedule facts (it drops anything it scheduled for a deleted plan).
- `cynthus-analysis`: produces nothing for plans; consumes the plan, schedule and proposed entry facts, `recipes.associated`.
- `cynthus-notification`: produces nothing; consumes the four access facts.
- `cynthus-recipe`: produces nothing; consumes `recipes.associated`.
- `cynthus-audit`: produces nothing; consumes every public meal plan signal.

## Signal payload examples

Every public signal is an envelope with `event_id`, `event_type`, `lifecycle_action`, `correlation_id`, `organization_id`, `workspace_id`, `actor_id`, `timestamp` and a `payload`; every payload has `schema_version`, `observed_at` and `metadata`. A refused payload is not published: the producer gets a validation error with a plain sentence.

### plan.created: success

```json
{
  "event_id": "00000001-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000001",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 3,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "owner_id": "usr_01HXYZJIL",
    "created_by": "usr_01HXYZJIL",
    "visibility": "workspace",
    "start_date": "2027-01-01",
    "end_date": "2027-12-31",
    "cadence": "daily",
    "cycle_count": 365,
    "schedule_count": 0,
    "meal_count": 0,
    "astri_assisted": false
  }
}
```

### plan.created: refused payload (error)

From schema 3 a payload must leave out `frequency`, `series_id` and `horizon`, and `cadence` and `schedule_count` are required. This payload is refused:

```json
{
  "payload": {
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "owner_id": "usr_01HXYZJIL",
    "created_by": "usr_01HXYZJIL",
    "visibility": "workspace",
    "start_date": "2027-01-01",
    "end_date": "2027-12-31",
    "schema_version": 3,
    "cadence": "daily",
    "horizon": "week",
    "meal_count": 0,
    "astri_assisted": false
  }
}
```

```text
The plan payload is not valid: horizon is not allowed from schema 3, and schedule_count is required.
```

### plan.updated: the plan was extended (success)

```json
{
  "event_id": "00000002-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000002",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJAK",
  "timestamp": "2027-01-10T11:15:00.000000+00:00",
  "payload": {
    "schema_version": 3,
    "observed_at": "2027-01-10T11:15:00.000000+00:00",
    "metadata": {},
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "owner_id": "usr_01HXYZJIL",
    "visibility": "workspace",
    "cadence": "daily",
    "cycle_count": 396,
    "updated_fields": [
      "end_date",
      "cycle_count"
    ]
  }
}
```

### plan.updated: made private (success)

```json
{
  "event_id": "00000003-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000003",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-01-11T08:00:00.000000+00:00",
  "payload": {
    "schema_version": 3,
    "observed_at": "2027-01-11T08:00:00.000000+00:00",
    "metadata": {},
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "owner_id": "usr_01HXYZJIL",
    "visibility": "private",
    "updated_fields": [
      "visibility"
    ]
  }
}
```

### plan.updated: refused payload (error)

`updated_fields` is required and must not be empty. This payload is refused:

```json
{
  "payload": {
    "schema_version": 3,
    "plan_id": "plan_01HXYZABC",
    "updated_fields": []
  }
}
```

### plan.deleted: success

```json
{
  "event_id": "00000004-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.deleted",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-0000-0000-000000000004",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-02-01T08:00:00.000000+00:00",
  "payload": {
    "schema_version": 3,
    "observed_at": "2027-02-01T08:00:00.000000+00:00",
    "metadata": {},
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "owner_id": "usr_01HXYZJIL",
    "created_by": "usr_01HXYZJIL",
    "visibility": "workspace",
    "start_date": "2027-01-01",
    "end_date": "2027-12-31",
    "cadence": "daily",
    "cycle_count": 365,
    "schedule_count": 1
  }
}
```

### schedule.created: success

```json
{
  "event_id": "00000005-0000-0000-0000-000000000001",
  "event_type": "public.meal.schedule.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000005",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "schedule_id": "sch_01HXYZ111",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "configuration_kind": "one_a_day",
    "attendee_ids": [
      "usr_01HXYZJAK"
    ],
    "place_id": null,
    "position": 1
  }
}
```

### schedule.created: refused payload (error)

`position` starts at 1 and `schedule_id`, `plan_id`, `workspace_id` and `configuration_kind` are required. This payload is refused:

```json
{
  "payload": {
    "schema_version": 1,
    "schedule_id": "sch_01HXYZ111",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "configuration_kind": "one_a_day",
    "position": 0
  }
}
```

### schedule.updated: attendees changed (success)

```json
{
  "event_id": "00000006-0000-0000-0000-000000000001",
  "event_type": "public.meal.schedule.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000006",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "schedule_id": "sch_01HXYZ111",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "updated_fields": [
      "attendee_ids"
    ],
    "attendee_ids": [
      "usr_01HXYZJAK",
      "usr_01HXYZSAM"
    ]
  }
}
```

### schedule.deleted: success

```json
{
  "event_id": "00000007-0000-0000-0000-000000000001",
  "event_type": "public.meal.schedule.deleted",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-0000-0000-000000000007",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "schedule_id": "sch_01HXYZ111",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123"
  }
}
```

### plan.requested: a plan is created (success)

```json
{
  "event_id": "00000008-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000008",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "operation": "create",
    "plan_id": null,
    "schedule_id": null,
    "filters": {},
    "data": {
      "name": "Weekday lunches",
      "start_date": "2027-01-01",
      "end_date": "2027-12-31",
      "cadence": "daily"
    }
  }
}
```

### plan.requested: a schedule is changed (success)

```json
{
  "event_id": "00000009-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000009",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 2,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "operation": "update_schedule",
    "plan_id": "plan_01HXYZABC",
    "schedule_id": "sch_01HXYZ111",
    "filters": {},
    "data": {
      "attendee_ids": [
        "usr_01HXYZJAK",
        "usr_01HXYZSAM"
      ]
    }
  }
}
```

### plan.requested: refused payload (error)

`get_schedule`, `update_schedule` and `delete_schedule` need a `schedule_id`, and `create_schedule` and `update_schedule` need non-empty `data`. This payload is refused:

```json
{
  "payload": {
    "schema_version": 2,
    "operation": "update_schedule",
    "plan_id": "plan_01HXYZABC",
    "data": {}
  }
}
```

```text
The request is not valid: update_schedule needs a schedule_id and some data.
```

### plan.responded: success

```json
{
  "event_id": "00000010-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.responded",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000010",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-meal",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "operation": "create",
    "status": 201,
    "result": {
      "id": "plan_01HXYZABC",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "created_by": "usr_01HXYZJIL",
      "start_date": "2027-01-01",
      "end_date": "2027-12-31",
      "cadence": "daily",
      "cycle_count": 365,
      "visibility": "workspace",
      "schedule_count": 1,
      "my_role": "owner",
      "can_request_access": false
    },
    "error": null
  }
}
```

### plan.responded: error

```json
{
  "event_id": "00000011-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.responded",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000011",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-meal",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "operation": "get",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

### plan.access_requested: success

```json
{
  "event_id": "00000012-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.access_requested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000012",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZSAM",
  "timestamp": "2027-01-11T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-11T09:00:00.000000+00:00",
    "metadata": {},
    "request_id": "req_01HXYZ333",
    "event_request_id": "evr_01HXYZ555",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "requestor_id": "usr_01HXYZSAM",
    "requested_role": "plan_contributor",
    "expires_at": "2027-01-16T09:00:00.000000+00:00"
  }
}
```

### plan.access_answered: allowed

```json
{
  "event_id": "00000013-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.access_answered",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000013",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-01-12T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-12T09:00:00.000000+00:00",
    "metadata": {},
    "request_id": "req_01HXYZ333",
    "event_request_id": "evr_01HXYZ555",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "requestor_id": "usr_01HXYZSAM",
    "status": "allowed",
    "role": "plan_contributor",
    "decided_by": "usr_01HXYZJIL"
  }
}
```

### plan.access_answered: denied

```json
{
  "event_id": "00000014-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.access_answered",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000014",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-01-12T09:05:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-12T09:05:00.000000+00:00",
    "metadata": {},
    "request_id": "req_01HXYZ333",
    "event_request_id": "evr_01HXYZ555",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "requestor_id": "usr_01HXYZSAM",
    "status": "denied",
    "role": "plan_contributor",
    "decided_by": "usr_01HXYZJIL"
  }
}
```

### plan.access_answered: expired

```json
{
  "event_id": "00000015-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.access_answered",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000015",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-meal",
  "timestamp": "2027-01-16T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-16T09:00:00.000000+00:00",
    "metadata": {},
    "request_id": "req_01HXYZ333",
    "event_request_id": "evr_01HXYZ555",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "requestor_id": "usr_01HXYZSAM",
    "status": "expired",
    "role": "plan_contributor",
    "decided_by": null
  }
}
```

### plan.access_changed: success

```json
{
  "event_id": "00000016-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.access_changed",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000016",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "user_id": "usr_01HXYZSAM",
    "changed_by": "usr_01HXYZJIL",
    "previous_role": "plan_contributor",
    "role": "plan_manager"
  }
}
```

### plan.access_revoked: revoked by the owner

```json
{
  "event_id": "00000017-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.access_revoked",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-0000-0000-000000000017",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "user_id": "usr_01HXYZSAM",
    "revoked_by": "usr_01HXYZJIL",
    "role": "plan_manager",
    "reason": "revoked"
  }
}
```

### plan.access_revoked: the member left

```json
{
  "event_id": "00000018-0000-0000-0000-000000000001",
  "event_type": "public.meal.plan.access_revoked",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-0000-0000-000000000018",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZSAM",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "user_id": "usr_01HXYZSAM",
    "revoked_by": "usr_01HXYZSAM",
    "role": "plan_contributor",
    "reason": "left"
  }
}
```

### access_expiry_due: the daily tick

```json
{
  "event_id": "00000019-0000-0000-0000-000000000001",
  "event_type": "internal.meal.plan.access_expiry_due",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000019",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-scheduler",
  "timestamp": "2026-12-09T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T09:00:00.000000+00:00",
    "metadata": {},
    "due_on": "2027-01-16"
  }
}
```

### recipes.associated: success (FT-MP-006)

```json
{
  "event_id": "00000020-0000-0000-0000-000000000001",
  "event_type": "public.meal.recipes.associated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000020",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-01-20T10:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-20T10:00:00.000000+00:00",
    "metadata": {},
    "meal_id": "meal_01HXYZ444",
    "recipe_ids": [
      "rcp_01HXYZ111",
      "rcp_01HXYZ112",
      "rcp_01HXYZ113"
    ]
  }
}
```

### recipes.associated: refused payload (error)

`meal_id` and `recipe_ids` are required. The list is the full set, so an empty list removes every association and is allowed. This payload is refused:

```json
{
  "payload": {
    "schema_version": 1,
    "recipe_ids": [
      "rcp_01HXYZ111"
    ]
  }
}
```

### entry.created (proposed): success

```json
{
  "event_id": "00000021-0000-0000-0000-000000000001",
  "event_type": "public.meal.entry.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000021",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-01-10T10:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-10T10:00:00.000000+00:00",
    "metadata": {},
    "meal_id": "meal_01HXYZ444",
    "schedule_id": "sch_01HXYZ111",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "meal_date": "2027-01-12",
    "slot_position": 1,
    "recipe_ids": [
      "rcp_01HXYZ111"
    ],
    "status": "planned"
  }
}
```

### entry.updated (proposed): success

```json
{
  "event_id": "00000022-0000-0000-0000-000000000001",
  "event_type": "public.meal.entry.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000022",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-01-12T13:30:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-12T13:30:00.000000+00:00",
    "metadata": {},
    "meal_id": "meal_01HXYZ444",
    "schedule_id": "sch_01HXYZ111",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123",
    "updated_fields": [
      "status"
    ],
    "status": "eaten"
  }
}
```

### entry.deleted (proposed): success

```json
{
  "event_id": "00000023-0000-0000-0000-000000000001",
  "event_type": "public.meal.entry.deleted",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-0000-0000-000000000023",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2027-01-13T09:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-13T09:00:00.000000+00:00",
    "metadata": {},
    "meal_id": "meal_01HXYZ444",
    "schedule_id": "sch_01HXYZ111",
    "plan_id": "plan_01HXYZABC",
    "workspace_id": "ws_01HXYZ123"
  }
}
```

## API requests and responses

Proposed on the Core API pattern. Routes are those of the design: `/api/v1/meal-plans`, `/api/v1/meal-plans/{id}/schedules`, `/api/v1/meal-plan-configurations`, `/api/v1/meal-plans/{id}/access-requests`, `/api/v1/meal-plans/{id}/members` and `/api/v1/meal-plan-templates`; the others are proposed.

### Common behavior

- All calls need `Authorization: Bearer <token>`. The organization, workspace and identity come from the token, never from the body.
- Reads need `meal:read`; every other call needs `meal:write`. The permission only means the caller may use the API; the plan role decides what happens, and only `PlanAccess` decides.
- The API checks the token, the permission and that a body is a JSON object. Everything else is judged by the meal module and reported in the answer's `status`.
- Every call is acknowledged at once with status 200 and a correlation id; the answer follows on the websocket as one `final` frame with `operation`, `status`, and `result` or `error`.
- A plan the caller may not read, whether private, deleted or in another workspace, is `PlanNotFound` (404), never forbidden.
- Repeating a request with the same `X-Request-Id` header does not process it twice; the first answer is returned.
- Lists take `limit` (1 to 100, default 25) and `offset` (default 0) and answer `items`, `total`, `limit` and `offset`.

Acknowledgement of every call (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000001",
  "status": "accepted"
}
```

### Common errors

These can answer any call below and are shown once.

- No token or an invalid token: HTTP 401 at once, no acknowledgement.

```json
{
  "error": "Sign in to use meal plans."
}
```

- A token without the permission: HTTP 403 at once.

```json
{
  "error": "Your account may not use meal plans."
}
```

- A write whose body is not a JSON object: HTTP 422 at once.

```json
{
  "error": "the request body must be a JSON object"
}
```

- The caller has no workspace (the nil workspace id): status 409, nothing is created. See the story [Be told when I need a workspace first](meal-planning.md#be-told-when-i-need-a-workspace-first).

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000101",
  "type": "final",
  "payload": {
    "operation": "create",
    "status": 409,
    "result": null,
    "error": {
      "name": "WorkspaceRequired",
      "message": "You need a workspace first. We can create one for you."
    }
  }
}
```

- The meal module cannot be reached: status 503.

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000102",
  "type": "final",
  "payload": {
    "operation": "list",
    "status": 503,
    "result": null,
    "error": {
      "name": "MealServiceUnavailable",
      "message": "Meal plans cannot be reached right now. Please try again in a few minutes."
    }
  }
}
```

- No answer in 30 seconds: the timeout frame.

```json
{
  "status": "timeout",
  "correlation_id": "dddddddd-0000-0000-0000-000000000099"
}
```

### Plans

#### Create a plan

- Story: [Create a meal plan](meal-planning.md#create-a-meal-plan) and [Choose a plan cadence and see its cycles](meal-planning.md#choose-a-plan-cadence-and-see-its-cycles)
- Call: `POST /api/v1/meal-plans`
- Operation: `create`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `name`: 1 to 100 characters. Required.
- `start_date`, `end_date`: dates, both included; the end is on or after the start. Required.
- `cadence`: `daily`, `weekly`, `yearly` or `custom`. Required.
- `owner_id`: a workspace member; default the caller. Only a workspace super admin or manager may name the workspace owner.
- `visibility`: `workspace` (default) or `private`.

A creator who is not the owner is given the plan manager role (`source` `creator`).

Request example:

```json
{
  "name": "Weekday lunches",
  "start_date": "2027-01-01",
  "end_date": "2027-12-31",
  "cadence": "daily"
}
```

Success (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000103",
  "type": "final",
  "payload": {
    "operation": "create",
    "status": 201,
    "result": {
      "id": "plan_01HXYZABC",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "created_by": "usr_01HXYZJIL",
      "start_date": "2027-01-01",
      "end_date": "2027-12-31",
      "cadence": "daily",
      "cycle_count": 365,
      "visibility": "workspace",
      "schedule_count": 1,
      "my_role": "owner",
      "can_request_access": false
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 422, `InvalidPlan`: the name is empty or over 100 characters, the end is before the start, or the cadence is unknown

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000104",
  "type": "final",
  "payload": {
    "operation": "create",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidPlan",
      "message": "The meal plan is not valid: the end date must be on or after the start date."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller names an owner they may not create for (a contributor or admin creating for the workspace owner)

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000105",
  "type": "final",
  "payload": {
    "operation": "create",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 403, `FeatureNotAvailable`: the cadence is `custom`, or the span is over 5 years (see [Use a custom cadence, configuration or span](meal-planning.md#use-a-custom-cadence-configuration-or-span))

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000106",
  "type": "final",
  "payload": {
    "operation": "create",
    "status": 403,
    "result": null,
    "error": {
      "name": "FeatureNotAvailable",
      "message": "That option is not part of your plan yet."
    }
  }
}
```

#### Read a plan

- Story: [List and read my meal plans](meal-planning.md#list-and-read-my-meal-plans)
- Call: `GET /api/v1/meal-plans/{id}`
- Operation: `get`
- Permission: `meal:read`; the caller's plan role then decides.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000107",
  "type": "final",
  "payload": {
    "operation": "get",
    "status": 200,
    "result": {
      "id": "plan_01HXYZABC",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "created_by": "usr_01HXYZJIL",
      "start_date": "2027-01-01",
      "end_date": "2027-12-31",
      "cadence": "daily",
      "cycle_count": 365,
      "visibility": "workspace",
      "schedule_count": 1,
      "my_role": "owner",
      "can_request_access": false,
      "schedules": [
        {
          "id": "sch_01HXYZ111",
          "plan_id": "plan_01HXYZABC",
          "name": "Lunch with Jack",
          "configuration": "one_a_day",
          "slots": [
            {
              "label": "Lunch",
              "position": 1,
              "start": "12:00",
              "end": "13:00"
            }
          ],
          "days": [
            "mon",
            "tue",
            "wed",
            "thu",
            "fri"
          ],
          "attendee_ids": [
            "usr_01HXYZJAK"
          ],
          "place_id": null,
          "position": 1
        }
      ]
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `PlanNotFound`: the plan does not exist, is deleted, is in another workspace, or is private and the caller may not read it

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000108",
  "type": "final",
  "payload": {
    "operation": "get",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### List plans

- Story: [List and read my meal plans](meal-planning.md#list-and-read-my-meal-plans)
- Call: `GET /api/v1/meal-plans`
- Operation: `list`
- Permission: `meal:read`; the caller's plan role then decides.

Fields:

- Query: `owner` (`me` or a user id), `from` and `to` (plans that overlap the range), `q` (text in the name), `limit`, `offset`.

Request: `GET /api/v1/meal-plans?owner=me&from=2027-01-01&to=2027-03-31`. Each item carries `my_role` (a plan role, `owner` or null) and `can_request_access`. Plans the caller may not read are absent.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000109",
  "type": "final",
  "payload": {
    "operation": "list",
    "status": 200,
    "result": {
      "items": [
        {
          "id": "plan_01HXYZABC",
          "name": "Weekday lunches",
          "workspace_id": "ws_01HXYZ123",
          "owner_id": "usr_01HXYZJIL",
          "created_by": "usr_01HXYZJIL",
          "start_date": "2027-01-01",
          "end_date": "2027-12-31",
          "cadence": "daily",
          "cycle_count": 365,
          "visibility": "workspace",
          "schedule_count": 1,
          "my_role": "owner",
          "can_request_access": false
        }
      ],
      "total": 1,
      "limit": 25,
      "offset": 0
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 422, `InvalidRange`: `to` is before `from`

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000110",
  "type": "final",
  "payload": {
    "operation": "list",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidRange",
      "message": "The range is not valid: the end must be on or after the start."
    }
  }
}
```

#### Change a plan

- Story: [Change a meal plan](meal-planning.md#change-a-meal-plan)
- Call: `PATCH /api/v1/meal-plans/{id}`
- Operation: `update`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- Any of `name`, `start_date`, `end_date`, `cadence`, `owner_id` (owners only), `visibility`. Settings need the manage permission; meals do not travel here.

Request example:

```json
{
  "end_date": "2028-01-31"
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000111",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 200,
    "result": {
      "id": "plan_01HXYZABC",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "created_by": "usr_01HXYZJIL",
      "start_date": "2027-01-01",
      "end_date": "2028-01-31",
      "cadence": "daily",
      "cycle_count": 396,
      "visibility": "workspace",
      "schedule_count": 1,
      "my_role": "owner",
      "can_request_access": false
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000112",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller can read the plan but holds no role that changes settings

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000113",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 422, `InvalidPlan`: the result would be invalid; the plan is left as it was

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000114",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidPlan",
      "message": "The meal plan is not valid: the end date must be on or after the start date."
    }
  }
}
```

- Status 422, `InvalidSchedule`: a schedule's days fall outside the new dates or cadence

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000115",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidSchedule",
      "message": "The schedule is not valid: choose days that fit the plan's cadence."
    }
  }
}
```

#### Make a plan private or visible

- Story: [Make a meal plan private](meal-planning.md#make-a-meal-plan-private)
- Call: `PATCH /api/v1/meal-plans/{id}`
- Operation: `update`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `visibility`: `private` or `workspace`. Allowed to the plan's owner, the workspace owner and a plan manager, admin or super admin.

Request example:

```json
{
  "visibility": "private"
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000116",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 200,
    "result": {
      "id": "plan_01HXYZABC",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "created_by": "usr_01HXYZJIL",
      "start_date": "2027-01-01",
      "end_date": "2027-12-31",
      "cadence": "daily",
      "cycle_count": 365,
      "visibility": "private",
      "schedule_count": 1,
      "my_role": "owner",
      "can_request_access": false
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 403, `PlanForbidden`: the caller is a plan contributor or viewer

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000117",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 404, `PlanNotFound`: the caller may not read the plan, a workspace super admin with no plan role included

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000118",
  "type": "final",
  "payload": {
    "operation": "update",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### Delete a plan

- Story: [Delete a meal plan](meal-planning.md#delete-a-meal-plan)
- Call: `DELETE /api/v1/meal-plans/{id}`
- Operation: `delete`
- Permission: `meal:write`; the caller's plan role then decides.

The delete is a soft delete (ADR-011); its schedules are soft deleted with it.

Request body: none.

Success (status 204):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000119",
  "type": "final",
  "payload": {
    "operation": "delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Errors specific to this call:

- Status 403, `PlanForbidden`: the caller is not the plan's owner or the workspace owner; no plan role may delete

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000120",
  "type": "final",
  "payload": {
    "operation": "delete",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 404, `PlanNotFound`: the plan is already deleted or the caller may not read it

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000121",
  "type": "final",
  "payload": {
    "operation": "delete",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

### Schedules

#### Add a schedule

- Story: [Add a schedule to a plan](meal-planning.md#add-a-schedule-to-a-plan), [Choose a schedule configuration](meal-planning.md#choose-a-schedule-configuration), [Set who attends a schedule](meal-planning.md#set-who-attends-a-schedule) and [Set where a schedule takes place](meal-planning.md#set-where-a-schedule-takes-place)
- Call: `POST /api/v1/meal-plans/{id}/schedules`
- Operation: `create_schedule`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `name`: 1 to 100 characters. Required.
- `configuration`: one of `one_a_day`, `two_a_day`, `three_a_day`, `three_and_snacks`, or `custom`. Required.
- `slots`: optional time windows for the slots, each `position`, `start` and `end` (`HH:MM`).
- `days`: days that fit the plan's cadence. Required.
- `attendee_ids`: workspace member ids; naming one sends no invitation.
- `place_id`: optional, not checked until places exist.

Needs `schema_version` 2 of the request payload.

Request example:

```json
{
  "name": "Lunch with Jack",
  "configuration": "one_a_day",
  "slots": [
    {
      "position": 1,
      "start": "12:00",
      "end": "13:00"
    }
  ],
  "days": [
    "mon",
    "tue",
    "wed",
    "thu",
    "fri"
  ],
  "attendee_ids": [
    "usr_01HXYZJAK"
  ]
}
```

Success (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000122",
  "type": "final",
  "payload": {
    "operation": "create_schedule",
    "status": 201,
    "result": {
      "id": "sch_01HXYZ111",
      "plan_id": "plan_01HXYZABC",
      "name": "Lunch with Jack",
      "configuration": "one_a_day",
      "slots": [
        {
          "label": "Lunch",
          "position": 1,
          "start": "12:00",
          "end": "13:00"
        }
      ],
      "days": [
        "mon",
        "tue",
        "wed",
        "thu",
        "fri"
      ],
      "attendee_ids": [
        "usr_01HXYZJAK"
      ],
      "place_id": null,
      "position": 1
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 422, `InvalidSchedule`: the days do not fit the cadence, a window ends before it starts, or an attendee is not a member of the workspace

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000123",
  "type": "final",
  "payload": {
    "operation": "create_schedule",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidSchedule",
      "message": "The schedule is not valid: choose days that fit the plan's cadence."
    }
  }
}
```

- Status 403, `FeatureNotAvailable`: the configuration is `custom`

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000124",
  "type": "final",
  "payload": {
    "operation": "create_schedule",
    "status": 403,
    "result": null,
    "error": {
      "name": "FeatureNotAvailable",
      "message": "That option is not part of your plan yet."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller holds no role that changes the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000125",
  "type": "final",
  "payload": {
    "operation": "create_schedule",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000126",
  "type": "final",
  "payload": {
    "operation": "create_schedule",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### Read a schedule

- Story: [Add a schedule to a plan](meal-planning.md#add-a-schedule-to-a-plan)
- Call: `GET /api/v1/meal-plans/{id}/schedules/{schedule_id}`
- Operation: `get_schedule`
- Permission: `meal:read`; the caller's plan role then decides.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000127",
  "type": "final",
  "payload": {
    "operation": "get_schedule",
    "status": 200,
    "result": {
      "id": "sch_01HXYZ111",
      "plan_id": "plan_01HXYZABC",
      "name": "Lunch with Jack",
      "configuration": "one_a_day",
      "slots": [
        {
          "label": "Lunch",
          "position": 1,
          "start": "12:00",
          "end": "13:00"
        }
      ],
      "days": [
        "mon",
        "tue",
        "wed",
        "thu",
        "fri"
      ],
      "attendee_ids": [
        "usr_01HXYZJAK"
      ],
      "place_id": null,
      "position": 1
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `ScheduleNotFound`: the schedule is deleted or is in another plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000128",
  "type": "final",
  "payload": {
    "operation": "get_schedule",
    "status": 404,
    "result": null,
    "error": {
      "name": "ScheduleNotFound",
      "message": "That schedule was not found."
    }
  }
}
```

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000129",
  "type": "final",
  "payload": {
    "operation": "get_schedule",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### List a plan's schedules

- Story: [Add a schedule to a plan](meal-planning.md#add-a-schedule-to-a-plan)
- Call: `GET /api/v1/meal-plans/{id}/schedules`
- Operation: `list_schedules`
- Permission: `meal:read`; the caller's plan role then decides.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000130",
  "type": "final",
  "payload": {
    "operation": "list_schedules",
    "status": 200,
    "result": {
      "items": [
        {
          "id": "sch_01HXYZ111",
          "plan_id": "plan_01HXYZABC",
          "name": "Lunch with Jack",
          "configuration": "one_a_day",
          "slots": [
            {
              "label": "Lunch",
              "position": 1,
              "start": "12:00",
              "end": "13:00"
            }
          ],
          "days": [
            "mon",
            "tue",
            "wed",
            "thu",
            "fri"
          ],
          "attendee_ids": [
            "usr_01HXYZJAK"
          ],
          "place_id": null,
          "position": 1
        }
      ],
      "total": 1,
      "limit": 25,
      "offset": 0
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000131",
  "type": "final",
  "payload": {
    "operation": "list_schedules",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### Change a schedule

- Story: [Change or remove a schedule](meal-planning.md#change-or-remove-a-schedule) and [Set who attends a schedule](meal-planning.md#set-who-attends-a-schedule)
- Call: `PATCH /api/v1/meal-plans/{id}/schedules/{schedule_id}`
- Operation: `update_schedule`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- Any field of the add call, and `position` to reorder.

Request example:

```json
{
  "attendee_ids": [
    "usr_01HXYZJAK",
    "usr_01HXYZSAM"
  ]
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000132",
  "type": "final",
  "payload": {
    "operation": "update_schedule",
    "status": 200,
    "result": {
      "id": "sch_01HXYZ111",
      "plan_id": "plan_01HXYZABC",
      "name": "Lunch with Jack",
      "configuration": "one_a_day",
      "slots": [
        {
          "label": "Lunch",
          "position": 1,
          "start": "12:00",
          "end": "13:00"
        }
      ],
      "days": [
        "mon",
        "tue",
        "wed",
        "thu",
        "fri"
      ],
      "attendee_ids": [
        "usr_01HXYZJAK",
        "usr_01HXYZSAM"
      ],
      "place_id": null,
      "position": 1
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 422, `InvalidSchedule`: the change breaks a rule; the schedule is left as it was

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000133",
  "type": "final",
  "payload": {
    "operation": "update_schedule",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidSchedule",
      "message": "The schedule is not valid: choose days that fit the plan's cadence."
    }
  }
}
```

- Status 404, `ScheduleNotFound`: the schedule is deleted or is in another plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000134",
  "type": "final",
  "payload": {
    "operation": "update_schedule",
    "status": 404,
    "result": null,
    "error": {
      "name": "ScheduleNotFound",
      "message": "That schedule was not found."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller holds no role that changes the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000135",
  "type": "final",
  "payload": {
    "operation": "update_schedule",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

#### Remove a schedule

- Story: [Change or remove a schedule](meal-planning.md#change-or-remove-a-schedule)
- Call: `DELETE /api/v1/meal-plans/{id}/schedules/{schedule_id}`
- Operation: `delete_schedule`
- Permission: `meal:write`; the caller's plan role then decides.

A soft delete. Removing the only schedule is allowed; the plan stays.

Request body: none.

Success (status 204):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000136",
  "type": "final",
  "payload": {
    "operation": "delete_schedule",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `ScheduleNotFound`: the schedule is already removed

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000137",
  "type": "final",
  "payload": {
    "operation": "delete_schedule",
    "status": 404,
    "result": null,
    "error": {
      "name": "ScheduleNotFound",
      "message": "That schedule was not found."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller holds no role that changes the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000138",
  "type": "final",
  "payload": {
    "operation": "delete_schedule",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

#### List the schedule configurations

- Story: [Choose a schedule configuration](meal-planning.md#choose-a-schedule-configuration) and [Use a custom cadence, configuration or span](meal-planning.md#use-a-custom-cadence-configuration-or-span)
- Call: `GET /api/v1/meal-plan-configurations`
- Operation: `list_configurations (proposed)`
- Permission: `meal:read`; the caller's plan role then decides.

The list has the four standard configurations and a `custom` one that is marked unavailable until entitlements exist (cynthus issue 95).

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000139",
  "type": "final",
  "payload": {
    "operation": "list_configurations (proposed)",
    "status": 200,
    "result": {
      "items": [
        {
          "kind": "one_a_day",
          "slots": [
            "Meal"
          ],
          "available": true
        },
        {
          "kind": "three_a_day",
          "slots": [
            "Breakfast",
            "Lunch",
            "Dinner"
          ],
          "available": true
        },
        {
          "kind": "three_and_snacks",
          "slots": [
            "Breakfast",
            "Snack",
            "Lunch",
            "Snack",
            "Dinner"
          ],
          "available": true
        },
        {
          "kind": "custom",
          "slots": [],
          "available": false,
          "reason": "That option is not part of your plan yet."
        }
      ]
    },
    "error": null
  }
}
```

Errors specific to this call:

#### See the dates a plan produces

- Story: [See the dates a plan produces](meal-planning.md#see-the-dates-a-plan-produces)
- Call: `GET /api/v1/meal-plans/{id}/occurrences?from=2027-05-01&to=2027-05-31`
- Operation: `occurrences (proposed)`
- Permission: `meal:read`; the caller's plan role then decides.

Fields:

- Query: `from` and `to`, both dates, both required. A range of more than 366 days is refused.

Derived from the cadence, the dates and each schedule's days. No job runs and nothing is stored. A range outside the plan answers an empty `items`.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000140",
  "type": "final",
  "payload": {
    "operation": "occurrences (proposed)",
    "status": 200,
    "result": {
      "plan_id": "plan_01HXYZABC",
      "items": [
        {
          "date": "2027-05-03",
          "schedule_id": "sch_01HXYZ111",
          "slots": [
            {
              "label": "Lunch",
              "start": "12:00",
              "end": "13:00"
            }
          ]
        }
      ],
      "total": 21
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 422, `InvalidRange`: `to` is before `from`, or the range is over 366 days

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000141",
  "type": "final",
  "payload": {
    "operation": "occurrences (proposed)",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidRange",
      "message": "The range is not valid: the end must be on or after the start."
    }
  }
}
```

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000142",
  "type": "final",
  "payload": {
    "operation": "occurrences (proposed)",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

### Meals inside a schedule (proposed, cynthus-core issue 130)

#### Add a meal

- Story: [Add a meal to a schedule](meal-planning.md#add-a-meal-to-a-schedule)
- Call: `POST /api/v1/meal-plans/{id}/schedules/{schedule_id}/meals`
- Operation: `add_meal (proposed)`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `date`: inside the plan. Required.
- `slot_position`: the slot of the configuration. Required.
- `recipe_id` or `name`: a recipe the caller can read, or free text. One is required.
- `status`: `planned` (default), `eaten` or `skipped`.
- `notes`, `time`, `place_id`: optional.

Request example:

```json
{
  "date": "2027-01-12",
  "slot_position": 1,
  "recipe_id": "rcp_01HXYZ111",
  "notes": "use leftover chicken"
}
```

Success (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000143",
  "type": "final",
  "payload": {
    "operation": "add_meal (proposed)",
    "status": 201,
    "result": {
      "id": "meal_01HXYZ444",
      "schedule_id": "sch_01HXYZ111",
      "date": "2027-01-12",
      "slot_position": 1,
      "recipe_ids": [
        "rcp_01HXYZ111"
      ],
      "status": "planned",
      "notes": "use leftover chicken"
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 409, `SlotFull`: the slot already holds the allowed number of meals (setting, default 1)

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000144",
  "type": "final",
  "payload": {
    "operation": "add_meal (proposed)",
    "status": 409,
    "result": null,
    "error": {
      "name": "SlotFull",
      "message": "That meal slot is full."
    }
  }
}
```

- Status 422, `InvalidMeal`: neither a recipe nor a name, or a date outside the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000145",
  "type": "final",
  "payload": {
    "operation": "add_meal (proposed)",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidMeal",
      "message": "The meal is not valid: choose a recipe or give the meal a name."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller is a plan viewer

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000146",
  "type": "final",
  "payload": {
    "operation": "add_meal (proposed)",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 404, `ScheduleNotFound`: the schedule is removed

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000147",
  "type": "final",
  "payload": {
    "operation": "add_meal (proposed)",
    "status": 404,
    "result": null,
    "error": {
      "name": "ScheduleNotFound",
      "message": "That schedule was not found."
    }
  }
}
```

#### Change a meal

- Story: [Add a meal to a schedule](meal-planning.md#add-a-meal-to-a-schedule)
- Call: `PATCH /api/v1/meal-plans/{id}/schedules/{schedule_id}/meals/{meal_id}`
- Operation: `update_meal (proposed)`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- Any field of the add call.

Request example:

```json
{
  "status": "eaten"
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000148",
  "type": "final",
  "payload": {
    "operation": "update_meal (proposed)",
    "status": 200,
    "result": {
      "id": "meal_01HXYZ444",
      "schedule_id": "sch_01HXYZ111",
      "date": "2027-01-12",
      "slot_position": 1,
      "recipe_ids": [
        "rcp_01HXYZ111"
      ],
      "status": "eaten",
      "notes": "use leftover chicken"
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `MealNotFound`: the meal is removed or is in another schedule

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000149",
  "type": "final",
  "payload": {
    "operation": "update_meal (proposed)",
    "status": 404,
    "result": null,
    "error": {
      "name": "MealNotFound",
      "message": "That meal was not found."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller is a plan viewer

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000150",
  "type": "final",
  "payload": {
    "operation": "update_meal (proposed)",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

#### Remove a meal

- Story: [Add a meal to a schedule](meal-planning.md#add-a-meal-to-a-schedule)
- Call: `DELETE /api/v1/meal-plans/{id}/schedules/{schedule_id}/meals/{meal_id}`
- Operation: `remove_meal (proposed)`
- Permission: `meal:write`; the caller's plan role then decides.

Request body: none.

Success (status 204):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000151",
  "type": "final",
  "payload": {
    "operation": "remove_meal (proposed)",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `MealNotFound`: the meal is already removed

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000152",
  "type": "final",
  "payload": {
    "operation": "remove_meal (proposed)",
    "status": 404,
    "result": null,
    "error": {
      "name": "MealNotFound",
      "message": "That meal was not found."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller is a plan viewer

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000153",
  "type": "final",
  "payload": {
    "operation": "remove_meal (proposed)",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

#### Set the recipes of a meal

- Story: [Associate a meal with several recipes](meal-planning.md#associate-a-meal-with-several-recipes)
- Call: `PUT /api/v1/meal-plans/{id}/schedules/{schedule_id}/meals/{meal_id}/recipes`
- Operation: `set_meal_recipes (proposed)`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `recipe_ids`: the full list, in order, 1 to 10 recipes the caller can read. Premium tiers only.

The call publishes `public.meal.recipes.associated` with the full set. The same recipe twice is stored once.

Request example:

```json
{
  "recipe_ids": [
    "rcp_01HXYZ111",
    "rcp_01HXYZ112",
    "rcp_01HXYZ113"
  ]
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000154",
  "type": "final",
  "payload": {
    "operation": "set_meal_recipes (proposed)",
    "status": 200,
    "result": {
      "id": "meal_01HXYZ444",
      "recipe_ids": [
        "rcp_01HXYZ111",
        "rcp_01HXYZ112",
        "rcp_01HXYZ113"
      ],
      "total_minutes": 95
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 403, `FeatureNotAvailable`: the subscription is a Basic tier

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000155",
  "type": "final",
  "payload": {
    "operation": "set_meal_recipes (proposed)",
    "status": 403,
    "result": null,
    "error": {
      "name": "FeatureNotAvailable",
      "message": "That option is not part of your plan yet."
    }
  }
}
```

- Status 422, `InvalidMeal`: a recipe cannot be read by the caller or the list is over 10

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000156",
  "type": "final",
  "payload": {
    "operation": "set_meal_recipes (proposed)",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidMeal",
      "message": "The meal is not valid: choose a recipe or give the meal a name."
    }
  }
}
```

- Status 404, `MealNotFound`: the meal is removed

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000157",
  "type": "final",
  "payload": {
    "operation": "set_meal_recipes (proposed)",
    "status": 404,
    "result": null,
    "error": {
      "name": "MealNotFound",
      "message": "That meal was not found."
    }
  }
}
```

### Templates

#### Create a template

- Story: [Save a meal plan as a template](meal-planning.md#save-a-meal-plan-as-a-template)
- Call: `POST /api/v1/meal-plan-templates`
- Operation: `template_create`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `name`: 1 to 100 characters. Required.
- `schedules`: a list of schedule shapes (name, configuration, slots, days, place); no dates, no attendees.
- `visibility`: `workspace` or `private`.

Request example:

```json
{
  "name": "Weekday lunches",
  "schedules": [
    {
      "name": "Lunch with Jack",
      "configuration": "one_a_day",
      "days": [
        "mon",
        "tue",
        "wed",
        "thu",
        "fri"
      ]
    }
  ]
}
```

Success (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000158",
  "type": "final",
  "payload": {
    "operation": "template_create",
    "status": 201,
    "result": {
      "id": "tpl_01HXYZ222",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "visibility": "workspace",
      "schedules": [
        {
          "name": "Lunch with Jack",
          "configuration": "one_a_day",
          "days": [
            "mon",
            "tue",
            "wed",
            "thu",
            "fri"
          ]
        }
      ]
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 422, `InvalidTemplate`: the name is empty or over 100 characters

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000159",
  "type": "final",
  "payload": {
    "operation": "template_create",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidTemplate",
      "message": "The template is not valid: give it a name of 1 to 100 characters."
    }
  }
}
```

- Status 403, `FeatureNotAvailable`: a schedule uses a custom configuration

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000160",
  "type": "final",
  "payload": {
    "operation": "template_create",
    "status": 403,
    "result": null,
    "error": {
      "name": "FeatureNotAvailable",
      "message": "That option is not part of your plan yet."
    }
  }
}
```

#### Save a plan as a template

- Story: [Save a meal plan as a template](meal-planning.md#save-a-meal-plan-as-a-template)
- Call: `POST /api/v1/meal-plans/{id}/templates`
- Operation: `template_from_plan`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `name`: optional, default the plan's name.
- `visibility`: optional.

A creator who is not the owner is given the manager role on the template.

Request example:

```json
{
  "name": "Weekday lunches"
}
```

Success (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000161",
  "type": "final",
  "payload": {
    "operation": "template_from_plan",
    "status": 201,
    "result": {
      "id": "tpl_01HXYZ222",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "visibility": "workspace",
      "schedules": [
        {
          "name": "Lunch with Jack",
          "configuration": "one_a_day",
          "days": [
            "mon",
            "tue",
            "wed",
            "thu",
            "fri"
          ]
        }
      ]
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000162",
  "type": "final",
  "payload": {
    "operation": "template_from_plan",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### Read a template

- Story: [Edit or delete a meal plan template](meal-planning.md#edit-or-delete-a-meal-plan-template)
- Call: `GET /api/v1/meal-plan-templates/{id}`
- Operation: `template_get`
- Permission: `meal:read`; the caller's plan role then decides.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000163",
  "type": "final",
  "payload": {
    "operation": "template_get",
    "status": 200,
    "result": {
      "id": "tpl_01HXYZ222",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "visibility": "workspace",
      "schedules": [
        {
          "name": "Lunch with Jack",
          "configuration": "one_a_day",
          "days": [
            "mon",
            "tue",
            "wed",
            "thu",
            "fri"
          ]
        }
      ]
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `TemplateNotFound`: the template is deleted, in another workspace, or private and the caller may not read it

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000164",
  "type": "final",
  "payload": {
    "operation": "template_get",
    "status": 404,
    "result": null,
    "error": {
      "name": "TemplateNotFound",
      "message": "That template was not found."
    }
  }
}
```

#### List templates

- Story: [Edit or delete a meal plan template](meal-planning.md#edit-or-delete-a-meal-plan-template)
- Call: `GET /api/v1/meal-plan-templates`
- Operation: `template_list`
- Permission: `meal:read`; the caller's plan role then decides.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000165",
  "type": "final",
  "payload": {
    "operation": "template_list",
    "status": 200,
    "result": {
      "items": [
        {
          "id": "tpl_01HXYZ222",
          "name": "Weekday lunches",
          "workspace_id": "ws_01HXYZ123",
          "owner_id": "usr_01HXYZJIL",
          "visibility": "workspace",
          "schedules": [
            {
              "name": "Lunch with Jack",
              "configuration": "one_a_day",
              "days": [
                "mon",
                "tue",
                "wed",
                "thu",
                "fri"
              ]
            }
          ]
        }
      ],
      "total": 1,
      "limit": 25,
      "offset": 0
    },
    "error": null
  }
}
```

Errors specific to this call:

#### Change a template

- Story: [Edit or delete a meal plan template](meal-planning.md#edit-or-delete-a-meal-plan-template)
- Call: `PATCH /api/v1/meal-plan-templates/{id}`
- Operation: `template_update`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- Any field of the create call.

Request example:

```json
{
  "name": "Weekday lunches (office)"
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000166",
  "type": "final",
  "payload": {
    "operation": "template_update",
    "status": 200,
    "result": {
      "id": "tpl_01HXYZ222",
      "name": "Weekday lunches (office)",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "visibility": "workspace",
      "schedules": [
        {
          "name": "Lunch with Jack",
          "configuration": "one_a_day",
          "days": [
            "mon",
            "tue",
            "wed",
            "thu",
            "fri"
          ]
        }
      ]
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 403, `PlanForbidden`: the caller is not the template's owner, the workspace owner or its manager

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000167",
  "type": "final",
  "payload": {
    "operation": "template_update",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 404, `TemplateNotFound`: the caller may not read the template

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000168",
  "type": "final",
  "payload": {
    "operation": "template_update",
    "status": 404,
    "result": null,
    "error": {
      "name": "TemplateNotFound",
      "message": "That template was not found."
    }
  }
}
```

- Status 422, `InvalidTemplate`: the result would be invalid

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000169",
  "type": "final",
  "payload": {
    "operation": "template_update",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidTemplate",
      "message": "The template is not valid: give it a name of 1 to 100 characters."
    }
  }
}
```

#### Delete a template

- Story: [Edit or delete a meal plan template](meal-planning.md#edit-or-delete-a-meal-plan-template)
- Call: `DELETE /api/v1/meal-plan-templates/{id}`
- Operation: `template_delete`
- Permission: `meal:write`; the caller's plan role then decides.

Plans made from the template are not changed.

Request body: none.

Success (status 204):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000170",
  "type": "final",
  "payload": {
    "operation": "template_delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Errors specific to this call:

- Status 403, `PlanForbidden`: the caller is not the template's owner, the workspace owner or its manager

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000171",
  "type": "final",
  "payload": {
    "operation": "template_delete",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 404, `TemplateNotFound`: the template is already deleted

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000172",
  "type": "final",
  "payload": {
    "operation": "template_delete",
    "status": 404,
    "result": null,
    "error": {
      "name": "TemplateNotFound",
      "message": "That template was not found."
    }
  }
}
```

#### Create a plan from a template

- Story: [Create a meal plan from a template](meal-planning.md#create-a-meal-plan-from-a-template)
- Call: `POST /api/v1/meal-plan-templates/{id}/plans`
- Operation: `plan_from_template`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `start_date`: required; the end date is derived from the template's span.
- `name`: optional, default the template's name.

The new plan has no members and no access requests.

Request example:

```json
{
  "start_date": "2027-09-01"
}
```

Success (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000173",
  "type": "final",
  "payload": {
    "operation": "plan_from_template",
    "status": 201,
    "result": {
      "id": "plan_01HXYZABC",
      "name": "Weekday lunches",
      "workspace_id": "ws_01HXYZ123",
      "owner_id": "usr_01HXYZJIL",
      "created_by": "usr_01HXYZJIL",
      "start_date": "2027-09-01",
      "end_date": "2028-08-31",
      "cadence": "daily",
      "cycle_count": 365,
      "visibility": "workspace",
      "schedule_count": 1,
      "my_role": "owner",
      "can_request_access": false
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `TemplateNotFound`: the caller may not read the template

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000174",
  "type": "final",
  "payload": {
    "operation": "plan_from_template",
    "status": 404,
    "result": null,
    "error": {
      "name": "TemplateNotFound",
      "message": "That template was not found."
    }
  }
}
```

- Status 422, `InvalidPlan`: the start date is missing or not a date

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000175",
  "type": "final",
  "payload": {
    "operation": "plan_from_template",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidPlan",
      "message": "The meal plan is not valid: the end date must be on or after the start date."
    }
  }
}
```

### Sharing, access and roles

#### List the members of a plan

- Story: [Change, revoke or leave a plan role](meal-planning.md#change-revoke-or-leave-a-plan-role)
- Call: `GET /api/v1/meal-plans/{id}/members`
- Operation: `members_list`
- Permission: `meal:read`; the caller's plan role then decides.

Request body: none.

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000176",
  "type": "final",
  "payload": {
    "operation": "members_list",
    "status": 200,
    "result": {
      "items": [
        {
          "user_id": "usr_01HXYZSAM",
          "role": "plan_viewer",
          "source": "access_request",
          "granted_by": "usr_01HXYZJAK"
        }
      ],
      "total": 1,
      "limit": 25,
      "offset": 0
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000177",
  "type": "final",
  "payload": {
    "operation": "members_list",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### Ask for a role

- Story: [Ask for a role on a meal plan](meal-planning.md#ask-for-a-role-on-a-meal-plan)
- Call: `POST /api/v1/meal-plans/{id}/access-requests`
- Operation: `access_request`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `role`: `plan_viewer`, `plan_contributor`, `plan_manager`, `plan_admin` or `plan_super_admin`. Required.
- `note`: up to 200 characters. Optional.

Request example:

```json
{
  "role": "plan_contributor",
  "note": "I can plan the Thursday lunches."
}
```

Success (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000178",
  "type": "final",
  "payload": {
    "operation": "access_request",
    "status": 201,
    "result": {
      "id": "req_01HXYZ333",
      "plan_id": "plan_01HXYZABC",
      "requestor_id": "usr_01HXYZSAM",
      "role": "plan_contributor",
      "status": "pending",
      "expires_at": "2027-01-16T09:00:00.000000+00:00"
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 409, `AccessRequestAlreadyOpen`: the caller already has a pending request on this plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000179",
  "type": "final",
  "payload": {
    "operation": "access_request",
    "status": 409,
    "result": null,
    "error": {
      "name": "AccessRequestAlreadyOpen",
      "message": "You already have an open request for this plan."
    }
  }
}
```

- Status 409, `AccessAlreadyHeld`: the caller already holds that role or a higher one

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000180",
  "type": "final",
  "payload": {
    "operation": "access_request",
    "status": 409,
    "result": null,
    "error": {
      "name": "AccessAlreadyHeld",
      "message": "You already have a role on this plan."
    }
  }
}
```

- Status 422, `InvalidAccessRequest`: the role is missing or unknown

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000181",
  "type": "final",
  "payload": {
    "operation": "access_request",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidAccessRequest",
      "message": "Choose one of the plan roles: viewer, contributor, manager, admin or super admin."
    }
  }
}
```

- Status 404, `PlanNotFound`: the caller may not read the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000182",
  "type": "final",
  "payload": {
    "operation": "access_request",
    "status": 404,
    "result": null,
    "error": {
      "name": "PlanNotFound",
      "message": "That meal plan was not found."
    }
  }
}
```

#### Answer a request

- Story: [Answer requests for my meal plans](meal-planning.md#answer-requests-for-my-meal-plans)
- Call: `POST /api/v1/meal-plans/{id}/access-requests/{request_id}/answer`
- Operation: `access_answer`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `answer`: `allow` or `deny`. Required.
- `role`: optional; allow a lower role than asked for.

Publishes the access fact and a decision signal. A role holder acting within their role is decided approved with reason `access_permitted`.

Request example:

```json
{
  "answer": "allow"
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000183",
  "type": "final",
  "payload": {
    "operation": "access_answer",
    "status": 200,
    "result": {
      "id": "req_01HXYZ333",
      "status": "allowed",
      "role": "plan_contributor",
      "decided_by": "usr_01HXYZJIL"
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 403, `PlanRoleNotGrantable`: the answerer is a plan admin or super admin and the role is above their own limit

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000184",
  "type": "final",
  "payload": {
    "operation": "access_answer",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanRoleNotGrantable",
      "message": "You may not give a role higher than your own."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller is a plan manager, contributor or viewer, or a workspace super admin with no plan role

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000185",
  "type": "final",
  "payload": {
    "operation": "access_answer",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

- Status 409, `AccessRequestNotPending`: the request was answered already or has expired

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000186",
  "type": "final",
  "payload": {
    "operation": "access_answer",
    "status": 409,
    "result": null,
    "error": {
      "name": "AccessRequestNotPending",
      "message": "That request was already answered or has expired."
    }
  }
}
```

- Status 404, `RequestNotFound`: the request is for another plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000187",
  "type": "final",
  "payload": {
    "operation": "access_answer",
    "status": 404,
    "result": null,
    "error": {
      "name": "RequestNotFound",
      "message": "That access request was not found."
    }
  }
}
```

#### Change a member's role

- Story: [Change, revoke or leave a plan role](meal-planning.md#change-revoke-or-leave-a-plan-role)
- Call: `PATCH /api/v1/meal-plans/{id}/members/{user_id}`
- Operation: `access_change`
- Permission: `meal:write`; the caller's plan role then decides.

Fields:

- `role`: the new role.

Request example:

```json
{
  "role": "plan_manager"
}
```

Success (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000188",
  "type": "final",
  "payload": {
    "operation": "access_change",
    "status": 200,
    "result": {
      "user_id": "usr_01HXYZSAM",
      "role": "plan_manager",
      "source": "access_request",
      "granted_by": "usr_01HXYZJAK"
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 403, `PlanRoleNotGrantable`: the new role is above the caller's own

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000189",
  "type": "final",
  "payload": {
    "operation": "access_change",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanRoleNotGrantable",
      "message": "You may not give a role higher than your own."
    }
  }
}
```

- Status 404, `MemberNotFound`: the user holds no role on the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000190",
  "type": "final",
  "payload": {
    "operation": "access_change",
    "status": 404,
    "result": null,
    "error": {
      "name": "MemberNotFound",
      "message": "That member has no role on this plan."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller may not grant roles

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000191",
  "type": "final",
  "payload": {
    "operation": "access_change",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

#### Revoke a member's role

- Story: [Change, revoke or leave a plan role](meal-planning.md#change-revoke-or-leave-a-plan-role)
- Call: `DELETE /api/v1/meal-plans/{id}/members/{user_id}`
- Operation: `access_revoke`
- Permission: `meal:write`; the caller's plan role then decides.

Access ends at once; the member's next read of a private plan answers not found.

Request body: none.

Success (status 204):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000192",
  "type": "final",
  "payload": {
    "operation": "access_revoke",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `MemberNotFound`: the user holds no role on the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000193",
  "type": "final",
  "payload": {
    "operation": "access_revoke",
    "status": 404,
    "result": null,
    "error": {
      "name": "MemberNotFound",
      "message": "That member has no role on this plan."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller may not grant roles

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000194",
  "type": "final",
  "payload": {
    "operation": "access_revoke",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

#### Leave a plan

- Story: [Change, revoke or leave a plan role](meal-planning.md#change-revoke-or-leave-a-plan-role)
- Call: `DELETE /api/v1/meal-plans/{id}/members/me`
- Operation: `access_leave`
- Permission: `meal:write`; the caller's plan role then decides.

Request body: none.

Success (status 204):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000195",
  "type": "final",
  "payload": {
    "operation": "access_leave",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `MemberNotFound`: the caller holds no role on the plan

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000196",
  "type": "final",
  "payload": {
    "operation": "access_leave",
    "status": 404,
    "result": null,
    "error": {
      "name": "MemberNotFound",
      "message": "That member has no role on this plan."
    }
  }
}
```

- Status 403, `PlanForbidden`: the caller is the plan's owner, who cannot leave

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000197",
  "type": "final",
  "payload": {
    "operation": "access_leave",
    "status": 403,
    "result": null,
    "error": {
      "name": "PlanForbidden",
      "message": "You may not change that meal plan."
    }
  }
}
```

### Expiry

An unanswered request expires after 5 days with no API call. `internal.meal.plan.access_expiry_due` arrives once a day; the meal module marks each pending request past its 5 days as expired, publishes `public.meal.plan.access_answered` with status `expired`, and a decision with reason `expired`. A later answer is `AccessRequestNotPending` (see "Answer a request"). The story is [Let an unanswered request expire](meal-planning.md#let-an-unanswered-request-expire).

## What this document does not cover

- Invitations of any kind (cynthus issue 92), cross-workspace grants and the user lookup by email.
- Places (cynthus issue 93): `place_id` is stored and not checked.
- Web pages and the workspace confirmation page (cynthus issue 94).
- Entitlements and the subscription lookup (cynthus issue 95): the `FeatureNotAvailable` answers are what they replace.
- Plan suggestions by Astri (story "Let Astri fill in a plan"): it reuses the suggestion interfaces and adds none.
- Decision signal names and payloads: ADR-013 and cynthus-shared issues 186 to 188.
