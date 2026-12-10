# Inventory: signals and API

The interfaces behind [User stories: inventory management](inventory-management.md). Part of cynthus issue 107, written under issue 110.

## How to read this document

- Built means code on the `dev` branch of cynthus-core and a class in cynthus-shared. Proposed means it exists nowhere yet. Catalog only means a row of the [Signal Catalog](../../signals/signal-catalog.md) with no class.
- Identifiers, dates and values are illustrations. Jack owns the records; Jill is another member of the workspace.
- Built signal examples were made with the cynthus-shared classes. Proposed examples are drafts.
- Signals travel on the public topic. The caller's token goes in the `authorization` message property, never in the payload.

## Findings that need a decision

- The web delete page sends no `confirm`, so a location or shelf that holds items cannot be deleted there. Needs an issue in cynthus-core.
- An item field sent as `null` is ignored, so an expiry date cannot be cleared. Needs an issue in cynthus-core or cynthus-shared.
- cynthus-core's inventory documentation says owner changes publish no fact and a redelivered create makes a second record. The code publishes owner facts and remembers processed requests. For cynthus issue 123.
- The catalog names `cynthus-core-cache`, `cynthus-scheduler`, `cynthus-shopping` and `cynthus-notification` as consumers. None consumes an inventory fact today. The worker handles only `public.inventory.item.added`, and only logs it. For issue 123.
- The catalog has role audit signals published by the Core API. Roles on a location have no design; the Inventory service, which owns the data, should publish them.
- Nothing publishes the live notification channel, so open pages do not update by themselves.
- Inviting people from another organization crosses the tenant boundary of ADR-010 and needs an ADR.

## Signals list

Built:

- `public.inventory.location.requested`, `public.inventory.shelf.requested`, `public.inventory.item.requested`, `public.inventory.owner.requested`
- The matching `.responded` signal for each.
- `public.inventory.list.requested` and `public.inventory.list.updated`
- `public.inventory.location.created`, `.updated`, `.deleted`
- `public.inventory.shelf.created`, `.updated`, `.deleted`
- `public.inventory.item.added`, `.updated`, `.removed`
- `public.inventory.owner.added`, `.removed`

Catalog only:

- `internal.inventory.location.subscription_created`, `.subscription_removed`
- `public.inventory.item.low`, `.expiry_approaching`
- `audit.inventory.location.role_assigned`, `.role_revoked`
- Ordering signals of the catalog's procurement domain.

Proposed, not in the catalog:

- `public.inventory.location.access_changed`, `.access_revoked`
- `public.inventory.share.invited`, `.invitation_answered`, `.invitation_withdrawn`
- `public.inventory.restored`

## Producer and consumer matrix

By signal:

- The four `.requested` signals and `public.inventory.list.requested`
  - Producer: cynthus-core-api.
  - Consumers: cynthus-inventory.

- The `.responded` signals and `public.inventory.list.updated`
  - Producer: cynthus-inventory.
  - Consumers: cynthus-core-api.

- Location, shelf and owner facts
  - Producer: cynthus-inventory.
  - Consumers: none built; catalog: cache, audit, and shopping for location deleted.

- `public.inventory.item.added`
  - Producer: cynthus-inventory.
  - Consumers: cynthus-worker (logs only); catalog: cache, cynthus-scheduler, audit.

- `public.inventory.item.updated`, `.removed`
  - Producer: cynthus-inventory.
  - Consumers: none built; catalog: cache, cynthus-scheduler, audit.

- `public.inventory.item.low`, `.expiry_approaching`
  - Producer: cynthus-scheduler.
  - Consumers: cynthus-session (notifications), cynthus-chat, cynthus-shopping, cynthus-audit.

- Subscription signals
  - Producer: proposed cynthus-inventory (catalog: cynthus-core-api).
  - Consumers: cynthus-scheduler, cynthus-audit.

- Role, access and invitation signals
  - Producer: cynthus-inventory.
  - Consumers: cynthus-session (notifications), cynthus-worker (email), cynthus-audit.

