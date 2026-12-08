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

### Two rules this ADR applies

The owner set these on 2026-12-04. They apply to meal plans here; recording them for the whole platform is an
ADR-010 amendment of its own.

1. **Owners hold every privilege, unless a rule says otherwise.** The owner of an object holds every privilege over it
   and over the parts it contains. The workspace owner therefore holds every privilege over the plans in their
   workspace, as the plan's owner does over the plan.
2. **Roles do not flow down.** A role on an object does not give a role on the separately owned objects inside it. A
   workspace role gives no plan role: a workspace `super_admin` or `admin` has no plan rights beyond any other member
   until a plan role is granted. A role on an object does cover the parts it contains: a plan role covers the plan's
   meals and slots.

Reading a plan with `workspace` visibility is visibility, not a role: every member of the workspace reads it.

### Plan permissions and roles

A plan has an owner and zero or more members with a plan role. The plan's owner is chosen at creation and defaults to
the caller. When the creator is not the owner, the creator is given `plan_manager` on the plan at creation (`source`
`creator`), so they keep access if the plan is made private. The same applies to templates. A plan role gives some of
four permissions:

- `read`: see the plan, its slots and its meals.
- `write`: change the content: add, change and remove meals, their recipe, time, place, status and notes.
- `manage`: change the settings: name, duration, frequency (slots), recurrence, place and visibility.
- `grant`: answer access requests and change or revoke members' roles, never above the granter's own role.

The five roles, from least to most:

- `plan_viewer`: read.
- `plan_contributor`: read and write.
- `plan_manager`: read, write and manage. Runs the plan for its owner; decides nothing about who joins.
- `plan_admin`: read, write, manage and grant, up to `plan_admin`.
- `plan_super_admin`: read, write, manage and grant, up to `plan_super_admin`.

Rules:

- **Delete and transfer belong to owners, never to a role.** Only the plan's owner and the workspace owner delete a
  plan or a series (a soft delete, ADR-011). Only the plan's owner transfers ownership, once ADR-010 decides how.
- **Every role is granted per plan**, `plan_admin` and `plan_super_admin` included. No workspace role grants one.
- **A plan role may exceed the holder's workspace role, for that plan only.** A workspace `viewer` may be a
  `plan_super_admin`. The plan role never changes what the holder can do anywhere else.
- **Joining a workspace gives no right to create or change resources** beyond what the workspace role allows.
- A plan role is held by a member row with `user_id`, `role`, `status`, `source` and `granted_by`. In this work a role
  comes from an allowed access request (`source` `access_request`) or from creating a plan for another owner (`source`
  `creator`).

### Private plans: an exception to ADR-010

A new plan has `workspace` visibility: every member of its workspace lists it and reads it, contents included. The
plan's owner, the workspace owner, and a member holding `manage` (`plan_manager`, `plan_admin`, `plan_super_admin`)
may set it to `private`.

A private plan is readable by its owner, the workspace owner (rule 1) and the members who hold a plan role on it. This
is an exception to the ADR-010 rule that private content is readable only by its owner and a `super_admin`, and it
applies to meal plans only. A workspace `super_admin` without a plan role does not read a private plan (rule 2).
Someone who cannot read a private plan does not see it listed. Asked for it by id, they get the same answer as for a
plan that does not exist (404, `PlanNotFound`). A plan in another workspace or a deleted plan answers the same way
(ADR-010, as Inventory does today).

### Access requests

A member asks for a role on a plan they can read. The flow is ADR-013's, with the decisions published and cached rather
than stored:

1. The member asks for a role. The meal module records the request as resource state: a row in `meal.access_requests`
   with `id`, `plan_id`, `requestor_id`, `requested_role`, `status` (`pending`, `allowed`, `denied` or `expired`; it
   moves once from `pending` and never back), `expires_at`, `decided_by` and the seam columns `subject_type` and
   `subject_id`. The decision is `approved_conditionally`, answer reason `approval_required`, one condition
   `approval_granted`, expiring in **5 days** (ADR-013). It is published as
   `public.decision.event_request.approved_conditionally` and cached. The module publishes
   `public.meal.plan.access_requested` with the decision's event request id.
2. Someone allowed to answer allows or denies it. The answer is a reply request with its own decision: answer reason
   `approval_granted` or `approval_denied`. Allowing it creates the member row (`source` `access_request`,
   `granted_by` the person who answered) and sets the request to `allowed`. Denying it sets `denied`.
   `public.meal.plan.access_answered` follows.
