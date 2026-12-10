# Recipes: signals and API

The interfaces behind [User stories: recipe management](recipe-management.md). Part of cynthus issue 107, written under issue 109.

## How to read this document

- Built means code on the `dev` branch of cynthus-core and a class in cynthus-shared (`docs/cynthus/messaging/component/recipe/index.md` of that repository). Proposed means it exists nowhere yet. Catalog only means a row of the [Signal Catalog](../../signals/signal-catalog.md) with no class.
- Identifiers, dates and values in examples are illustrations. Jack owns the recipe; Jill is another member of the workspace.
- Error sentences from the recipe service are the built ones unless marked as illustrations. The 401 and 403 sentences given at once by the Core API are illustrations.
- The signals travel on the public topic. The caller's token goes in the `authorization` message property, never in the payload.

## Findings that need a decision

- Built recipe signals are named `public.recipe.recipe.*`; the catalog names `public.recipe.created`, `.updated` and `.deleted`, with a `library_id` the built payloads do not have. For cynthus issue 123.
- The catalog says search is a synchronous gRPC query and that imports run through `cynthus-worker`. Built: search is the list operation over signals, and the recipe service imports by itself. For issue 123.
- The catalog has FT-RM-006 to 011; the Feature Registry stops at FT-RM-005. For issue 123.
- A recipe answer is read on `/ws/{correlation_id}`, which today demands `inventory:read`. A caller with only recipe permissions cannot read their answer. This looks like a defect and needs an issue in cynthus-core.
- The registry fields difficulty, cost estimate and tags are not stored.
- Recipe libraries have no design. Everything about them here is proposed, including how today's workspace recipes would move into libraries.

- People outside a household or business belong to another organization. Sharing with them crosses the tenant boundary of ADR-010 and needs a design decision and an ADR before it is built.

## Signals list

Built:

- `public.recipe.recipe.requested`: the Core API asks for create, get, list, update, delete, import_url or import_image.
- `public.recipe.recipe.responded`: the answer.
- `public.recipe.recipe.created`, `.updated`, `.deleted`: facts after a change.

Class built, nothing publishes it yet:

- `public.meal.recipes.associated`: the full list of recipes of a meal.

Catalog only:

- `public.recipe.library.created`, `.updated`, `.deleted`
- `public.recipe.library.access_requested`, `.access_answered`, `.access_changed`, `.access_revoked` (proposed, not in the catalog; they mirror the meal plan signals)
- `audit.recipe.library.role_assigned`, `.role_revoked`
- `public.recipe.share.invited`, `.invitation_answered`, `.invitation_withdrawn`, `.access_requested`, `.access_answered` (proposed, not in the catalog)
- `public.recipe.import_batch.requested`, `.item_finished`, `.finished` (proposed, not in the catalog)
- `public.recipe.scaled`
- `public.recipe.substitution.requested`, `.suggested`
- `public.recipe.variant.saved`
- `internal.recipe.modification.clinically_suggested`
- `internal.recipe.pricing.updated`
- `internal.recipe.nutrition.enriched`
- `internal.recipe.scrape.url_submitted`, `.completed`
- `internal.recipe.import.url_submitted`, `.completed`, `.failed` and `internal.recipe.ocr.image_submitted`, `.completed`: not used by the built imports.

## Producer and consumer matrix

By signal:

- `public.recipe.recipe.requested`
  - Producer: cynthus-core-api.
  - Consumers: cynthus-recipe.
- `public.recipe.recipe.responded`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-core-api.
- `public.recipe.recipe.created`, `.updated`, `.deleted`
  - Producer: cynthus-recipe.
  - Consumers: none built; catalog: cynthus-core-api, cynthus-analysis (not deleted), cynthus-audit.
- `public.meal.recipes.associated`
  - Producer: cynthus-core-api in cynthus-shared; proposed cynthus-meal, which owns meals.
  - Consumers: cynthus-recipe, cynthus-analysis.
- `public.recipe.library.created`, `.updated`, `.deleted`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-audit.
- `public.recipe.library.access_requested`, `.access_answered`, `.access_changed`, `.access_revoked`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-session (notifications), cynthus-audit.
- `audit.recipe.library.role_assigned`, `.role_revoked`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-audit.
- `public.recipe.share.invited`, `.invitation_answered`, `.invitation_withdrawn`, `.access_requested`, `.access_answered`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-session (notifications), cynthus-worker (email), cynthus-audit.
- `public.recipe.import_batch.requested`
  - Producer: cynthus-core-api.
  - Consumers: cynthus-worker.
- `public.recipe.import_batch.item_finished`, `.finished`
  - Producer: cynthus-worker.
  - Consumers: cynthus-session (notifications), cynthus-audit.
- `public.recipe.scaled`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-core-api, cynthus-analysis, cynthus-audit.
- `public.recipe.substitution.requested`
  - Producer: cynthus-core-api.
  - Consumers: cynthus-chat, cynthus-audit.
- `public.recipe.substitution.suggested`
  - Producer: cynthus-chat.
  - Consumers: cynthus-recipe, cynthus-audit.
- `public.recipe.variant.saved`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-core-api, cynthus-audit.
- `internal.recipe.modification.clinically_suggested`
  - Producer: cynthus-chat.
  - Consumers: cynthus-recipe, cynthus-audit.
- `internal.recipe.pricing.updated`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-core-api.
- `internal.recipe.nutrition.enriched`
  - Producer: cynthus-worker.
  - Consumers: cynthus-recipe.
- `internal.recipe.scrape.url_submitted`
  - Producer: cynthus-recipe.
  - Consumers: cynthus-worker.
- `internal.recipe.scrape.completed`
  - Producer: cynthus-worker.
  - Consumers: cynthus-recipe.

By service:

- `cynthus-core-api`: produces requested and substitution.requested; consumes responded.
- `cynthus-recipe`: produces responded, the recipe facts, the library and role facts, scaled, variant.saved, pricing.updated and scrape.url_submitted; consumes requested, meal.recipes.associated, substitution.suggested, clinically_suggested, nutrition.enriched and scrape.completed.
- `cynthus-chat`: produces substitution.suggested and clinically_suggested; consumes substitution.requested.
- `cynthus-worker`: produces nutrition.enriched and scrape.completed; consumes scrape.url_submitted.
- `cynthus-analysis`: consumes recipe created and updated, scaled and meal.recipes.associated.
- `cynthus-audit`: consumes the recipe facts, library and role facts, scaled, substitution and variant signals.

## Signal payload examples

### requested: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000001",
  "event_type": "public.recipe.recipe.requested",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "create",
    "resource_id": null,
    "filters": {},
    "data": {
      "title": "Weeknight tacos",
      "servings": 4,
      "ingredients": [
        "1 lb ground beef",
        "8 corn tortillas"
      ],
      "steps": [
        "Brown the beef."
      ]
    }
  }
}
```

### requested: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000002",
    "event_type": "public.recipe.recipe.requested",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000002",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "operation": "copy",
      "resource_id": null,
      "filters": {},
      "data": {}
    }
  },
  "reason": "operation must be create, get, list, update, delete, import_url or import_image"
}
```