- `public.inventory.restored`
  - Producer: cynthus-inventory.
  - Consumers: cynthus-scheduler, cynthus-audit.

By service:

- `cynthus-core-api`: produces the requests; consumes the answers.
- `cynthus-inventory`: consumes the requests; produces answers, facts, access, invitation and subscription signals.
- `cynthus-scheduler`: consumes item facts and subscriptions; produces low and expiry signals.
- `cynthus-session`: consumes signals meant for people and pushes them to browsers.
- `cynthus-worker`: sends email.
- `cynthus-shopping`: consumes low items and deleted locations.
- `cynthus-audit`: consumes facts and access changes.

## Signal payload examples

Each request signal takes the same fields: `operation`, `resource_id`, `parent_id`, `filters` and `data`. Each answer takes `operation`, `status`, `result` and `error`. A refused signal is shown with the reason it is refused.

### location.requested: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000001",
  "event_type": "public.inventory.location.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "resource_id": null,
    "parent_id": null,
    "filters": {},
    "data": {
      "name": "Kitchen fridge",
      "type": "refrigerated"
    }
  }
}
```

### location.responded: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000002",
  "event_type": "public.inventory.location.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000002",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "status": 201,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "name": "Kitchen fridge",
      "type": "refrigerated",
      "is_default": true,
      "archived": false
    },
    "error": null
  }
}
```

### shelf.requested: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000003",
  "event_type": "public.inventory.shelf.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000003",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "resource_id": null,
    "parent_id": null,
    "filters": {},
    "data": {
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Door"
    }
  }
}
```

### shelf.responded: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000004",
  "event_type": "public.inventory.shelf.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000004",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "status": 201,
    "result": {
      "id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Door",
      "position": 0,
      "is_default": true,
      "fill_order": "back_left_horizontal"
    },
    "error": null
  }
}
```

### item.requested: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000005",
  "event_type": "public.inventory.item.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000005",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "resource_id": null,
    "parent_id": null,
    "filters": {},
    "data": {
      "shelf_id": "55555555-0000-4000-8000-000000000001",
      "name": "Milk",
      "quantity": 2,
      "unit": "l"
    }
  }
}
```

### item.responded: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000006",
  "event_type": "public.inventory.item.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000006",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "status": 201,
    "result": {
      "id": "66666666-0000-4000-8000-000000000001",
      "shelf_id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Milk",
      "quantity": 2.0,
      "unit": "l",
      "low_threshold": 1.0,
      "expiry_date": "2026-12-20",
      "barcode": null,
      "catalog_item_id": null,
      "created_at": "2026-12-10T18:00:00Z",
      "updated_at": "2026-12-10T18:00:00Z"
    },
    "error": null
  }
}
```

### owner.requested: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000007",
  "event_type": "public.inventory.owner.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000007",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "resource_id": null,
    "parent_id": "55555555-0000-4000-8000-000000000001",
    "filters": {},
    "data": {
      "owner_id": "33333333-0000-4000-8000-000000000002"
    }
  }
}
```

### owner.responded: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000008",
  "event_type": "public.inventory.owner.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000008",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "status": 201,
    "result": {
      "shelf_id": "55555555-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000002",
      "granted_by": "33333333-0000-4000-8000-000000000001"
    },
    "error": null
  }
}
```

### location.responded: error, holds items

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000009",
  "event_type": "public.inventory.location.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000009",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "delete",
    "status": 409,
    "result": null,
    "error": "the location holds 3 item(s); send confirm=true to delete it with them"
  }
}
```

### shelf.responded: error, not found

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000010",
  "event_type": "public.inventory.shelf.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000010",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "get",
    "status": 404,
    "result": null,
    "error": "shelf not found"
  }
}
```

### item.responded: error, may not change

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000011",
  "event_type": "public.inventory.item.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000011",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000002",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "update",
    "status": 403,
    "result": null,
    "error": "inventory:write is required"
  }
}
```

### owner.responded: error, already an owner

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000012",
  "event_type": "public.inventory.owner.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000012",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "operation": "create",
    "status": 409,
    "result": null,
    "error": "that user already owns the shelf"
  }
}
```