3. Nobody answers within 5 days. The Scheduler publishes `internal.meal.plan.access_expiry_due` once a day. The meal
   module sets each pending request past `expires_at` to `expired` and publishes a decision `denied` with answer reason
   `expired`, then `public.meal.plan.access_answered` with status `expired`. A later answer is refused with 409
   `AccessRequestNotPending`.

Rules:

- **Who answers:** the plan's owner and the workspace owner may grant any plan role. A `plan_super_admin` grants up
  to `plan_super_admin`, and a `plan_admin` up to `plan_admin`. Nobody else answers; a `plan_manager` does not. The
  rule is checked when the answer is made (ADR-013). A role above the answerer's own is refused with 403
  `PlanRoleNotGrantable`.
- **One open request per plan and user.** A second answers 409 `AccessRequestAlreadyOpen`. A request for a role the
  member already holds answers 409 `AccessAlreadyHeld`.
- **A role holder acting within their role** is decided `approved` with answer reason `access_permitted`, without a
  condition. An owner acting on their own plan is `approved` with `permitted`. Anyone else is `denied` with
  `insufficient_privileges` (403 `PlanForbidden`).
- **Changing and ending a role:** whoever may answer a request may change a member's role or revoke it, within the same
  grant rule, and only for a member whose role is not above their own (`public.meal.plan.access_changed`,
  `public.meal.plan.access_revoked` with reason `revoked`). A member may leave a plan (`access_revoked`, reason
  `left`). Access ends at once in each case.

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

- `PlanAccess` is the only place in the meal module that decides who may read, write, manage, grant or delete. Routes,
  handler and services ask it.
- A list or a response tells the caller their `my_role`: one of the five plan roles, `owner` for the plan's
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
4. **Three managing roles with the same rights (`plan_manager`, `plan_admin`, `plan_super_admin` all with read,
   write and manage).** Three names for one role. Rejected: `grant` separates them, and the grant ceiling separates
   `plan_admin` from `plan_super_admin`.
5. **A workspace `super_admin` acts on every plan.** Simpler for administration, but a workspace role would flow into
   plans, against rule 2. Rejected: every plan role, `plan_super_admin` included, is granted per plan.
6. **Store decisions in schema `meal` (the meal plans design before 2026-11-25).** Overruled by D10 of the partner
   service list design. The request status stays in the meal module because it is resource state, not a decision.
7. **This ADR.** Five plan roles granted per plan, owners above every role, a private exception limited to role holders,
   decisions as signals, and recurrence created by the Scheduler's daily signal.

## Consequences

- The meal module gains `plan_members` and `access_requests` tables and the `PlanAccess` class. No decision tables.
- A workspace `super_admin` loses the reach into plans that ADR-010 Amendment 2 gives it over workspace content;
  only the workspace owner keeps it (rule 1). Recording rules 1 and 2 for the whole platform is an ADR-010 amendment.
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

- A workspace `super_admin` needs to act on plans without a grant.
- Another resource needs private content readable by people other than its owner and a `super_admin`.
- A plan role needs a right that is not on the list above, or delete becomes a role's right.
- The audit engine needs a decision that is not published as a signal.
- Invitations need more than the seams above.

## Amendment 1 (2026-12-08): plans, schedules and meals replace recurrence

The owner decided on 2026-12-06 and 2026-12-08 that a meal plan has a start date, an end date and a cadence, holds
schedules, and that schedules hold meals (meal plans design, Revision 2026-12-08, cynthus issue 105).

- The recurrence rule of this ADR is withdrawn. A plan no longer repeats as a series that copies itself. The cadence and
  the dates repeat the plan, and the dates it produces are derived on request. No series, no copy and no Scheduler tick
  for recurrence. The two internal recurrence ticks named in cynthus-shared stay unused.
- Plan roles, private plans and access requests are unchanged. They cover the whole plan, including its schedules and
  meals. A schedule has no roles of its own.
- A schedule is in exactly one plan and a meal is in exactly one schedule.
- A custom cadence, custom configuration or span over 5 years is an advanced feature. It is refused with 403
  `FeatureNotAvailable` until entitlements exist (cynthus issue 95).
- The work plan above gains: S1 (issue 201), S2 (issue 202) and S4b (issue 260) replace the recurring plans slice
  (issue 256), which becomes the derived occurrences view.