### responded: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000001",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "create",
    "status": 201,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "title": "Weeknight tacos",
      "description": "Quick tacos",
      "servings": 4,
      "prep_minutes": 10,
      "cook_minutes": 20,
      "total_minutes": 30,
      "author": null,
      "image_url": null,
      "source": "manual",
      "source_url": null,
      "source_name": null,
      "created_at": "2026-12-10T18:00:00+00:00",
      "updated_at": "2026-12-10T18:00:00+00:00",
      "ingredients": [
        {
          "text": "1 lb ground beef",
          "quantity": 1.0,
          "unit": "lb",
          "name": "ground beef"
        },
        {
          "text": "8 corn tortillas",
          "quantity": 8.0,
          "unit": null,
          "name": "corn tortillas"
        }
      ],
      "steps": [
        "Brown the beef.",
        "Warm the tortillas and fill them."
      ]
    },
    "error": null
  }
}
```

### responded: error

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000003",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000003",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000002",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "update",
    "status": 403,
    "result": null,
    "error": "only the owner of a recipe can change it"
  }
}
```

### created: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000001",
  "event_type": "public.recipe.recipe.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001",
    "source": "manual",
    "source_url": null
  }
}
```

### updated: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000004",
  "event_type": "public.recipe.recipe.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000004",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001",
    "changed": [
      "cook_minutes",
      "ingredients"
    ]
  }
}
```

### deleted: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000005",
  "event_type": "public.recipe.recipe.deleted",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000005",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001"
  }
}
```

### created: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000006",
    "event_type": "public.recipe.recipe.created",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000006",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "source": "manual"
    }
  },
  "reason": "recipe_id is required"
}
```

### meal.recipes.associated: success

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000007",
  "event_type": "public.meal.recipes.associated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000007",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "meal_id": "meal_01HXYZDEF",
    "recipe_ids": [
      "44444444-0000-4000-8000-000000000001"
    ]
  }
}
```

### meal.recipes.associated: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000008",
    "event_type": "public.meal.recipes.associated",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000008",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "recipe_ids": [
        "44444444-0000-4000-8000-000000000001"
      ]
    }
  },
  "reason": "meal_id is required"
}
```

### public.recipe.library.access_requested: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000020",
  "event_type": "public.recipe.library.access_requested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000020",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "requestor_id": "33333333-0000-4000-8000-000000000002",
    "requested_role": "contributor",
    "expires_at": "2026-12-15T18:00:00+00:00"
  }
}
```

### public.recipe.library.access_requested: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000020",
    "event_type": "public.recipe.library.access_requested",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000020",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "requestor_id": "33333333-0000-4000-8000-000000000002",
      "requested_role": "contributor",
      "expires_at": "2026-12-15T18:00:00+00:00"
    }
  },
  "reason": "library_id is required"
}
```

### public.recipe.library.access_answered: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000021",
  "event_type": "public.recipe.library.access_answered",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000021",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "requestor_id": "33333333-0000-4000-8000-000000000002",
    "status": "allowed",
    "role": "contributor"
  }
}
```

### public.recipe.library.access_answered: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000021",
    "event_type": "public.recipe.library.access_answered",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000021",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "requestor_id": "33333333-0000-4000-8000-000000000002",
      "status": "allowed",
      "role": "contributor"
    }
  },
  "reason": "library_id is required"
}
```

### public.recipe.library.access_changed: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000022",
  "event_type": "public.recipe.library.access_changed",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000022",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "viewer"
  }
}
```

### public.recipe.library.access_changed: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000022",
    "event_type": "public.recipe.library.access_changed",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000022",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "user_id": "33333333-0000-4000-8000-000000000002",
      "role": "viewer"
    }
  },
  "reason": "library_id is required"
}
```

### public.recipe.library.access_revoked: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000023",
  "event_type": "public.recipe.library.access_revoked",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000023",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "reason": "left"
  }
}
```

### public.recipe.library.access_revoked: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000023",
    "event_type": "public.recipe.library.access_revoked",
    "lifecycle_action": "deleted",
    "correlation_id": "cccccccc-0000-4000-8000-000000000023",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "user_id": "33333333-0000-4000-8000-000000000002",
      "reason": "left"
    }
  },
  "reason": "library_id is required"
}
```

### public.recipe.library.created: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000024",
  "event_type": "public.recipe.library.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000024",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001",
    "name": "Family dinners",
    "visibility": "private"
  }
}
```

### public.recipe.library.created: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000024",
    "event_type": "public.recipe.library.created",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000024",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "name": "Family dinners",
      "visibility": "private"
    }
  },
  "reason": "library_id is required"
}
```

### public.recipe.library.updated: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000025",
  "event_type": "public.recipe.library.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000025",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "changed": [
      "name"
    ]
  }
}
```

### public.recipe.library.updated: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000025",
    "event_type": "public.recipe.library.updated",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000025",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "changed": [
        "name"
      ]
    }
  },
  "reason": "library_id is required"
}
```

### public.recipe.library.deleted: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000026",
  "event_type": "public.recipe.library.deleted",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000026",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "recipe_count": 12
  }
}
```

### public.recipe.library.deleted: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000026",
    "event_type": "public.recipe.library.deleted",
    "lifecycle_action": "deleted",
    "correlation_id": "cccccccc-0000-4000-8000-000000000026",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "recipe_count": 12
    }
  },
  "reason": "library_id is required"
}
```

### audit.recipe.library.role_assigned: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000027",
  "event_type": "audit.recipe.library.role_assigned",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000027",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "contributor"
  }
}
```

### audit.recipe.library.role_assigned: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000027",
    "event_type": "audit.recipe.library.role_assigned",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000027",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "user_id": "33333333-0000-4000-8000-000000000002",
      "role": "contributor"
    }
  },
  "reason": "library_id is required"
}
```

### audit.recipe.library.role_revoked: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000028",
  "event_type": "audit.recipe.library.role_revoked",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000028",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "library_id": "55555555-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "contributor"
  }
}
```

### audit.recipe.library.role_revoked: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000028",
    "event_type": "audit.recipe.library.role_revoked",
    "lifecycle_action": "deleted",
    "correlation_id": "cccccccc-0000-4000-8000-000000000028",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "user_id": "33333333-0000-4000-8000-000000000002",
      "role": "contributor"
    }
  },
  "reason": "library_id is required"
}
```

### public.recipe.share.invited: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000029",
  "event_type": "public.recipe.share.invited",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000029",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "invitation_id": "77777777-0000-4000-8000-000000000001",
    "resource_type": "library",
    "resource_id": "55555555-0000-4000-8000-000000000001",
    "role": "contributor",
    "expires_at": "2026-12-15T18:00:00+00:00"
  }
}
```

### public.recipe.share.invited: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000029",
    "event_type": "public.recipe.share.invited",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000029",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "resource_type": "library",
      "resource_id": "55555555-0000-4000-8000-000000000001",
      "role": "contributor",
      "expires_at": "2026-12-15T18:00:00+00:00"
    }
  },
  "reason": "invitation_id is required"
}
```

### public.recipe.share.invitation_answered: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000030",
  "event_type": "public.recipe.share.invitation_answered",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000030",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "invitation_id": "77777777-0000-4000-8000-000000000001",
    "status": "accepted"
  }
}
```

### public.recipe.share.invitation_answered: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000030",
    "event_type": "public.recipe.share.invitation_answered",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000030",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "status": "accepted"
    }
  },
  "reason": "invitation_id is required"
}
```

### public.recipe.share.invitation_withdrawn: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000031",
  "event_type": "public.recipe.share.invitation_withdrawn",
  "lifecycle_action": "deleted",
  "correlation_id": "cccccccc-0000-4000-8000-000000000031",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "invitation_id": "77777777-0000-4000-8000-000000000001"
  }
}
```

### public.recipe.share.invitation_withdrawn: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000031",
    "event_type": "public.recipe.share.invitation_withdrawn",
    "lifecycle_action": "deleted",
    "correlation_id": "cccccccc-0000-4000-8000-000000000031",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1
    }
  },
  "reason": "invitation_id is required"
}
```