### list.requested: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000013",
  "event_type": "public.inventory.list.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000013",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "item_type": "refrigerated",
    "name": "milk"
  }
}
```

### list.updated: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000014",
  "event_type": "public.inventory.list.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000014",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "items": [
      {
        "item_id": "66666666-0000-4000-8000-000000000001",
        "name": "Milk",
        "quantity": 2.0,
        "unit": "l",
        "low_threshold": 1.0,
        "expiry_date": "2026-12-20",
        "barcode": null,
        "catalog_item_id": null,
        "shelf_id": "55555555-0000-4000-8000-000000000001",
        "shelf_name": "Door",
        "location_id": "44444444-0000-4000-8000-000000000001",
        "location_name": "Kitchen fridge",
        "location_type": "refrigerated"
      }
    ]
  }
}
```

### list.requested: refused (error)

```json
{
  "rejected": {
    "event_type": "public.inventory.list.requested",
    "workspace_id": null
  },
  "reason": "workspace_id is required"
}
```

### public.inventory.location.created: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000015",
  "event_type": "public.inventory.location.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000015",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": "Kitchen fridge",
    "type": "refrigerated"
  }
}
```

### public.inventory.location.updated: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000016",
  "event_type": "public.inventory.location.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000016",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": "Basement fridge",
    "type": null,
    "archived": null
  }
}
```

### public.inventory.location.deleted: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000017",
  "event_type": "public.inventory.location.deleted",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000017",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001"
  }
}
```

### public.inventory.shelf.created: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000018",
  "event_type": "public.inventory.shelf.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000018",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": "Door",
    "position": 0
  }
}
```

### public.inventory.shelf.updated: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000019",
  "event_type": "public.inventory.shelf.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000019",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": null,
    "position": 1
  }
}
```

### public.inventory.shelf.deleted: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000020",
  "event_type": "public.inventory.shelf.deleted",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000020",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001"
  }
}
```

### public.inventory.item.added: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000021",
  "event_type": "public.inventory.item.added",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000021",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "item_id": "66666666-0000-4000-8000-000000000001",
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": "Milk",
    "quantity": 2.0,
    "unit": "l",
    "low_threshold": null,
    "expiry_date": null,
    "barcode": null,
    "catalog_item_id": null
  }
}
```

### public.inventory.item.updated: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000022",
  "event_type": "public.inventory.item.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000022",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "item_id": "66666666-0000-4000-8000-000000000001",
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": null,
    "quantity": 1.0,
    "unit": null,
    "low_threshold": null,
    "expiry_date": null
  }
}
```

### public.inventory.item.removed: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000023",
  "event_type": "public.inventory.item.removed",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000023",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "item_id": "66666666-0000-4000-8000-000000000001",
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001"
  }
}
```

### public.inventory.owner.added: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000024",
  "event_type": "public.inventory.owner.added",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000024",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000002",
    "granted_by": "33333333-0000-4000-8000-000000000001"
  }
}
```

### public.inventory.owner.removed: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000025",
  "event_type": "public.inventory.owner.removed",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000025",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "shelf_id": "55555555-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000002"
  }
}
```

### item.added: refused (error)

```json
{
  "rejected": {
    "event_type": "public.inventory.item.added",
    "payload": {
      "name": "Milk"
    }
  },
  "reason": "item_id is required"
}
```

### Proposed signals

Draft payloads, one success each. Each is refused when an identifier it names is missing, for example `location_id is required`.

### internal.inventory.location.subscription_created: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000026",
  "event_type": "internal.inventory.location.subscription_created",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000026",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "topics": [
      "low",
      "expiry"
    ],
    "channels": [
      "app"
    ]
  }
}
```

### internal.inventory.location.subscription_removed: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000027",
  "event_type": "internal.inventory.location.subscription_removed",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000027",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002"
  }
}
```

### public.inventory.item.low: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000028",
  "event_type": "public.inventory.item.low",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000028",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "item_id": "66666666-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": "Milk",
    "quantity": 1.0,
    "unit": "l",
    "low_threshold": 1.0,
    "recipient_ids": [
      "33333333-0000-4000-8000-000000000001"
    ]
  }
}
```

