# User stories: recipe management

Recipes, their ingredients and recipe libraries (FT-RM). Part of cynthus issue 107, written under issue 109. These stories are written as the project owner asking a developer for a feature. Stories are listed by title.

## Where things stand

- Built in cynthus-core and cynthus-shared: adding, reading, listing, changing and deleting recipes, searching by title, and importing from a web page or a picture. These are reached through the API. There are no recipe web pages yet.
- Not built: recipe libraries, their roles and access requests, other search conditions, and everything under adapting, scaling and information.
- The Signal Catalog also has FT-RM-006 to 011, which the Feature Registry does not list. Their stories are filed under the nearest registry feature and say so.
- Page layouts, wording, notification choices and library rules below are proposals unless a story says they are built. Access requests follow ADR-013 (proposed) and the meal plan sharing rules of ADR-015.

## How every recipe page behaves

I do not want to repeat these in each story, but they are requirements of every one of them.

### Layout

I want recipe pages to look and work like the inventory pages we already have.

1. A "Skip to main content" link comes first.
2. Then the header with "Cynthus Life".
3. Then the navigation, with Recipes under Tracking. It is a list of links, not an application menu.
4. Then the main area: a breadcrumb (Recipes, then the library, then the recipe), one level 1 heading naming the page, the main action button, any filter form, a count of results, and the content.
5. Then the footer.

Recipes has two sub-pages: "My recipes" and "Libraries". Lists are real lists or tables with headings. Every form field has a visible label, with its error text under it and tied to it. Everything works with the keyboard alone and with a screen reader, to WCAG 2 AA. On a narrow screen the same content stacks in one column in the same order. Nothing is shown by color alone.

### What I see while I wait

Saving and loading are not instant: the system accepts my request and the answer follows. So:

1. When I press a button, it shows that it is working and cannot be pressed twice. A status message says, for example, "Saving your recipe".
2. When the answer arrives, the status says what happened, for example "Recipe saved", and focus moves to the heading of the result.
3. If the answer takes more than a few seconds, the status says "Still working. You can keep waiting."
4. A refusal keeps everything I typed, moves focus to a summary at the top of the form, and each item in the summary links to its field.

### When something is down

I must never lose what I typed, and I must never be told something failed when we do not know that.

- **The website cannot reach a service when a page loads:** I get the "Service unavailable" page we already have. It says nothing I did caused it and nothing I entered was lost, and it offers "Try again".
- **My connection drops while I am on a page:** a message says "You are offline. Your changes are still here." The button works again when the connection returns.
- **The system accepts my request but the recipe service does not answer:** I am told "We have not been able to confirm this yet. Check your recipes before trying again, so you do not save it twice." The request may still be carried out when the service returns, and if it is, I am notified.
- **The system cannot accept the request at all:** "We could not send that. Nothing was changed. Try again in a minute."
- **Something unexpected fails:** "Something went wrong on our side. Your text is still here." with a reference number I can give to support.
- **Only part is down:** if importing or Astri is unavailable, the rest of recipes keeps working, and only that button says it is unavailable.

### How notifications work

- A notification is a short sentence with a link to the thing it is about, such as "Jill asked to be a contributor on Family dinners".
- If I am signed in, it appears at once as a brief on-screen message that is also announced politely. It never moves my focus and never interrupts typing.
- It is also kept in a Notifications list, reached from the User part of the navigation, with a count of unread items written in words. This list is how I catch up after being away, and nothing important is shown only in a passing message.
- Only the people a notification is for ever receive it, and it holds no medical information.
- Reading it, or following its link, marks it read. I can turn off kinds of notification in Settings, except those that tell me my own access changed.
- Email is not decided. I propose email for access requests and their answers, for people who have not read the notification within a day.

Built today: a live channel that pushes messages to a signed-in person or workspace. Not built: the Notifications list, saved notifications, settings and email.

### How access works

A library belongs to its creator. Everyone else needs a role: viewer (read), contributor (also add recipes and change their own), manager (also change and remove any recipe) or administrator (also change the library and decide who has access). Nobody can give a role higher than their own. Granting, rejecting, revoking and leaving each have their own story below. Every one of them is recorded, so we can always answer who gave access, to whom and when.

### Residential and business users

Residential means a household, and business means a Commercial account such as a restaurant or caterer. Both use the same pages and roles. In a business, libraries and their recipes belong to the business and stay when a person leaves, there are more people and more managers, and changes need to be traceable. Each story says what differs.

### Acting on behalf of another person

When I create or change something for someone else, the page says so the whole time I am doing it, the other person stays or becomes the owner, both our names and the time are recorded, and they are told. I can never use this to gain access I do not already hold.

## Recipe libraries

### Create a recipe library

- Feature: FT-RM-001
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to create a recipe library, so that I can keep a set of recipes apart from others and choose who sees them.

Why I want this: my household's dinners, a church potluck collection and a kitchen's costed menu are different things with different audiences. Today every recipe sits in one workspace pile that everyone in the workspace can read.

For residential users: A parent makes "Family dinners" or "Holiday baking" for the household.

For business users: A kitchen lead makes "Lunch menu" or one library per site; it belongs to the business, so it stays when staff leave.

What I see: on Recipes, then Libraries, there is a "Create a library" button above my list. The form has a Name field, an optional Description, and a "Who can see it" choice: "Only people I give a role" (selected at first) or "Anyone in my workspace can read it". Each choice has one sentence explaining it. Below are "Create library" and "Cancel".

How it works:

1. I choose "Create a library" and focus moves to Name.
2. I type "Family dinners", leave it private and choose "Create library".
3. I land on the new library's page. Its heading is the name, a line says "You are the administrator", and an empty state says "No recipes yet" with "Add a recipe", "Import a recipe" and "Share this library".

Notifications: none. Creating something for myself should not notify anyone.

When something goes wrong:

- A blank name: "Give the library a name."
- A name I already use: "You already have a library with that name."
- I have no workspace yet: I am told I need one and offered to create it, without losing the name I typed.
- The service is down: the common rules apply; my name and description stay in the form.

Acceptance criteria:

1. I can create a library with only a name.
2. It is private unless I choose otherwise.
3. I am its administrator.
4. Nobody without a role can read, or even see the name of, a private library.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### See my libraries

- Feature: FT-RM-001
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to see the libraries I created or can access, so that I know where to look and where I may add.

Why I want this: before adding or searching I need to know which collections I have and what I may do in each.

For residential users: I see a short list of household and community libraries.

For business users: I may see many, by site or menu, so I can filter by name and owner.

What I see: the Libraries page has a table with the columns Library, Your role, Recipes and Owner. The library name is the link. Below it, "Shared with my workspace" lists libraries anyone here may read. Pending access requests of mine appear in a third list, "Waiting for an answer", with the date each one expires.