### public.recipe.share.access_requested: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000032",
  "event_type": "public.recipe.share.access_requested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000032",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "requestor_id": "33333333-0000-4000-8000-000000000002",
    "requested_role": "viewer"
  }
}
```

### public.recipe.share.access_requested: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000032",
    "event_type": "public.recipe.share.access_requested",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000032",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "requestor_id": "33333333-0000-4000-8000-000000000002",
      "requested_role": "viewer"
    }
  },
  "reason": "recipe_id is required"
}
```

### public.recipe.share.access_answered: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000033",
  "event_type": "public.recipe.share.access_answered",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000033",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "requestor_id": "33333333-0000-4000-8000-000000000002",
    "status": "allowed"
  }
}
```

### public.recipe.share.access_answered: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000033",
    "event_type": "public.recipe.share.access_answered",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000033",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "requestor_id": "33333333-0000-4000-8000-000000000002",
      "status": "allowed"
    }
  },
  "reason": "recipe_id is required"
}
```

### public.recipe.import_batch.requested: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000034",
  "event_type": "public.recipe.import_batch.requested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000034",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "batch_id": "88888888-0000-4000-8000-000000000001",
    "kind": "url",
    "item_count": 3
  }
}
```

### public.recipe.import_batch.requested: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000034",
    "event_type": "public.recipe.import_batch.requested",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000034",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "kind": "url",
      "item_count": 3
    }
  },
  "reason": "batch_id is required"
}
```

### public.recipe.import_batch.item_finished: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000035",
  "event_type": "public.recipe.import_batch.item_finished",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000035",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "batch_id": "88888888-0000-4000-8000-000000000001",
    "position": 1,
    "status": 201,
    "recipe_id": "44444444-0000-4000-8000-000000000001"
  }
}
```

### public.recipe.import_batch.item_finished: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000035",
    "event_type": "public.recipe.import_batch.item_finished",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000035",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "position": 1,
      "status": 201,
      "recipe_id": "44444444-0000-4000-8000-000000000001"
    }
  },
  "reason": "batch_id is required"
}
```

### public.recipe.import_batch.finished: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000036",
  "event_type": "public.recipe.import_batch.finished",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000036",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "batch_id": "88888888-0000-4000-8000-000000000001",
    "imported": 2,
    "already_saved": 0,
    "failed": 1
  }
}
```

### public.recipe.import_batch.finished: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000036",
    "event_type": "public.recipe.import_batch.finished",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000036",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "imported": 2,
      "already_saved": 0,
      "failed": 1
    }
  },
  "reason": "batch_id is required"
}
```

### public.recipe.scaled: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000037",
  "event_type": "public.recipe.scaled",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000037",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "base_servings": 4,
    "target_servings": 40
  }
}
```

### public.recipe.scaled: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000037",
    "event_type": "public.recipe.scaled",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000037",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "base_servings": 4,
      "target_servings": 40
    }
  },
  "reason": "recipe_id is required"
}
```

### public.recipe.substitution.requested: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000038",
  "event_type": "public.recipe.substitution.requested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000038",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "ingredient": "whole milk",
    "question": "What is dairy free?"
  }
}
```

### public.recipe.substitution.requested: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000038",
    "event_type": "public.recipe.substitution.requested",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000038",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "ingredient": "whole milk",
      "question": "What is dairy free?"
    }
  },
  "reason": "recipe_id is required"
}
```

### public.recipe.substitution.suggested: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000039",
  "event_type": "public.recipe.substitution.suggested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000039",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "ingredient": "whole milk",
    "suggestions": [
      {
        "substitute": "oat milk",
        "amount": "1 to 1",
        "technique_note": "Add a little cornstarch."
      }
    ]
  }
}
```

### public.recipe.substitution.suggested: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000039",
    "event_type": "public.recipe.substitution.suggested",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000039",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "ingredient": "whole milk",
      "suggestions": [
        {
          "substitute": "oat milk",
          "amount": "1 to 1",
          "technique_note": "Add a little cornstarch."
        }
      ]
    }
  },
  "reason": "recipe_id is required"
}
```

### public.recipe.variant.saved: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000040",
  "event_type": "public.recipe.variant.saved",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000040",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "variant_id": "44444444-0000-4000-8000-000000000002",
    "name": "Dairy-free"
  }
}
```

### public.recipe.variant.saved: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000040",
    "event_type": "public.recipe.variant.saved",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000040",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "variant_id": "44444444-0000-4000-8000-000000000002",
      "name": "Dairy-free"
    }
  },
  "reason": "recipe_id is required"
}
```

### internal.recipe.modification.clinically_suggested: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000041",
  "event_type": "internal.recipe.modification.clinically_suggested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000041",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "suggestion_count": 1
  }
}
```

### internal.recipe.modification.clinically_suggested: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000041",
    "event_type": "internal.recipe.modification.clinically_suggested",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000041",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "suggestion_count": 1
    }
  },
  "reason": "recipe_id is required"
}
```

### internal.recipe.pricing.updated: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000042",
  "event_type": "internal.recipe.pricing.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000042",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "cost_per_serving": "2.10",
    "currency": "USD"
  }
}
```

### internal.recipe.pricing.updated: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000042",
    "event_type": "internal.recipe.pricing.updated",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000042",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "cost_per_serving": "2.10",
      "currency": "USD"
    }
  },
  "reason": "recipe_id is required"
}
```

### internal.recipe.nutrition.enriched: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000043",
  "event_type": "internal.recipe.nutrition.enriched",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000043",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "recipe_id": "44444444-0000-4000-8000-000000000001",
    "per_serving": {
      "calories": 520,
      "protein_g": 32
    },
    "unmatched_ingredients": 0
  }
}
```

### internal.recipe.nutrition.enriched: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000043",
    "event_type": "internal.recipe.nutrition.enriched",
    "lifecycle_action": "updated",
    "correlation_id": "cccccccc-0000-4000-8000-000000000043",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "per_serving": {
        "calories": 520,
        "protein_g": 32
      },
      "unmatched_ingredients": 0
    }
  },
  "reason": "recipe_id is required"
}
```

### internal.recipe.scrape.url_submitted: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000044",
  "event_type": "internal.recipe.scrape.url_submitted",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000044",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "url": "https://blog.example.com/soup"
  }
}
```

### internal.recipe.scrape.url_submitted: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000044",
    "event_type": "internal.recipe.scrape.url_submitted",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000044",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1
    }
  },
  "reason": "url is required"
}
```

### internal.recipe.scrape.completed: success (proposed payload)

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000045",
  "event_type": "internal.recipe.scrape.completed",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000045",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "url": "https://blog.example.com/soup",
    "title": "Tomato soup",
    "ingredient_count": 8
  }
}
```

### internal.recipe.scrape.completed: refused payload (error)

```json
{
  "rejected": {
    "event_id": "eeeeeeee-0000-4000-8000-000000000045",
    "event_type": "internal.recipe.scrape.completed",
    "lifecycle_action": "created",
    "correlation_id": "cccccccc-0000-4000-8000-000000000045",
    "organization_id": "11111111-0000-4000-8000-000000000001",
    "workspace_id": "22222222-0000-4000-8000-000000000001",
    "actor_id": "33333333-0000-4000-8000-000000000001",
    "timestamp": "2026-12-10T18:00:00+00:00",
    "payload": {
      "schema_version": 1,
      "title": "Tomato soup",
      "ingredient_count": 8
    }
  },
  "reason": "url is required"
}
```

## API requests and responses

### Common behavior

Built calls check the token and the permission, publish `public.recipe.recipe.requested` and acknowledge at once:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000001",
  "status": "accepted"
}
```