### public.inventory.item.expiry_approaching: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000029",
  "event_type": "public.inventory.item.expiry_approaching",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000029",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "item_id": "66666666-0000-4000-8000-000000000001",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "name": "Milk",
    "expiry_date": "2026-12-20",
    "days_left": 3,
    "recipient_ids": [
      "33333333-0000-4000-8000-000000000001"
    ]
  }
}
```

### audit.inventory.location.role_assigned: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000030",
  "event_type": "audit.inventory.location.role_assigned",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000030",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "contributor",
    "granted_by": "33333333-0000-4000-8000-000000000001"
  }
}
```

### audit.inventory.location.role_revoked: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000031",
  "event_type": "audit.inventory.location.role_revoked",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000031",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "revoked_by": "33333333-0000-4000-8000-000000000001"
  }
}
```

### public.inventory.location.access_changed: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000032",
  "event_type": "public.inventory.location.access_changed",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000032",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "manager"
  }
}
```

### public.inventory.location.access_revoked: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000033",
  "event_type": "public.inventory.location.access_revoked",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000033",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "location_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002"
  }
}
```

### public.inventory.share.invited: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000034",
  "event_type": "public.inventory.share.invited",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000034",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "invitation_id": "cccccccc-0000-4000-8000-000000000900",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "email": "ana@example.com",
    "role": "viewer",
    "expires_at": "2026-12-15T18:00:00Z"
  }
}
```

### public.inventory.share.invitation_answered: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000035",
  "event_type": "public.inventory.share.invitation_answered",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000035",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "invitation_id": "cccccccc-0000-4000-8000-000000000900",
    "location_id": "44444444-0000-4000-8000-000000000001",
    "answer": "accepted"
  }
}
```

### public.inventory.share.invitation_withdrawn: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000036",
  "event_type": "public.inventory.share.invitation_withdrawn",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000036",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "invitation_id": "cccccccc-0000-4000-8000-000000000900",
    "location_id": "44444444-0000-4000-8000-000000000001"
  }
}
```

### public.inventory.restored: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000037",
  "event_type": "public.inventory.restored",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000037",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T18:00:00Z",
    "metadata": {},
    "kind": "location",
    "id": "44444444-0000-4000-8000-000000000001"
  }
}
```

## API calls

All paths are on the Core API and need a bearer token. A built inventory call answers at once with the acknowledgement below; the result arrives on `/ws/{correlation_id}`, whose first frame is `{"access_token": "<token>"}`. The browser uses `/session/ws/{correlation_id}` instead and never holds the token.

### Acknowledgement

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000001",
  "status": "accepted"
}
```

### Error: no permission

```json
{
  "error": "permission denied"
}
```

### Error: not a JSON object, status 422

```json
{
  "error": "the request body must be a JSON object"
}
```

### Error: no answer in 30 seconds

```json
{
  "status": "timeout",
  "correlation_id": "cccccccc-0000-4000-8000-000000000001"
}
```

### POST /api/v1/inventory/locations

Built. Needs `inventory:write`.

Request body:

```json
{
  "name": "Kitchen fridge",
  "type": "refrigerated"
}
```

Success:

```json
{
  "payload": {
    "operation": "create",
    "status": 201,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "name": "Kitchen fridge",
      "type": "refrigerated",
      "is_default": true,
      "archived": false
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "create",
    "status": 422,
    "result": null,
    "error": "name: Field required"
  }
}
```

### GET /api/v1/inventory/locations

Built. Needs `inventory:read`.

Success:

```json
{
  "payload": {
    "operation": "list",
    "status": 200,
    "result": [
      {
        "id": "44444444-0000-4000-8000-000000000001",
        "name": "Kitchen fridge",
        "type": "refrigerated",
        "is_default": true,
        "archived": false
      }
    ],
    "error": null
  }
}
```

Error:

```json
{
  "error": "permission denied"
}
```

