# User stories: meal planning

Stories for the Meal Planning domain of the [Feature Registry](../feature-registry.md#domain-meal-planning): meals, meal schedules and meal plans. Part of cynthus issue 107, written under issue 108.

## How to read this document

- Stories are listed by title. Each is written from the intent of its feature in the registry and in the [meal plans design](../meal-plans.md) (Revision 2026-12-08); the code is read only to set the status.
- Every story has an example situation, prerequisites and assumptions, inputs, behavior, outputs and expected outcome, edge cases, and numbered acceptance criteria.
- Account types are those of the registry: Residential (user label User) and Commercial (user label Manager or Organization). Every meal planning feature is available to both. Roles inside a plan (owner, plan viewer, plan contributor, plan manager, plan admin, plan super admin) are named in each story.
- Status values: implemented (works in a running stack), in progress (partly built), planned (nothing built).

## Status basis

Checked on 2026-12-09 against the origin/dev branches.

- cynthus-shared v0.22.0 has the meal plan, schedule, member, access request and template classes, the plan and schedule events and the plan signals. This is a library; it gives no running feature.
- cynthus-core has no meal module yet. Its issues 252 (plans), 253 (templates), 254 (sharing and roles), 255 (access requests), 257 (tests) and 260 (schedules) are open; 256 (recurring plans) is superseded by revision 2.
- Nothing exists for suggestions, browsing by category or votes.
- So no story here is implemented. Stories whose model and signals are released are in progress; the rest are planned.
- The Feature Registry has not yet been updated for revision 2: FT-MP-016 still describes recurring series, which the design withdrew.

## Stories

### Suggestions and browsing

#### Ask Astri for a meal suggestion

- Feature: FT-MP-001
- Account types and role: Residential, Commercial (any member of a workspace)
- Status: planned
- Story: As a member of a workspace, I want the ability to ask Astri for a meal suggestion based on my energy level, food preferences, medical profile and a specified meal type, so that I get a meal I can actually make and eat.

Example: I say, "Astri, what should I eat for lunch on Tuesday? I will have a full day, so I want something easy, preferably under 20 minutes total time." Astri looks at my suggestion history, my meal history, and my medical and preference profiles. It offers one lunch, say a chicken and rice bowl ready in 15 minutes, and tells me why it fits. I can accept it, reject it or ask Astri to try again.

Prerequisites and assumptions:

- I am signed in. Astri accepts suggestion requests only from authenticated users.
- My workspace is known from my token; a user with no workspace is told to create one first (see the workspace story under Plans).
- My medical and preference profiles exist, or Astri knows it lacks them (see edge cases).
- Inventory is used when an inventory subscription exists (MI tiers) and ignored otherwise.

Inputs:

- Meal type: breakfast, lunch, dinner or snack (required).
- Day and time: a date such as Tuesday, or now (default now).
- Energy level or time available, for example a full day, or total time under 20 minutes (optional).
- Food preferences for this request, such as food type, or hot, warm or cold (optional).
- Free text, spoken or typed, that carries any of the above.

Behavior:

- Astri consults my suggestion history, my meal history, and my medical and preference profiles.
- Astri returns exactly one suggestion that meets every criterion given in the request.
- Astri does not offer a meal I rejected recently, and does not repeat my last meals of the same type unless nothing else fits.
- I respond with accept, reject or try again.
- If Astri lacks the information for an informed suggestion, it asks me for parameters first, such as food type or hot, warm or cold, and then suggests.

Outputs and expected outcome:

- One suggestion: meal name, meal type, total time, a short reason, and the recipe when one exists.
- A suggestion record that stores the request, the suggestion and my response.
- On accept, the suggestion is cataloged for future reference (see the accept, reject or retry story).

Edge cases:

- No criteria given beyond a meal type: Astri asks one question, or suggests from profile and history alone and says so.
- Criteria that cannot all be met, such as under 10 minutes and a roast: Astri says which criterion it relaxed or asks which to relax. It never silently drops an allergy or medical constraint.
- A medical or allergy conflict: the meal is never suggested, whatever else matches.
- No history yet (new user): Astri uses the profiles only and says that it has little history.
- Request from a signed-out user or an expired token: refused with a plain sentence, no suggestion made.
- The language model provider is unavailable: a plain sentence says so and nothing is stored.

Acceptance criteria:

1. Astri answers one suggestion for the meal type and day I name.
2. The suggestion meets every requested criterion, such as total time under 20 minutes.
3. The suggestion never contains an ingredient that my medical profile lists as an allergy or an intolerance.
4. Astri consults suggestion history, meal history, and the medical and preference profiles for every request.
5. A request without a valid sign-in is refused and nothing is stored.
6. When information is missing, Astri asks for parameters (food type, hot, warm or cold) before suggesting.
7. The answer says why the meal was chosen in a plain sentence.
8. I can accept, reject or try again, as often as I like.

Note: The signals, the producer and consumer matrix, the API requests and responses, and an example of each, with success and error cases, are in [Meal suggestion: signals and API](meal-suggestion-interfaces.md). The API and three of the signals there are proposed, not built.

#### Subscribe to scheduled meal suggestions

- Feature: FT-MP-002
- Account types and role: Residential, Commercial (any member)
- Status: planned
- Story: As a member, I want Astri to send me meal suggestions at login, daily, weekly or monthly, so that I do not have to remember to ask.

Example: On Sunday evening I set a weekly subscription for dinner suggestions. Each Sunday at 18:00 Astri sends me a dinner idea for the coming week, built from my profiles and what I accepted before. I turn it off after a month because I now use plans.

Prerequisites and assumptions:

- I am signed in and have a workspace.
- Delivery uses the notification channel; notification settings per user are a later plan, so the first delivery channel is the in-app notice.
- The Scheduler fires the subscription; it never reads Astri's data (segment isolation, ADR-014).

Inputs:

- Cadence: at login, daily, weekly or monthly (one at a time).
- Meal type for the suggestion (default dinner).
- Time of day for daily, weekly and monthly (default 08:00); day of week or month for weekly and monthly.

Behavior:

- Astri produces one suggestion at each due time and delivers it to me.
- At login, Astri suggests once per sign-in, not on token refresh.
- I can change the cadence or turn it off at any time; the change applies from the next due time.
- Each delivered suggestion can be accepted, rejected or retried.

Outputs and expected outcome:

- A notice with the suggestion, delivered at the chosen cadence.
- A stored subscription I can read back and change.

Edge cases:

- I am offline at the due time: the suggestion waits and shows at my next sign-in; missed ones are not stacked, only the newest shows.
- A monthly subscription on the 31st: the suggestion is sent on the last day of shorter months.
- I have no workspace: no subscription can be made, and I get the workspace message.
- Two subscriptions of the same cadence and meal type: the second replaces the first, and I am told.

Acceptance criteria:

1. I choose one cadence: at login, daily, weekly or monthly.
2. I can change or turn off the subscription at any time, and the change applies to the next suggestion.
3. A suggestion arrives at each due time without my asking.
4. A suggestion missed while I was away is shown once, as the newest only.
5. Each suggestion can be accepted, rejected or retried.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal suggestion: signals and API](meal-suggestion-interfaces.md).

