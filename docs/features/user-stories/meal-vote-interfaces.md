# Meal votes: signals and API

The interfaces behind the group vote stories of [User stories: meal planning](meal-planning.md): [Propose a group meal and start a vote](meal-planning.md#propose-a-group-meal-and-start-a-vote) (FT-MP-007), [Vote on a group meal](meal-planning.md#vote-on-a-group-meal) (FT-MP-008), [See live vote results](meal-planning.md#see-live-vote-results) (FT-MP-009) and [Let Astri settle a split vote](meal-planning.md#let-astri-settle-a-split-vote) (FT-MP-010). Part of cynthus issue 107, written under issue 108.

## How to read this document

- Built means a class in cynthus-shared v0.22.0 (`docs/cynthus/messaging/component/meal/vote.md` of that repository) and a row of the [Signal Catalog](../../signals/signal-catalog.md). Proposed means it exists nowhere yet. Groups (FT-GM) are a Phase 2 domain, so none of this can run before groups exist.
- Owner decision (2026-12-09): the meal service, `cynthus-meal`, in the Domain container owns votes. It stores them and publishes the vote facts. The Core API follows its usual pattern: a call publishes a request signal, acknowledges at once, and the answer arrives on the websocket `/ws/{correlation_id}`. The catalog still names `cynthus-core-api` as publisher of the vote facts; that goes to cynthus issue 121.
- Identifiers, dates and sentences in examples are illustrations. Error sentences are plain sentences that a page can show unchanged.
- Today is Wednesday 2026-12-09. The example group has five members: Jack, Jill, Sam, Pat and Rae.

## Findings that need a decision

- Decided: `cynthus-meal` owns votes, their ballots and their deadline, and publishes initiated, cast, resolved and closed_unresolved. The catalog names `cynthus-core-api` as publisher; that row is wrong and is added to cynthus issue 121.
- Decided (owner, 2026-12-10): the ballot is yes or no (thumbs up or down). `cynthus-chat` posts the proposal, the running tally and the result in the group conversation. `cynthus-worker` runs the voting deadline, so it detects a tie or too few votes and publishes `internal.meal.vote.stalemate_detected`. The catalog names `cynthus-analysis` as its publisher; that goes to cynthus issue 121.
- Proposed: when the deadline passes with a clear winner, the worker publishes `internal.meal.vote.deadline_reached` and `cynthus-meal` closes the vote with `resolved`.
- The vote calls need a request and an answer signal, which do not exist. Proposed: `public.meal.vote.requested` with an `operation` (`start`, `cast`, `get`, `list`), and `public.meal.vote.responded`, published by `cynthus-meal`, the same shape as `public.meal.plan.requested` and `.responded`
- The catalog and cynthus-shared disagree on consumers: for initiated, cast, resolved and auto_resolved the catalog lists `cynthus-audit` where cynthus-shared lists `cynthus-analysis` (cast has `cynthus-analysis` in both, and the catalog adds `cynthus-audit`). The matrix gives both. For cynthus issue 121.
- `internal.meal.vote.stalemate_detected` (published by `cynthus-analysis`, consumed by `cynthus-chat`) is in the catalog and has no class and no payload documentation in cynthus-shared.
- A stalemate on a Basic tier has no signal: `auto_resolved` is a Premium feature (FT-MP-010). Proposed: `public.meal.vote.closed_unresolved`, published by the vote owner, so notification can tell the group.
- The `cast` payload carries `current_tally` including a `pending` count but not who voted. The live results story needs who voted; the `get` answer and the live frames carry it, taken from the meal service's store, not from the bus.
- A changed vote publishes `cast` again with lifecycle action `updated`. The built class does not say whether a first vote is `created`; proposed: first vote `created`, later ones `updated`.
- Live results over a websocket are proposed as `/ws/meal-votes/{vote_id}`, held by the Core API. The existing Core API websocket is per correlation id and closes after one answer; this one stays open until the vote closes. The Core API reads the current result with the `get` operation, then relays `cast`, `resolved`, `auto_resolved` and `closed_unresolved` as `tally` and `closed` frames.

## Signals list

Built:

- `public.meal.vote.initiated`: a vote is opened for a group.
- `public.meal.vote.cast`: a member voted or changed their vote.
- `public.meal.vote.resolved`: the vote closed with a clear winner (majority or unanimous).
- `public.meal.vote.auto_resolved`: the vote closed in a stalemate and Astri chose (Premium tiers).

In the catalog, with no class:

- `internal.meal.vote.stalemate_detected`: the worker saw a tie or too little participation at the deadline.

Proposed:

- `public.meal.vote.closed_unresolved`: the vote closed in a stalemate and the group has no Premium tier.
- `internal.meal.vote.deadline_reached`: the voting deadline passed with a clear winner.
- `public.meal.vote.requested`: a client asks the meal service to start, change, read or list votes (operation `start`, `cast`, `get`, `list`).
- `public.meal.vote.responded`: the meal service answers a request, with the same correlation id.

## Producer and consumer matrix

By signal:

- `public.meal.vote.initiated`
  - Producer: cynthus-meal (catalog: cynthus-core-api).
  - Consumers: cynthus-messaging, cynthus-notification, cynthus-audit (catalog); cynthus-messaging, cynthus-notification, cynthus-analysis (cynthus-shared); cynthus-chat, cynthus-worker (owner decision).
- `public.meal.vote.cast`
  - Producer: cynthus-meal (catalog: cynthus-core-api).
  - Consumers: cynthus-analysis, cynthus-messaging, cynthus-audit (catalog); cynthus-analysis, cynthus-messaging (cynthus-shared); cynthus-chat, cynthus-worker (owner decision); cynthus-core-api (live results).
- `public.meal.vote.resolved`
  - Producer: cynthus-meal (catalog: cynthus-core-api).
  - Consumers: cynthus-chat, cynthus-notification, cynthus-audit (catalog); cynthus-chat, cynthus-notification, cynthus-analysis (cynthus-shared); cynthus-worker (owner decision); cynthus-core-api (live results).
- `public.meal.vote.auto_resolved`
  - Producer: cynthus-chat.
  - Consumers: cynthus-core-api, cynthus-notification, cynthus-audit (catalog); cynthus-core-api, cynthus-notification, cynthus-analysis (cynthus-shared); cynthus-meal (it must record the result); cynthus-worker (owner decision).
- `internal.meal.vote.stalemate_detected`
  - Producer: cynthus-worker (owner decision; catalog: cynthus-analysis).
  - Consumers: cynthus-chat; cynthus-meal (to close a vote without Astri).
- `internal.meal.vote.deadline_reached (proposed)`
  - Producer: cynthus-worker.
  - Consumers: cynthus-meal.
- `public.meal.vote.closed_unresolved (proposed)`
  - Producer: cynthus-meal.
  - Consumers: cynthus-notification, cynthus-messaging, cynthus-audit, cynthus-chat, cynthus-worker, cynthus-core-api (live results).
- `public.meal.vote.requested (proposed)`
  - Producer: cynthus-core-api.
  - Consumers: cynthus-meal.
- `public.meal.vote.responded (proposed)`
  - Producer: cynthus-meal.
  - Consumers: cynthus-core-api.

By service:

- `cynthus-meal`: produces initiated, cast, resolved, closed_unresolved, responded; consumes requested, auto_resolved, stalemate_detected, deadline_reached.
- `cynthus-core-api`: produces requested; consumes responded, cast, resolved, auto_resolved, closed_unresolved (live results).
- `cynthus-chat`: produces auto_resolved; consumes initiated, cast, resolved, closed_unresolved, stalemate_detected.
- `cynthus-worker`: produces stalemate_detected, deadline_reached; consumes initiated, cast, resolved, auto_resolved, closed_unresolved (to run and cancel the deadline).
- `cynthus-analysis`: produces nothing; consumes initiated, cast, resolved, auto_resolved (cynthus-shared).
- `cynthus-notification`: produces nothing; consumes initiated, resolved, auto_resolved, closed_unresolved.
- `cynthus-messaging`: produces nothing (cynthus-messaging is a library, not a service); consumes initiated, cast, closed_unresolved.
- `cynthus-audit`: produces nothing; consumes every public vote signal (catalog).

The `cynthus-messaging` entries come from the catalog and shared documents; the owner has said cynthus-messaging is a library of schemas and helpers, not a service, so these consumers need an owner (cynthus issue 121).

## Signal payload examples

Every public signal is an envelope with `event_id`, `event_type`, `lifecycle_action`, `correlation_id`, `organization_id`, `workspace_id`, `actor_id`, `timestamp` and a `payload`; every payload has `schema_version`, `observed_at` and `metadata`. A refused payload is not published.

### vote.initiated: success

```json
{
  "event_id": "00000001-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.initiated",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000001",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJAK",
  "timestamp": "2026-12-11T17:30:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T17:30:00.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "proposed_meal": "Chicken Stir Fry",
    "recipe_id": "rcp_01HXYZDEF",
    "expires_at": "2026-12-11T18:30:00.000000+00:00"
  }
}
```

### vote.initiated: refused payload (error)

Every field is required. This payload has no `expires_at` and is refused:

```json
{
  "payload": {
    "schema_version": 1,
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "proposed_meal": "Chicken Stir Fry",
    "recipe_id": "rcp_01HXYZDEF"
  }
}
```

### vote.cast: a first vote (success)

```json
{
  "event_id": "00000002-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.cast",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000002",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-11T17:35:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T17:35:00.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "vote": "yes",
    "current_tally": {
      "yes": 1,
      "no": 0,
      "pending": 4
    }
  }
}
```

### vote.cast: a changed vote (success)

```json
{
  "event_id": "00000003-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.cast",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000003",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZSAM",
  "timestamp": "2026-12-11T17:50:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T17:50:00.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "vote": "no",
    "current_tally": {
      "yes": 2,
      "no": 2,
      "pending": 1
    }
  }
}
```

### vote.cast: refused payload (error)

`vote` is `yes`, `no` or `pending`; `current_tally` is required. This payload is refused:

```json
{
  "payload": {
    "schema_version": 1,
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "vote": "maybe",
    "current_tally": {
      "yes": 1
    }
  }
}
```

### vote.resolved: success

```json
{
  "event_id": "00000004-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.resolved",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000004",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-meal",
  "timestamp": "2026-12-11T18:30:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T18:30:00.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "resolution": "Chicken Stir Fry",
    "recipe_id": "rcp_01HXYZDEF"
  }
}
```

### vote.auto_resolved: success

```json
{
  "event_id": "00000005-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.auto_resolved",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000005",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-chat",
  "timestamp": "2026-12-11T18:30:05.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T18:30:05.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "resolution": "Pasta with spinach",
    "recipe_id": "rcp_01HXYZPAS",
    "tiebreak_rationale": "Chosen because the spinach in the fridge expires tomorrow and the group rated pasta highest in the last month.",
    "resolved_by": "astri"
  }
}
```

### vote.auto_resolved: refused payload (error)

`tiebreak_rationale` and `resolved_by` are required, so the group can be told why. This payload is refused:

```json
{
  "payload": {
    "schema_version": 1,
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "resolution": "Pasta with spinach",
    "recipe_id": "rcp_01HXYZPAS"
  }
}
```

### deadline_reached (proposed): success

```json
{
  "event_id": "00000006-0000-0000-0000-000000000002",
  "event_type": "internal.meal.vote.deadline_reached",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000006",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-worker",
  "timestamp": "2026-12-11T18:30:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T18:30:00.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123"
  }
}
```

### stalemate_detected (in the catalog, payload proposed): success

```json
{
  "event_id": "00000006-0000-0000-0000-000000000001",
  "event_type": "internal.meal.vote.stalemate_detected",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000006",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-worker",
  "timestamp": "2026-12-11T18:30:01.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T18:30:01.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "reason": "tied",
    "tally": {
      "yes": 2,
      "no": 2,
      "pending": 1
    }
  }
}
```

### closed_unresolved (proposed): success

```json
{
  "event_id": "00000007-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.closed_unresolved",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000007",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-meal",
  "timestamp": "2026-12-11T18:30:01.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T18:30:01.000000+00:00",
    "metadata": {},
    "vote_id": "vote_01HXYZABC",
    "group_id": "grp_01HXYZ123",
    "reason": "tied",
    "tally": {
      "yes": 2,
      "no": 2,
      "pending": 1
    }
  }
}
```

### vote.requested (proposed): a member votes

```json
{
  "event_id": "00000008-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.requested",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-0000-0000-000000000008",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "usr_01HXYZJIL",
  "timestamp": "2026-12-11T17:35:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T17:35:00.000000+00:00",
    "metadata": {},
    "operation": "cast",
    "vote_id": "vote_01HXYZABC",
    "body": {
      "vote": "yes"
    }
  }
}
```

### vote.requested (proposed): refused payload (error)

`operation` must be `start`, `cast`, `get` or `list`. This payload is refused:

```json
{
  "payload": {
    "schema_version": 1,
    "operation": "delete",
    "vote_id": "vote_01HXYZABC"
  }
}
```

### vote.responded (proposed): success

```json
{
  "event_id": "00000009-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000009",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-meal",
  "timestamp": "2026-12-11T17:35:01.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T17:35:01.000000+00:00",
    "metadata": {},
    "operation": "cast",
    "status": 200,
    "result": {
      "id": "vote_01HXYZABC",
      "group_id": "grp_01HXYZ123",
      "proposed_meal": "Chicken Stir Fry",
      "recipe_id": "rcp_01HXYZDEF",
      "proposed_by": "usr_01HXYZJAK",
      "state": "open",
      "expires_at": "2026-12-11T18:30:00.000000+00:00",
      "tally": {
        "yes": 3,
        "no": 1,
        "pending": 1
      },
      "consensus_percent": 75,
      "voters": [
        {
          "user_id": "usr_01HXYZJAK",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZJIL",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZSAM",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZPAT",
          "vote": "no"
        },
        {
          "user_id": "usr_01HXYZRAE",
          "vote": "pending"
        }
      ],
      "my_vote": "yes"
    },
    "error": null
  }
}
```

### vote.responded (proposed): error

```json
{
  "event_id": "00000010-0000-0000-0000-000000000001",
  "event_type": "public.meal.vote.responded",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-0000-0000-000000000010",
  "organization_id": "org_01HXYZABC",
  "workspace_id": "ws_01HXYZ123",
  "actor_id": "svc_cynthus-meal",
  "timestamp": "2026-12-11T18:31:00.000000+00:00",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-11T18:31:00.000000+00:00",
    "metadata": {},
    "operation": "cast",
    "status": 409,
    "result": null,
    "error": {
      "name": "VoteClosed",
      "message": "That vote has closed."
    }
  }
}
```

## API requests and responses

Proposed, on the Core API pattern, because `cynthus-meal` owns votes: a call checks the token and the permission, publishes `public.meal.vote.requested` and acknowledges at once. The answer is the `public.meal.vote.responded` payload and arrives on the websocket `/ws/{correlation_id}` as one `final` frame. The live results socket below is the exception.

### Common behavior

- All calls need `Authorization: Bearer <token>`. The organization, workspace and identity come from the token.
- Reads need `meal:read`; starting and voting need `meal:write`.
- Only members of the group may see or answer its votes. A vote or a group the caller may not see is `VoteNotFound` or `GroupNotFound` (404), never forbidden.
- Every call is acknowledged at once with status 200: `{"correlation_id": "dddddddd-0000-0000-0000-000000000001", "status": "accepted"}`. The answer frame has `operation`, `status`, and `result` or `error` (`name` and `message`).
- The vote service is down: answer status 503, `MealServiceUnavailable`.

### Common errors

- No token or an invalid token: HTTP 401 at once, no acknowledgement.

```json
{
  "error": "Sign in to vote."
}
```

- A token without the permission: HTTP 403 at once.

```json
{
  "error": "Your account may not use meal votes."
}
```

- The body is not a JSON object: HTTP 422 at once.

```json
{
  "error": "the request body must be a JSON object"
}
```

- The caller has no workspace: answer frame, status 409.

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000101",
  "type": "final",
  "payload": {
    "operation": "start",
    "status": 409,
    "result": null,
    "error": {
      "name": "WorkspaceRequired",
      "message": "You need a workspace first. We can create one for you."
    }
  }
}
```

### Propose a meal and start a vote

- Story: [Propose a group meal and start a vote](meal-planning.md#propose-a-group-meal-and-start-a-vote)
- Call: `POST /api/v1/groups/{group_id}/meal-votes`
- Operation: `start`
- Permission: `meal:write`

Fields:

- `proposed_meal`: the meal name, 1 to 100 characters. Required.
- `recipe_id`: a recipe the caller can read. Required.
- `closes_in_minutes`: 5 to 1440; default 60.

Publishes `public.meal.vote.initiated`. A group of one closes at once with the proposer's yes.

Request example:

```json
{
  "proposed_meal": "Chicken Stir Fry",
  "recipe_id": "rcp_01HXYZDEF",
  "closes_in_minutes": 60
}
```

Acknowledgement: status 200, as in the common behavior. Answer frame on `/ws/{correlation_id}` (status 201):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000061",
  "type": "final",
  "payload": {
    "operation": "start",
    "status": 201,
    "result": {
      "id": "vote_01HXYZABC",
      "group_id": "grp_01HXYZ123",
      "proposed_meal": "Chicken Stir Fry",
      "recipe_id": "rcp_01HXYZDEF",
      "proposed_by": "usr_01HXYZJAK",
      "state": "open",
      "expires_at": "2026-12-11T18:30:00.000000+00:00",
      "tally": {
        "yes": 3,
        "no": 1,
        "pending": 1
      },
      "consensus_percent": 75,
      "voters": [
        {
          "user_id": "usr_01HXYZJAK",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZJIL",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZSAM",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZPAT",
          "vote": "no"
        },
        {
          "user_id": "usr_01HXYZRAE",
          "vote": "pending"
        }
      ],
      "my_vote": "yes"
    },
    "error": null
  }
}
```