How it works:

1. I open Recipes, then Libraries.
2. The status announces, for example, "2 libraries".
3. I follow a name to open it.

Notifications: the list updates by itself when I am given or lose a role, and a polite message says which.

When something goes wrong:

- I have none: "You have no libraries yet." with "Create a library".
- The list cannot load: "We could not load your libraries" with "Try again". An empty list is never shown in place of an error.

Acceptance criteria:

1. Every library I hold a role on is listed with my role in words.
2. Private libraries I have no role on never appear.
3. My pending requests are shown with their expiry.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Give people roles on a library

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (library administrator)
- Status: planned
- Story: As a library administrator, I want to grant a role to a person, so that they can do exactly what I intend and no more.

Why I want this: my partner should be able to add recipes. My teenager should only read. I want to decide this directly, without waiting for them to ask.

For residential users: I add family members; a child is usually a viewer.

For business users: I add staff: line cooks as viewers, chefs as contributors, the head chef as manager.

What I see: the library page has a "People" link. That page lists each person with their name, role, who gave it and when, and "Change" and "Remove" buttons named with the person ("Remove Sam"). Above the list is "Add a person": a field to pick a member of my organization, a role choice with one sentence under each role, and "Grant access".

How it works:

1. I choose "Add a person" and type part of Jill's name.
2. I pick Jill, choose Contributor and choose "Grant access".
3. The status says "Jill is now a contributor" and Jill appears in the list.
4. Jill gets the role at once, with no acceptance step.

Notifications: Jill is told "Jack gave you the contributor role on Family dinners", with a link. Other administrators see it in the People list but are not notified.

When something goes wrong:

- Jill already has a role: the form says which and offers to change it instead.
- I pick a role above my own: it is not offered, and the system refuses it if sent anyway.
- The person is outside my household or business: I am offered "Invite someone" instead.
- The service is down: the list does not change, and I am not told Jill has access until it is confirmed.

Acceptance criteria:

1. I can grant each of the four roles, never above mine.
2. The role takes effect at once.
3. The person is notified.
4. The grant records who, to whom, which role and when.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Ask for access to a library

- Feature: FT-RM-001
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a member, I want to ask for a role on a library I can see, so that I can use it without chasing someone by text message.

Why I want this: I can read the church potluck library but want to add my own dish. I should not need to know who runs it.

For residential users: A relative asks to add dishes to the family collection.

For business users: A new hire asks to read the prep library on their first shift.

What I see: on a library I can read, under the heading, a line says "You can read this library" and there is an "Ask for more access" button. It opens a short form: the role I want, an optional message of up to 500 characters, and "Send request". A private library I cannot read is not visible, so I cannot ask for it; its administrator adds me or sends me an invitation.

How it works:

1. I choose "Ask for more access", pick Contributor and write "I would like to add my pierogi".
2. I choose "Send request".
3. The form is replaced by: "Request sent. You asked to be a contributor on Church potlucks. An administrator can answer it until 15 December. We will tell you the answer." A "Withdraw request" button sits below.
4. The same sentence appears under "Waiting for an answer" on my Libraries page.
5. If nobody answers within 5 days it expires, and I may ask again.

Notifications: everyone who may grant that role gets "Sam asked to be a contributor on Church potlucks", with the message and a link to the request. I get one when it is answered or expires.

When something goes wrong:

- I already have an open request: I am shown it, with no second one sent.
- I already hold that role or a higher one: the role is not offered.
- The service is down: I am told the request was not confirmed. The button stays off until I reload and see whether it exists.

Acceptance criteria:

1. I can send one open request per library, and withdraw it.
2. I see its state: waiting, allowed, declined or expired.
3. It expires after 5 days.
4. It gives me no access until it is allowed.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Approve or reject an access request

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (library administrator)
- Status: planned
- Story: As a library administrator, I want to allow or decline a request, so that access is only ever given deliberately.

Why I want this: I want one place that shows who is waiting, what they asked for and why, and a decision I can make in two actions.

For residential users: Whoever runs the household library answers.

For business users: Any of several managers can answer, so requests do not wait on one person's shift.

What I see: the notification leads to the library's People page, where a "Requests waiting" section sits above the people. Each request shows the person, the role asked for, their message, when they asked and when it expires, with "Allow Sam" and "Decline Sam" buttons.

How it works to allow:

1. I choose "Allow Sam".
2. A confirmation asks "Make Sam a contributor on Church potlucks?" and lets me pick a lower role instead.
3. I confirm. The request leaves the list, Sam appears under people, and the status says "Sam is now a contributor".

How it works to decline:

1. I choose "Decline Sam".
2. I may add a reason Sam will see.
3. I confirm. The request leaves the list. Sam keeps whatever they had before.

Notifications: Sam is told "Your request was allowed" or "Your request was declined", with my reason if I gave one. Other administrators see the request disappear.

When something goes wrong:

- Another administrator answered first, or Sam withdrew it, or it expired: "This request is no longer waiting." and the list refreshes. The first answer stands.
- I try to allow a role above mine: refused.
- The service is down: the request stays in the list as waiting. I am not told Sam has access until confirmed.

Acceptance criteria:

1. I can allow or decline from the People page.
2. A decision cannot be applied twice.
3. The person is told the outcome.
4. Who decided, and when, is recorded.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Change or revoke someone's access

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (library administrator)
- Status: planned
- Story: As a library administrator, I want to lower, raise or revoke a person's role, so that access matches who should have it today.

Why I want this: a seasonal cook leaves at the end of summer. Their access should end that day.

For residential users: A house guest leaves and their access ends.

For business users: A cook leaves the business and loses access the same day; their recipes stay with the business.

What I see: on the People page each person has "Change" and "Remove". "Change" offers the roles. "Remove" opens a confirmation naming the person and saying that their recipes stay in the library.

How it works:

1. I choose "Remove Sam".
2. I read "Sam will no longer be able to open this library. Recipes Sam added stay." and confirm.
3. Sam disappears from the list and access ends at once.
4. If Sam has the library open, their next action says "You no longer have access to this library" and takes them to Libraries.

Notifications: Sam is told their role changed or was removed, and by whom. This one cannot be turned off.

When something goes wrong:

- I try to remove the last administrator: "A library needs at least one administrator. Make someone else an administrator first."
- The person's role is above mine: I cannot change it.
- The service is down: nothing is shown as removed until it is confirmed, so I never believe access has ended when it has not.

Acceptance criteria:

1. Changes take effect on the person's next action.
2. The library always keeps an administrator.
3. The person is told.
4. The change is recorded.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Leave a library