#### Browse meals by category

- Feature: FT-MP-003
- Account types and role: Residential, Commercial (any member)
- Status: planned
- Story: As a member, I want to choose a meal from a list grouped by category, so that I can plan without asking Astri.

Example: I am filling Thursday's dinner. I open the dinner category, then the Italian group, read the list, and pick lasagna. The meal goes into my plan.

Prerequisites and assumptions:

- The meal catalog exists and holds meals with categories; its owner and contents are outside this story.
- Browsing is read-only and does not change the catalog.
- I may browse without a plan; picking a meal needs a plan or a suggestion to put it in.

Inputs:

- A category: breakfast, lunch, dinner, snack, or a cuisine type.
- Optional filters: my allergies and diet from my profile (on by default).

Behavior:

- The page lists categories, then the meals in the one I open.
- Each meal shows its name and total time.
- I can choose a meal to add to a plan.
- The list is in a stable order, so the same screen reads the same twice.

Outputs and expected outcome:

- A list of meals for the category, and my chosen meal passed to the plan.

Edge cases:

- An empty category: a plain sentence says there are no meals yet.
- Meals that conflict with my allergies are hidden, and a count says how many were hidden.
- Very long lists are paged; the page and count are announced to a screen reader.
- The catalog is unavailable: a plain sentence says so.

Acceptance criteria:

1. Meals are grouped by category such as breakfast, lunch, dinner, snack and cuisine type.
2. I can open a category and read its meals.
3. I can choose a meal to put it in a plan.
4. Meals that conflict with my allergies are not listed by default.
5. The list works with the keyboard and a screen reader.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal suggestion: signals and API](meal-suggestion-interfaces.md).

#### Accept, reject or retry a meal suggestion

- Feature: FT-MP-005
- Account types and role: Residential, Commercial (any member)
- Status: planned
- Story: As a member, I want to accept or reject an Astri suggestion, or ask for another, so that Astri learns what I like and I get a meal I want.

Example: Astri suggests a mushroom risotto for Tuesday lunch. I reject it because I had rice yesterday. Astri says it will remember and offers a sandwich. I accept. The sandwich is cataloged as an accepted lunch and Astri will weigh it in later suggestions.

Prerequisites and assumptions:

- A suggestion exists and is addressed to me.
- The registry calls the second answer deny; this story says reject; they mean the same.

Inputs:

- My answer: accept, reject or try again.
- An optional reason for a rejection, typed or chosen from a short list (too long, not hungry for it, had it recently).

Behavior:

- Accept: the suggestion is cataloged for future reference and, if I choose, put in a plan.
- Reject: the suggestion is recorded as rejected with my reason; Astri offers a follow-up suggestion.
- Try again: Astri offers another suggestion for the same request without recording a rejection.
- Each response is stored and informs later recommendations.

Outputs and expected outcome:

- A recorded answer on the suggestion, and a follow-up suggestion after a reject or try again.

Edge cases:

- I answer twice: the first answer stands, and the second is refused with a plain sentence.
- I do not answer: the suggestion stays open and expires after the next one is made.
- The same meal is rejected three times in a row: Astri stops offering it for a period and says so.
- Another member tries to answer my suggestion: refused.

Acceptance criteria:

1. I can accept, reject or try again on each suggestion.
2. A rejection makes Astri offer a follow-up suggestion; try again does too, without recording a rejection.
3. An accepted suggestion is cataloged for future reference.
4. My answers are stored and used by later recommendations.
5. An answer already given cannot be given twice for one suggestion.

Note: The signals and API for accept, reject and retry are in [Meal suggestion: signals and API](meal-suggestion-interfaces.md).

