# Meal suggestion: signals and API

The interfaces behind the story [Ask Astri for a meal suggestion](meal-planning.md#ask-astri-for-a-meal-suggestion) (FT-MP-001), the story [Accept, reject or retry a meal suggestion](meal-planning.md#accept-reject-or-retry-a-meal-suggestion) (FT-MP-005), and, at the end, the stories for scheduled suggestions (FT-MP-002) and browsing meals (FT-MP-003). Part of cynthus issue 107, written under issue 108.

## How to read this document

- Signals marked built are classes in cynthus-shared v0.22.0 (`cynthus.messaging.component.meal`, documented in `docs/cynthus/messaging/component/meal/suggestion.md` of that repository) and rows of the [Signal Catalog](../../signals/signal-catalog.md).
- Items marked proposed do not exist anywhere yet. They are what the stories need, written so the owner can accept, change or drop them. Nothing proposed is in the Signal Catalog or the shared library.
- The suggestion API does not exist. It is proposed on the pattern the Core API already uses for recipes, shopping and plans: the call publishes a request signal and acknowledges at once, and the answer arrives on the websocket.
- Every identifier, date and message sentence in an example is an illustration. The error sentences are proposals and must stay plain sentences that a page can show unchanged.
- Today is Wednesday 2026-12-09 in the examples, so "Tuesday" is 2026-12-15.

## Findings that need a decision

- The Signal Catalog and `signal-list-by-service.md` name the rejection signal `public.meal.suggestion.denied`; cynthus-shared names it `public.meal.suggestion.rejected`. The stories say reject. This document uses `rejected` and proposes that the catalog be corrected.
- The catalog lists `cynthus-chat`, `cynthus-analysis` and `cynthus-audit` as consumers of accepted and denied; cynthus-shared lists `cynthus-analysis` for accepted and `cynthus-core-api` and `cynthus-analysis` for rejected. The matrix below gives both and marks the difference.
- The catalog lists `cynthus-core-api`, `cynthus-notification` and `cynthus-audit` as consumers of generated; cynthus-shared lists `cynthus-core-api`, `cynthus-analysis` and `cynthus-notification`.
- The built `requested` payload has `context_bundle_id`, `trigger` and `energy_level`. The story also needs the meal type and the day. The other criteria (time limit, preferences, free text) may hold personal text, so they travel in the context bundle, not on the bus. Proposed: two additive optional fields, `meal_type` and `meal_date`, at schema 2.
- "Try again" has no signal: a rejection records a rejected suggestion and a try again must not. Proposed: `public.meal.suggestion.retried`.
- "Ask the user for parameters" has no signal or API answer. Proposed: `public.meal.suggestion.clarification_requested`.
- A suggestion that cannot be produced (provider down, no candidates) has no signal. Proposed: `public.meal.suggestion.failed`.
- Decided by the owner (2026-12-09): the signals and the API stay as proposed; suggestions use the existing `meal:read` and `meal:write` permissions (no new permission); Astri streams the suggestion to the page in parts.
- The discrepancies above (denied and rejected, the consumer lists) go to cynthus issue 121 (reconcile documentation discrepancies); this document does not change the catalog.
- Streaming changes what the Core API does today: its websocket sends one answer and closes. A suggestion keeps the socket open for several frames. This is a Core API change that the plan for the suggestion service must include.

## The flow

1. I ask. The Core API checks my token and permission, mints a `context_bundle_id` and a `correlation_id`, assembles the bundle (profile snapshot, inventory snapshot, recipe candidates, request details) and publishes `public.meal.suggestion.requested`. It acknowledges with the correlation id.
2. The Core API forwards the full bundle to `cynthus-chat` over the private network (not on the bus).
3. `cynthus-chat` either produces a suggestion and publishes `public.meal.suggestion.generated`, or needs more information and publishes the proposed `clarification_requested`, or cannot produce one and publishes the proposed `failed`.
4. The answer reaches my page on the websocket under the same correlation id.
5. I answer. Accept publishes `accepted`. Reject publishes `rejected` and starts a new round. Try again publishes the proposed `retried` and starts a new round.

## Signals list

Built:

- `public.meal.suggestion.requested`: I asked, or the Scheduler triggered a scheduled suggestion.
- `public.meal.suggestion.generated`: Astri produced a suggestion.
- `public.meal.suggestion.accepted`: I accepted it.
- `public.meal.suggestion.rejected`: I rejected it, with or without a reason.

Proposed:

- `public.meal.suggestion.clarification_requested`: Astri needs parameters before it can suggest.
- `public.meal.suggestion.retried`: I asked for another suggestion without rejecting this one.
- `public.meal.suggestion.failed`: Astri could not produce a suggestion.

Related, belonging to the story [Subscribe to scheduled meal suggestions](meal-planning.md#subscribe-to-scheduled-meal-suggestions) (FT-MP-002); in the catalog, with no class and no payload documentation yet (proposed payloads are below):

- `internal.meal.suggestion_schedule.configured`: I set or changed my cadence.
- `internal.meal.suggestion_schedule.triggered`: the Scheduler fired a due suggestion.

Not a signal: browsing meals by category (FT-MP-003) is a synchronous read; its calls are at the end of this document.

## Producer and consumer matrix

By signal:

- `public.meal.suggestion.requested`
  - Producer: `cynthus-core-api`.
  - Consumers: `cynthus-chat` (catalog; cynthus-shared says the bundle reaches chat over the private network, not the bus) and `cynthus-audit`.
- `public.meal.suggestion.generated`
  - Producer: `cynthus-chat`.
  - Consumers: `cynthus-core-api`, `cynthus-notification`, `cynthus-audit` (catalog); `cynthus-core-api`, `cynthus-analysis`, `cynthus-notification` (cynthus-shared). Union to confirm: all four.
- `public.meal.suggestion.accepted`
  - Producer: `cynthus-core-api`.
  - Consumers: `cynthus-chat`, `cynthus-analysis`, `cynthus-audit` (catalog); `cynthus-analysis` (cynthus-shared).
- `public.meal.suggestion.rejected` (catalog name `denied`)
  - Producer: `cynthus-core-api`.
  - Consumers: `cynthus-chat`, `cynthus-analysis`, `cynthus-audit` (catalog); `cynthus-core-api` and `cynthus-analysis` (cynthus-shared).
- `public.meal.suggestion.clarification_requested` (proposed)
  - Producer: `cynthus-chat`.
  - Consumers: `cynthus-core-api`, `cynthus-audit`.
- `public.meal.suggestion.retried` (proposed)
  - Producer: `cynthus-core-api`.
  - Consumers: `cynthus-chat`, `cynthus-analysis`, `cynthus-audit`.
- `public.meal.suggestion.failed` (proposed)
  - Producer: `cynthus-chat`.
  - Consumers: `cynthus-core-api`, `cynthus-audit`.
- `internal.meal.suggestion_schedule.configured`
  - Producer: `cynthus-core-api`. Consumer: `cynthus-scheduler`.
- `internal.meal.suggestion_schedule.triggered`
  - Producer: `cynthus-scheduler`. Consumer: `cynthus-core-api`.

By service:

- `cynthus-core-api`
  - Produces: requested, accepted, rejected, retried (proposed), schedule configured.
  - Consumes: generated, clarification_requested (proposed), failed (proposed), schedule triggered, and for the rejected follow-up, rejected (cynthus-shared).
- `cynthus-chat`
  - Produces: generated, clarification_requested (proposed), failed (proposed).
  - Consumes: requested (catalog), accepted, rejected, retried (proposed).
- `cynthus-analysis`
  - Produces: nothing for suggestions.
  - Consumes: generated (cynthus-shared), accepted, rejected, retried (proposed).
- `cynthus-notification`
  - Consumes: generated.
- `cynthus-scheduler`
  - Produces: schedule triggered. Consumes: schedule configured.
- `cynthus-audit`
  - Consumes every public suggestion signal.

## Signal payload examples

Every public signal is an envelope with `event_id`, `event_type`, `lifecycle_action`, `correlation_id`, `organization_id`, `workspace_id`, `actor_id`, `timestamp` and a `payload`. Every payload has `schema_version`, `observed_at` (optional) and `metadata` (optional). The examples show the envelope in full; the matching built examples are in cynthus-shared.

### requested: on demand (success)

I asked for Tuesday lunch with a time limit. `energy_level` is my Energy Banker budget. The two fields `meal_type` and `meal_date` are proposed (schema 2); the time limit and my words are in the bundle, not here.

```json
{
  "event_id": "11111111-0000-0000-0000-000000000001",
  "event_type": "public.meal.suggestion.requested",
  "lifecycle_action": "created",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000001",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZDEF",
  "timestamp": "2026-12-09T14:32:00.000000+00:00",
  "payload": {
    "schema_version": 2,
    "observed_at": "2026-12-09T14:32:00.000000+00:00",
    "metadata": {"source": "web"},
    "context_bundle_id": "cb_01HXYZABC",
    "trigger": "on_demand",
    "energy_level": 4,
    "meal_type": "lunch",
    "meal_date": "2026-12-15"
  }
}
```

### requested: scheduled (success)

The Scheduler fired my weekly subscription. The actor is the user the subscription belongs to.

```json
{
  "event_id": "11111111-0000-0000-0000-000000000002",
  "event_type": "public.meal.suggestion.requested",
  "lifecycle_action": "created",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000002",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZDEF",
  "timestamp": "2026-12-13T18:00:00.000000+00:00",
  "payload": {
    "schema_version": 2,
    "observed_at": "2026-12-13T18:00:00.000000+00:00",
    "metadata": {},
    "context_bundle_id": "cb_01HXYZABD",
    "trigger": "scheduled",
    "energy_level": 6,
    "meal_type": "dinner",
    "meal_date": "2026-12-13"
  }
}
```

### requested: refused payload (error)

A payload is refused when `trigger` is not `on_demand` or `scheduled`, when `energy_level` is missing, or when `schema_version` is below 1. The producer receives a validation error and no signal is published. Example of a refused payload and the plain sentence the Core API logs and answers with status 422:

```json
{
  "payload": {
    "schema_version": 2,
    "context_bundle_id": "cb_01HXYZABC",
    "trigger": "whenever",
    "energy_level": 4
  }
}
```

```text
The suggestion request is not valid: trigger must be on_demand or scheduled.
```

### generated (success)

Chat produced one suggestion. The meal name, recipes, reason and total time are not on the bus; they are in `cynthus-intel-db` under `suggestion_id`.

```json
{
  "event_id": "22222222-0000-0000-0000-000000000002",
  "event_type": "public.meal.suggestion.generated",
  "lifecycle_action": "created",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000001",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-chat",
  "timestamp": "2026-12-09T14:32:01.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T14:32:01.000000+00:00",
    "metadata": {"model_version": "astri-v1.0"},
    "suggestion_id": "sug_01HXYZGHI",
    "context_bundle_id": "cb_01HXYZABC"
  }
}
```

### generated: a relaxed criterion (success with a note)

Nothing met every criterion, so Astri relaxed one and says so. The signal looks the same; the note lives in the stored suggestion and in the answer to the page, and `metadata` carries a non-personal flag for operations.

```json
{
  "event_id": "22222222-0000-0000-0000-000000000003",
  "event_type": "public.meal.suggestion.generated",
  "lifecycle_action": "created",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000003",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-chat",
  "timestamp": "2026-12-09T14:40:02.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T14:40:02.000000+00:00",
    "metadata": {"model_version": "astri-v1.0", "criteria_relaxed": 1},
    "suggestion_id": "sug_01HXYZGHJ",
    "context_bundle_id": "cb_01HXYZABE"
  }
}
```

### accepted (success)

I accepted the suggestion. The meal is cataloged for later suggestions by `cynthus-analysis`, which resolves the detail in `cynthus-intel-db`.

```json
{
  "event_id": "33333333-0000-0000-0000-000000000003",
  "event_type": "public.meal.suggestion.accepted",
  "lifecycle_action": "updated",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000001",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZDEF",
  "timestamp": "2026-12-09T14:33:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T14:33:00.000000+00:00",
    "metadata": {},
    "suggestion_id": "sug_01HXYZGHI",
    "context_bundle_id": "cb_01HXYZABC"
  }
}
```

### rejected: with a reason (success)

```json
{
  "event_id": "44444444-0000-0000-0000-000000000004",
  "event_type": "public.meal.suggestion.rejected",
  "lifecycle_action": "updated",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000001",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZDEF",
  "timestamp": "2026-12-09T14:32:45.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T14:32:45.000000+00:00",
    "metadata": {},
    "suggestion_id": "sug_01HXYZGHI",
    "context_bundle_id": "cb_01HXYZABC",
    "reason": "Had rice yesterday"
  }
}
```

### rejected: silent (success)

`reason` is null. This is the common case and consumers must accept it.

```json
{
  "event_id": "55555555-0000-0000-0000-000000000005",
  "event_type": "public.meal.suggestion.rejected",
  "lifecycle_action": "updated",
  "correlation_id": "bbbbbbbb-0000-0000-0000-000000000002",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZDEF",
  "timestamp": "2026-12-09T15:10:12.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T15:10:12.000000+00:00",
    "metadata": {},
    "suggestion_id": "sug_01HXYZJKL",
    "context_bundle_id": "cb_01HXYZDEF",
    "reason": null
  }
}
```

### clarification_requested (proposed)

Astri could not suggest without more information. `needed` names the parameters; the sentence Astri shows is stored with the round, not on the bus.

```json
{
  "event_id": "66666666-0000-0000-0000-000000000006",
  "event_type": "public.meal.suggestion.clarification_requested",
  "lifecycle_action": "created",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000004",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-chat",
  "timestamp": "2026-12-09T14:50:01.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T14:50:01.000000+00:00",
    "metadata": {},
    "context_bundle_id": "cb_01HXYZABF",
    "needed": ["food_type", "temperature"]
  }
}
```

### retried (proposed)

I asked for another suggestion without rejecting this one. No rejection is recorded.

```json
{
  "event_id": "77777777-0000-0000-0000-000000000007",
  "event_type": "public.meal.suggestion.retried",
  "lifecycle_action": "updated",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000001",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZDEF",
  "timestamp": "2026-12-09T14:32:30.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T14:32:30.000000+00:00",
    "metadata": {},
    "suggestion_id": "sug_01HXYZGHI",
    "context_bundle_id": "cb_01HXYZABC"
  }
}
```

### failed (proposed, error)

Chat could not produce a suggestion. `reason` is one of `provider_unavailable`, `no_candidates` and `constraints_unsatisfiable`. Nothing is stored for the suggestion, and the page gets a plain sentence.

```json
{
  "event_id": "88888888-0000-0000-0000-000000000008",
  "event_type": "public.meal.suggestion.failed",
  "lifecycle_action": "created",
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000005",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-chat",
  "timestamp": "2026-12-09T15:00:05.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T15:00:05.000000+00:00",
    "metadata": {},
    "context_bundle_id": "cb_01HXYZABG",
    "reason": "provider_unavailable"
  }
}
```

### Refused payloads for the answer signals (error)

`accepted`, `rejected` and `retried` are refused when `suggestion_id` or `context_bundle_id` is missing or empty, or when `schema_version` is below 1. A `rejected` with a `reason` that is not a string or text over the limit is also refused. No signal is published, and the API answers 422.

```json
{
  "payload": {
    "schema_version": 1,
    "context_bundle_id": "cb_01HXYZABC",
    "reason": 42
  }
}
```

```text
The answer is not valid: suggestion_id is required and reason must be text.
```

## API requests and responses

Proposed. All calls need `Authorization: Bearer <token>`. The caller's organization, workspace and identity come from the token, never from the body. Calls that ask, clarify or answer need `meal:write`; the read needs `meal:read`. A call answers the acknowledgement at once; the answer arrives on the websocket `/ws/{correlation_id}`: the client sends `{"access_token": "<token>"}` as the first frame and the API sends the answer, then closes. After 30 seconds without a first frame of the answer it sends a timeout frame.

A suggestion is streamed in parts. The socket stays open and carries these frames in order:

- `part` frames, each with a `sequence` number from 1 and a piece of text of the explanation or the method, so a screen reader can read it as it arrives. A part is never repeated and never changes an earlier part.
- One `final` frame, with the same shape as a plain answer: `operation`, `status`, and `result` or `error`. The socket closes after it.
- If the stream breaks, an `error` frame with status 503 closes it and the parts already sent are discarded by the page. A page that reloads reads the whole suggestion with the read call.
- A call that is not a suggestion (answer, read) sends only a `final` frame.

### Answer frame

The answer frame has the shape of the plan answers: `operation`, `status` (an HTTP-style code), and `result` on success or `error` on failure. An error has a name and a plain-sentence message.

### Request a suggestion

`POST /api/v1/meal-suggestions`

Body fields:

- `meal_type`: `breakfast`, `lunch`, `dinner` or `snack`. Required.
- `meal_date`: a date; default today.
- `energy_level`: 0 to 10; default the user's current Energy Banker value.
- `max_total_minutes`: 1 to 1440. Optional.
- `food_type`, `temperature` (`hot`, `warm` or `cold`): optional.
- `text`: my own words, up to 500 characters. Optional.

Example request:

```json
{
  "meal_type": "lunch",
  "meal_date": "2026-12-15",
  "energy_level": 4,
  "max_total_minutes": 20,
  "text": "I will have a full day, so I want something easy."
}
```

Acknowledgement (status 200):

```json
{"correlation_id": "aaaaaaaa-0000-0000-0000-000000000001", "status": "accepted"}
```

Frames on the websocket, success. Two parts, then the final frame (status 201):

```json
{"correlation_id": "aaaaaaaa-0000-0000-0000-000000000001", "type": "part", "sequence": 1, "text": "Chicken and rice bowl. Ready in 15 minutes, "}
```

```json
{"correlation_id": "aaaaaaaa-0000-0000-0000-000000000001", "type": "part", "sequence": 2, "text": "no allergens from your profile, and you have not had it in the last two weeks."}
```

The final frame:

```json
{
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000001",
  "type": "final",
  "payload": {
    "operation": "suggest",
    "status": 201,
    "result": {
      "suggestion_id": "sug_01HXYZGHI",
      "meal_type": "lunch",
      "meal_date": "2026-12-15",
      "name": "Chicken and rice bowl",
      "total_minutes": 15,
      "recipe_ids": ["rcp_01HXYZ111"],
      "reason": "Ready in 15 minutes, no allergens from your profile, and you have not had it in the last two weeks.",
      "criteria_relaxed": [],
      "actions": ["accept", "reject", "retry"]
    },
    "error": null
  }
}
```

Final frame, success with a relaxed criterion (status 201); its parts said the same in pieces:

```json
{
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000003",
  "type": "final",
  "payload": {
    "operation": "suggest",
    "status": 201,
    "result": {
      "suggestion_id": "sug_01HXYZGHJ",
      "meal_type": "lunch",
      "meal_date": "2026-12-15",
      "name": "Lentil soup",
      "total_minutes": 24,
      "recipe_ids": ["rcp_01HXYZ222"],
      "reason": "Nothing met every wish. This is 4 minutes over your 20 minute limit and is the closest safe match.",
      "criteria_relaxed": ["max_total_minutes"],
      "actions": ["accept", "reject", "retry"]
    },
    "error": null
  }
}
```

Final frame, Astri needs more information (status 200; no parts are sent):

```json
{
  "correlation_id": "aaaaaaaa-0000-0000-0000-000000000004",
  "type": "final",
  "payload": {
    "operation": "suggest",
    "status": 200,
    "result": {
      "clarification": {
        "needed": ["food_type", "temperature"],
        "message": "What kind of food do you want, and should it be hot, warm or cold?"
      }
    },
    "error": null
  }
}
```

Errors:

- No token or an invalid token: HTTP 401 at once, no acknowledgement.

  ```json
  {"error": "Sign in to ask Astri for a suggestion."}
  ```

- A token without the permission: HTTP 403 at once.

  ```json
  {"error": "Your account may not ask for meal suggestions."}
  ```

- The body is not a JSON object: HTTP 422 at once.

  ```json
  {"error": "the request body must be a JSON object"}
  ```

- A field is not valid (for example `meal_type` is `brunch`): acknowledged, then answered with status 422.

  ```json
  {
    "correlation_id": "aaaaaaaa-0000-0000-0000-000000000006",
    "payload": {
      "operation": "suggest",
      "status": 422,
      "result": null,
      "error": {"name": "InvalidSuggestionRequest", "message": "Choose breakfast, lunch, dinner or snack for the meal type."}
    }
  }
  ```

- The user has no workspace: status 409.

  ```json
  {
    "correlation_id": "aaaaaaaa-0000-0000-0000-000000000007",
    "payload": {
      "operation": "suggest",
      "status": 409,
      "result": null,
      "error": {"name": "WorkspaceRequired", "message": "You need a workspace first. We can create one for you."}
    }
  }
  ```

- Nothing can be suggested without breaking an allergy or a medical constraint: status 422, never a suggestion.

  ```json
  {
    "correlation_id": "aaaaaaaa-0000-0000-0000-000000000008",
    "payload": {
      "operation": "suggest",
      "status": 422,
      "result": null,
      "error": {"name": "NoSafeSuggestion", "message": "Astri could not find a safe meal for those wishes. Try loosening one of them."}
    }
  }
  ```

- Too many requests in a short time: status 429 (the limit is a setting; proposed 10 a minute for each user).

  ```json
  {
    "correlation_id": "aaaaaaaa-0000-0000-0000-000000000009",
    "payload": {
      "operation": "suggest",
      "status": 429,
      "result": null,
      "error": {"name": "TooManySuggestionRequests", "message": "Please wait a moment before asking again."}
    }
  }
  ```

- The language model provider is unavailable, before or during the stream: status 503, nothing stored, and any parts already sent are to be discarded.

  ```json
  {
    "correlation_id": "aaaaaaaa-0000-0000-0000-000000000010",
    "type": "error",
    "payload": {
      "operation": "suggest",
      "status": 503,
      "result": null,
      "error": {"name": "AstriUnavailable", "message": "Astri cannot make suggestions right now. Please try again in a few minutes."}
    }
  }
  ```

- No first frame in 30 seconds: the timeout frame.

  ```json
  {"status": "timeout", "correlation_id": "aaaaaaaa-0000-0000-0000-000000000011"}
  ```

### Give the parameters Astri asked for

`POST /api/v1/meal-suggestions/{correlation_id}/clarifications`

The body carries the parameters Astri named. A new round starts under the same correlation id. Request:

```json
{"food_type": "soup", "temperature": "hot"}
```

The acknowledgement and the answers are those of "Request a suggestion". Errors specific to this call:

- The round is unknown, belongs to another user, or is not waiting for parameters: status 404 (a round that belongs to someone else is also 404, never 403).

  ```json
  {
    "correlation_id": "aaaaaaaa-0000-0000-0000-000000000012",
    "payload": {
      "operation": "clarify",
      "status": 404,
      "result": null,
      "error": {"name": "SuggestionNotFound", "message": "That suggestion request was not found."}
    }
  }
  ```

- A parameter Astri did not ask for, or an invalid value: status 422 with the name `InvalidSuggestionRequest`.

### Accept, reject or retry

`POST /api/v1/meal-suggestions/{suggestion_id}/answer`

Body fields:

- `answer`: `accept`, `reject` or `retry`. Required.
- `reason`: text up to 200 characters; only with `reject`. Optional.
- `plan_id` and `schedule_id`: only with `accept`, to put the meal into a schedule of a plan at once. Optional.

Request, reject:

```json
{"answer": "reject", "reason": "Had rice yesterday"}
```

Acknowledgement (status 200):

```json
{"correlation_id": "bbbbbbbb-0000-0000-0000-000000000003", "status": "accepted"}
```

Answer, accepted (status 200):

```json
{
  "correlation_id": "bbbbbbbb-0000-0000-0000-000000000001",
  "payload": {
    "operation": "answer",
    "status": 200,
    "result": {"suggestion_id": "sug_01HXYZGHI", "state": "accepted", "cataloged": true, "next_suggestion": null},
    "error": null
  }
}
```

Answer, rejected (status 200): Astri starts the follow-up round, and its suggestion arrives as a new answer under a new correlation id that the result names.

```json
{
  "correlation_id": "bbbbbbbb-0000-0000-0000-000000000003",
  "payload": {
    "operation": "answer",
    "status": 200,
    "result": {
      "suggestion_id": "sug_01HXYZGHI",
      "state": "rejected",
      "cataloged": false,
      "next_suggestion": {"correlation_id": "bbbbbbbb-0000-0000-0000-000000000004"}
    },
    "error": null
  }
}
```

Answer, retried (status 200): the same as rejected, with `"state": "retried"` and no rejection recorded.

Errors:

- The suggestion is not found, or is another user's: status 404.

  ```json
  {
    "correlation_id": "bbbbbbbb-0000-0000-0000-000000000005",
    "payload": {
      "operation": "answer",
      "status": 404,
      "result": null,
      "error": {"name": "SuggestionNotFound", "message": "That suggestion was not found."}
    }
  }
  ```

- The suggestion was already answered: status 409. The first answer stands.

  ```json
  {
    "correlation_id": "bbbbbbbb-0000-0000-0000-000000000006",
    "payload": {
      "operation": "answer",
      "status": 409,
      "result": null,
      "error": {"name": "SuggestionAlreadyAnswered", "message": "You already answered this suggestion."}
    }
  }
  ```

- The suggestion expired because a newer one replaced it: status 409.

  ```json
  {
    "correlation_id": "bbbbbbbb-0000-0000-0000-000000000007",
    "payload": {
      "operation": "answer",
      "status": 409,
      "result": null,
      "error": {"name": "SuggestionExpired", "message": "This suggestion is out of date. Ask Astri again."}
    }
  }
  ```

- `answer` is missing or not one of the three, or `reason` is used with accept: status 422.

  ```json
  {
    "correlation_id": "bbbbbbbb-0000-0000-0000-000000000008",
    "payload": {
      "operation": "answer",
      "status": 422,
      "result": null,
      "error": {"name": "InvalidSuggestionAnswer", "message": "Answer with accept, reject or retry."}
    }
  }
  ```

- `plan_id` names a plan the user may not change: status 403 for a readable plan, 404 for a private plan the user cannot read. The suggestion stays unanswered.

  ```json
  {
    "correlation_id": "bbbbbbbb-0000-0000-0000-000000000009",
    "payload": {
      "operation": "answer",
      "status": 403,
      "result": null,
      "error": {"name": "PlanForbidden", "message": "You may not add meals to that plan."}
    }
  }
  ```

- HTTP 401, 403, 422 and the timeout frame are as for "Request a suggestion".

### Read one suggestion

`GET /api/v1/meal-suggestions/{suggestion_id}`

A read for a page that reloads or reconnects. It is acknowledged and answered like the others.

Answer, success (status 200):

```json
{
  "correlation_id": "cccccccc-0000-0000-0000-000000000001",
  "payload": {
    "operation": "get",
    "status": 200,
    "result": {
      "suggestion_id": "sug_01HXYZGHI",
      "state": "open",
      "meal_type": "lunch",
      "meal_date": "2026-12-15",
      "name": "Chicken and rice bowl",
      "total_minutes": 15,
      "reason": "Ready in 15 minutes, no allergens from your profile, and you have not had it in the last two weeks.",
      "actions": ["accept", "reject", "retry"]
    },
    "error": null
  }
}
```

Errors: status 404 `SuggestionNotFound` as above; HTTP 401 and 403 as above.

## Scheduled suggestions (FT-MP-002)

The story is [Subscribe to scheduled meal suggestions](meal-planning.md#subscribe-to-scheduled-meal-suggestions). The flow: I set a cadence; the Core API publishes `internal.meal.suggestion_schedule.configured`; `cynthus-scheduler` keeps the schedule; when one is due it publishes `internal.meal.suggestion_schedule.triggered`; the Core API assembles the bundle and publishes `public.meal.suggestion.requested` with `trigger` `scheduled`, and the rest is the flow above. The Scheduler never reads Astri's data and holds no profile or history (ADR-014).

The two signals are in the catalog and have no classes and no payload documentation in cynthus-shared. The payloads below are proposed.

### schedule.configured (proposed payload): success

```json
{
  "event_id": "00000031-0000-0000-0000-000000000001",
  "event_type": "internal.meal.suggestion_schedule.configured",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000031",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJAK",
  "timestamp": "2026-12-09T20:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-09T20:00:00.000000+00:00",
    "metadata": {},
    "subscription_id": "sub_01HXYZ777",
    "cadence": "weekly",
    "meal_type": "dinner",
    "day_of_week": "sun",
    "time_of_day": "18:00",
    "enabled": true
  }
}
```

### schedule.configured: turned off (success)

```json
{
  "event_id": "00000032-0000-0000-0000-000000000001",
  "event_type": "internal.meal.suggestion_schedule.configured",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000032",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJAK",
  "timestamp": "2027-01-09T20:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2027-01-09T20:00:00.000000+00:00",
    "metadata": {},
    "subscription_id": "sub_01HXYZ777",
    "cadence": "weekly",
    "meal_type": "dinner",
    "day_of_week": "sun",
    "time_of_day": "18:00",
    "enabled": false
  }
}
```

### schedule.configured: refused payload (error)

`cadence` is `login`, `daily`, `weekly` or `monthly`. This payload is refused:

```json
{
  "payload": {
    "schema_version": 1,
    "subscription_id": "sub_01HXYZ777",
    "cadence": "hourly",
    "meal_type": "dinner",
    "enabled": true
  }
}
```

### schedule.triggered: success

```json
{
  "event_id": "00000033-0000-0000-0000-000000000001",
  "event_type": "internal.meal.suggestion_schedule.triggered",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000033",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-scheduler",
  "timestamp": "2026-12-13T18:00:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-13T18:00:00.000000+00:00",
    "metadata": {},
    "subscription_id": "sub_01HXYZ777",
    "user_id": "usr_01HXYZJAK",
    "due_at": "2026-12-13T18:00:00.000000+00:00"
  }
}
```

### schedule.triggered: refused payload (error)

`subscription_id`, `user_id` and `due_at` are required. This payload has no `user_id`:

```json
{
  "payload": {
    "schema_version": 1,
    "subscription_id": "sub_01HXYZ777",
    "due_at": "2026-12-13T18:00:00.000000+00:00"
  }
}
```

### Subscription calls

Proposed. They use `meal:write` (change) and `meal:read` (read), are acknowledged at once and answered on the websocket as one `final` frame, like the other suggestion calls. A user has one subscription for each meal type; the second for the same meal type replaces the first.

#### Set the subscription

- Call: `PUT /api/v1/meal-suggestion-subscriptions/{meal_type}`
- Operation: `subscription_set`

Fields:

- `cadence`: `login`, `daily`, `weekly` or `monthly`. Required.
- `day_of_week`: `mon` to `sun`; only for weekly; default `sun`.
- `day_of_month`: 1 to 31; only for monthly; the last day of a shorter month is used.
- `time_of_day`: `HH:MM`, not for `login`; default `08:00`.

Request example:

```json
{
  "cadence": "weekly",
  "day_of_week": "sun",
  "time_of_day": "18:00"
}
```

Success (status 200; 201 when it is the first):

```json
{
  "correlation_id": "eeeeeeee-0000-0000-0000-000000000001",
  "type": "final",
  "payload": {
    "operation": "subscription_set",
    "status": 200,
    "result": {
      "id": "sub_01HXYZ777",
      "user_id": "usr_01HXYZJAK",
      "cadence": "weekly",
      "meal_type": "dinner",
      "day_of_week": "sun",
      "time_of_day": "18:00",
      "enabled": true,
      "next_due": "2026-12-13T18:00:00+00:00"
    },
    "error": null
  }
}
```

Errors specific to this call:

- Status 422, `InvalidSubscription`: the cadence is unknown, `day_of_week` is used with a daily cadence, or the time is not `HH:MM`.

```json
{
  "correlation_id": "eeeeeeee-0000-0000-0000-000000000002",
  "type": "final",
  "payload": {
    "operation": "subscription_set",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidSubscription",
      "message": "The subscription is not valid: choose login, daily, weekly or monthly, and a time such as 18:00."
    }
  }
}
```

- Status 409, `WorkspaceRequired`: the caller has no workspace (the common error of the suggestion calls).

```json
{
  "correlation_id": "eeeeeeee-0000-0000-0000-000000000003",
  "type": "final",
  "payload": {
    "operation": "subscription_set",
    "status": 409,
    "result": null,
    "error": {
      "name": "WorkspaceRequired",
      "message": "You need a workspace first. We can create one for you."
    }
  }
}
```

#### Read the subscriptions

- Call: `GET /api/v1/meal-suggestion-subscriptions`
- Operation: `subscription_list`

Request body: none. Success (status 200):

```json
{
  "correlation_id": "eeeeeeee-0000-0000-0000-000000000004",
  "type": "final",
  "payload": {
    "operation": "subscription_list",
    "status": 200,
    "result": {
      "items": [
        {
          "id": "sub_01HXYZ777",
          "user_id": "usr_01HXYZJAK",
          "cadence": "weekly",
          "meal_type": "dinner",
          "day_of_week": "sun",
          "time_of_day": "18:00",
          "enabled": true,
          "next_due": "2026-12-13T18:00:00+00:00"
        }
      ],
      "total": 1
    },
    "error": null
  }
}
```

A user with none gets `"items": []`. There is no error specific to this call.

#### Turn the subscription off

- Call: `DELETE /api/v1/meal-suggestion-subscriptions/{meal_type}`
- Operation: `subscription_delete`

Request body: none. Success (status 204):

```json
{
  "correlation_id": "eeeeeeee-0000-0000-0000-000000000005",
  "type": "final",
  "payload": {
    "operation": "subscription_delete",
    "status": 204,
    "result": null,
    "error": null
  }
}
```

Errors specific to this call:

- Status 404, `SubscriptionNotFound`: the user has no subscription for that meal type.

```json
{
  "correlation_id": "eeeeeeee-0000-0000-0000-000000000006",
  "type": "final",
  "payload": {
    "operation": "subscription_delete",
    "status": 404,
    "result": null,
    "error": {
      "name": "SubscriptionNotFound",
      "message": "You have no scheduled suggestions for that meal."
    }
  }
}
```

#### What the user sees when a scheduled suggestion is due

The suggestion is made as for an on-demand request with `trigger` `scheduled`, and delivered as a notice. A user who is offline gets only the newest one at their next sign-in. A user who was signed out when the subscription fired but has since lost their workspace gets nothing, and the subscription is kept. These are not API answers.

## Browse meals by category (FT-MP-003)

The story is [Browse meals by category](meal-planning.md#browse-meals-by-category). The catalog marks it a synchronous read with no signal, so there is nothing to publish. The calls below are proposed as direct HTTP answers with `meal:read`. Which service owns the meal catalog is open.

### List the categories

- Call: `GET /api/v1/meal-categories`

Request body: none. Success (status 200):

```json
{
  "items": [
    {
      "id": "breakfast",
      "name": "Breakfast",
      "meal_count": 42
    },
    {
      "id": "lunch",
      "name": "Lunch",
      "meal_count": 58
    },
    {
      "id": "dinner",
      "name": "Dinner",
      "meal_count": 120
    },
    {
      "id": "snack",
      "name": "Snack",
      "meal_count": 31
    },
    {
      "id": "italian",
      "name": "Italian",
      "meal_count": 37
    }
  ]
}
```

### List the meals of a category

- Call: `GET /api/v1/meal-categories/{category_id}/meals?limit=25&offset=0&hide_conflicts=true`

Query: `limit` (1 to 100, default 25), `offset`, and `hide_conflicts` (default true), which hides meals that conflict with the caller's allergies and medical profile and reports how many it hid. Success (status 200):

```json
{
  "category": {
    "id": "dinner",
    "name": "Dinner"
  },
  "items": [
    {
      "id": "meal_cat_01HXYZ900",
      "name": "Lasagna",
      "total_minutes": 75,
      "recipe_ids": [
        "rcp_01HXYZ901"
      ]
    },
    {
      "id": "meal_cat_01HXYZ902",
      "name": "Chicken stir fry",
      "total_minutes": 25,
      "recipe_ids": [
        "rcp_01HXYZDEF"
      ]
    }
  ],
  "total": 118,
  "hidden_by_profile": 2,
  "limit": 25,
  "offset": 0
}
```

An empty category answers status 200 with `"items": []` and `"total": 0`; the page says there are no meals yet in a plain sentence.

Errors:

- Status 404, `CategoryNotFound`: the category does not exist.

```json
{
  "error": "That category was not found.",
  "name": "CategoryNotFound"
}
```

- Status 422, `InvalidPaging`: `limit` is outside 1 to 100 or `offset` is negative.

```json
{
  "error": "Choose a page size from 1 to 100.",
  "name": "InvalidPaging"
}
```

- Status 503, `MealCatalogUnavailable`: the catalog cannot be reached.

```json
{
  "error": "Meals cannot be listed right now. Please try again in a few minutes.",
  "name": "MealCatalogUnavailable"
}
```

- HTTP 401 and 403 are as for the other calls.

## What this document does not cover

- The shape of the context bundle in `cynthus-intel-db`, which is private to the Intelligence services.
- The prompts and the model; the stories describe behavior only.