- Feature: FT-RM-001
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a member, I want to leave a library, so that it stops showing up when I no longer need it.

Why I want this: I should be able to tidy my own list without asking permission.

For residential users: I leave a community collection I no longer use.

For business users: Staff leave a menu library they no longer work on; a manager can see that they did.

What I see: the library page has "Leave this library" at the end of the main area, away from everyday buttons.

How it works:

1. I choose it and read "You will lose access. You can ask again if you can still see the library."
2. I confirm and return to Libraries with the status "You left Church potlucks".

Notifications: administrators are told "Sam left Church potlucks".

When something goes wrong:

- I am the last administrator: I am told to appoint another first.
- The service is down: I stay a member and am told so.

Acceptance criteria:

1. Anyone but the last administrator can leave.
2. Access ends at once.
3. Recipes I added stay.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Change or delete a library

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (library administrator)
- Status: planned
- Story: As a library administrator, I want to rename or delete a library, so that my collections stay tidy and nobody loses recipes by accident.

Why I want this: names change, and test libraries need removing. Deleting is the most destructive thing here, so it must be hard to do by mistake.

For residential users: Tidying an old family collection.

For business users: Retiring a seasonal menu; the page shows which planned events and meals still use it.

What I see: a "Settings" link on the library page. It has the name, description and visibility, with "Save changes", and a separate "Delete this library" section.

How it works:

1. To rename, I edit the name and save. The new name appears everywhere.
2. To delete, I choose "Delete this library".
3. A page states how many recipes and people are affected, and which upcoming meals use those recipes.
4. I type the library name and choose "Delete library".
5. I return to Libraries with the status "Library deleted".

Notifications: everyone with a role is told it was deleted and by whom.

When something goes wrong:

- The typed name does not match: nothing is deleted.
- Someone else renamed it while I was editing: I am shown their version and asked to save again.
- The service is down: nothing is deleted, or I am told it is unconfirmed and to check before retrying.

Acceptance criteria:

1. Only administrators can do either.
2. Delete states what is lost before it happens.
3. Meals keep a note that a recipe is no longer available.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

## Recipes

### Add a recipe by hand

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: in progress
- Story: As a user, I want to add a recipe with its ingredients and steps, so that I can find it and cook it again.

Why I want this: the recipes that matter most to me are in my head or on scraps of paper. Typing one in should be as easy as writing it down. Built today without libraries or pages: a recipe belongs to me and everyone in my workspace can read it. Difficulty, cost and tags are not stored yet.

For residential users: I type a family dish.

For business users: A chef records a house recipe with batch servings, so the whole kitchen cooks it the same way.

What I see: "Add a recipe" on My recipes (Alt+N, as for inventory). The form, in order: Title (required), Description, Servings, Preparation, Cooking and Total minutes, Ingredients, Steps, Author, Picture address, Source name and address, and later a Library choice. Ingredients is one large box with the hint "One per line, as you would write it". Steps is the same, one step per line. "Save recipe" and "Cancel" follow.

How it works:

1. I type "Weeknight tacos", serves 4, 10 and 20 minutes.
2. I type "1 lb ground beef" and the other lines.
3. I type the steps and choose "Save recipe".
4. I land on the recipe page and the status says "Recipe saved".
5. Each ingredient keeps my wording, and the system also separates quantity, unit and name for later use.

Notifications: none for my own recipe. Later, people who follow a library may be told of new recipes, at most once a day.

When something goes wrong:

- No title: "Give the recipe a title."
- Over a limit (150 characters for the title, 200 ingredients, 200 steps, 1000 servings): the message names the field and the limit.
- I leave the page with unsaved text: I am asked first.
- The service is down: my text stays, and I am warned to check before saving again.
- I press save twice: one recipe is made.

Acceptance criteria:

1. A title is enough to save.
2. Ingredient wording is kept.
3. I am the owner.
4. A refusal names the field and keeps what I typed.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Read a recipe

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: implemented
- Story: As a user, I want to open a recipe, so that I can cook from it without hunting around the page.

Why I want this: I read this with flour on my hands, or by ear. The order and headings matter more than decoration. Built: the data; the page described here is not.

For residential users: I read it on a phone or tablet while cooking dinner.

For business users: Staff read it on a shared kitchen screen, which must show who is signed in and sign out when idle.

What I see: the title as the heading; then times and servings in one line; the description; "Ingredients" as a list; "Steps" as a numbered list; then author and source with a link; then "Change" and "Delete" if the recipe is mine. Picture, if any, follows the heading and has a text alternative.

How it works:

1. I follow the recipe's name from a list or search.
2. I move by headings to Ingredients or Steps.
3. "Back" returns me to the same place in the list.

Notifications: if the owner changes it while I read, a polite message offers "Show the new version". The page does not change under me.

When something goes wrong:

- It was deleted, or is not mine to see: "We could not find that recipe." Both look the same on purpose.
- It cannot load: "We could not load this recipe" with "Try again".
- The service goes down while I have it open: what is on screen stays readable.

Acceptance criteria:

1. Ingredients and steps are in order, under headings.
2. I cannot read another workspace's recipe.
3. An open recipe stays usable if the connection drops.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### List the recipes I can see

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: implemented
- Story: As a user, I want to browse recipes, so that I can see what we have.

Why I want this: sometimes I do not know what I am looking for.

For residential users: I browse what the household cooks.

For business users: A cook browses the current menu library among hundreds of recipes.

What I see: My recipes has "Add a recipe" and "Import a recipe", a filter form (search words, Source: any, typed, web or picture, and "Only mine"), a count, then a list. Each entry shows the title as a link, total time, servings, source and owner. "Previous" and "Next" page through 50 at a time.

How it works:

1. I open Recipes.
2. I tick "Only mine" and choose "Filter".
3. The count is announced, and the filters stay in the page address so I can return to them.

Notifications: none.

When something goes wrong:

- No recipes at all: an explanation and the two add buttons.
- No match: "No recipes match" and "Clear filters".
- The list cannot load: an error with "Try again", never an empty list.

Acceptance criteria:

1. Listed by title.
2. I can narrow to mine and by source.
3. Paging keeps my filters.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Change my recipe

- Feature: FT-RM-002
- Account types and role: Residential, Commercial (recipe owner)
- Status: implemented
- Story: As the owner of a recipe, I want to change it, so that it matches how I really cook it.

Why I want this: recipes improve with use. Built: only the owner can change it. With libraries, managers may too.

For residential users: I adjust a dish to the family's taste.

For business users: A chef updates a menu recipe, and staff must see that it changed before the next service.

What I see: "Change" on my recipe opens the add form already filled in. The source and source address are shown but cannot be edited, with a sentence saying why.

How it works:

1. I change the cooking time to 25 minutes and edit an ingredient line.
2. I choose "Save changes".
3. I return to the recipe with "Recipe updated".

Notifications: others who have it in an upcoming meal are told it changed.

When something goes wrong:

- Not my recipe: the button is not shown, and an attempt is refused.
- Nothing changed: I am told so and nobody is notified.
- It was changed elsewhere since I opened it: I see both and choose. This protection is not built; today the last save wins.
- The service is down: my edits stay in the form.

Acceptance criteria:

1. Only permitted people can change it.
2. Fields I did not touch stay as they were.
3. The source cannot change.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Delete my recipe

- Feature: FT-RM-002
- Account types and role: Residential, Commercial (recipe owner)
- Status: implemented
- Story: As the owner of a recipe, I want to delete it, so that mistakes and duplicates go away.

Why I want this: a cluttered list is hard to use, especially by ear.

For residential users: I remove a duplicate.

For business users: Removing a menu recipe warns about planned services that use it.

What I see: "Delete" on my recipe leads to a confirmation page with the title and any upcoming meals that use it, with "Delete recipe" and "Keep it". Focus starts on the heading, not on the delete button.

How it works:

1. I choose "Delete".
2. I read the confirmation and choose "Delete recipe".
3. I return to the list with "Recipe deleted".

Notifications: people with it in an upcoming meal are told it was removed.

When something goes wrong:

- Already deleted elsewhere: "That recipe is already gone."
- Not mine: refused.
- The service is down: the recipe stays listed and I am told the delete is unconfirmed.

Acceptance criteria:

1. Delete always asks first.
2. It disappears from lists and search.
3. Meals say it is no longer available.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Link recipes to a meal

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to attach recipes to a meal, so that whoever cooks knows how.

Why I want this: a dinner is often a main and a side. The meal should carry both.

For residential users: Friday dinner gets a main and a side.

For business users: A catered event meal gets each dish, so prep staff have one place to look.

What I see: the meal page has a "Recipes" section with the attached recipes, each with "Remove", and "Add a recipe", which opens a search of recipes I can read.

How it works:

1. I open Friday dinner and choose "Add a recipe".
2. I search "taco", pick it, then add a rice recipe.
3. Both appear in the section, and anyone who can see the meal can open the ones they may read.

Notifications: the person assigned to cook is told the recipes changed.

When something goes wrong:

- I may not change the meal: no button.
- Someone viewing may not read a recipe: they see its title and "You cannot open this recipe" with a way to ask.
- The recipe service is down: the meal still shows, with recipe titles and a note that details are unavailable.

Acceptance criteria:

1. A meal can have several recipes.
2. I can add and remove them.
3. The meal still works when recipes are unavailable.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

## Finding recipes

### Search recipes by title

- Feature: FT-RM-003
- Account types and role: Residential, Commercial
- Status: in progress
- Story: As a user, I want to search by words in the title, so that I find a recipe quickly.

Why I want this: I usually remember part of the name.

For residential users: I look for "tacos".

For business users: A cook looks up a dish by its menu name during service.

What I see: a labeled "Search recipes" field at the top of My recipes, and a "Search" button. Results replace the list below.

How it works:

1. I type "taco" and press Enter.
2. The status announces "1 recipe matches taco".
3. I move to the results. My words stay in the field.

Notifications: none.

When something goes wrong:

- No match: "No recipe titles contain taco. Check the spelling or browse all."
- More than 150 characters: refused with a message.
- Search is unavailable: I am told, and the last results stay.

Acceptance criteria:

1. Case does not matter.
2. Punctuation is matched literally.
3. Results include only recipes I may read.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Search by ingredients, time, cost and difficulty

- Feature: FT-RM-003
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to search by ingredient, time, cost and difficulty, so that a recipe fits my food, budget and energy today.

Why I want this: on a bad day I need something easy with what is already in the house.

For residential users: I search around what is in the pantry and my energy today.

For business users: A chef searches by cost per serving and allergens to build a menu.

What I see: "More search options" opens, on the same page, fields for ingredients (one or more), maximum total minutes, maximum cost per serving, difficulty and library. "Clear all" resets them. My conditions are summarized in a sentence above the results.

How it works:

1. I enter "chicken", 30 minutes and Easy.
2. I choose "Search".
3. My dietary and medical hard constraints are applied automatically, and the page says "Filtered for your restrictions" without naming a condition.

Notifications: none.

When something goes wrong:

- No match: the page says which condition to loosen. It never offers to loosen a hard constraint.
- Some recipes lack a time or cost: I am told how many were left out and why.
- The profile service is down: no results are shown. We do not show unfiltered food to someone with restrictions.

Acceptance criteria:

1. All conditions must match.
2. No result breaks a hard constraint.
3. If the constraints cannot be checked, nothing is shown.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

## Bringing recipes in

### How importing works today

This describes the code on the `dev` branch of cynthus-core.

- The Core API accepts the request, publishes `public.recipe.recipe.requested` and answers "accepted". The recipe service does the whole import itself and publishes the answer.
- The worker service plays no part. Its tasks handle inventory signals only. The Signal Catalog plans worker signals for web, picture and blog imports; the code does not use them.
- There is no batch import. Each request imports one web address or one picture.
- Web address: only public `http` or `https` addresses on ports 80 and 443; redirects are refused; at most 3 MB and 20 seconds. The page must publish schema.org recipe data in JSON-LD. The same address cannot be imported twice by the same person in a workspace.
- Picture: the Core API checks type and size (8 MB), then holds the picture for 2 minutes. The recipe service takes it once, removes it, and reads it with Tesseract, in English, for at most 60 seconds. The text needs an Ingredients heading or a Directions, Instructions, Method, Preparation, Steps or Procedure heading. The first line above them becomes the title.
- The websocket waits 30 seconds for an answer, and an answer is kept for 2 minutes. A slow picture read can pass 30 seconds, so the page must connect again with the same correlation id.
- A repeated delivery of a successful import returns the same recipe. A failed one is not remembered. A picture already taken cannot be read again and must be sent again.

### Import a recipe from a web page

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: in progress
- Story: As a user, I want to import a recipe from its web address, so that I do not retype it.

Why I want this: I find recipes online and lose them in bookmarks. The import is built; pages, libraries and the Premium check are not.

For residential users: I save a dish a friend sent me.

For business users: A chef imports a starting point, then adapts it; the source stays recorded for credit and licensing.

What I see: "Import a recipe", then "From a web page": one "Web address" field, a library choice, and "Import".

How it works:

1. I paste the address and choose "Import".
2. The status says "Reading the page". This can take up to 20 seconds.
3. I land on the new recipe with "Imported from Example Recipes. Please check it." and a "Change" button.