### Plans

#### Create a meal plan

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (workspace member)
- Status: in progress
- Story: As a member of a workspace, I want to create a meal plan with a name, a start date, an end date and a cadence, so that I can plan meals over a period.

Example: Jill, a workspace member, creates "Weekday lunches" from 2027-01-01 to 2027-12-31, daily cadence. The plan belongs to her workspace and she owns it. Jack, the workspace owner, asks his manager Sam to create a plan for him: Sam creates it with Jack as owner and gets the plan manager role on it.

Prerequisites and assumptions:

- I am signed in and my token names a workspace; with no workspace see the workspace story below.
- Joining a workspace gives me no right to create or change resources by itself; the create permission comes with my role.
- The meal module is not built yet; this story describes the target behavior, and the shared model already enforces the field rules.

Inputs:

- Name, 1 to 100 characters (required).
- Start date and end date, both included (required).
- Cadence: daily, weekly, yearly or custom (required).
- Owner, optional; defaults to me.
- Visibility, optional; defaults to the workspace.

Behavior:

- The service checks the owner against my token and never trusts the body alone.
- I may create for the workspace owner only if my workspace role is super admin or manager; a contributor or admin creates only as themselves.
- When I create for someone else, I get the plan manager role on the plan (source: creator).
- The plan is saved, an event is published, and every member of the workspace can list and read it.
- The request is acknowledged with a correlation id, and the answer arrives once.

Outputs and expected outcome:

- The plan with its id, owner, dates, cadence, cycle count and visibility.
- A plan-created fact on the signal bus.

Edge cases:

- Name empty or over 100 characters: refused with a plain sentence.
- End before start: refused.
- Owner other than me or the workspace owner, or a role that may not create for the owner: 403 with a plain sentence.
- The same request id sent twice: one plan only.
- A plan that overlaps another one: allowed.
- Dates beyond 5 years or a custom cadence: see the custom options story.

Acceptance criteria:

1. A plan has a name of 1 to 100 characters, a start date, an end date on or after the start, and a cadence.
2. The owner defaults to the caller and is checked against the token.
3. Only a super admin or manager may create for the workspace owner; others are refused.
4. A creator who is not the owner gets the plan manager role.
5. A new plan can be listed and read by every workspace member.
6. Repeating one request id does not create a second plan.

Note: The shared model and signals are released (cynthus-shared v0.22.0); the meal module is not built (cynthus-core issues 252 and 260). The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Choose a plan cadence and see its cycles

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: in progress
- Story: As a plan owner, I want to pick daily, weekly or yearly, so that the plan repeats the way my life does.

Example: Nancy and Drew plan coffee on Monday and Friday at 17:30 and Wednesday at 07:00, weekly, for three months. The plan shows 13 weekly cycles. A weekly plan from 2027-04-06 to 2027-05-31 shows 8 cycles, counting the last partial one.

Prerequisites and assumptions:

- The standard cadences are daily, weekly and yearly; a standard plan spans 1 day to 5 years.
- The week start setting (Sunday or Monday, default Monday) only decides where week boundaries fall when cycles are counted.

Inputs:

- Cadence, start date and end date.

Behavior:

- Daily counts the days, both ends included; weekly counts 7-day cycles from the start date, a last partial week included; yearly counts the anniversaries of the start on or before the end.
- A weekly plan may start on any day.
- The cycle count is stored with the plan and shown to me.

Outputs and expected outcome:

- The plan with its cycle count.

Edge cases:

- Yearly from 29 February: the anniversary falls on 28 February in a year without a 29 February.
- A span over 5 years: advanced, refused until entitlements exist.
- End before the start: refused with a plain sentence.
- A one-day plan: one cycle.

Acceptance criteria:

1. The standard cadences are daily, weekly and yearly.
2. A weekly plan from 2027-04-06 to 2027-05-31 has 8 cycles.
3. A weekly plan may start on any day.
4. A standard plan spans 1 day to 5 years; a longer span is advanced.
5. An end before the start is refused.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Use a custom cadence, configuration or span

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: in progress
- Story: As a plan owner, I want a custom cadence, schedule configuration or span when the standard ones do not fit, so that the plan matches my life.

Example: I want a plan that repeats every 10 days and has six small meals a day. Today the app answers, "That option is not part of your plan yet." When my subscription includes custom options later, the same request succeeds.

Prerequisites and assumptions:

- Custom options are advanced features that the subscription level controls.
- Entitlements do not exist yet (cynthus issue 95); until they do, every advanced option is refused.
- The number of meals is never limited directly; the configurations on offer decide it.

Inputs:

- A custom cadence, a custom schedule configuration, or a span over 5 years.

Behavior:

- The model reports which advanced features a plan needs.
- The meal module refuses them with 403 FeatureNotAvailable.

Outputs and expected outcome:

- A refusal with the plain sentence "That option is not part of your plan yet."
- Nothing is stored.

Edge cases:

- A plan that mixes standard and advanced options: refused as a whole.
- After entitlements exist: allowed when the subscription includes the feature, with the same request.

Acceptance criteria:

1. A custom cadence, configuration or span is refused with 403 FeatureNotAvailable and the plain sentence.
2. Nothing is stored when it is refused.
3. The same request succeeds once the subscription includes the feature.