The client then opens `/ws/{correlation_id}`, sends its token as the first frame, and receives the whole `responded` signal.

```json
{
  "access_token": "<token>"
}
```

### Common errors

These can answer any call and are shown once.

- No token or an invalid one: HTTP 401 at once.

```json
{
  "error": "Sign in to use recipes."
}
```

- A token without the permission: HTTP 403 at once.

```json
{
  "error": "Your account may not use recipes."
}
```

- A write whose body is not a JSON object: HTTP 422 at once.

```json
{
  "error": "the request body must be a JSON object"
}
```

- The answer does not arrive in time: the websocket says so and closes.

```json
{
  "status": "timeout",
  "correlation_id": "cccccccc-0000-4000-8000-000000000001"
}
```

- An unexpected failure: status 500 in the answer.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000009",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000009",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "get",
    "status": 500,
    "result": null,
    "error": "the request could not be carried out"
  }
}
```

### Add a recipe

Story: [Add a recipe by hand](recipe-management.md#add-a-recipe-by-hand). Call: `POST /api/v1/recipes`. Needs `recipe:write`.

Request:

```json
{
  "title": "Weeknight tacos",
  "servings": 4,
  "ingredients": [
    "1 lb ground beef",
    "8 corn tortillas"
  ],
  "steps": [
    "Brown the beef."
  ]
}
```

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000101",
  "status": "accepted"
}
```

Success, status 201:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000101",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000101",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "create",
    "status": 201,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "title": "Weeknight tacos",
      "description": "Quick tacos",
      "servings": 4,
      "prep_minutes": 10,
      "cook_minutes": 20,
      "total_minutes": 30,
      "author": null,
      "image_url": null,
      "source": "manual",
      "source_url": null,
      "source_name": null,
      "created_at": "2026-12-10T18:00:00+00:00",
      "updated_at": "2026-12-10T18:00:00+00:00",
      "ingredients": [
        {
          "text": "1 lb ground beef",
          "quantity": 1.0,
          "unit": "lb",
          "name": "ground beef"
        },
        {
          "text": "8 corn tortillas",
          "quantity": 8.0,
          "unit": null,
          "name": "corn tortillas"
        }
      ],
      "steps": [
        "Brown the beef.",
        "Warm the tortillas and fill them."
      ]
    },
    "error": null
  }
}
```

Error, status 422, the title is blank (sentence illustrative):

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000102",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000102",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "create",
    "status": 422,
    "result": null,
    "error": "title: must not be blank"
  }
}
```

Error, status 409, the source address is already used:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000103",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000103",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "create",
    "status": 409,
    "result": null,
    "error": "you already have a recipe from that address"
  }
}
```

### Get one recipe

Story: [Read a recipe](recipe-management.md#read-a-recipe). Call: `GET /api/v1/recipes/{recipe_id}`. Needs `recipe:read`.

Request:

No body.

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000104",
  "status": "accepted"
}
```

Success, status 200:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000104",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000104",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "get",
    "status": 200,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "title": "Weeknight tacos",
      "description": "Quick tacos",
      "servings": 4,
      "prep_minutes": 10,
      "cook_minutes": 20,
      "total_minutes": 30,
      "author": null,
      "image_url": null,
      "source": "manual",
      "source_url": null,
      "source_name": null,
      "created_at": "2026-12-10T18:00:00+00:00",
      "updated_at": "2026-12-10T18:00:00+00:00",
      "ingredients": [
        {
          "text": "1 lb ground beef",
          "quantity": 1.0,
          "unit": "lb",
          "name": "ground beef"
        },
        {
          "text": "8 corn tortillas",
          "quantity": 8.0,
          "unit": null,
          "name": "corn tortillas"
        }
      ],
      "steps": [
        "Brown the beef.",
        "Warm the tortillas and fill them."
      ]
    },
    "error": null
  }
}
```

Error, status 404, the recipe does not exist here:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000105",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000105",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "get",
    "status": 404,
    "result": null,
    "error": "recipe not found"
  }
}
```

### List recipes

Story: [List the recipes I can see](recipe-management.md#list-the-recipes-i-can-see). Call: `GET /api/v1/recipes?owner=me&limit=50`. Needs `recipe:read`. Query: `source`, `owner`, `limit`, `offset`.

Request:

No body.

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000106",
  "status": "accepted"
}
```

Success, status 200:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000106",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000106",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "list",
    "status": 200,
    "result": {
      "items": [
        {
          "id": "44444444-0000-4000-8000-000000000001",
          "owner_id": "33333333-0000-4000-8000-000000000001",
          "title": "Weeknight tacos",
          "description": "Quick tacos",
          "servings": 4,
          "prep_minutes": 10,
          "cook_minutes": 20,
          "total_minutes": 30,
          "author": null,
          "image_url": null,
          "source": "manual",
          "source_url": null,
          "source_name": null,
          "created_at": "2026-12-10T18:00:00+00:00",
          "updated_at": "2026-12-10T18:00:00+00:00"
        }
      ],
      "total": 1,
      "limit": 50,
      "offset": 0
    },
    "error": null
  }
}
```

Error, status 422, the limit is too high (sentence illustrative):

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000107",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000107",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "list",
    "status": 422,
    "result": null,
    "error": "limit: must be at most 200"
  }
}
```

### Search by title

Story: [Search recipes by title](recipe-management.md#search-recipes-by-title). Call: `GET /api/v1/recipes?q=taco`. Needs `recipe:read`.

Request:

No body.

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000108",
  "status": "accepted"
}
```

Success, status 200:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000108",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000108",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "list",
    "status": 200,
    "result": {
      "items": [
        {
          "id": "44444444-0000-4000-8000-000000000001",
          "owner_id": "33333333-0000-4000-8000-000000000001",
          "title": "Weeknight tacos",
          "description": "Quick tacos",
          "servings": 4,
          "prep_minutes": 10,
          "cook_minutes": 20,
          "total_minutes": 30,
          "author": null,
          "image_url": null,
          "source": "manual",
          "source_url": null,
          "source_name": null,
          "created_at": "2026-12-10T18:00:00+00:00",
          "updated_at": "2026-12-10T18:00:00+00:00"
        }
      ],
      "total": 1,
      "limit": 50,
      "offset": 0
    },
    "error": null
  }
}
```

Error, status 422, the words are too long (sentence illustrative):

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000109",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000109",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "list",
    "status": 422,
    "result": null,
    "error": "q: must be at most 150 characters"
  }
}
```

### Change a recipe

Story: [Change my recipe](recipe-management.md#change-my-recipe). Call: `PATCH /api/v1/recipes/{recipe_id}`. Needs `recipe:write`.

Request:

```json
{
  "cook_minutes": 25
}
```

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000110",
  "status": "accepted"
}
```

Success, status 200:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000110",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000110",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "update",
    "status": 200,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "title": "Weeknight tacos",
      "description": "Quick tacos",
      "servings": 4,
      "prep_minutes": 10,
      "cook_minutes": 25,
      "total_minutes": 30,
      "author": null,
      "image_url": null,
      "source": "manual",
      "source_url": null,
      "source_name": null,
      "created_at": "2026-12-10T18:00:00+00:00",
      "updated_at": "2026-12-10T18:00:00+00:00",
      "ingredients": [
        {
          "text": "1 lb ground beef",
          "quantity": 1.0,
          "unit": "lb",
          "name": "ground beef"
        },
        {
          "text": "8 corn tortillas",
          "quantity": 8.0,
          "unit": null,
          "name": "corn tortillas"
        }
      ],
      "steps": [
        "Brown the beef.",
        "Warm the tortillas and fill them."
      ]
    },
    "error": null
  }
}
```