Errors specific to this call, each an answer frame:

- Status 404, `GroupNotFound`: the group does not exist or the caller is not a member

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000070",
  "type": "final",
  "payload": {
    "operation": "start",
    "status": 404,
    "result": null,
    "error": {
      "name": "GroupNotFound",
      "message": "That group was not found."
    }
  }
}
```

- Status 422, `InvalidProposal`: the meal is empty or the closing time is out of range

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000071",
  "type": "final",
  "payload": {
    "operation": "start",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidProposal",
      "message": "The proposal is not valid: choose a meal and a closing time between 5 minutes and 24 hours from now."
    }
  }
}
```

- Status 409, `VoteAlreadyOpen`: the group already has an open vote for the same meal time

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000072",
  "type": "final",
  "payload": {
    "operation": "start",
    "status": 409,
    "result": null,
    "error": {
      "name": "VoteAlreadyOpen",
      "message": "This group already has an open vote for that meal time."
    }
  }
}
```

### Cast or change a vote

- Story: [Vote on a group meal](meal-planning.md#vote-on-a-group-meal)
- Call: `PUT /api/v1/meal-votes/{vote_id}/ballot`
- Operation: `cast`
- Permission: `meal:write`

Fields:

- `vote`: `yes` or `no`. Required. A second call replaces the first while the vote is open.

Publishes `public.meal.vote.cast` with the new tally. When every member has voted the same way the vote closes and `public.meal.vote.resolved` follows.

Request example:

```json
{
  "vote": "yes"
}
```

Acknowledgement: status 200, as in the common behavior. Answer frame on `/ws/{correlation_id}` (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000056",
  "type": "final",
  "payload": {
    "operation": "cast",
    "status": 200,
    "result": {
      "id": "vote_01HXYZABC",
      "group_id": "grp_01HXYZ123",
      "proposed_meal": "Chicken Stir Fry",
      "recipe_id": "rcp_01HXYZDEF",
      "proposed_by": "usr_01HXYZJAK",
      "state": "open",
      "expires_at": "2026-12-11T18:30:00.000000+00:00",
      "tally": {
        "yes": 3,
        "no": 1,
        "pending": 1
      },
      "consensus_percent": 75,
      "voters": [
        {
          "user_id": "usr_01HXYZJAK",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZJIL",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZSAM",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZPAT",
          "vote": "no"
        },
        {
          "user_id": "usr_01HXYZRAE",
          "vote": "pending"
        }
      ],
      "my_vote": "yes"
    },
    "error": null
  }
}
```