Note: Refusal is in the shared model; the entitlement lookup is a later plan (cynthus issue 95). The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### List and read my meal plans

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (workspace member)
- Status: in progress
- Story: As a member, I want to list the plans I can see and open one, so that I can find what is planned.

Example: Sam opens the plan list and sees three plans: two shared with the workspace and one he owns. Each shows his role: none, none, owner. A private plan of Jack's is not in the list. If Sam types its address, he is told it was not found.

Prerequisites and assumptions:

- I am signed in with a workspace.
- Reading needs no plan role for a workspace-visible plan.

Inputs:

- Optional filters: owner, date range, name text.
- A plan id to open one plan.

Behavior:

- The list shows every plan in my workspace that I may read, with my role on it and whether I can ask for access.
- Opening a plan shows its schedules and their meals.

Outputs and expected outcome:

- A page of plans with id, name, dates, cadence, owner, my_role and can_request_access.
- One plan with its schedules.

Edge cases:

- A plan in another workspace, a deleted plan, or a private plan I may not read: not listed, and 'not found' when opened (never 'forbidden').
- No plans: a plain sentence says so and offers to create one.
- A long list is paged.

Acceptance criteria:

1. The list holds every plan in my workspace that I may read.
2. Each entry shows my role and whether I can ask for access.
3. Other workspaces' plans, deleted plans and private plans I may not read are absent and answer 'not found'.
4. Opening a plan shows its schedules and meals.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Change a meal plan

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or role holder)
- Status: in progress
- Story: As a plan owner or role holder, I want to change a plan, so that it stays right as plans change.

Example: Jill extends "Weekday lunches" to 2028-01-31. As a plan contributor she could add meals but not change the dates, so Jack, who owns the plan, makes the change. A plan manager could do it too.

Prerequisites and assumptions:

- Plan roles: viewer reads; contributor edits meals; manager, admin and super admin also change settings and visibility; only owners delete.
- The workspace owner has every privilege on every plan in the workspace.

Inputs:

- Any of name, start, end, cadence, visibility, with the plan id.

Behavior:

- The service checks my right on the plan, then validates the whole result.
- An update publishes a plan-updated fact.

Outputs and expected outcome:

- The changed plan and the new cycle count.

Edge cases:

- No role: 403 on a readable plan, 404 on a private plan I may not read.
- A change that breaks a rule (end before start): the plan stays as it was.
- Shortening a plan so that schedules fall outside it: refused with a plain sentence naming them.
- Two people change at once: the later one is told the plan changed.

Acceptance criteria:

1. The owner, the workspace owner and a plan manager, admin or super admin can change settings and visibility.
2. A plan contributor changes meals only.
3. A member with no role is refused.
4. A refused or invalid change leaves the plan as it was.
5. An update publishes a plan-updated fact.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Delete a meal plan

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or workspace owner)
- Status: in progress
- Story: As a plan owner, I want to delete a plan, so that I can remove what I no longer need.

Example: Jack deletes the old plan "Autumn 2026". Its schedules go with it and nobody sees it. A plan manager tries to delete it and is refused: only owners delete.

Prerequisites and assumptions:

- Deletes are soft deletes (ADR-011): the record stays, marked deleted.

Inputs:

- The plan id.

Behavior:

- Only the plan's owner and the workspace owner delete; no plan role does.
- Deleting a plan soft deletes its schedules.
- A plan-deleted fact is published.

Outputs and expected outcome:

- The plan is no longer listed or readable.

Edge cases:

- Not an owner: 403 (or 404 for a private plan I may not read).
- Already deleted: 404.
- Plans made from the plan's template are unaffected.

Acceptance criteria:

1. Only the owner and the workspace owner can delete.
2. Deleting a plan also deletes its schedules.
3. The delete is a soft delete and the record is kept.
4. After deletion nobody can list or read the plan.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Be told when I need a workspace first

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (user with no workspace)
- Status: planned
- Story: As a user with no workspace, I want a clear message and a choice to create one, so that I am not blocked without knowing why.

Example: Priya has just registered. She has a tenant but no workspace. She opens meal plans and sees, "You need a workspace first. We can create one for you." She confirms, and the plan page opens.

Prerequisites and assumptions:

- Registration gives a user a tenant and no workspace.
- Workspace creation is the existing Auth call; no new Auth work is needed.
- The confirmation page belongs to the web plan (accessible, WCAG 2 AA).

Inputs:

- A plan request with a token for the nil workspace.
- My confirm or cancel.

Behavior:

- The meal module answers 409 workspace_required with a plain sentence and creates nothing.
- On confirm, the client creates the workspace and gets a new token; on cancel, nothing happens.

Outputs and expected outcome:

- The plain sentence, and after confirm a token for the new workspace.

Edge cases:

- I cancel: nothing is created and I can come back.
- I confirm twice: one workspace is created.
- Only a tenant's owner can create a workspace in it; others are told to ask the owner.

Acceptance criteria:

1. With no workspace, plan requests answer 409 workspace_required with a plain sentence and create nothing.
2. A workspace is created only after I confirm.
3. If I do not confirm, nothing is created.

Note: The answer is designed; the page belongs to the web plan. The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Let Astri fill in a plan

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: planned
- Story: As a plan owner, I want Astri to propose meals for my plan, so that planning takes less effort.

Example: I ask Astri to fill next week. It proposes dinners that avoid my allergies, use what is in my inventory and skip meals I rejected. I accept five, change one and clear one. Only then are they saved.

Prerequisites and assumptions:

- I hold at least the plan contributor role.
- Astri reads my profiles, history and, on MI tiers, my inventory.
- The meal-time checks (duplicates, conflicts) are in other plans (#14, #100).

Inputs:

- The plan or one schedule, and optional criteria like those of the suggestion story.

Behavior:

- Astri proposes meals into empty slots only.
- Nothing is saved until I accept.

Outputs and expected outcome:

- A proposed list I accept, change or clear item by item.

Edge cases:

- No empty slots: Astri says so.
- Not enough information: Astri asks for parameters.
- I leave without accepting: nothing is saved.

Acceptance criteria:

1. Astri fills empty slots only.
2. Proposed meals respect my allergies and medical profile.
3. Nothing is saved until I accept each meal.
4. I can change or clear any proposal.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

### Schedules

#### Add a schedule to a plan

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: in progress
- Story: As a plan owner, I want to add a schedule that says who eats, when and where, so that one plan can cover different people and times.

Example: Jill's plan has two schedules: Tuesday lunch with Jack, and Wednesday dinner with Jane. Each has its own attendees. Fred and George have one schedule: breakfast and dinner every day.

Prerequisites and assumptions:

- A schedule is in exactly one plan, and a plan holds one or more schedules.
- Users see one plan; the split into schedules is internal.

Inputs:

- Plan id, name (1 to 100 characters), configuration, days that fit the plan's cadence, attendees, optional place.

Behavior:

- The service checks I may change the plan, validates the schedule, saves it and publishes a schedule-created fact.
- Plan roles cover the whole plan; a schedule has no roles of its own.

Outputs and expected outcome:

- The schedule with its slots, days and position in the plan.

Edge cases:

- Days that do not fit the cadence: refused with a plain sentence.
- Two schedules for the same person at the same time: allowed, and the page warns.
- A plan that is deleted: not found.

Acceptance criteria:

1. A schedule has a name, configuration, slots, days, attendees, optional place and a position.
2. A schedule is in exactly one plan.
3. One plan can hold several schedules.
4. Schedules have no roles of their own.

Note: Schedule classes and signals are released (cynthus-shared v0.22.0); the service is cynthus-core issue 260. The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Choose a schedule configuration

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: in progress
- Story: As a plan owner, I want to pick a configuration from a list, so that the meal slots are set for me.

Example: Fred picks "three a day": Breakfast, Lunch and Dinner appear. Coffee for Nancy and Drew uses a one-a-day configuration with the window 17:30 to 18:00 on Mondays and Fridays.

Prerequisites and assumptions:

- The options are templates; the subscription level decides which are available.

Inputs:

- A configuration, and optional start and end times for each slot.

Behavior:

- The standard list is one a day, two a day, three a day (Breakfast, Lunch, Dinner) and three meals and snacks (five slots).
- A slot's time window has a start and an end.

Outputs and expected outcome:

- The schedule's slots, labeled and positioned.

Edge cases:

- End before start in a window: refused.
- Overlapping windows in one day: allowed, with a warning.
- A custom configuration: see the custom options story.

Acceptance criteria:

1. The four standard configurations are offered.
2. A slot can have a start and an end.
3. A custom configuration is refused until entitlements exist.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Set who attends a schedule

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: in progress
- Story: As a plan owner, I want to name the attendees of a schedule, so that everyone who eats is counted.

Example: Jill adds Jack to the Tuesday lunch and Jane to the Wednesday dinner. Neither gets a message and neither gets any right on the plan.

Prerequisites and assumptions:

- Attendees are users in the workspace; there is no invitation flow yet (cynthus issue 92).

Inputs:

- A list of workspace user ids.

Behavior:

- Attendees are stored on the schedule.
- Naming one sends no invitation and grants no right.

Outputs and expected outcome:

- The schedule with its attendees.

Edge cases:

- A user not in the workspace: refused with a plain sentence.
- The same user twice: stored once.
- Removing the last attendee: allowed; the owner is then the only eater.

Acceptance criteria:

1. Attendees are workspace members.
2. Naming an attendee sends no invitation and grants no right.
3. Attendees can be added and removed at any time.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Set where a schedule takes place

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: planned
- Story: As a plan owner, I want to give a schedule a place, so that people know where to eat.

Example: The Tuesday lunch is at the office kitchen. The Wednesday dinner has no place.

Prerequisites and assumptions:

- Places are a later plan in Logistics (cynthus issue 93); until then the place id is stored without a check.

Inputs:

- An optional place id.

Behavior:

- The place id is nullable, with no foreign key.
- Once places exist, the id is checked against the workspace's places.

Outputs and expected outcome:

- The schedule shows its place when it has one.

Edge cases:

- A place that does not exist (after places are built): refused.
- A deleted place: the schedule keeps the id and shows it as unavailable.

Acceptance criteria:

1. A place is optional.
2. The place is checked once places exist.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Change or remove a schedule

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: in progress
- Story: As a plan owner, I want to change or remove a schedule, so that the plan follows real life.

Example: Wednesday dinner moves to Thursday. Jill changes the day. Later Jane drops out and Jill removes that schedule.

Prerequisites and assumptions:

- Changing a schedule needs a role that may change the plan.

Inputs:

- Schedule id and the fields to change, or a delete.

Behavior:

- Changes are validated like a new schedule and publish a schedule-updated fact.
- Removal is a soft delete and publishes a schedule-deleted fact.

Outputs and expected outcome:

- The changed schedule, or its absence.

Edge cases:

- Removing the only schedule: allowed; the plan stays.
- A schedule of a deleted plan: not found.

Acceptance criteria:

1. Any field of a schedule can be changed.
2. Removing a schedule is a soft delete.
3. Other schedules are unaffected.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### See the dates a plan produces

- Feature: FT-MP-016
- Account types and role: Residential, Commercial (workspace member)
- Status: planned
- Story: As a member, I want to see the dates a plan produces in a range, so that I know when meals happen.

Example: Nancy asks for May 2027 of the coffee plan. She gets every Monday, Wednesday and Friday of that month with the time windows.

Prerequisites and assumptions:

- Revision 2 withdrew recurring series; the cadence and dates already repeat the plan.
- I can read the plan.

Inputs:

- From and to dates.

Behavior:

- The dates are derived from the cadence, the plan's dates and each schedule's days. No plan is copied and no job runs.

Outputs and expected outcome:

- A list of dates with schedule, slots and time windows.

Edge cases:

- A range outside the plan: an empty list.
- To before from: refused.
- A very large range: limited with a plain sentence.

Acceptance criteria:

1. The dates follow the cadence and the schedules' days.
2. No plan is copied and no job runs.
3. A range outside the plan returns nothing.

Note: FT-MP-016 as a series feature was withdrawn by meal plans revision 2 (2026-12-08); the registry text still describes the series. The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

### Meals

#### Add a meal to a schedule

- Feature: FT-MP-004
- Account types and role: Residential, Commercial (plan owner or role holder)
- Status: planned
- Story: As a plan owner, I want to put a meal in a slot of a schedule, so that the plan says what is eaten.

Example: Jill puts chicken salad into Tuesday lunch for 2027-02-02 and adds a note, "use leftover chicken." A viewer on the plan can see it but not change it.

Prerequisites and assumptions:

- Meals inside a plan are the narrowed scope of cynthus-core issue 130.
- I hold at least the plan contributor role.

Inputs:

- Schedule id, slot, a recipe or free text, date, time, place, status and notes.

Behavior:

- A meal is in exactly one schedule.
- Meals per slot are limited by a setting the service reads (default 1); a full slot answers 409 slot_full.

Outputs and expected outcome:

- The meal in its slot.

Edge cases:

- Slot full: 409 slot_full with a plain sentence.
- A recipe in another workspace: not found.
- A date outside the plan: refused.

Acceptance criteria:

1. A meal is a recipe or free text with status, notes, date, time and place.
2. A meal is in one schedule.
3. A contributor can add and change meals; a viewer cannot.
4. A full slot is refused with slot_full.

Note: Tracked in the narrowed cynthus-core issue 130. The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Associate a meal with several recipes

- Feature: FT-MP-006
- Account types and role: Residential, Commercial (role holder; Premium tiers)
- Status: planned
- Story: As a member, I want a meal to refer to several recipes, so that a main dish and its sides plan together.

Example: Sunday dinner is roast chicken, roast potatoes and green beans, three recipes in one meal. Inventory use counts all three.

Prerequisites and assumptions:

- Available on MP-Premium and MI-Premium.
- Recipes are in the recipe library the member can read.

Inputs:

- A meal id and a list of recipe ids.

Behavior:

- The meal stores the recipes in order.
- Ingredient use is the sum over all recipes.

Outputs and expected outcome:

- The meal with its recipes and the total time.

Edge cases:

- A recipe the member cannot read: refused.
- The same recipe twice: stored once.
- On a Basic tier: refused with the not-in-your-plan sentence.

Acceptance criteria:

1. A meal can reference more than one recipe.
2. Inventory use is calculated from all the recipes.
3. Only Premium tiers can use it.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

### Templates

#### Save a meal plan as a template

- Feature: FT-MP-012
- Account types and role: Residential, Commercial (plan owner or editor)
- Status: in progress
- Story: As a plan owner, I want to save a plan as a template, so that I can reuse its shape.

Example: Jill saves "Weekday lunches" as a template. It keeps the schedules, configurations, slots and place and drops the dates.

Prerequisites and assumptions:

- Templates hold name, schedules, configurations, slots and place; no dates.

Inputs:

- A plan id, a template name, and visibility.

Behavior:

- A template is created from the plan.
- A creator who is not the owner gets the manager role on the template.

Outputs and expected outcome:

- The template.

Edge cases:

- A plan I cannot read: not found.
- A template name already in use: allowed; names are not unique.

Acceptance criteria:

1. A template keeps schedules, configurations, slots and place, and no dates.
2. The creator gets the manager role when not the owner.
3. A template is visible in the workspace or private, as a plan is.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Create a meal plan from a template

- Feature: FT-MP-012
- Account types and role: Residential, Commercial (workspace member)
- Status: in progress
- Story: As a member, I want to create a plan from a template and a start date, so that I do not start from nothing.

Example: Jill makes a plan from "Weekday lunches" starting 2027-09-01. The plan's end date follows from the template's span.

Prerequisites and assumptions:

- I may create plans in the workspace and can read the template.

Inputs:

- Template id and a start date.

Behavior:

- The plan has the template's shape; its end date is derived.
- The new plan has no members or requests.

Outputs and expected outcome:

- A new plan.

Edge cases:

- A private template I cannot read: not found.
- A start date in the past: allowed.

Acceptance criteria:

1. The plan has the template's shape and a derived end date.
2. It has no members and no requests.
3. Changing the plan does not change the template.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Edit or delete a meal plan template

- Feature: FT-MP-012
- Account types and role: Residential, Commercial (template owner or workspace owner)
- Status: in progress
- Story: As a template owner, I want to edit and delete my templates, so that they stay useful.

Example: Jack renames a template and later deletes one he no longer uses. Plans made from it remain.

Prerequisites and assumptions:

- Templates are edited by their owner, the workspace owner and the creator through the manager role.

Inputs:

- Template id and changes, or a delete.

Behavior:

- Edits are validated; deletes are soft deletes.

Outputs and expected outcome:

- The changed template, or its absence.

Edge cases:

- Not an owner or manager: 403.
- A deleted template: not found.

Acceptance criteria:

1. Owners and the manager role can edit.
2. Deleting a template leaves the plans made from it.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

### Sharing, requests and privacy

#### See and share a plan with my workspace

- Feature: FT-MP-013
- Account types and role: Residential, Commercial (plan owner)
- Status: in progress
- Story: As a plan owner, I want my plan to be visible to the other members of my workspace, so that they can see what is planned.

Example: Jack creates a plan. Without doing anything else, Jill and Sam can list and read it, contents included. Neither can edit it.

Prerequisites and assumptions:

- Sharing means: listable in the workspace; editing needs a plan role.
- A plan is reached only from inside its workspace.

Inputs:

- None; this is the default of a new plan.

Behavior:

- A new plan has workspace visibility.

Outputs and expected outcome:

- The plan appears in every member's list.

Edge cases:

- Someone in another workspace: not found.
- A member who leaves the workspace loses access at once.

Acceptance criteria:

1. A new plan can be listed and read by every member.
2. Seeing a plan gives no right to change it.
3. Only members of the workspace reach the plan.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Change, revoke or leave a plan role

- Feature: FT-MP-013
- Account types and role: Residential, Commercial (plan owner, role holder)
- Status: in progress
- Story: As a plan owner, I want to change or remove a member's role, and as a member I want to leave a plan, so that access matches what is needed.

Example: Jack promotes Jill from plan contributor to plan manager, later revokes it. Jane no longer wants to help and leaves the plan herself.

Prerequisites and assumptions:

- Plan roles: viewer, contributor, manager, admin, super admin, granted per plan.
- A plan role may be above the member's workspace role, for that plan only; no workspace role gives a plan role.

Inputs:

- Plan id, member id and the new role, or revoke, or leave.

Behavior:

- Nobody grants a role above their own.
- A change publishes an access-changed fact; a revoke or leave publishes an access-revoked fact with the reason.

Outputs and expected outcome:

- The member list with roles.

Edge cases:

- Revoking the last manager: allowed; the owner remains in charge.
- Changing my own role upward: refused.
- Leaving a plan I own: not allowed.

Acceptance criteria:

1. The five plan roles exist per plan.
2. Nobody grants above their own role.
3. A change or revoke takes effect at once.
4. A member can leave.
5. The member list shows each role.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Ask for a role on a meal plan

- Feature: FT-MP-014
- Account types and role: Residential, Commercial (workspace member)
- Status: in progress
- Story: As a member, I want to ask for a role on a plan I can read, so that I can help with it.

Example: Jill reads Jack's plan and asks for plan contributor, with a note. Jack sees the request.

Prerequisites and assumptions:

- I can read the plan.
- Requests follow ADR-013.

Inputs:

- Plan id, the role I want, an optional note.

Behavior:

- A pending request is stored and an access-requested fact is published.

Outputs and expected outcome:

- A request in the pending state.

Edge cases:

- A second open request on the same plan: 409 AccessRequestAlreadyOpen.
- A role I already hold: 409.
- A private plan I cannot read: not found.

Acceptance criteria:

1. I can ask for one role on a readable plan.
2. A second open request or a held role is refused.
3. I am told the outcome.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Answer requests for my meal plans

- Feature: FT-MP-014
- Account types and role: Residential, Commercial (plan owner, workspace owner, plan admin, plan super admin)
- Status: in progress
- Story: As a plan owner, I want to allow or deny requests for my plans, so that I choose who helps.

Example: Jack allows Jill's request. Jill becomes plan contributor and the grant records Jack as the one who granted it. Another request is denied.

Prerequisites and assumptions:

- A plan manager does not answer requests.

Inputs:

- Request id, allow or deny, an optional reason.

Behavior:

- The owner and the workspace owner grant any role; a plan super admin up to plan super admin; a plan admin up to plan admin.
- Each decision is published as a decision signal (ADR-013).

Outputs and expected outcome:

- The request in the allowed or denied state, and a role for the requester when allowed.

Edge cases:

- An answered request answered again: refused.
- A role above the answerer's rule: refused.
- A request expired in the meantime: refused.

Acceptance criteria:

1. Owners grant any role; admin and super admin within their limits.
2. A manager cannot answer.
3. An allowed request grants the role and records who granted it.
4. A request cannot be answered twice.
5. Every decision is a decision signal and none is changed.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Let an unanswered request expire

- Feature: FT-MP-014
- Account types and role: Residential, Commercial (requesting member)
- Status: in progress
- Story: As a member who asked, I want an unanswered request to end by itself, so that stale requests do not pile up.

Example: Jill asks on Monday. Nobody answers. On Saturday the request is marked expired and Jill can ask again.

Prerequisites and assumptions:

- The Scheduler publishes the daily expiry signal; the meal module handles it.
- Not verified: whether the generic expiry job is built (risk R3 of the design).

Inputs:

- The date.

Behavior:

- A request pending for 5 days becomes expired and an access-answered fact with status expired is published.

Outputs and expected outcome:

- The request in the expired state.

Edge cases:

- An answer arrives at the same moment: one outcome, by a database rule.
- A later answer: refused.

Acceptance criteria:

1. A request is marked expired after 5 days.
2. A decision with reason expired is published.
3. A later answer is refused.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

#### Make a meal plan private

- Feature: FT-MP-015
- Account types and role: Residential, Commercial (plan owner or manager)
- Status: in progress
- Story: As a plan owner, I want to make a plan private, so that only the people I choose see it.

Example: Jack marks his plan private. Sam, who has no role on it, no longer sees it in the list and gets 'not found' if he opens it. Jill, who holds a plan role, still reads it.

Prerequisites and assumptions:

- This is a recorded exception to ADR-010 (ADR-015).
- A workspace super admin without a plan role is treated as any member.

Inputs:

- Plan id and visibility.

Behavior:

- Private plans are listed and read only by the owner, the workspace owner and role holders.
- The owner, workspace owner and plan manager, admin and super admin set visibility.

Outputs and expected outcome:

- The plan with its visibility.

Edge cases:

- A contributor or viewer tries: refused.
- Making it private while a request is open: the request stays and is answered by the same rules.
- Making it visible again: the list shows it to everyone.

Acceptance criteria:

1. Only owners and role holders read a private plan.
2. Everyone else gets 'not found'.
3. Only the listed roles set visibility.
4. It can be made visible again.

Note: A recorded exception to ADR-010 (ADR-015). The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal plans: signals and API](meal-plan-interfaces.md).