Error, status 403, the caller is not the owner:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000111",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000111",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "update",
    "status": 403,
    "result": null,
    "error": "only the owner of a recipe can change it"
  }
}
```

Error, status 404, the recipe does not exist here:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000112",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000112",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "update",
    "status": 404,
    "result": null,
    "error": "recipe not found"
  }
}
```

### Delete a recipe

Story: [Delete my recipe](recipe-management.md#delete-my-recipe). Call: `DELETE /api/v1/recipes/{recipe_id}`. Needs `recipe:write`.

Request:

No body.

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000113",
  "status": "accepted"
}
```

Success, status 204:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000113",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000113",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Error, status 403, the caller is not the owner:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000114",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000114",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "delete",
    "status": 403,
    "result": null,
    "error": "only the owner of a recipe can change it"
  }
}
```

Error, status 404, the recipe does not exist here:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000115",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000115",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "delete",
    "status": 404,
    "result": null,
    "error": "recipe not found"
  }
}
```

### Import from a web page

Story: [Import a recipe from a web page](recipe-management.md#import-a-recipe-from-a-web-page). Call: `POST /api/v1/recipes/import/url`. Needs `recipe:write`.

Request:

```json
{
  "url": "https://recipes.example.com/tomato-soup"
}
```

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000116",
  "status": "accepted"
}
```

Success, status 201:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000116",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000116",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_url",
    "status": 201,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "title": "Tomato soup",
      "description": "Quick tacos",
      "servings": 4,
      "prep_minutes": 10,
      "cook_minutes": 20,
      "total_minutes": 30,
      "author": null,
      "image_url": null,
      "source": "web",
      "source_url": "https://recipes.example.com/tomato-soup",
      "source_name": "Example Recipes",
      "created_at": "2026-12-10T18:00:00+00:00",
      "updated_at": "2026-12-10T18:00:00+00:00",
      "ingredients": [
        {
          "text": "1 lb ground beef",
          "quantity": 1.0,
          "unit": "lb",
          "name": "ground beef"
        },
        {
          "text": "8 corn tortillas",
          "quantity": 8.0,
          "unit": null,
          "name": "corn tortillas"
        }
      ],
      "steps": [
        "Brown the beef.",
        "Warm the tortillas and fill them."
      ]
    },
    "error": null
  }
}
```

Error, status 422, the page has no recipe data:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000117",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000117",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_url",
    "status": 422,
    "result": null,
    "error": "No structured recipe was found on that page."
  }
}
```

Error, status 422, the address is private:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000118",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000118",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_url",
    "status": 422,
    "result": null,
    "error": "url: that address is not allowed"
  }
}
```

Error, status 422, the page redirects:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000119",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000119",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_url",
    "status": 422,
    "result": null,
    "error": "url: that page redirects elsewhere; please use the final address"
  }
}
```

Error, status 502, the site is slow:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000120",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000120",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_url",
    "status": 502,
    "result": null,
    "error": "The page took too long to respond."
  }
}
```

Error, status 409, it was imported before:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000121",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000121",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_url",
    "status": 409,
    "result": null,
    "error": "you already have a recipe from that address"
  }
}
```

### Import from a picture

Story: [Import a recipe from a picture](recipe-management.md#import-a-recipe-from-a-picture). Call: `POST /api/v1/recipes/import/image`. Needs `recipe:write`. Send `multipart/form-data` with the picture in `file`.

Request:

No body.

Acknowledgement:

```json
{
  "correlation_id": "cccccccc-0000-4000-8000-000000000122",
  "status": "accepted"
}
```

Success, status 201:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000122",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000122",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_image",
    "status": 201,
    "result": {
      "id": "44444444-0000-4000-8000-000000000001",
      "owner_id": "33333333-0000-4000-8000-000000000001",
      "title": "Gran's pancakes",
      "description": "Quick tacos",
      "servings": 4,
      "prep_minutes": 10,
      "cook_minutes": 20,
      "total_minutes": 30,
      "author": null,
      "image_url": null,
      "source": "image",
      "source_url": null,
      "source_name": "card.jpg",
      "created_at": "2026-12-10T18:00:00+00:00",
      "updated_at": "2026-12-10T18:00:00+00:00",
      "ingredients": [
        {
          "text": "1 lb ground beef",
          "quantity": 1.0,
          "unit": "lb",
          "name": "ground beef"
        },
        {
          "text": "8 corn tortillas",
          "quantity": 8.0,
          "unit": null,
          "name": "corn tortillas"
        }
      ],
      "steps": [
        "Brown the beef.",
        "Warm the tortillas and fill them."
      ]
    },
    "error": null
  }
}
```

Error, status 422, no headings are found:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000123",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000123",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_image",
    "status": 422,
    "result": null,
    "error": "no recipe could be read from that image"
  }
}
```

Error, status 404, more than two minutes passed:

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000124",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000124",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_image",
    "status": 404,
    "result": null,
    "error": "the upload was not found or has expired"
  }
}
```

Error, status 503, recognition is down (sentence illustrative):

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000125",
  "event_type": "public.recipe.recipe.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000125",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T18:00:00+00:00",
  "payload": {
    "schema_version": 1,
    "operation": "import_image",
    "status": 503,
    "result": null,
    "error": "Text recognition is not available."
  }
}
```

Refused at once, before any signal: HTTP 411, 413, 415 or 422, in this order of examples.

```json
{
  "error": "the upload must declare its length"
}
```

```json
{
  "error": "the picture must be at most 8 MB"
}
```

```json
{
  "error": "the picture must be a JPEG, PNG, GIF, BMP, TIFF or WebP file"
}
```

```json
{
  "error": "the picture must be sent in the \"file\" field"
}
```

## Proposed calls

None of these exists. They follow the same acknowledge and answer pattern, so each response below is the `payload` of the answer without its `operation`. Each needs new operations on a request signal.

### Create a recipe library