Notifications: if I leave before it finishes, I am notified of success or of the reason it failed.

When something goes wrong:

- No recipe data on the page: "We found no recipe on that page." with "Type it in instead".
- The page redirects, is too large, is slow or is down: a sentence says which. The other site being down is never described as ours.
- I imported it before: I am linked to the one I have.
- A private network address: refused.
- Our service is down: the address stays in the field.

Acceptance criteria:

1. The source is recorded and linked.
2. Every failure has a plain reason and a next step.
3. Private addresses are never fetched.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Import a recipe from a picture

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: implemented
- Story: As a user, I want to import a recipe from a photo of a card, so that family recipes are not lost.

Why I want this: my grandmother's cards will not last forever. The catalog calls this FT-RM-008. The reading is built; the page is not.

For residential users: Grandmother's recipe cards.

For business users: Binders of kitchen recipe cards are moved into the library.

What I see: "From a picture": a file field that also opens the camera on a phone, a hint with the allowed types and 8 MB limit, and "Import".

How it works:

1. I choose the photo and choose "Import".
2. The status says "Sending", then "Reading the card".
3. The recipe opens in the change form so I can correct misread words before relying on it.
4. The photo is removed once it has been read.

Notifications: as for web import.

When something goes wrong:

- Wrong type or too big: refused before sending.
- No Ingredients or Directions heading found: I am told what the card needs, or to type it in.
- The recipe service does not take the picture within two minutes of upload: it expires and I am asked to send it again.
- Reading takes more than 60 seconds: it is refused as taking too long.
- The page has waited 30 seconds: it asks again for the same import rather than sending a new one.
- The text reader is down: "Reading pictures is unavailable right now. You can still type recipes in."

Acceptance criteria:

1. Only I can import my picture.
2. I am asked to check the result.
3. A failure leaves no half-made recipe.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Import a recipe from a blog without the story

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want only the recipe from a long blog page, so that I am not wading through the story.

Why I want this: with a screen reader, a long introduction before the ingredients costs real time. Catalog feature FT-RM-009.

For residential users: I keep only the recipe from a food blog.

For business users: The same, while developing a menu; the source stays recorded.

What I see: the same "From a web page" form. No separate button; the system should work it out.

How it works:

1. I paste the blog address.
2. If the page has no structured recipe, the system extracts ingredients and steps from the text.
3. The result opens marked "Extracted from page text. Check quantities carefully."

Notifications: as for web import.

When something goes wrong:

- Nothing reliable found: no recipe is saved and I am offered to type it.
- Quantities are uncertain: those lines are marked in words.
- The extraction service is down: pages with structured data still import.

Acceptance criteria:

1. The story is not saved.
2. Uncertain results are labeled.
3. The source address is kept.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Import several recipes from a list of web addresses

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to paste a list of web addresses and import them all, so that moving my bookmarks takes one action.

Why I want this: importing forty saved pages one at a time is work I will not do. Nothing in the code does this today.

For residential users: I move my bookmarks folder into Cynthus.

For business users: A new kitchen manager brings in the supplier and test recipes collected over a year.

What I see: on "Import a recipe", a tab or link "Import several". It has one box, "Web addresses, one per line", the library choice, a count of addresses found, and "Start import". The limit of 50 is stated.

How it works:

1. I paste the addresses and choose "Start import".
2. The page checks each line and lists any that are not web addresses before anything starts.
3. The batch is handed to the worker, which asks the recipe service to import one address at a time, so a long batch does not hold up other people.
4. I land on the batch page and may leave it.

Notifications: one notification when the batch finishes: "38 imported, 2 already saved, 3 failed", with a link. Never one per recipe.

When something goes wrong:

- One address fails: the others continue.
- An address I already have: counted as "already saved" with a link.
- The same address twice in the list: imported once.
- More than 50: refused before starting.
- The worker is down: "Your import is waiting to start." Single imports still work.
- The recipe service is down: remaining items wait and are retried, never marked failed for that reason.

Acceptance criteria:

1. Each address has its own result and reason.
2. One failure does not stop the batch.
3. Retrying creates no duplicates.
4. I am told once, at the end.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Import several pictures at once

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to choose many photos of recipe cards, so that a whole box is imported in one go.

Why I want this: a box of cards is dozens of photos. Today each is sent separately and must be read within two minutes of upload.

For residential users: I photograph a family recipe box.

For business users: A restaurant moves a binder of prep cards into its library.

What I see: "Import several" accepts up to 20 pictures. A list shows each file name with "Remove", then "Start import".

How it works:

1. I choose the photos; wrong types and sizes are marked before upload.
2. I choose "Start import" and see each upload progress in words.
3. Once uploaded, I may leave. The pictures are held until each is processed, which needs longer storage than the 2 minutes used today.
4. The worker feeds them one at a time to the recipe service.
5. Each picture becomes one draft recipe for me to check.

Notifications: one summary when finished, saying how many need checking.

When something goes wrong:

- An unreadable card: marked failed with the reason; the others continue.
- My connection drops during upload: uploaded pictures are kept and I add the rest.
- Text reading is down: pictures wait up to a day, then I am asked to send them again.
- Pictures are removed after processing or when I cancel.

Acceptance criteria:

1. Each file has its own result.
2. Only I can import my pictures.
3. No picture is kept after its result.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Follow and finish a batch import

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to see how a batch is going, stop it and retry what failed, so that I stay in control.

Why I want this: a long job that gives no sign of life looks broken.

For residential users: I start it on my phone and check later on the laptop.

For business users: A manager checks an import a staff member started.

What I see: a batch page with a sentence "12 of 40 done", and a table: item, state in words (waiting, working, imported, already saved, failed), reason and link. Buttons: "Stop import" and "Retry failed".

How it works:

1. I open it from the notification or the Import page.
2. Counts update without moving focus; progress is announced only when I ask and at the end.
3. "Stop import" keeps what is already imported and cancels what is waiting.
4. "Retry failed" runs only the failed items.

Notifications: the finish summary only. A batch waiting more than 15 minutes tells me once that it is delayed.

When something goes wrong:

- The page cannot load: the batch carries on regardless.
- I lose my recipe role during a batch: the rest is refused with that reason.
- I stop it as the last item finishes: the page shows what really happened.

Acceptance criteria:

1. State survives closing the browser.
2. Stopping never removes imported recipes.
3. Retry creates no duplicates.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Import one recipe from several pictures

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to send the front and back of a card together, so that I get one recipe, not two halves.

Why I want this: many cards put ingredients on one side and steps on the other. Today one picture makes one recipe, and a side without headings is refused.

For residential users: A two-sided card.

For business users: A prep sheet that runs to three pages.