### GET /api/v1/inventory/locations/{id}

Built. Needs `inventory:read`.

Success:

```json
{
  "payload": {
    "operation": "get",
    "status": 200,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "name": "Kitchen fridge",
      "type": "refrigerated",
      "is_default": true,
      "archived": false
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "get",
    "status": 404,
    "result": null,
    "error": "location not found"
  }
}
```

### PATCH /api/v1/inventory/locations/{id}

Built. Needs `inventory:write`.

Request body:

```json
{
  "archived": true
}
```

Success:

```json
{
  "payload": {
    "operation": "update",
    "status": 200,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "name": "Kitchen fridge",
      "type": "refrigerated",
      "is_default": true,
      "archived": true
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "update",
    "status": 404,
    "result": null,
    "error": "location not found"
  }
}
```

### DELETE /api/v1/inventory/locations/{id}

Built. Needs `inventory:write`. Add `?confirm=true` for a location or shelf that holds items.

Success:

```json
{
  "payload": {
    "operation": "delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "delete",
    "status": 404,
    "result": null,
    "error": "location not found"
  }
}
```

### POST /api/v1/inventory/shelves

Built. Needs `inventory:write`.

Request body:

```json
{
  "location_id": "44444444-0000-4000-8000-000000000001",
  "name": "Door",
  "position": 0
}
```

Success:

```json
{
  "payload": {
    "operation": "create",
    "status": 201,
    "result": {
      "id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Door",
      "position": 0,
      "is_default": true,
      "fill_order": "back_left_horizontal"
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "create",
    "status": 422,
    "result": null,
    "error": "name: Field required"
  }
}
```

### GET /api/v1/inventory/shelves

Built. Needs `inventory:read`.

Success:

```json
{
  "payload": {
    "operation": "list",
    "status": 200,
    "result": [
      {
        "id": "55555555-0000-4000-8000-000000000001",
        "location_id": "44444444-0000-4000-8000-000000000001",
        "name": "Door",
        "position": 0,
        "is_default": true,
        "fill_order": "back_left_horizontal"
      }
    ],
    "error": null
  }
}
```

Error:

```json
{
  "error": "permission denied"
}
```

### GET /api/v1/inventory/shelves/{id}

Built. Needs `inventory:read`.

Success:

```json
{
  "payload": {
    "operation": "get",
    "status": 200,
    "result": {
      "id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Door",
      "position": 0,
      "is_default": true,
      "fill_order": "back_left_horizontal"
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "get",
    "status": 404,
    "result": null,
    "error": "shelf not found"
  }
}
```

### PATCH /api/v1/inventory/shelves/{id}

Built. Needs `inventory:write`.

Request body:

```json
{
  "position": 1
}
```

Success:

```json
{
  "payload": {
    "operation": "update",
    "status": 200,
    "result": {
      "id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Door",
      "position": 1,
      "is_default": true,
      "fill_order": "back_left_horizontal"
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "update",
    "status": 404,
    "result": null,
    "error": "shelf not found"
  }
}
```

### DELETE /api/v1/inventory/shelves/{id}

Built. Needs `inventory:write`. Add `?confirm=true` for a location or shelf that holds items.

Success:

```json
{
  "payload": {
    "operation": "delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "delete",
    "status": 404,
    "result": null,
    "error": "shelf not found"
  }
}
```

### POST /api/v1/inventory/items

Built. Needs `inventory:write`.

Request body:

```json
{
  "shelf_id": "55555555-0000-4000-8000-000000000001",
  "name": "Milk",
  "quantity": 2,
  "unit": "l"
}
```

Success:

```json
{
  "payload": {
    "operation": "create",
    "status": 201,
    "result": {
      "id": "66666666-0000-4000-8000-000000000001",
      "shelf_id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Milk",
      "quantity": 2.0,
      "unit": "l",
      "low_threshold": 1.0,
      "expiry_date": "2026-12-20",
      "barcode": null,
      "catalog_item_id": null,
      "created_at": "2026-12-10T18:00:00Z",
      "updated_at": "2026-12-10T18:00:00Z"
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "create",
    "status": 422,
    "result": null,
    "error": "name: Field required"
  }
}
```