Story: [Create a recipe library](recipe-management.md#create-a-recipe-library). Call: `POST /api/v1/recipe-libraries`. Needs `recipe:write`.

Request:

```json
{
  "name": "Family dinners",
  "visibility": "private"
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "id": "55555555-0000-4000-8000-000000000001",
    "name": "Family dinners",
    "visibility": "private",
    "my_role": "administrator",
    "recipe_count": 0
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "You already have a library with that name."
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "Give the library a name."
}
```

### Give people roles on a library

Story: [Give people roles on a library](recipe-management.md#give-people-roles-on-a-library). Call: `PUT /api/v1/recipe-libraries/{library_id}/members/{user_id}`. Needs `recipe:write`.

Request:

```json
{
  "role": "contributor"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "contributor"
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "Only an administrator can change roles."
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "A library needs at least one administrator."
}
```

### Ask for access to a library

Story: [Ask for access to a library](recipe-management.md#ask-for-access-to-a-library). Call: `POST /api/v1/recipe-libraries/{library_id}/access-requests`. Needs `recipe:read`.

Request:

```json
{
  "role": "contributor",
  "message": "I would like to add my pierogi."
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "request_id": "66666666-0000-4000-8000-000000000001",
    "status": "pending",
    "requested_role": "contributor",
    "expires_at": "2026-12-15T18:00:00+00:00"
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "You already have a request waiting."
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "library not found"
}
```

Withdraw is `DELETE /api/v1/recipe-libraries/{library_id}/access-requests/{request_id}`.

Success:

```json
{
  "status": 204,
  "result": null,
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "This request is no longer waiting."
}
```

### Approve or reject an access request

Story: [Approve or reject an access request](recipe-management.md#approve-or-reject-an-access-request). Call: `POST /api/v1/recipe-libraries/{library_id}/access-requests/{request_id}/answer`. Needs `recipe:write`.

Request:

```json
{
  "answer": "allow",
  "role": "contributor"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "request_id": "66666666-0000-4000-8000-000000000001",
    "status": "allowed",
    "requested_role": "contributor",
    "expires_at": "2026-12-15T18:00:00+00:00"
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "This request is no longer waiting."
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "You cannot grant that role."
}
```

Reject:

```json
{
  "answer": "deny",
  "reason": "We are keeping this one small."
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "request_id": "66666666-0000-4000-8000-000000000001",
    "status": "denied",
    "requested_role": "contributor",
    "expires_at": "2026-12-15T18:00:00+00:00"
  },
  "error": null
}
```

### Change or revoke someone's access

Story: [Change or revoke someone's access](recipe-management.md#change-or-revoke-someones-access). Call: `PATCH /api/v1/recipe-libraries/{library_id}/members/{user_id}`. Needs `recipe:write`.

Request:

```json
{
  "role": "viewer"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "viewer"
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "A library needs at least one administrator."
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "You cannot change that person."
}
```

Revoke is `DELETE /api/v1/recipe-libraries/{library_id}/members/{user_id}`.

Success:

```json
{
  "status": 204,
  "result": null,
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "A library needs at least one administrator."
}
```

### Leave a library

Story: [Leave a library](recipe-management.md#leave-a-library). Call: `DELETE /api/v1/recipe-libraries/{library_id}/members/me`. Needs `recipe:read`.

Request:

No body.

Success:

```json
{
  "status": 204,
  "result": null,
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "A library needs at least one administrator."
}
```

### Change or delete a library

Story: [Change or delete a library](recipe-management.md#change-or-delete-a-library). Call: `PATCH /api/v1/recipe-libraries/{library_id}`. Needs `recipe:write`.

Request:

```json
{
  "name": "Weeknight dinners"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "id": "55555555-0000-4000-8000-000000000001",
    "name": "Weeknight dinners",
    "visibility": "private",
    "my_role": "administrator",
    "recipe_count": 0
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "Only an administrator can change this library."
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "library not found"
}
```

Delete is `DELETE /api/v1/recipe-libraries/{library_id}?confirm=true`.

Success:

```json
{
  "status": 204,
  "result": null,
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "Confirm that you want to delete this library."
}
```

### See my libraries

Story: [See my libraries](recipe-management.md#see-my-libraries). Call: `GET /api/v1/recipe-libraries`. Needs `recipe:read`.

Request:

No body.

Success:

```json
{
  "status": 200,
  "result": {
    "items": [
      {
        "id": "55555555-0000-4000-8000-000000000001",
        "name": "Family dinners",
        "visibility": "private",
        "my_role": "administrator",
        "recipe_count": 0
      }
    ],
    "total": 1
  },
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "limit: must be at most 200"
}
```

### Link recipes to a meal

Story: [Link recipes to a meal](recipe-management.md#link-recipes-to-a-meal). Call: `PUT /api/v1/meal-plans/{plan_id}/meals/{meal_id}/recipes`. Needs `meal:write`.

Request:

```json
{
  "recipe_ids": [
    "44444444-0000-4000-8000-000000000001"
  ]
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "meal_id": "meal_01HXYZDEF",
    "recipe_ids": [
      "44444444-0000-4000-8000-000000000001"
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "recipe not found"
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "You may not change this plan."
}
```

### Search by ingredients, time, cost and difficulty

Story: [Search by ingredients, time, cost and difficulty](recipe-management.md#search-by-ingredients-time-cost-and-difficulty). Call: `GET /api/v1/recipes?ingredient=chicken&max_total_minutes=30&difficulty=easy`. Needs `recipe:read`.

Request:

No body.

Success:

```json
{
  "status": 200,
  "result": {
    "items": [
      {
        "id": "44444444-0000-4000-8000-000000000001",
        "owner_id": "33333333-0000-4000-8000-000000000001",
        "title": "Weeknight tacos",
        "description": "Quick tacos",
        "servings": 4,
        "prep_minutes": 10,
        "cook_minutes": 20,
        "total_minutes": 30,
        "author": null,
        "image_url": null,
        "source": "manual",
        "source_url": null,
        "source_name": null,
        "created_at": "2026-12-10T18:00:00+00:00",
        "updated_at": "2026-12-10T18:00:00+00:00"
      }
    ],
    "total": 1,
    "limit": 50,
    "offset": 0
  },
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "difficulty: must be easy, medium or hard"
}
```

### Import a recipe from a blog without the story

Story: [Import a recipe from a blog without the story](recipe-management.md#import-a-recipe-from-a-blog-without-the-story). Call: `POST /api/v1/recipes/import/blog`. Needs `recipe:write`.

Request:

```json
{
  "url": "https://blog.example.com/soup"
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001",
    "title": "Tomato soup",
    "description": "Quick tacos",
    "servings": 4,
    "prep_minutes": 10,
    "cook_minutes": 20,
    "total_minutes": 30,
    "author": null,
    "image_url": null,
    "source": "web",
    "source_url": "https://recipes.example.com/tomato-soup",
    "source_name": "Example Recipes",
    "created_at": "2026-12-10T18:00:00+00:00",
    "updated_at": "2026-12-10T18:00:00+00:00",
    "ingredients": [
      {
        "text": "1 lb ground beef",
        "quantity": 1.0,
        "unit": "lb",
        "name": "ground beef"
      },
      {
        "text": "8 corn tortillas",
        "quantity": 8.0,
        "unit": null,
        "name": "corn tortillas"
      }
    ],
    "steps": [
      "Brown the beef.",
      "Warm the tortillas and fill them."
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "No recipe was found on that page."
}
```

### Get changes suggested for my health and preferences

Story: [Get changes suggested for my health and preferences](recipe-management.md#get-changes-suggested-for-my-health-and-preferences). Call: `POST /api/v1/recipes/{recipe_id}/suggestions`. Needs `recipe:write`.

Request:

```json
{}
```

Success:

```json
{
  "status": 200,
  "result": {
    "suggestions": [
      {
        "ingredient": "chicken stock",
        "substitute": "low-sodium stock",
        "reason": "Less salt."
      }
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "Turn on clinical consent to use this."
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "That option is not part of your plan yet."
}
```

### Ask for a substitute for one ingredient

Story: [Ask for a substitute for one ingredient](recipe-management.md#ask-for-a-substitute-for-one-ingredient). Call: `POST /api/v1/recipes/{recipe_id}/substitutions`. Needs `recipe:write`.

Request:

```json
{
  "ingredient": "whole milk"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "suggestions": [
      {
        "substitute": "oat milk",
        "amount": "1 to 1"
      }
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "That ingredient is not in this recipe."
}
```

### Save a changed recipe as a variant

Story: [Save a changed recipe as a variant](recipe-management.md#save-a-changed-recipe-as-a-variant). Call: `POST /api/v1/recipes/{recipe_id}/variants`. Needs `recipe:write`.

Request:

```json
{
  "name": "Dairy-free",
  "swaps": [
    {
      "from": "whole milk",
      "to": "oat milk"
    }
  ]
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001",
    "title": "Weeknight tacos (dairy-free)",
    "description": "Quick tacos",
    "servings": 4,
    "prep_minutes": 10,
    "cook_minutes": 20,
    "total_minutes": 30,
    "author": null,
    "image_url": null,
    "source": "manual",
    "source_url": null,
    "source_name": null,
    "created_at": "2026-12-10T18:00:00+00:00",
    "updated_at": "2026-12-10T18:00:00+00:00",
    "ingredients": [
      {
        "text": "1 lb ground beef",
        "quantity": 1.0,
        "unit": "lb",
        "name": "ground beef"
      },
      {
        "text": "8 corn tortillas",
        "quantity": 8.0,
        "unit": null,
        "name": "corn tortillas"
      }
    ],
    "steps": [
      "Brown the beef.",
      "Warm the tortillas and fill them."
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "You already have a variant with that name."
}
```

### Scale a recipe

Story: [Scale a recipe](recipe-management.md#scale-a-recipe). Call: `GET /api/v1/recipes/{recipe_id}/scaled?servings=40`. Needs `recipe:read`.

Request:

No body.

Success:

```json
{
  "status": 200,
  "result": {
    "servings": 40,
    "ingredients": [
      {
        "text": "10 lb ground beef",
        "quantity": 10,
        "unit": "lb",
        "name": "ground beef"
      }
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "This recipe does not say how many it serves."
}
```

### See the cost of a recipe

Story: [See the cost of a recipe](recipe-management.md#see-the-cost-of-a-recipe). Call: `GET /api/v1/recipes/{recipe_id}/cost`. Needs `recipe:read`.

Request:

No body.

Success:

```json
{
  "status": 200,
  "result": {
    "estimate": true,
    "total": "8.40",
    "per_serving": "2.10",
    "currency": "USD",
    "unpriced_lines": 0
  },
  "error": null
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "recipe not found"
}
```

### See nutrition information

Story: [See nutrition information](recipe-management.md#see-nutrition-information). Call: `GET /api/v1/recipes/{recipe_id}/nutrition`. Needs `recipe:read`.

Request:

No body.

Success:

```json
{
  "status": 200,
  "result": {
    "per_serving": {
      "calories": 520,
      "protein_g": 32,
      "fat_g": 24,
      "carbohydrates_g": 45
    },
    "complete": true,
    "allergens": [
      "gluten"
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "recipe not found"
}
```

## Acting on behalf of another person (proposed)

The caller stays the actor on every signal. `on_behalf_of` names the owner, and facts carry it too.

### Add and change recipes for another person as a contributor

Story: [Add and change recipes for another person as a contributor](recipe-management.md#add-and-change-recipes-for-another-person-as-a-contributor). Call: `POST /api/v1/recipes`. Needs `recipe:write`.

Request:

```json
{
  "on_behalf_of": "33333333-0000-4000-8000-000000000002",
  "title": "Pierogi"
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000002",
    "title": "Pierogi",
    "description": "Quick tacos",
    "servings": 4,
    "prep_minutes": 10,
    "cook_minutes": 20,
    "total_minutes": 30,
    "author": null,
    "image_url": null,
    "source": "manual",
    "source_url": null,
    "source_name": null,
    "created_at": "2026-12-10T18:00:00+00:00",
    "updated_at": "2026-12-10T18:00:00+00:00",
    "ingredients": [
      {
        "text": "1 lb ground beef",
        "quantity": 1.0,
        "unit": "lb",
        "name": "ground beef"
      },
      {
        "text": "8 corn tortillas",
        "quantity": 8.0,
        "unit": null,
        "name": "corn tortillas"
      }
    ],
    "steps": [
      "Brown the beef.",
      "Warm the tortillas and fill them."
    ],
    "entered_by": "33333333-0000-4000-8000-000000000001"
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "This person has not allowed you to act for them."
}
```

### Create and change libraries for another person

Story: [Create and change libraries for another person](recipe-management.md#create-and-change-libraries-for-another-person). Call: `POST /api/v1/recipe-libraries`. Needs `recipe:write`.

Request:

```json
{
  "on_behalf_of": "33333333-0000-4000-8000-000000000002",
  "name": "Mum's kitchen",
  "visibility": "private"
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "id": "55555555-0000-4000-8000-000000000001",
    "name": "Mum's kitchen",
    "visibility": "private",
    "my_role": "manager",
    "recipe_count": 0,
    "owner_id": "33333333-0000-4000-8000-000000000002"
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "You cannot create a library for another person."
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "That person is not in your workspace."
}
```

### Add and change recipes for another person as a manager or administrator

Story: [Add and change recipes for another person as a manager or administrator](recipe-management.md#add-and-change-recipes-for-another-person-as-a-manager-or-administrator). Call: `PATCH /api/v1/recipes/{recipe_id}`. Needs `recipe:write`.

Request:

```json
{
  "on_behalf_of": "33333333-0000-4000-8000-000000000002",
  "cook_minutes": 25,
  "reason": "Wrong time."
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000002",
    "title": "Weeknight tacos",
    "description": "Quick tacos",
    "servings": 4,
    "prep_minutes": 10,
    "cook_minutes": 25,
    "total_minutes": 30,
    "author": null,
    "image_url": null,
    "source": "manual",
    "source_url": null,
    "source_name": null,
    "created_at": "2026-12-10T18:00:00+00:00",
    "updated_at": "2026-12-10T18:00:00+00:00",
    "ingredients": [
      {
        "text": "1 lb ground beef",
        "quantity": 1.0,
        "unit": "lb",
        "name": "ground beef"
      },
      {
        "text": "8 corn tortillas",
        "quantity": 8.0,
        "unit": null,
        "name": "corn tortillas"
      }
    ],
    "steps": [
      "Brown the beef.",
      "Warm the tortillas and fill them."
    ],
    "changed_by": "33333333-0000-4000-8000-000000000001"
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "You do not manage the library this recipe is in."
}
```

### Change recipe and library settings for another person

Story: [Change recipe and library settings for another person](recipe-management.md#change-recipe-and-library-settings-for-another-person). Call: `PATCH /api/v1/recipe-libraries/{library_id}/settings`. Needs `recipe:write`.

Request:

```json
{
  "on_behalf_of": "33333333-0000-4000-8000-000000000002",
  "visibility": "private"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "id": "55555555-0000-4000-8000-000000000001",
    "name": "Family dinners",
    "visibility": "private",
    "my_role": "administrator",
    "recipe_count": 0,
    "owner_id": "33333333-0000-4000-8000-000000000002"
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "Only an administrator can change this setting."
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "A library needs at least one administrator."
}
```

## Invitations and recipe sharing (proposed)

An email address is sent only in the request and is never put on a signal.

### Invite someone to a library

Story: [Invite someone to a library](recipe-management.md#invite-someone-to-a-library). Call: `POST /api/v1/recipe-libraries/{library_id}/invitations`. Needs `recipe:write`.

Request:

```json
{
  "email": "ana@example.com",
  "role": "contributor"
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "invitation_id": "77777777-0000-4000-8000-000000000001",
    "role": "contributor",
    "state": "waiting",
    "expires_at": "2026-12-15T18:00:00+00:00"
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "An invitation is already waiting for that address."
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "You cannot grant that role."
}
```

### Accept or decline an invitation

Story: [Accept or decline an invitation](recipe-management.md#accept-or-decline-an-invitation). Call: `POST /api/v1/recipe-invitations/{invitation_id}/answer`. Needs `a signed-in user`.

Request:

```json
{
  "answer": "accept"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "invitation_id": "77777777-0000-4000-8000-000000000001",
    "role": "contributor",
    "state": "accepted",
    "expires_at": "2026-12-15T18:00:00+00:00"
  },
  "error": null
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "This invitation is no longer available."
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "This invitation is for a different address."
}
```

### Manage the invitations I have sent

Story: [Manage the invitations I have sent](recipe-management.md#manage-the-invitations-i-have-sent). Call: `GET /api/v1/recipe-libraries/{library_id}/invitations`. Needs `recipe:write`.

Request:

No body.

Success:

```json
{
  "status": 200,
  "result": {
    "items": [
      {
        "invitation_id": "77777777-0000-4000-8000-000000000001",
        "role": "contributor",
        "state": "waiting",
        "expires_at": "2026-12-15T18:00:00+00:00"
      }
    ],
    "total": 1
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "Only an administrator can see invitations."
}
```

Withdraw is `DELETE /api/v1/recipe-invitations/{invitation_id}` and resend is `POST /api/v1/recipe-invitations/{invitation_id}/resend`.

Success:

```json
{
  "status": 204,
  "result": null,
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "This invitation was already answered."
}
```

### Share a single recipe with someone

Story: [Share a single recipe with someone](recipe-management.md#share-a-single-recipe-with-someone). Call: `POST /api/v1/recipes/{recipe_id}/shares`. Needs `recipe:write`.

Request:

```json
{
  "user_id": "33333333-0000-4000-8000-000000000002",
  "role": "viewer"
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "viewer"
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "Only the owner can share this recipe."
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "recipe not found"
}
```

### Ask for access to a single recipe

Story: [Ask for access to a single recipe](recipe-management.md#ask-for-access-to-a-single-recipe). Call: `POST /api/v1/recipes/{recipe_id}/access-requests`. Needs `recipe:read`.

Request:

```json
{
  "role": "viewer"
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "request_id": "66666666-0000-4000-8000-000000000002",
    "status": "pending"
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "You already have a request waiting."
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "recipe not found"
}
```

Answer is `POST /api/v1/recipes/{recipe_id}/access-requests/{request_id}/answer`.

Request:

```json
{
  "answer": "allow"
}
```

Success:

```json
{
  "status": 200,
  "result": {
    "status": "allowed"
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "This request is no longer waiting."
}
```

## Batch and multiple page imports (proposed)

None of this exists. The worker runs a batch and asks the recipe service for one item at a time with the built import operations, passing the owner's authority; how it does that without storing the caller's token needs a design.

### Import several recipes from a list of web addresses

Story: [Import several recipes from a list of web addresses](recipe-management.md#import-several-recipes-from-a-list-of-web-addresses). Call: `POST /api/v1/recipes/import-batches`. Needs `recipe:write`.

Request:

```json
{
  "urls": [
    "https://recipes.example.com/a",
    "https://recipes.example.com/b"
  ]
}
```

Success:

```json
{
  "status": 202,
  "result": {
    "batch_id": "88888888-0000-4000-8000-000000000001",
    "state": "waiting",
    "total": 3,
    "imported": 0,
    "failed": 0
  },
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "A batch can hold at most 50 addresses."
}
```

### Import several pictures at once

Story: [Import several pictures at once](recipe-management.md#import-several-pictures-at-once). Call: `POST /api/v1/recipes/import-batches/pictures`. Needs `recipe:write`.

Request:

```json
{
  "files": [
    "card1.jpg",
    "card2.jpg"
  ]
}
```

Success:

```json
{
  "status": 202,
  "result": {
    "batch_id": "88888888-0000-4000-8000-000000000001",
    "state": "waiting",
    "total": 3,
    "imported": 0,
    "failed": 0
  },
  "error": null
}
```

Error:

```json
{
  "status": 413,
  "result": null,
  "error": "the picture must be at most 8 MB"
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "A batch can hold at most 20 pictures."
}
```

### Follow and finish a batch import

Story: [Follow and finish a batch import](recipe-management.md#follow-and-finish-a-batch-import). Call: `GET /api/v1/recipes/import-batches/{batch_id}`. Needs `recipe:read`.

Request:

No body.

Success:

```json
{
  "status": 200,
  "result": {
    "batch_id": "88888888-0000-4000-8000-000000000001",
    "state": "finished",
    "total": 3,
    "imported": 2,
    "failed": 1,
    "items": [
      {
        "position": 3,
        "state": "failed",
        "reason": "No structured recipe was found on that page."
      }
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "import not found"
}
```

Stop is `POST /api/v1/recipes/import-batches/{batch_id}/stop` and retry is `POST /api/v1/recipes/import-batches/{batch_id}/retry`.

Success:

```json
{
  "status": 200,
  "result": {
    "batch_id": "88888888-0000-4000-8000-000000000001",
    "state": "stopped",
    "total": 3,
    "imported": 0,
    "failed": 0
  },
  "error": null
}
```

Error:

```json
{
  "status": 409,
  "result": null,
  "error": "This import has already finished."
}
```

### Import one recipe from several pictures

Story: [Import one recipe from several pictures](recipe-management.md#import-one-recipe-from-several-pictures). Call: `POST /api/v1/recipes/import/images`. Needs `recipe:write`.

Request:

```json
{
  "files": [
    "front.jpg",
    "back.jpg"
  ]
}
```

Success:

```json
{
  "status": 201,
  "result": {
    "id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001",
    "title": "Gran's pancakes",
    "description": "Quick tacos",
    "servings": 4,
    "prep_minutes": 10,
    "cook_minutes": 20,
    "total_minutes": 30,
    "author": null,
    "image_url": null,
    "source": "image",
    "source_url": null,
    "source_name": "card.jpg",
    "created_at": "2026-12-10T18:00:00+00:00",
    "updated_at": "2026-12-10T18:00:00+00:00",
    "ingredients": [
      {
        "text": "1 lb ground beef",
        "quantity": 1.0,
        "unit": "lb",
        "name": "ground beef"
      },
      {
        "text": "8 corn tortillas",
        "quantity": 8.0,
        "unit": null,
        "name": "corn tortillas"
      }
    ],
    "steps": [
      "Brown the beef.",
      "Warm the tortillas and fill them."
    ]
  },
  "error": null
}
```

Error:

```json
{
  "status": 422,
  "result": null,
  "error": "no recipe could be read from that image"
}
```

### Check an imported recipe before relying on it

Story: [Check an imported recipe before relying on it](recipe-management.md#check-an-imported-recipe-before-relying-on-it). Call: `POST /api/v1/recipes/{recipe_id}/confirm`. Needs `recipe:write`.

Request:

```json
{}
```

Success:

```json
{
  "status": 200,
  "result": {
    "id": "44444444-0000-4000-8000-000000000001",
    "owner_id": "33333333-0000-4000-8000-000000000001",
    "title": "Gran's pancakes",
    "description": "Quick tacos",
    "servings": 4,
    "prep_minutes": 10,
    "cook_minutes": 20,
    "total_minutes": 30,
    "author": null,
    "image_url": null,
    "source": "image",
    "source_url": null,
    "source_name": "card.jpg",
    "created_at": "2026-12-10T18:00:00+00:00",
    "updated_at": "2026-12-10T18:00:00+00:00",
    "ingredients": [
      {
        "text": "1 lb ground beef",
        "quantity": 1.0,
        "unit": "lb",
        "name": "ground beef"
      },
      {
        "text": "8 corn tortillas",
        "quantity": 8.0,
        "unit": null,
        "name": "corn tortillas"
      }
    ],
    "steps": [
      "Brown the beef.",
      "Warm the tortillas and fill them."
    ],
    "needs_checking": false
  },
  "error": null
}
```

Error:

```json
{
  "status": 403,
  "result": null,
  "error": "Only the owner or a manager can confirm this recipe."
}
```

Error:

```json
{
  "status": 404,
  "result": null,
  "error": "recipe not found"
}
```

## What this document does not cover

- The design of recipe libraries and of entitlements.
- How Astri chooses a substitute.