What I see: on the picture import page, "Add another page", with pages listed in order and "Move up", "Move down" and "Remove".

How it works:

1. I add the pictures in order.
2. Their text is read and joined in that order.
3. One recipe opens for checking.

Notifications: as for a single import.

When something goes wrong:

- One page is unreadable: I am told which, and may replace it or continue without it.
- No headings on any page: no recipe is made.

Acceptance criteria:

1. One recipe from all pages.
2. Page order is mine to set.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Check an imported recipe before relying on it

- Feature: FT-RM-004
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to compare an import with its source and confirm it, so that reading errors do not reach my cooking.

Why I want this: a misread "1" for "7" matters. Today an import is saved as a finished recipe with no review mark.

For residential users: I check quantities before cooking from Grandmother's card.

For business users: A chef must verify quantities and allergens before staff may cook from it.

What I see: the recipe is marked "Needs checking". The change form is open, with the source link, or the picture while I check it, and "Confirm this recipe". Lines with no quantity are listed in a summary.

How it works:

1. I compare each line with the source.
2. I correct what is wrong.
3. I choose "Confirm this recipe" and the mark goes.

Notifications: in a business, managers can see what still needs checking; no repeated reminders.

When something goes wrong:

- I leave without confirming: it stays marked, and the mark shows in lists and meals.
- Holding the picture for review needs it kept until I confirm; today it is removed when read.
- The service is down: my corrections stay on screen.

Acceptance criteria:

1. Imports start as unchecked.
2. Unchecked recipes are labeled in words everywhere.
3. Who confirmed and when is recorded.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

## Adapting, scaling and information

### Get changes suggested for my health and preferences

- Feature: FT-RM-005
- Account types and role: Residential
- Status: planned
- Story: As a user, I want Astri to suggest swaps based on my medical profile and preferences, so that a recipe suits me.

Why I want this: I should not have to work out the sodium in a soup myself. Professional tiers, Phase 7.

For residential users: This is for me and my own medical profile.

For business users: Not offered. The registry limits this to residential users, and a business must never see anyone's medical profile.

What I see: "Suggest changes for me" on a recipe. Results appear below the ingredients as a list: the original, the suggestion, a short reason and "Use this".

How it works:

1. The first time, I am asked for Clinical Bridge consent in plain words.
2. I choose "Suggest changes for me".
3. I pick the swaps I want and save them as a variant. The original never changes.

Notifications: none to anyone else. My health is mine.

When something goes wrong:

- No consent: nothing is read, and I am told how to give it.
- No safe swap: Astri says so and does not invent one.
- Astri is down: the recipe reads normally and only this button is unavailable.

Acceptance criteria:

1. Consent is checked every time.
2. Suggestions respect hard constraints.
3. Use of health data is audited.
4. Nobody else sees my reasons.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Ask for a substitute for one ingredient

- Feature: FT-RM-005
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want a substitute for one ingredient, so that I can cook with what I have or can eat.

Why I want this: I am out of milk halfway through. Catalog feature FT-RM-011.

For residential users: I am out of something at home.

For business users: A supplier is short and a cook needs a swap; the allergen effect must be stated before use.

What I see: each ingredient has a "Substitute" button named with the ingredient. It opens an optional question box and "Ask".

How it works:

1. I choose "Substitute whole milk" and type "dairy free".
2. Astri answers with options: amount, technique and effect on flavor.
3. I use one for tonight or save a variant. Closing returns focus to the button.

Notifications: none.

When something goes wrong:

- No good option: said plainly.
- A swap that breaks a hard constraint is never shown.
- Astri is down: I am told, and the recipe is unaffected.

Acceptance criteria:

1. Amounts are given.
2. Constraints are respected.
3. The original is unchanged.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Save a changed recipe as a variant

- Feature: FT-RM-005
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to save my changes as a named variant, so that the original stays intact.

Why I want this: the dairy-free version is for one guest, not everyone.

For residential users: A dairy-free version for one family member.

For business users: An allergen-free version of a menu dish, clearly named so it is not confused on the line.

What I see: "Save as variant" with a name already suggested and a list of the swaps. The original shows a "Variants" list.

How it works:

1. I accept swaps and choose "Save as variant".
2. I confirm the name.
3. The new recipe opens, linked to the original.

Notifications: the original's owner is told a variant was made, if they can see it.

When something goes wrong:

- A name I already use: asked for another.
- The original is deleted later: the variant stays.
- The service is down: my accepted swaps stay on screen.

Acceptance criteria:

1. The original is unchanged.
2. The variant lists its swaps.
3. I own the variant.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Scale a recipe

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a home cook or caterer, I want to scale a recipe, so that I buy and cook the right amounts.

Why I want this: feeding 40 from a recipe for 4 should not need a calculator. Catalog feature FT-RM-006.

For residential users: Doubling dinner for guests.

For business users: Scaling to 40 or 400 servings, with amounts in purchasing units.

What I see: a "Servings" number field above the ingredients, with "Scale". A note says "Showing amounts for 40. The saved recipe serves 4."

How it works:

1. I enter 40 and choose "Scale".
2. Amounts are recalculated in cooking units.
3. "Add to shopping list" and "Back to original" are offered.

Notifications: none.

When something goes wrong:

- The recipe has no servings: I am asked how many it serves.
- "Salt to taste" stays as written.
- Large batches: a note that cooking times may differ.
- The service is down: the original amounts stay, clearly labeled as unscaled.

Acceptance criteria:

1. Amounts are correct.
2. The saved recipe is unchanged.
3. It is always clear which servings are shown.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### See the cost of a recipe

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want an estimated cost per serving, so that I can cook within my budget.

Why I want this: a cook needs it to price a menu; a household needs it at the end of the month. Catalog feature FT-RM-007.

For residential users: It helps with the monthly food budget.

For business users: It prices the menu and shows margin when supplier prices move.

What I see: a "Cost" line under the times: "About $2.10 a serving, estimated", with a link to the line by line figures in a table.

How it works:

1. I open the recipe.
2. The estimate uses the prices we know.
3. When prices change, the estimate and its date change.

Notifications: for commercial users only, an optional message when cost rises past a limit they set.

When something goes wrong:

- Unknown prices: "2 ingredients have no price, so the real cost is higher."
- Pricing is down: the last estimate with its date, or "Cost unavailable". The recipe still opens.

Acceptance criteria:

1. Always labeled an estimate and dated.
2. Missing prices are counted.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### See nutrition information

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want nutrition per serving and allergens, so that I can judge whether a recipe is right.

Why I want this: for some of my users an allergen mistake is dangerous. Catalog feature FT-RM-010.

For residential users: I check a dish against my family's needs.

For business users: The business needs per-serving values and allergens for menu labels, and a person must verify them before publishing.