### GET /api/v1/inventory/items

Built. Needs `inventory:read`.

Success:

```json
{
  "payload": {
    "operation": "list",
    "status": 200,
    "result": [
      {
        "id": "66666666-0000-4000-8000-000000000001",
        "shelf_id": "55555555-0000-4000-8000-000000000001",
        "location_id": "44444444-0000-4000-8000-000000000001",
        "name": "Milk",
        "quantity": 2.0,
        "unit": "l",
        "low_threshold": 1.0,
        "expiry_date": "2026-12-20",
        "barcode": null,
        "catalog_item_id": null,
        "created_at": "2026-12-10T18:00:00Z",
        "updated_at": "2026-12-10T18:00:00Z"
      }
    ],
    "error": null
  }
}
```

Error:

```json
{
  "error": "permission denied"
}
```

### GET /api/v1/inventory/items/{id}

Built. Needs `inventory:read`.

Success:

```json
{
  "payload": {
    "operation": "get",
    "status": 200,
    "result": {
      "id": "66666666-0000-4000-8000-000000000001",
      "shelf_id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Milk",
      "quantity": 2.0,
      "unit": "l",
      "low_threshold": 1.0,
      "expiry_date": "2026-12-20",
      "barcode": null,
      "catalog_item_id": null,
      "created_at": "2026-12-10T18:00:00Z",
      "updated_at": "2026-12-10T18:00:00Z"
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "get",
    "status": 404,
    "result": null,
    "error": "item not found"
  }
}
```

### PATCH /api/v1/inventory/items/{id}

Built. Needs `inventory:write`.

Request body:

```json
{
  "quantity": 1
}
```

Success:

```json
{
  "payload": {
    "operation": "update",
    "status": 200,
    "result": {
      "id": "66666666-0000-4000-8000-000000000001",
      "shelf_id": "55555555-0000-4000-8000-000000000001",
      "location_id": "44444444-0000-4000-8000-000000000001",
      "name": "Milk",
      "quantity": 1,
      "unit": "l",
      "low_threshold": 1.0,
      "expiry_date": "2026-12-20",
      "barcode": null,
      "catalog_item_id": null,
      "created_at": "2026-12-10T18:00:00Z",
      "updated_at": "2026-12-10T18:00:00Z"
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "update",
    "status": 404,
    "result": null,
    "error": "item not found"
  }
}
```

### DELETE /api/v1/inventory/items/{id}

Built. Needs `inventory:write`.

Success:

```json
{
  "payload": {
    "operation": "delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "delete",
    "status": 404,
    "result": null,
    "error": "item not found"
  }
}
```

### POST /api/v1/inventory/shelves/{shelf_id}/owners

Built. Needs `inventory:write`.

Request body:

```json
{
  "owner_id": "33333333-0000-4000-8000-000000000002"
}
```

Success:

```json
{
  "payload": {
    "operation": "create",
    "status": 201,
    "result": {
      "shelf_id": "55555555-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000002",
      "granted_by": "33333333-0000-4000-8000-000000000001"
    },
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "create",
    "status": 409,
    "result": null,
    "error": "that user already owns the shelf"
  }
}
```

### GET /api/v1/inventory/shelves/{shelf_id}/owners

Built. Needs `inventory:read`.

Success:

```json
{
  "payload": {
    "operation": "list",
    "status": 200,
    "result": [
      {
        "shelf_id": "55555555-0000-4000-8000-000000000001",
        "owner_id": "33333333-0000-4000-8000-000000000002",
        "granted_by": "33333333-0000-4000-8000-000000000001"
      }
    ],
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "list",
    "status": 404,
    "result": null,
    "error": "shelf not found"
  }
}
```

### DELETE /api/v1/inventory/shelves/{shelf_id}/owners/{owner_id}

Built. Needs `inventory:write`.

Success:

```json
{
  "payload": {
    "operation": "delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Error:

```json
{
  "payload": {
    "operation": "delete",
    "status": 404,
    "result": null,
    "error": "owner not found"
  }
}
```

### GET /api/v1/inventory/list

Built. Needs `inventory:read`. Query: `type`, `name`.

Success:

```json
{
  "payload": {
    "items": [
      {
        "item_id": "66666666-0000-4000-8000-000000000001",
        "name": "Milk",
        "quantity": 2.0,
        "unit": "l",
        "low_threshold": 1.0,
        "expiry_date": "2026-12-20",
        "barcode": null,
        "catalog_item_id": null,
        "shelf_id": "55555555-0000-4000-8000-000000000001",
        "shelf_name": "Door",
        "location_id": "44444444-0000-4000-8000-000000000001",
        "location_name": "Kitchen fridge",
        "location_type": "refrigerated"
      }
    ]
  }
}
```

Error:

```json
{
  "error": "permission denied"
}
```

### Workspace access requests

Built in the sign-in service, answered directly, with no web pages: `POST` and `GET /auth/workspaces/{workspace_id}/access-requests`, `GET /auth/access-requests`, and `POST /auth/access-requests/{id}/approve`, `/reject` and `/revoke`.

### POST /auth/workspaces/{workspace_id}/access-requests

Built.

Request body:

```json
{
  "role": "contributor",
  "reason": "I do the shopping"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000901",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "role": "contributor",
  "status": "pending",
  "expires_at": "2026-12-15T18:00:00Z"
}
```

Error:

```json
{
  "error": "access request refused",
  "code": "already_requested"
}
```

### GET /auth/workspaces/{workspace_id}/access-requests

Built.

Success:

```json
{
  "requests": [
    {
      "id": "cccccccc-0000-4000-8000-000000000901",
      "user": "33333333-0000-4000-8000-000000000002",
      "role": "contributor",
      "status": "pending",
      "requested_on": "2026-12-10T18:00:00Z"
    }
  ]
}
```

Error:

```json
{
  "error": "access request refused",
  "code": "not_found"
}
```

### GET /auth/access-requests

Built.

Success:

```json
{
  "requests": [
    {
      "id": "cccccccc-0000-4000-8000-000000000901",
      "role": "contributor",
      "status": "pending"
    }
  ]
}
```

Error:

```json
{
  "error": "invalid token"
}
```

### POST /auth/access-requests/{id}/approve

Built.

Request body:

```json
{
  "reason": "optional"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000901",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "role": "contributor",
  "status": "active"
}
```

Error:

```json
{
  "error": "access request refused",
  "code": "insufficient_privileges"
}
```

### POST /auth/access-requests/{id}/reject

Built.

Request body:

```json
{
  "reason": "optional"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000901",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "role": "contributor",
  "status": "revoked"
}
```

Error:

```json
{
  "error": "access request refused",
  "code": "not_found"
}
```

### POST /auth/access-requests/{id}/revoke

Built.

Request body:

```json
{
  "reason": "optional"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000901",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "role": "contributor",
  "status": "revoked"
}
```

Error:

```json
{
  "error": "access request refused",
  "code": "not_active"
}
```

## Proposed API calls

Drafts. All answer directly or by the same acknowledgement pattern; that choice is open.

### GET /api/v1/inventory/locations/{id}/people

Proposed. Errors shown are illustrations.

Success:

```json
{
  "people": [
    {
      "user_id": "33333333-0000-4000-8000-000000000002",
      "role": "contributor",
      "granted_by": "33333333-0000-4000-8000-000000000001"
    }
  ]
}
```

Error:

```json
{
  "error": "location not found"
}
```

### PUT /api/v1/inventory/locations/{id}/people/{user_id}

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "role": "contributor"
}
```

Success:

```json
{
  "user_id": "33333333-0000-4000-8000-000000000002",
  "role": "contributor"
}
```

Error:

```json
{
  "error": "you cannot grant a role above your own"
}
```

### DELETE /api/v1/inventory/locations/{id}/people/{user_id}

Proposed. Errors shown are illustrations.

Success:

```json
{
  "removed": "33333333-0000-4000-8000-000000000002"
}
```

Error:

```json
{
  "error": "the last administrator cannot be removed"
}
```

### POST /api/v1/inventory/locations/{id}/access-requests

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "role": "viewer"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000902",
  "status": "pending"
}
```

Error:

```json
{
  "error": "you already have a request waiting"
}
```

### POST /api/v1/inventory/access-requests/{id}/answer

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "answer": "approve"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000902",
  "status": "active"
}
```

Error:

```json
{
  "error": "this request is no longer waiting"
}
```

### POST /api/v1/inventory/locations/{id}/invitations

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "email": "ana@example.com",
  "role": "viewer"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000900",
  "status": "sent"
}
```

Error:

```json
{
  "error": "already invited"
}
```

### GET /api/v1/inventory/invitations

Proposed. Errors shown are illustrations.

Success:

```json
{
  "invitations": [
    {
      "id": "cccccccc-0000-4000-8000-000000000900",
      "status": "sent"
    }
  ]
}
```

Error:

```json
{
  "error": "permission denied"
}
```

### POST /api/v1/inventory/invitations/{id}/answer

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "answer": "accept"
}
```

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000900",
  "status": "accepted"
}
```

Error:

```json
{
  "error": "the invitation has expired"
}
```

### DELETE /api/v1/inventory/invitations/{id}

Proposed. Errors shown are illustrations.

Success:

```json
{
  "id": "cccccccc-0000-4000-8000-000000000900",
  "status": "withdrawn"
}
```

Error:

```json
{
  "error": "the invitation was already accepted"
}
```

### PUT /api/v1/inventory/locations/{id}/subscription

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "topics": [
    "low",
    "expiry"
  ],
  "channels": [
    "app"
  ],
  "for_user_id": null
}
```

Success:

```json
{
  "subscribed": true
}
```

Error:

```json
{
  "error": "location not found"
}
```

### DELETE /api/v1/inventory/locations/{id}/subscription

Proposed. Errors shown are illustrations.

Success:

```json
{
  "subscribed": false
}
```

Error:

```json
{
  "error": "location not found"
}
```

### POST /api/v1/inventory/items/batch

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "shelf_id": "55555555-0000-4000-8000-000000000001",
  "items": [
    {
      "name": "Milk",
      "quantity": 2,
      "unit": "l"
    }
  ]
}
```

Success:

```json
{
  "added": 1,
  "failed": []
}
```

Error:

```json
{
  "error": "at most 50 items"
}
```

### GET /api/v1/inventory/barcodes/{code}

Proposed. Errors shown are illustrations.

Success:

```json
{
  "barcode": "0000000000000",
  "name": "Milk"
}
```

Error:

```json
{
  "error": "unknown barcode"
}
```

### GET /api/v1/inventory/deleted

Proposed. Errors shown are illustrations.

Success:

```json
{
  "deleted": [
    {
      "kind": "location",
      "id": "44444444-0000-4000-8000-000000000001",
      "name": "Kitchen fridge"
    }
  ]
}
```

Error:

```json
{
  "error": "permission denied"
}
```

### POST /api/v1/inventory/deleted/{id}/restore

Proposed. Errors shown are illustrations.

Success:

```json
{
  "restored": "44444444-0000-4000-8000-000000000001"
}
```

Error:

```json
{
  "error": "restore its location first"
}
```

### POST /api/v1/inventory/orders

Proposed. Errors shown are illustrations.

Request body:

```json
{
  "item_ids": [
    "66666666-0000-4000-8000-000000000001"
  ],
  "supplier_id": "cccccccc-0000-4000-8000-000000000903",
  "confirmed": true
}
```

Success:

```json
{
  "order_id": "cccccccc-0000-4000-8000-000000000904",
  "status": "placed"
}
```

Error:

```json
{
  "error": "the supplier is unavailable"
}
```

Acting for another person adds `for_user_id` to the create and change calls. Restoring an archived location is built: `PATCH` it with `{"archived": false}`. Sharing to a chat belongs to the messaging stories.
