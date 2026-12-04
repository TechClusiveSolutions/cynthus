# ADR-015: Plan roles, private plans, access requests and recurrence

**Status:** Proposed (2026-12-04)
**Relates to:** ADR-008 (fewer, larger containers), ADR-010 Amendment 2 (roles and the privilege matrix), ADR-011
(soft deletes), ADR-013 (access requests and decisions), ADR-014 (per-segment storage), the meal plans design
(`docs/features/meal-plans.md`, issue 90) and the partner service list design (`docs/features/partner-service-list.md`,
decisions D9 and D10).

## Context

Meal plans are the first content in Cynthus that a user shares with other members of a workspace at a finer grain than
the workspace role. The owner asked that a user can share a plan, let others view, contribute to or manage it, and
make it private. Four rules in place today do not allow that:

- ADR-010 Amendment 2 says private content is readable only by its owner and a `super_admin`. A plan that the owner
  makes private but still shares with a few members breaks that rule.
- ADR-010 Amendment 2 gives each user one role per workspace. A plan role is narrower: it applies to one plan, and it
  can be above the holder's workspace role.
- ADR-013 has each service keep its own decision records. On 2026-11-25 the owner ruled that decisions are published as
  their own signals and cached for a short time, not stored by each service (partner service list, D9 and D10). The
  meal plans design was written before that ruling.
- Nothing describes recurring plans or what a recurring series copies.

Invitations, where the owner offers a role instead of a member asking for one, are their own story sequence after this
work (meal plans design, D11). This ADR keeps seams for them so they do not reopen it.

## Decision

### Plan roles

A plan has an owner and zero or more members with a plan role. The plan's owner is chosen at creation and defaults to
the caller. The four roles, from least to most:

- `viewer`
  - read the plan and its meals: yes
  - edit meals: no
  - edit settings: no
  - set visibility: no
- `contributor`
  - read: yes
  - edit meals: yes
  - edit settings: no
  - set visibility: no
- `admin`
  - read: yes
  - edit meals: yes
  - edit settings: yes
  - set visibility: no
- `manager`
  - read: yes
  - edit meals: yes
  - edit settings: yes
  - set visibility: yes

Settings are the plan's name, duration, frequency, recurrence and place. Visibility is `workspace` or `private`.

- **Delete is never a role's right.** Only the plan's owner, the workspace owner and a workspace `super_admin` delete
  a plan. Delete is a soft delete (ADR-011). A manager cannot delete.
- **A `super_admin`** of the workspace does everything the plan's owner can, except transfer ownership.
- **A workspace role alone gives no write access to another user's plan.** Every member of the workspace reads a plan
  with `workspace` visibility. Changing it needs a plan role, or being its owner, the workspace owner or a
  `super_admin`.
- **A plan role may exceed the holder's workspace role, for that plan only.** A workspace `viewer` may be a plan
  `manager`. This is deliberate: the plan's owner decides who works on their plan. The plan role never changes what the
  holder can do anywhere else.
- **Joining a workspace gives no right to create or change resources** beyond what the workspace role allows.
- A plan role is held by a member row with `user_id`, `role`, `status`, `source` and `granted_by`. In this work a role
  comes only from an allowed access request (`source` `access_request`).

### Private plans: an exception to ADR-010

A new plan has `workspace` visibility: every member of its workspace lists it and reads it, contents included. The
plan's owner, the workspace owner, a `super_admin` or a plan `manager` may set it to `private`.

A private plan is readable by its owner, the workspace owner, a workspace `super_admin` and the members who hold a
plan role on it. The workspace owner is included because the owner holds every privilege in their workspace (ADR-010);
the meal plans design's A4 named only the plan's owner, a `super_admin` and role holders. This is an exception to the
ADR-010 rule that private content is readable only by its owner and a
`super_admin`, and it applies to meal plans only. Someone who cannot read a private plan does not see it listed. Asked
for it by id, they get the same answer as for a plan that does not exist (404, `PlanNotFound`). A plan in another
workspace or a deleted plan answers the same way (ADR-010, as Inventory does today).