What I see: a "Nutrition per serving" table after the steps, and an "Allergens" sentence near the top.

How it works:

1. Ingredients are matched to a food database after the recipe is saved.
2. Until then the section says "Being calculated".
3. The table and allergens appear when ready.

Notifications: the owner is told if some ingredients could not be matched.

When something goes wrong:

- Partial match: totals say they are incomplete, and we never say an allergen is absent.
- The food database is down: "Nutrition unavailable. Check ingredient labels."

Acceptance criteria:

1. Values are per serving.
2. Incomplete data is stated.
3. Absence of an allergen is never claimed on partial data.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

## Acting for another person

### Add and change recipes for another person as a contributor

- Feature: FT-RM-002
- Account types and role: Residential, Commercial (contributor with the person's permission)
- Status: planned
- Story: As a recipe contributor, I want to create and change recipes on behalf of another user, so that their recipes are recorded as theirs even when I do the typing.

Why I want this: some people have the recipes but not the time, confidence or ability to enter them.

For residential users: I type up my father's recipes for him. They show as his.

For business users: A prep cook enters recipes the head chef dictates. The chef is the owner; the cook is recorded as having entered them.

What I see: when I add or change a recipe, a "Whose recipe is this?" field offers "Mine" and the people who have allowed me to act for them. Choosing someone shows a banner, "You are working on behalf of Dad", which stays until I save or cancel.

How it works:

1. The other person turns on "Let this person add and change my recipes" for me, in the library's People page. They can turn it off at any time.
2. I choose "Add a recipe" and pick their name.
3. I fill in the recipe and save.
4. It is saved with them as owner, and "Entered by" with my name and the date.
5. To change one of theirs, I open it and choose "Change"; the same banner appears.

Notifications: the owner is told "Sam added Pierogi on your behalf" or "changed", with a link and the fields that changed.

When something goes wrong:

- They have not given permission, or withdrew it while I was typing: nothing is saved to their name, my text stays, and I may save it as mine.
- They are no longer in the library: refused with that reason.
- I try to delete their recipe: not allowed to a contributor.
- The service is down: my text and the chosen owner stay; the result is unconfirmed until I check.

Acceptance criteria:

1. I need both the contributor role and the owner's permission.
2. The owner is the other person.
3. Both names are recorded.
4. The owner is told.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Create and change libraries for another person

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (manager or administrator)
- Status: planned
- Story: As a recipe manager or administrator, I want to create and change recipe libraries on behalf of another user, so that they get a working library without having to set it up.

Why I want this: setting up a library, its visibility and its people is a chore I can take off someone.

For residential users: I set up "Mum's kitchen" for my mother, owned by her.

For business users: A manager sets up a library for a newly hired head chef before their first day, or for a new site's kitchen lead.

Role needed: a recipe manager or administrator role held for the whole workspace, because no library role exists before the library does.

What I see: "Create a library" has an "Owner" field, filled with my name and offering the people in my workspace. Picking someone else shows "You are creating this on behalf of Mum. They will be the administrator."

How it works:

1. I choose "Create a library", name it and pick the owner.
2. I choose visibility and save.
3. The library is created with them as owner and administrator. I become a manager of it, and the page says so.
4. To change one later I open it and edit; the page names the owner while I do.

Notifications: the owner is told "Jill created Mum's kitchen for you" and about later changes.

When something goes wrong:

- The owner is not a member of the workspace: refused.
- They already have a library with that name: asked for another.
- I do not hold the role needed: the Owner field is not shown.
- The service is down: nothing is shown as created until confirmed.

Acceptance criteria:

1. The other person owns it.
2. My own access is shown to both of us.
3. The owner can remove me.
4. Who created and changed it is recorded.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Add and change recipes for another person as a manager or administrator

- Feature: FT-RM-002
- Account types and role: Residential, Commercial (manager or administrator)
- Status: planned
- Story: As a recipe manager or administrator, I want to create and change any recipe in my library on behalf of its owner, so that the collection stays correct when they cannot do it.

Why I want this: recipes go stale or contain mistakes, and the owner may be away or gone.

For residential users: I fix a wrong oven temperature in my partner's recipe.

For business users: A head chef corrects an allergen error in a cook's recipe before service, or enters recipes for a chef who is on leave.

What I see: the same "Whose recipe is this?" field, listing every member of the library. A banner names whose behalf I am acting on, and an optional "Reason for change" field appears.

How it works:

1. I open the recipe in my library and choose "Change".
2. I make the correction and give a reason.
3. I save. The owner stays the same; the page shows "Last changed by" me.
4. To add for someone, I pick their name as owner. No separate permission is needed, because my role grants it.

Notifications: the owner is told what changed, by whom and why. In a business, people with the recipe in an upcoming service are told too.

When something goes wrong:

- The recipe is in a library I do not manage: not allowed.
- The owner changed it while I was editing: I see both versions and choose.
- The owner has left: I am asked to give it a new owner.
- The service is down: my correction stays on screen, and the old recipe is clearly still the live one.

Acceptance criteria:

1. Allowed only within libraries I manage or administer.
2. Ownership does not change by editing.
3. The owner is told.
4. Who, when, for whom and why are recorded.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Change recipe and library settings for another person

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (administrator; manager for recipe settings)
- Status: planned
- Story: As a recipe manager or administrator, I want to change recipe and library settings on behalf of another user, so that visibility, ownership and sharing stay right.

Why I want this: someone may leave, or may not know how to make their collection private.

For residential users: I make a relative's library private at their request.

For business users: When a chef leaves, an administrator passes their recipes to a successor and tightens who can see the menu library.

What I see: the "Settings" page of a library or recipe, with a banner naming the owner. Library settings are name, description, visibility, owner and who may act on others' behalf. Recipe settings are owner, library and who can see it. A review step lists old and new values.

How it works:

1. I open Settings and make changes.
2. I choose "Review changes".
3. The page lists each change in a table, with who is affected.
4. I confirm. A change of owner also needs the new owner to be a member.

Notifications: the owner, and any new owner, are told each changed setting.

When something goes wrong:

- A manager tries to change library roles, owner or visibility: only an administrator can; managers change a recipe's library and visibility.
- The change would leave no administrator: refused.
- The service is down: settings stay as they were, and I am told, so I never believe something is private when it is not.

Acceptance criteria:

1. Changes are reviewed before they apply.
2. The owner is told.
3. Old and new values are recorded.
4. Privacy never shows as changed until confirmed.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

## Invitations and sharing

Direct granting is for members of my own household or business. People outside it are invited, and get nothing until they accept. Invitations expire after 5 days.

### Invite someone to a library

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (library administrator)
- Status: planned
- Story: As a library administrator, I want to invite someone outside my household or business to a library, so that they can view, contribute or manage once they agree.

Why I want this: the people I cook with are not all in my account, and nobody should be given access to my things without agreeing.

For residential users: I invite my sister, who has her own account, to contribute to our holiday recipes.

For business users: I invite a consulting chef as a contributor. They see that one library and nothing else of the business.

What I see: on the library's People page, "Invite someone" sits beside "Add a person". The form has an email address, a role with a sentence under each, an optional message, and "Send invitation". The text says "They get no access until they accept."

How it works:

1. I enter the address, choose the role and send.
2. The status says "Invitation sent to `ana@example.com`. It lasts until 15 December."
3. It appears under "Invitations" as waiting.
4. Someone without an account is asked to create one with that address first, then sees the invitation.

Notifications: the invited person gets an email, and a notification if they have an account, naming me, the library and the role. It contains no recipes.

When something goes wrong:

- An invitation is already waiting for that address: I am shown it.
- They are in my own household or business: I am offered "Add a person" instead.
- A role above my own: not offered.
- The page never tells me whether an address already has an account.
- Email cannot be sent: the invitation is marked "Not delivered" with "Resend".
- The service is down: I am told it was not confirmed and to check the list before sending again.

Acceptance criteria:

1. No access before acceptance.
2. It expires after 5 days.
3. Never above my own role.
4. Access covers only what was shared.
5. The invitation is recorded.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Accept or decline an invitation

- Feature: FT-RM-001
- Account types and role: Residential, Commercial
- Status: planned
- Story: As an invited person, I want to accept or decline an invitation, so that nothing is added to my account without my agreement.

Why I want this: I should know who is asking and what I would be able to do before I say yes.

For residential users: My brother invites me to the family collection.

For business users: A client invites my catering business's chef to their event menu library. It is clear which account I am accepting as.

What I see: the email link opens a page, after sign-in, with who invited me, the library or recipe name, the role in plain words, their message, the expiry date, what they will see about me (my name), and "Accept" and "Decline". Waiting invitations are also listed on my Libraries page.

How it works:

1. I open the invitation and sign in.
2. I choose "Accept", and land on the library with "You are now a contributor". It is listed under "Shared with me" with the owner's name.
3. Or I choose "Decline", and nothing is added.

Notifications: the inviter is told I accepted or declined.

When something goes wrong:

- Expired or withdrawn: "This invitation is no longer available." with no library details.
- I am signed in with a different address: I am asked to switch accounts.
- The link is used twice: the second visit shows the result.
- The service is down: nothing is accepted, the link keeps working, and I am told to try again.

Acceptance criteria:

1. Only the invited address can accept.
2. Declining gives nothing.
3. I can leave later.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Manage the invitations I have sent

- Feature: FT-RM-001
- Account types and role: Residential, Commercial (the inviter or a library administrator)
- Status: planned
- Story: As an inviter, I want to see, resend and withdraw invitations, so that no offer stays open that I no longer mean.

Why I want this: addresses get mistyped and plans change.

For residential users: I withdraw an invitation I sent to the wrong cousin.

For business users: A manager reviews all outstanding outside invitations and withdraws one when a contract ends before it is accepted.

What I see: an "Invitations" table on the People page: address, role, who sent it, sent date, expiry and state (waiting, accepted, declined, expired, withdrawn, not delivered), with "Resend" and "Withdraw" named with the address.

How it works:

1. I open People and find the row.
2. I choose "Withdraw" and confirm.
3. The state changes and the link stops working.
4. "Resend" sends a new link, cancels the old one and restarts the 5 days.

Notifications: withdrawing sends nothing. Expiry tells the inviter.

When something goes wrong:

- Accepted while I was withdrawing: I am told, and offered to remove their access.
- Too many resends: I am asked to wait.
- The service is down: the row stays "waiting" and I am not told it is withdrawn.

Acceptance criteria:

1. Every invitation shows its state.
2. A withdrawn link gives nothing.
3. Library administrators see all of them.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Share a single recipe with someone

- Feature: FT-RM-002
- Account types and role: Residential, Commercial (recipe owner or library administrator)
- Status: planned
- Story: As a recipe owner, I want to share one recipe as viewer or contributor, so that I do not have to open a whole library.

Why I want this: often I only want to give someone one dish, or get help fixing it.

For residential users: I share the lasagna with a neighbor to read.

For business users: I let an outside baker edit one dessert recipe while we develop it, without showing the rest of the menu.

What I see: "Share" on the recipe opens a list of who has access and a form: a person from my household or business, or an email address; viewer ("can read") or contributor ("can read and change this recipe"); and "Share" or "Send invitation".

How it works:

1. For someone in my account I choose them and the access starts at once.
2. For someone outside, an invitation is sent and they accept as above.
3. The recipe appears for them under "Shared with me".
4. I can change or remove their access from the same list.

Notifications: they are told what was shared and by whom, and again if access changes or ends.

When something goes wrong:

- Contributors cannot delete it, share it further or change its settings.
- The recipe is deleted: their access ends and they are told it was removed.
- A private ingredient cost or note must not show to outside people.
- The service is down: the list does not change until confirmed.

Acceptance criteria:

1. Only that recipe is exposed.
2. Outside people accept first.
3. Access can be removed at once.
4. Changes by others are recorded by name.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).