Errors specific to this call, each an answer frame:

- Status 404, `VoteNotFound`: the vote does not exist or the caller is not in the group

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000070",
  "type": "final",
  "payload": {
    "operation": "cast",
    "status": 404,
    "result": null,
    "error": {
      "name": "VoteNotFound",
      "message": "That vote was not found."
    }
  }
}
```

- Status 409, `VoteClosed`: the deadline passed or the vote already resolved

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000071",
  "type": "final",
  "payload": {
    "operation": "cast",
    "status": 409,
    "result": null,
    "error": {
      "name": "VoteClosed",
      "message": "That vote has closed."
    }
  }
}
```

- Status 422, `InvalidVote`: `vote` is missing or is not yes or no

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000072",
  "type": "final",
  "payload": {
    "operation": "cast",
    "status": 422,
    "result": null,
    "error": {
      "name": "InvalidVote",
      "message": "The vote is not valid: answer yes or no."
    }
  }
}
```

### Read a vote and its results

- Story: [See live vote results](meal-planning.md#see-live-vote-results)
- Call: `GET /api/v1/meal-votes/{vote_id}`
- Operation: `get`
- Permission: `meal:read`

`consensus_percent` is yes votes divided by votes cast, rounded down. `voters` says who voted and how, `pending` for those who have not. `state` is `open`, `resolved`, `auto_resolved` or `closed_unresolved`.

Request body: none.

Acknowledgement: status 200, as in the common behavior. Answer frame on `/ws/{correlation_id}` (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000043",
  "type": "final",
  "payload": {
    "operation": "get",
    "status": 200,
    "result": {
      "id": "vote_01HXYZABC",
      "group_id": "grp_01HXYZ123",
      "proposed_meal": "Chicken Stir Fry",
      "recipe_id": "rcp_01HXYZDEF",
      "proposed_by": "usr_01HXYZJAK",
      "state": "open",
      "expires_at": "2026-12-11T18:30:00.000000+00:00",
      "tally": {
        "yes": 3,
        "no": 1,
        "pending": 1
      },
      "consensus_percent": 75,
      "voters": [
        {
          "user_id": "usr_01HXYZJAK",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZJIL",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZSAM",
          "vote": "yes"
        },
        {
          "user_id": "usr_01HXYZPAT",
          "vote": "no"
        },
        {
          "user_id": "usr_01HXYZRAE",
          "vote": "pending"
        }
      ],
      "my_vote": "yes"
    },
    "error": null
  }
}
```