### Access requests

A member asks for a role on a plan they can read. The flow is ADR-013's, with the decisions published and cached rather
than stored:

1. The member asks for a role. The meal module records the request as resource state: a row in `meal.access_requests`
   with `id`, `plan_id`, `requestor_id`, `requested_role`, `status` (`pending`, `allowed`, `denied` or
   `expired`; it moves once from `pending` and never back), `expires_at`, `decided_by` and the seam columns
   `subject_type` and `subject_id`. The decision is
   `approved_conditionally`, answer reason `approval_required`, one condition `approval_granted`, expiring in **5 days**
   (ADR-013). It is published as `public.decision.event_request.approved_conditionally` and cached. The module
   publishes `public.meal.plan.access_requested` with the decision's event request id.
2. Someone allowed to answer allows or denies it. The answer is a reply request with its own decision: answer reason
   `approval_granted` or `approval_denied`. Allowing it creates the member row (`source` `access_request`,
   `granted_by` the person who answered) and sets the request to `allowed`. Denying it sets `denied`.
   `public.meal.plan.access_answered` follows.
3. Nobody answers within 5 days. The Scheduler publishes `internal.meal.plan.access_expiry_due` once a day. The meal
   module sets each pending request past `expires_at` to `expired` and publishes a decision `denied` with answer reason
   `expired`, then `public.meal.plan.access_answered` with status `expired`. A later answer is refused with 409
   `AccessRequestNotPending`.

Rules:

- **Who answers:** the plan's owner, the workspace owner and a `super_admin` may grant any plan role. A plan `manager`
  may grant up to `manager`. Nobody else answers. The rule is checked when the answer is made (ADR-013).
- **One open request per plan and user.** A second answers 409 `AccessRequestAlreadyOpen`. A request for a role the
  member already holds
  answers 409 `AccessAlreadyHeld`.
- **A role holder acting within their role** is decided `approved` with answer reason `access_permitted`, without a
  condition. An owner acting on their own plan is `approved` with `permitted`. Anyone else is `denied` with
  `insufficient_privileges` (403 `PlanForbidden`).
- **Changing and ending a role:** whoever may answer a request may change a member's role within the same grant rule
  (`public.meal.plan.access_changed`) or revoke it (`public.meal.plan.access_revoked`, reason `revoked`). A member may
  leave a plan (`access_revoked`, reason `left`). Access ends at once in each case.

### Decisions are signals, not meal tables

Schema `meal` keeps no `event_requests`, `decisions` or `decision_conditions` tables. This applies the owner's ruling of
2026-11-25 (partner service list, D10), which replaces ADR-013's line that other services keep their own records. The
status of the request is resource state in `meal.access_requests`, and it can always answer what is pending. Each
decision is published as its own `public.decision.event_request.*` signal and cached by `DecisionCache` (cynthus-shared
issue 188). Once the audit engine exists, the decision signal is the durable record. Auth keeps its own decision tables
for workspace access (ADR-013) until a later change moves them.

### Recurrence

- A plan has a recurrence: `none`, or `repeat` with an `until` date or a `count` of 1 to 100, never both. An `until`
  before the plan's start is refused (422, `InvalidRecurrence`).
- The plans of a series share a `series_id` and carry a `series_index`. Only one plan exists per
  `(series_id, series_index)`, so a repeated signal creates one plan.
- The Scheduler publishes `internal.meal.plan.recurrence_due` once a day. The meal module creates the next plan of a
  series 7 days before the current plan starts, and stops at `until` or `count`. The Scheduler never reads schema
  `meal`.
- The next plan copies duration, frequency and slots, visibility and place. It never copies members or access
  requests.
- A series edit changes this plan and the plans of the series that have not started. Deleting one plan leaves the
  others. Deleting the series deletes the plans that have not started.
- Today is the UTC date. Dates are stored as dates. No workspace time zone exists.