### Ask for access to a single recipe

- Feature: FT-RM-002
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to ask for access to one recipe, so that I can read or help with it.

Why I want this: I may see a recipe's name on a meal or in a link and not be able to open it.

For residential users: Dinner on the family plan uses a recipe I cannot open, and I am cooking tonight.

For business users: A cook assigned to a dish asks to read its recipe before the shift.

What I see: where a recipe's title is shown to me but I cannot open it, "Ask to see this recipe". The form has viewer or contributor, an optional message and "Send request". Afterwards the same place says "Request sent, waiting until 15 December", with "Withdraw".

How it works:

1. I send the request.
2. The owner, or a library administrator, sees it under "Requests waiting" and chooses "Allow" or "Decline", optionally with a lower role or a reason.
3. I am told, and if allowed the recipe opens.

Notifications: the owner is told when I ask; I am told when it is answered or expires.

When something goes wrong:

- A private recipe I have never been shown: it looks as if it does not exist, and I cannot ask.
- I already have a request waiting: I am shown it.
- The owner has left a business: the request goes to library administrators.
- The service is down: the request is unconfirmed and I check before sending again.

Acceptance criteria:

1. One open request per recipe.
2. It expires after 5 days.
3. No access until allowed.
4. Who decided is recorded.

Note: The signals, API calls and examples are in [Recipes: signals and API](recipe-interfaces.md).