### Group votes

#### Propose a group meal and start a vote

- Feature: FT-MP-007
- Account types and role: Residential, Commercial (group member)
- Status: planned
- Story: As a member of a group, I want to propose a meal and start a vote, so that the group agrees on what to eat.

Example: In the family group, I propose tacos for Friday. The others are told and a vote opens for one hour.

Prerequisites and assumptions:

- Groups are in the Group Management domain (Phase 2); this story waits for them.

Inputs:

- Group id, a meal, the closing time.

Behavior:

- A vote opens and members of the group are notified.

Outputs and expected outcome:

- An open vote.

Edge cases:

- A group of one: the vote closes at once with my yes.
- A second open vote on the same slot: refused.

Acceptance criteria:

1. I pick a meal and a group I belong to.
2. Members are told.
3. Only group members see the vote.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal votes: signals and API](meal-vote-interfaces.md).

#### Vote on a group meal

- Feature: FT-MP-008
- Account types and role: Residential, Commercial (group member)
- Status: planned
- Story: As a member, I want to vote yes or no on a proposed meal, so that my preference counts.

Example: I get the tacos proposal and vote yes. Later I change it to no before the vote closes.

Prerequisites and assumptions:

- A vote is open and I belong to the group.

Inputs:

- Yes or no.

Behavior:

- My vote is stored; it can change while the vote is open.

Outputs and expected outcome:

- My vote and the current result.

Edge cases:

- The vote closed: refused.
- A non-member: not found.

Acceptance criteria:

1. I can vote yes or no.
2. I can change my vote while it is open.
3. The proposer sees that I voted.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal votes: signals and API](meal-vote-interfaces.md).

#### See live vote results

- Feature: FT-MP-009
- Account types and role: Residential, Commercial (group member)
- Status: planned
- Story: As a member, I want to see who voted and the consensus so far, so that I know where the group stands.

Example: Four of five members voted: three yes and one no, 75 percent yes. The page updates when the fifth votes.

Prerequisites and assumptions:

- Real-time updates use the notification socket.

Inputs:

- The vote id.

Behavior:

- The result is recalculated on every vote.

Outputs and expected outcome:

- Who voted, the counts and the percentage.

Edge cases:

- No votes yet: zero, with a plain sentence.
- A tie: shown as a tie.

Acceptance criteria:

1. The result lists who voted and the percentage.
2. It updates without a reload.
3. It is readable by a screen reader and does not rely on color.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal votes: signals and API](meal-vote-interfaces.md).

#### Let Astri settle a split vote

- Feature: FT-MP-010
- Account types and role: Residential, Commercial (group member; Premium tiers)
- Status: planned
- Story: As a member, I want Astri to settle a tie, so that the group does not stall.

Example: Two yes and two no on tacos. Astri picks pasta, because the group liked it before and spinach in the fridge expires tomorrow, and says so.

Prerequisites and assumptions:

- Premium tiers only; Phase 4.
- Astri has the group's history and inventory.

Inputs:

- A split or stalled vote.

Behavior:

- Astri picks one option using history and expiry dates.

Outputs and expected outcome:

- The pick and the reason.

Edge cases:

- No history: Astri says so and picks by expiry only.
- A new vote after the pick: allowed.

Acceptance criteria:

1. Astri picks one option for a split vote.
2. It uses history and expiry dates.
3. It gives a plain reason.
4. Only Premium tiers.

Note: The signals, the producer and consumer matrix, the API calls and an example of each, with success and error cases, are in [Meal votes: signals and API](meal-vote-interfaces.md).