### Seams kept for invitations

The invitations sequence (issue 92) adds a second way to get a plan role and invitations to meals. So that it changes
the fewest places:

- A member row records `source` (`access_request` now, `invitation` later) and `granted_by`.
- `meal.access_requests` has generic `subject_type` and `subject_id` columns. The meal plan is one subject type.
- These signal names are reserved and not built: `public.meal.plan_invitation.sent`, `.answered` and `.cancelled`;
  `public.meal.meal_invitation.sent`, `.answered` and `.cancelled`.
- `PlanAccess.in_workspace` is the only function that compares workspace ids. A cross-workspace grant changes that one
  function, under its own reviewed exception.

### Who decides, and the token

- `PlanAccess` is the only place in the meal module that decides who may read, edit meals, edit settings, set
  visibility, answer a request or delete. Routes, handler and services ask it.
- A list or a response tells the caller their `my_role`: one of the four plan roles, `owner` for the plan's
  owner, or null; and `can_request_access`.
- The access token carries `workspace_owner_id` (meal plans design, D12), so the module knows the workspace owner
  without calling Auth (ADR-014). A token keeps the owner it was issued with until it expires or is reissued.
- Auth adds `meal:read` and `meal:write` to every role. The permission means "may call the meal API". The plan role
  decides what happens.

## Options considered

1. **Use the workspace role for plans (no plan roles).** Simple, but a member could only share with the whole
   workspace at the level of their workspace role, and the owner could not let one viewer manage one plan. Rejected.
2. **Plan roles capped by the workspace role.** Safer on paper, but the owner of a plan could not ask a workspace
   viewer to manage it. The owner confirmed that a plan role may exceed the workspace role (risk R4). Rejected.
3. **Private means owner and `super_admin` only (ADR-010 as written).** A private plan could not be shared at all, so
   "make it private" and "share it" could not both hold. Rejected for meal plans (risk R5).
4. **Store decisions in schema `meal` (the meal plans design before 2026-11-25).** Overruled by D10 of the partner
   service list design. The request status stays in the meal module because it is resource state, not a decision.
5. **This ADR.** Plan roles per plan, a private exception limited to role holders, decisions as signals, and
   recurrence created by the Scheduler's daily signal.

## Consequences

- The meal module gains `plan_members` and `access_requests` tables and the `PlanAccess` class. No decision tables.
- ADR-010's private-content rule has one written exception. Any other resource that wants the same needs its own ADR.
- The Scheduler gains two daily internal signals. The decision cache and the decision signals become dependencies of
  the meal module (cynthus-shared issues 186 to 188).
- A change of workspace owner is not seen by the meal module until the next token (risk R14).
- Invitations change `PlanAccess.in_workspace`, the member `source` and the reserved signals, and nothing in this ADR.

## Work plan (each its own issue and pull request)

1. This ADR, the Feature Registry and Signal Catalog entries, and the narrowed cynthus-core issue 130 (cynthus issue
   91).
2. Signals and payload fields (cynthus-shared issue 162). Model classes, `MealService` and the claim (cynthus-shared
   issue 163).
3. `meal:read`, `meal:write` and the `workspace_owner_id` value (cynthus-trust issue 86).
4. The `meal` module and plans (cynthus-core issue 252), templates (253), sharing and plan roles (254), access requests
   and expiry (255), recurring plans (256), and the end-to-end scenario (257).

## Not decided here

- Invitations, cross-workspace grants and a user lookup by email (issue 92).
- Transfer of plan or workspace ownership (ADR-010 leaves it open).
- Notifications to the plan's owner when a request arrives; the signal is the contract.
- Whether a denied request can be made again at once.
- Sharing templates, which have no roles in this work.

## Review triggers

- Another resource needs private content readable by people other than its owner and a `super_admin`.
- A plan role needs a right that is not on the list above, or delete becomes a role's right.
- The audit engine needs a decision that is not published as a signal.
- Invitations need more than the seams above.