Errors specific to this call, each an answer frame:

- Status 404, `VoteNotFound`: the vote does not exist or the caller is not in the group

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000070",
  "type": "final",
  "payload": {
    "operation": "get",
    "status": 404,
    "result": null,
    "error": {
      "name": "VoteNotFound",
      "message": "That vote was not found."
    }
  }
}
```

### List a group's votes

- Story: [See live vote results](meal-planning.md#see-live-vote-results)
- Call: `GET /api/v1/groups/{group_id}/meal-votes?state=open`
- Operation: `list`
- Permission: `meal:read`

Fields:

- Query: `state` (`open` or `closed`), `limit` (1 to 100, default 25), `offset`.

Request body: none.

Acknowledgement: status 200, as in the common behavior. Answer frame on `/ws/{correlation_id}` (status 200):

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000020",
  "type": "final",
  "payload": {
    "operation": "list",
    "status": 200,
    "result": {
      "items": [
        {
          "id": "vote_01HXYZABC",
          "group_id": "grp_01HXYZ123",
          "proposed_meal": "Chicken Stir Fry",
          "recipe_id": "rcp_01HXYZDEF",
          "proposed_by": "usr_01HXYZJAK",
          "state": "open",
          "expires_at": "2026-12-11T18:30:00.000000+00:00",
          "tally": {
            "yes": 3,
            "no": 1,
            "pending": 1
          },
          "consensus_percent": 75,
          "voters": [
            {
              "user_id": "usr_01HXYZJAK",
              "vote": "yes"
            },
            {
              "user_id": "usr_01HXYZJIL",
              "vote": "yes"
            },
            {
              "user_id": "usr_01HXYZSAM",
              "vote": "yes"
            },
            {
              "user_id": "usr_01HXYZPAT",
              "vote": "no"
            },
            {
              "user_id": "usr_01HXYZRAE",
              "vote": "pending"
            }
          ],
          "my_vote": "yes"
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

Errors specific to this call, each an answer frame:

- Status 404, `GroupNotFound`: the group does not exist or the caller is not a member

```json
{
  "correlation_id": "dddddddd-0000-0000-0000-000000000070",
  "type": "final",
  "payload": {
    "operation": "list",
    "status": 404,
    "result": null,
    "error": {
      "name": "GroupNotFound",
      "message": "That group was not found."
    }
  }
}
```

### Live results

[See live vote results](meal-planning.md#see-live-vote-results). The page opens the websocket `/ws/meal-votes/{vote_id}` and sends `{"access_token": "<token>"}` as its first frame. The server sends the current result at once, then a `tally` frame on every vote, then one `closed` frame, and closes. Only members of the group are served; a token for anyone else closes the socket with code 1008, the same as a vote that does not exist.

A `tally` frame:

```json
{
  "type": "tally",
  "vote_id": "vote_01HXYZABC",
  "tally": {
    "yes": 3,
    "no": 1,
    "pending": 1
  },
  "consensus_percent": 75,
  "voters": [
    {
      "user_id": "usr_01HXYZJAK",
      "vote": "yes"
    },
    {
      "user_id": "usr_01HXYZJIL",
      "vote": "yes"
    },
    {
      "user_id": "usr_01HXYZSAM",
      "vote": "yes"
    },
    {
      "user_id": "usr_01HXYZPAT",
      "vote": "no"
    },
    {
      "user_id": "usr_01HXYZRAE",
      "vote": "pending"
    }
  ]
}
```

A `closed` frame, after Astri settled a split vote (the Premium path):

```json
{
  "type": "closed",
  "vote_id": "vote_01HXYZABC",
  "state": "auto_resolved",
  "resolution": "Pasta with spinach",
  "recipe_id": "rcp_01HXYZPAS",
  "resolved_by": "astri",
  "tiebreak_rationale": "Chosen because the spinach in the fridge expires tomorrow and the group rated pasta highest in the last month."
}
```

A `closed` frame for a stalemate without Astri (a Basic tier):

```json
{
  "type": "closed",
  "vote_id": "vote_01HXYZABC",
  "state": "closed_unresolved",
  "tally": {
    "yes": 2,
    "no": 2,
    "pending": 1
  },
  "message": "The vote ended in a tie. Talk it over and propose again."
}
```

Errors on the socket:

- The first frame does not arrive within 10 seconds, is not a JSON object with a string `access_token`, or holds an invalid token: the socket closes with code 1008.
- The vote is not found or the caller is not in the group: code 1008, with no detail, so a vote's existence is not shown.
- The connection drops: the page reconnects and reads the current result at once; a frame it missed is not replayed.

### Astri settles a stalemate (not an API call)

[Let Astri settle a split vote](meal-planning.md#let-astri-settle-a-split-vote). No call asks for this. At the deadline `cynthus-worker` publishes `internal.meal.vote.stalemate_detected` when the vote is tied or too few members voted. For a Premium tier `cynthus-chat` chooses and publishes `public.meal.vote.auto_resolved`; for any other tier `cynthus-meal` publishes `public.meal.vote.closed_unresolved`. The members see the result in the `closed` frame and in a notification. A call to the Premium path on a Basic tier would be `FeatureNotAvailable`:

```json
{
  "error": "That option is not part of your plan yet.",
  "name": "FeatureNotAvailable"
}
```

## What this document does not cover

- Groups, their membership and roles (FT-GM, Phase 2).
- Notification delivery and its settings.
- How `cynthus-chat` words its posts and how `cynthus-worker` schedules the deadline.
- How Astri weighs history and expiry dates; the story states only the outcome.
