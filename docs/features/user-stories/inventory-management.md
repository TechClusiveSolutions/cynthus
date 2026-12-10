# User stories: inventory management

Storage locations, shelves and items (FT-IM). Part of cynthus issue 107, written under issue 110. These stories are written as the project owner asking a developer for a feature. Stories are listed by title.

## Where things stand

- Built, with web pages: adding, reading, changing and deleting locations, shelves and items; an overview of everything grouped by place; a filter by item name; and on-screen notes for expired, expiring and low items.
- Built in the service but not on the web pages: archiving a location, default location and shelf, shelf fill order, shelf owners, moving an item, barcodes and filtering by location type.
- Not built: roles on a location, subscriptions, every inventory notification, barcode scanning, quick add, ordering from suppliers, and getting back something deleted.
- Today access is by workspace, not by location. Everyone in the workspace sees all of its inventory. Shelf owners are recorded but restrict nothing.
- Page layouts, wording, notification choices and sharing rules below are proposals unless a story says they are built.

## Known problems in what is built

Found by reading the code, not by running it. Each needs an issue in cynthus-core.

1. Deleting a location or shelf that still holds items from the web page is refused. The service asks for a confirmation that the page does not send.
2. Clearing an item's expiry date on the web page does nothing. The page reports "Saved" but the old date stays.

## How every inventory page behaves

These are requirements of every story below.

### Layout

1. A "Skip to main content" link comes first.
2. Then the header with "Cynthus Life".
3. Then the navigation, with Inventory under Tracking. It is a list of links, not an application menu.
4. Then the main area: a breadcrumb (Inventory, then Locations, Shelves or Items, then the record), one level 1 heading, the main action button, any filter form, a count of results, and the content.
5. Then the footer.

Inventory has the sub-pages Locations, Shelves, Items and "Add an item". Every form field has a visible label with its hint and error text tied to it. Everything works with the keyboard alone and with a screen reader, to WCAG 2 AA. Nothing is shown by color alone. The built shortcuts are Alt+N to add, Alt+U to update, Alt+R to delete, Alt+S to save and Alt+C to cancel.

### What I see while I wait

The system accepts my request and the answer follows. While it does, the button I pressed cannot be pressed twice and a status message says what is happening. When the answer arrives, a message says what happened and focus goes to it, so it is read aloud. If I am refused, everything I typed stays.

### When something is down

I must never lose what I typed, and I must never be told something failed when we do not know that.

- **A service cannot be reached when a page loads:** I get the "Service unavailable" page, which offers "Try again". Built. A page that only reads is tried again twice by itself first.
- **No answer arrives:** "The service did not answer in time." The wording I want adds "Check the list before trying again, so you do not add it twice." A change is never sent again automatically.
- **The service answers but refuses:** the reason is shown in words.
- **My session ended:** I am sent to sign in. Where possible it is renewed without my noticing. Built.
- **My connection drops:** a message says I am offline and my text stays. Proposed.

### How notifications work

- A notification is a short sentence with a link, such as "Milk is running low in the kitchen fridge".
- If I am signed in it appears at once, is announced politely, and never moves my focus.
- It is kept in a Notifications list with an unread count in words, so I can catch up.
- Only the people it is for receive it.
- I can turn off kinds of notification, except changes to my own access. Email and push are choices I make per kind.

Built today: a live channel to the browser, and inventory pages that redraw when an inventory message arrives, unless I am typing. Nothing sends those messages yet.

### How access works

Today my role in a workspace decides everything. A super admin, manager or contributor can change inventory. An admin or viewer can only read it. A new account is a super admin of its own workspace. Asking for a role in a workspace, and approving, rejecting and revoking it, is built in the sign-in service but has no web pages.

What I am asking for (FT-IM-002) is a role on one location: viewer (read), contributor (also add items and change their own), manager (also change any item and the shelves) or administrator (also delete the location and decide who has access). Nobody can give a role higher than their own.

### Residential, business and supplier users

Residential means a household. Business means a Commercial account such as a restaurant, caterer or store. Supplier means an account that stocks goods for others. In a business, inventory belongs to the business and stays when a person leaves, there are more locations and people, and changes need to be traceable. Suppliers get the location and item features but not the alerts for their own items (FT-IM-005 and 007) or ordering.

### Acting on behalf of another person

When I create or change something for someone else, the page says so the whole time, the other person stays or becomes the owner, both names and the time are recorded, and they are told. I can never use this to gain access I do not already hold.

## Locations

### Add a storage location

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to add a storage location, so that I can record what is kept there.

Why I want this: my pantry, fridge and garage freezer are different places, and "do we have it" only helps if I also know where.

For residential users: I add "Kitchen fridge", "Pantry" and "Garage freezer".

For business users: A kitchen adds each walk-in, cooler and dry store; a supplier adds warehouse sections.

What I see: on Locations, "Add a location". The form has Location name and Type, with the hint "For example ambient, refrigerated or frozen", then Save and Cancel.

How it works:

1. I choose "Add a location" or press Alt+N; focus is in the name field.
2. I type "Kitchen fridge", change Type to "refrigerated" and save.
3. I land on the location page, which says "Location added." It already has one shelf called Main.
4. My first location becomes the default.

Notifications: none. Others who share the location do not need to hear about my own setup.

When something goes wrong:

- No name: "Please enter a name for the location."
- A name longer than 120 characters is not accepted.
- I only have read access: I am told I may not change inventory.
- The service is down: the common rules apply and my text stays.

Acceptance criteria:

1. A name is enough; type is "ambient" if I leave it.
2. The new location has a shelf I can use at once.
3. The first location in a workspace is the default.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### See my locations

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want a list of my locations, so that I can go to the one I need.

Why I want this: it is the front door to everything I store.

For residential users: A short list of rooms and appliances.

For business users: Many sites and rooms; I want to filter by type.

What I see: the heading "Locations", an "Add a location" button, a count such as "3 locations.", and each name as a link with "Type: frozen." under it.

How it works:

1. I open Inventory, then Locations.
2. The count is read to me.
3. I follow a name.

Notifications: none.

When something goes wrong:

- None yet: "You have no locations yet."
- The list cannot load: I get the unavailable page, never an empty list that looks true.

Acceptance criteria:

1. Every location I may see is listed by name.
2. Archived locations are left out.
3. Planned: a filter by type on the page. The service already has it.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Open a location

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to open one location, so that I see its shelves and add to them.

Why I want this: I think in places: I am standing at the freezer.

For residential users: I check the freezer before shopping.

For business users: A cook checks one cooler at the start of a shift.

What I see: the location name as the heading, its type, "Shelves in this location" with a count, each shelf as a link, "Add a shelf to this location", then Update and Delete.

How it works:

1. I follow the location from the list or the overview.
2. I choose a shelf, or add one.

Notifications: none.

When something goes wrong:

- It was deleted: "That location was not found." with a link back to the list.
- It belongs to another workspace: the same "not found", so its existence stays private.

Acceptance criteria:

1. I see its name, type and shelves.
2. I can add a shelf with the location already chosen.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Change a location

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to rename a location or change its type, so that it stays true.

Why I want this: the "garage freezer" moves to the basement.

For residential users: I rename it after moving house.

For business users: A cooler is re-purposed as a freezer.

What I see: the same form as adding, with the current values, under the heading "Update" and the name.

How it works:

1. I choose Update, or press Alt+U.
2. I change the name or type and save.
3. I return to the location, which says "Saved."

Notifications: planned: people who subscribe to the location are told when it is renamed.

When something goes wrong:

- A blank name is refused.
- It was deleted by someone else: "not found".
- Two people save at once: the later save wins today. I want to be told that it changed while I was editing.

Acceptance criteria:

1. Only what I changed is changed.
2. Its shelves and items stay where they are.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Delete a location

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to delete a location I no longer have, so that my inventory matches reality.

Why I want this: a freezer breaks and goes to the dump with everything in it.

For residential users: I remove an old appliance.

For business users: A site closes. I want to know exactly how much I am removing.

What I see: a page headed "Delete" and the name, a sentence saying how many shelves and items go with it, and Delete and Cancel.

How it works:

1. I choose Delete, or press Alt+R.
2. The question is read and focus is on the Delete button.
3. I confirm. The location, its shelves and items disappear, and I am told "Location deleted."

Notifications: planned: subscribers and people with a role are told who deleted it.

When something goes wrong:

- Today, if it holds items the page is refused with "the location holds 3 item(s); send confirm=true to delete it with them". This is a defect: my confirmation on the page must count.
- It is already gone: "It may already be deleted."

Acceptance criteria:

1. I am asked first and told what goes with it.
2. Confirming removes it all, including when it holds items.
3. If one location is left, it becomes the default.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Archive a location

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to set a location aside without deleting it, so that it stops cluttering my lists and I can bring it back.

Why I want this: the camping cooler is only used in summer. The service can do this; the web page cannot.

For residential users: Seasonal storage.

For business users: A site closed for renovation.

What I see: an Archive button on the location page, an "Archived locations" link on the list, and "Restore" beside each.

How it works:

1. I choose Archive and confirm.
2. The location and its items leave the lists and the overview.
3. Later I open "Archived locations" and choose Restore.

Notifications: planned: subscribers are told, and alerts for its items pause.

When something goes wrong:

- I follow an old link to one of its items: I should be told it is in an archived location, not "not found".
- The service is down: nothing changes.

Acceptance criteria:

1. Nothing is lost by archiving.
2. Archived items are not counted or listed.
3. Restoring brings everything back.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Choose my default location and shelf

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to say where things usually go, so that adding an item takes fewer steps.

Why I want this: most of my groceries go in one place. The service keeps the choice; no page shows it.

For residential users: The pantry is my default.

For business users: Receiving goes to one dry store by default.

What I see: "Make this the default" on a location and on a shelf, and the word "Default" in words beside the current one.

How it works:

1. I open a location and choose "Make this the default".
2. The previous default loses the mark.
3. On "Add an item" the default shelf is already chosen.

Notifications: none.

When something goes wrong:

- The default is deleted and one remains: that one takes over. Built.
- Several remain: nothing is chosen for me and the page asks.

Acceptance criteria:

1. One default location per workspace and one default shelf per location.
2. I can still choose another place.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

## Shelves

### Add a shelf

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to add shelves to a location, so that I can find things inside it.

Why I want this: "in the freezer" is not enough when the freezer is full.

For residential users: Door, top drawer, bottom drawer.

For business users: Numbered racks, or one shelf per product family.

What I see: Shelf name, Storage location (already chosen when I come from a location) and Position, with the hint "Shelves are listed in this order within their location".

How it works:

1. I choose "Add a shelf to this location".
2. I type "Door" and save.
3. I land on the shelf page: "Shelf added."

Notifications: none.

When something goes wrong:

- There is no location yet: "Add a location before you add a shelf." with a link.
- No name: I am asked for one.
- The location was deleted meanwhile: "location not found" and my text stays.

Acceptance criteria:

1. A shelf always belongs to one location.
2. The first shelf of a location is its default.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### See and open shelves

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to list my shelves and open one, so that I can see what is on it.

Why I want this: I want to check one drawer without reading the whole freezer.

For residential users: I open "Spice rack".

For business users: A picker opens the rack on the slip.

What I see: a list of shelves, each with "In" and its location. A shelf page shows location, position, "Items on this shelf" with a count, "Add an item to this shelf", Update and Delete.

How it works:

1. I open Shelves and follow a name.
2. I read the items or add one.

Notifications: none.

When something goes wrong:

- No shelves: "You have no shelves yet."
- Deleted shelf: "That shelf was not found."

Acceptance criteria:

1. Each shelf says which location it is in.
2. The shelf page lists only its own items.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Change a shelf

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to rename or reorder a shelf, so that the list matches the real layout.

Why I want this: screen reader users move through lists in order, so order matters.

For residential users: I list the door first.

For business users: Racks are listed in walking order.

What I see: the shelf form with name and position.

How it works:

1. I choose Update.
2. I change the name or position and save.

Notifications: none.

When something goes wrong:

- A negative position is not accepted.
- Deleted meanwhile: "not found".

Acceptance criteria:

1. Shelves are listed by position, then name.
2. Items stay on the shelf.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Delete a shelf

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to delete a shelf, so that the list has no places that do not exist.

Why I want this: a drawer is removed or two are merged.

For residential users: I take a rack out of the pantry.

For business users: Racking is reorganized.

What I see: the question "Delete Door and the 4 items on it? This cannot be undone." with Delete and Cancel. I also want "Move the items first".

How it works:

1. I choose Delete.
2. I move the items or confirm that they go too.

Notifications: planned: people with a role on the location are told when items were removed with it.

When something goes wrong:

- Today a shelf with items cannot be deleted from the web page. This is the same defect as for locations.

Acceptance criteria:

1. I am asked first.
2. Confirming removes the shelf and its items.
3. Moving first loses nothing.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Say how a shelf is filled

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to record where filling starts on a shelf, so that older stock gets used first.

Why I want this: rotation matters. The service stores eight fill orders, such as back left, across; no page shows them and nothing uses them yet.

For residential users: Rarely needed at home.

For business users: First in, first out on a kitchen or warehouse rack.

What I see: a "Fill order" choice on the shelf form, with each option written as a sentence.

How it works:

1. I choose "Starts back left, goes across".
2. The shelf page repeats the sentence.

Notifications: none.

When something goes wrong:

- An unknown value is refused.

Acceptance criteria:

1. The choice is described in words, not only a picture.
2. The default is back left, across.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Name who is responsible for a shelf

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to name owners of a shelf, so that everyone knows whose it is.

Why I want this: in a shared fridge, "whose is this" is the daily question. The service records owners; there is no page, and ownership restricts nothing.

For residential users: Each housemate has a shelf.

For business users: A station chef answers for a rack.

What I see: an "Owners" list on the shelf page with names, who named them and when, "Add an owner" and "Remove" with the person in the button name.

How it works:

1. I choose "Add an owner" and pick a person.
2. The status says "Sam is now an owner of Door."

Notifications: planned: the person named, or removed, is told.

When something goes wrong:

- Already an owner: "that user already owns the shelf".
- The person is not in this workspace: they cannot be picked.

Acceptance criteria:

1. A shelf can have several owners.
2. A removed owner can be added again.
3. Names are shown, never identifiers.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

## Items

### Add an item

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to add an item to a shelf, so that I know I have it.

Why I want this: this is the point of inventory.

For residential users: I put away groceries.

For business users: A delivery is received.

What I see: Item name, Quantity (1 to start), Unit, Shelf as "location / shelf", Expiry date (optional) and "Tell me when the quantity is at or below".

How it works:

1. I press "Add an item".
2. I type "Milk", 2, "l", pick the fridge door and an expiry date, and save.
3. I land on the item page: "Item added."

Notifications: planned: subscribers see it in the location activity, not as an interruption.

When something goes wrong:

- No shelf exists: "Add a shelf before you add an item."
- No name or no shelf: I am told which.
- A negative quantity is refused.
- No answer in time: I check the list before adding again.

Acceptance criteria:

1. Only name and shelf are required.
2. Quantity may have up to three decimals and never be negative.
3. The unit is free text.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Find an item

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to filter items by name, so that I can answer "do we have it, and where".

Why I want this: standing in a shop, I need one fast answer.

For residential users: I search "flour".

For business users: A cook searches "stock" across coolers.

What I see: on Items, "Filter by name" and Filter. A count says, for example, 2 items match "flour". Each line gives name, amount, notes and "On Top in Pantry."

How it works:

1. I type part of a name and filter.
2. The count is read.
3. I follow the item.

Notifications: none.

When something goes wrong:

- Nothing matches: "No items match."
- The service is down: the unavailable page, not an empty result.

Acceptance criteria:

1. Matching ignores case and finds part of a name.
2. Each result says where it is.
3. Planned: filter by location or type on the page.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### See everything on one page

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want one overview grouped by location and shelf, so that I can walk through my kitchen on screen.

Why I want this: it also puts expired and low items first.

For residential users: I check before the weekly shop.

For business users: A morning walk-through.

What I see: the Inventory page: a note naming what is expired or running low, with Dismiss, then a heading for each location with its count, and each shelf with its items.

How it works:

1. I open Inventory.
2. I move by headings.
3. I dismiss the note; it returns when the items in it change.

Notifications: none; the note is on the page itself.

When something goes wrong:

- Nothing stored: "You have no inventory." and how to start.
- Part cannot load: an error, not a partial list.

Acceptance criteria:

1. Headings follow location, then shelf.
2. Dismissing moves focus to the page heading.
3. Items in archived locations are not shown.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Open an item

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to read one item, so that I see everything recorded about it.

Why I want this: I want the exact date and quantity.

For residential users: I check an expiry date.

For business users: I check a stock figure before ordering.

What I see: quantity (with "Low" if it is), expiry date (with "Expired" or "Expires in 2 days"), low-stock level or "Off", shelf and location as links, Update and Delete.

How it works:

1. I follow the item name.
2. I read the fields.

Notifications: none.

When something goes wrong:

- It was deleted: "That item was not found."

Acceptance criteria:

1. Every note is in words and read with the value.
2. Planned: who added it and when.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Change an item and use things up

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to change the quantity, unit, date or name of an item, so that the record follows what I use.

Why I want this: inventory is only worth keeping if updating is quick.

For residential users: I used one of two cartons.

For business users: Counts after service.

What I see: the Update form. I also want "Use one" and "Used up" buttons on the item and in lists.

How it works:

1. I choose Update, change the quantity and save.
2. Or I choose "Use one" and hear "Milk: 1 l left."

Notifications: planned: a low alert if the change takes it to its low level.

When something goes wrong:

- Clearing the expiry date is silently ignored today. This is a defect.
- Less than zero is refused.
- Someone else changed it meanwhile: I want to be told before my count replaces theirs.

Acceptance criteria:

1. Changes to name, quantity, unit, date and low level work.
2. An optional field can be cleared.
3. Planned: one-step "Use one".

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Move an item

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a user, I want to move an item to another shelf, so that I do not delete and retype it.

Why I want this: things move from freezer to fridge to thaw. The service can move; the web form has no shelf choice when editing.

For residential users: Thawing meat.

For business users: Stock moved from receiving to a station.

What I see: "Move" on the item page, with a "Move to" list of "location / shelf".

How it works:

1. I choose Move, pick "Fridge / Bottom" and confirm.
2. The item page shows the new place.

Notifications: planned: subscribers of both places see it in their activity.

When something goes wrong:

- The target shelf was deleted: "shelf not found" and the item stays put.

Acceptance criteria:

1. Everything about the item is kept.
2. Only places I may change are offered.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Remove an item

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: implemented
- Story: As a user, I want to delete an item, so that the list has only what I have.

Why I want this: finished things should disappear.

For residential users: The jam is finished.

For business users: Spoiled stock is discarded; I want to record why.

What I see: "Delete Milk? This cannot be undone." with Delete and Cancel.

How it works:

1. I choose Delete.
2. I confirm.
3. I am told "Item deleted." and land on the item list.

Notifications: none today.

When something goes wrong:

- Already deleted: "It may already be deleted."
- Refused: the item stays and the reason is shown.

Acceptance criteria:

1. I am asked once.
2. Planned: a reason (used, spoiled, other) for business waste records.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Get back something I deleted

- Feature: FT-IM-001, FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a user, I want to restore something I deleted by mistake, so that one wrong press does not lose my records.

Why I want this: the service keeps deleted records, but nothing can bring them back.

For residential users: I deleted the wrong location.

For business users: A manager restores what a new employee removed.

What I see: a "Recently deleted" page with what, when, by whom, and "Restore".

How it works:

1. I open "Recently deleted".
2. I restore the freezer, and its shelves and items return with it.

Notifications: planned: the person who deleted it is told it was restored.

When something goes wrong:

- The parent is also deleted: I am asked to restore it first.
- Too old to restore: it is not listed.

Acceptance criteria:

1. Items deleted together return together.
2. The retention period is stated on the page.
3. The delete pages stop saying "This cannot be undone."

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Add several items at once

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a user, I want to type or paste a list and add it in one go, so that putting away a big shop is quick.

Why I want this: one form per item is more work than I will do. This is the "quick add" of the registry.

For residential users: A weekly shop.

For business users: A delivery note.

What I see: "Quick add": a shelf choice and a text box, one item per line, such as "2 l milk". Then a table to check before saving.

How it works:

1. I paste ten lines and choose "Check".
2. Each line shows name, quantity and unit; unclear ones are marked in words.
3. I fix them and choose "Add 10 items".

Notifications: none.

When something goes wrong:

- Some fail: I am told which, and only those stay in the box.
- More than 50 lines: I am asked to split them.

Acceptance criteria:

1. Nothing is saved before I check.
2. A failed line never loses the others.
3. Retrying does not add the successful ones twice.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Add an item by scanning its barcode

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a user, I want to scan a barcode, so that the item is filled in for me.

Why I want this: typing product names is slow and error-prone. An item can already store a barcode, but nothing scans or looks one up.

For residential users: I scan with my phone.

For business users: Receiving staff scan cases.

What I see: "Scan barcode" beside the name field, and always a field to type the number instead.

How it works:

1. I scan.
2. A sound and a spoken message give the product name.
3. I set quantity and shelf and save.

Notifications: none.

When something goes wrong:

- Camera refused: I am told how to allow it, or I type the number.
- Unknown code: the number is kept and I type the name.
- The lookup is down: the same, and adding still works.

Acceptance criteria:

1. Scanning is never the only way.
2. Success and failure are announced, not only shown.
3. Nothing is saved without my confirmation.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

## Access, invitations and sharing

### Give people roles on a location

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a location administrator, I want to give a person a role on one location, so that they can do exactly what I intend and no more.

Why I want this: my housemate may use the pantry but not my medicine fridge. Today roles cover a whole workspace.

For residential users: A child is a viewer of the pantry.

For business users: Cooks are contributors to their station; a head chef manages all coolers.

What I see: a "People" page for the location: name, role, who gave it and when, "Change" and "Remove" named with the person, and "Add a person".

How it works:

1. I choose "Add a person", pick Jill and Contributor.
2. I choose "Grant access".
3. Jill appears in the list and has the role at once.

Notifications: Jill is told who gave her which role on which location.

When something goes wrong:

- Jill already has a role: I am offered to change it.
- A role above mine is not offered and is refused if sent.
- Not confirmed: I am not told she has access.

Acceptance criteria:

1. Four roles per location.
2. Private locations are invisible to people with no role.
3. Each grant is recorded.
4. There is a plan for existing inventory so nobody loses access on the day this ships.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Ask for access to inventory

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As a member, I want to ask for a role, so that I can help without chasing someone.

Why I want this: a new housemate or hire needs to get in. Asking for a role in a whole workspace is built, without a page; asking for one location is planned.

For residential users: A partner asks to manage the kitchen.

For business users: A new cook asks on the first shift.

What I see: "Ask for access" with the role, an optional reason, and "Send request". Then: "Request sent. It can be answered until" and the date, with "Withdraw".

How it works:

1. I follow a link to the workspace or location.
2. I choose Contributor and send.
3. My request is listed as waiting.
4. It expires after 5 days.

Notifications: those who may grant the role are told; I am told the answer or the expiry.

When something goes wrong:

- Already asked, a member or the owner: I am told which.
- Not found or not visible: one answer, "not found".
- No confirmation: I check my requests before asking again.

Acceptance criteria:

1. One open request at a time.
2. No access until approved.
3. I can see every request I made and its state.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Approve or reject an access request

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As an owner or administrator, I want to answer requests, so that only the right people get in.

Why I want this: access to what I store is my decision. The service does this; there is no page.

For residential users: I approve my partner.

For business users: A manager approves new staff.

What I see: a "Requests" list: who, which role, their reason, when it expires, with "Approve" and "Reject" named with the person.

How it works:

1. I follow the notification.
2. I approve or reject, with an optional reason.
3. The request leaves the list.

Notifications: the person is told the answer and the reason.

When something goes wrong:

- Someone answered first: "This request is no longer waiting."
- It expired: I am told.
- The role is above what I may grant: I cannot approve it.

Acceptance criteria:

1. Every answer is recorded.
2. A rejected person may ask again.
3. An approved person can switch to the workspace.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Change or revoke access

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: in progress
- Story: As an owner or administrator, I want to change or remove a role, so that access ends when it should.

Why I want this: people move out and leave jobs. Revoking a workspace role is built; per location and changing a role are planned.

For residential users: A housemate moves out.

For business users: An employee leaves on their last day.

What I see: "Change" and "Remove" beside each person, and a confirmation saying what they lose.

How it works:

1. I choose "Remove Sam" and confirm.
2. Sam loses access at once.

Notifications: Sam is told. This one cannot be turned off.

When something goes wrong:

- A role above mine: refused.
- The last administrator cannot be removed.
- Not confirmed: the person is still shown.

Acceptance criteria:

1. Removal takes effect on the next request.
2. What they added stays.
3. The change is recorded.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Leave a shared location

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a member, I want to leave a location shared with me, so that I stop seeing it and its alerts.

Why I want this: I no longer help with the church pantry.

For residential users: I leave a relative's freezer.

For business users: I leave a site I no longer work at, if I am allowed.

What I see: "Leave this location" on its page.

How it works:

1. I choose it and confirm.
2. It leaves my lists and my subscription ends.

Notifications: its administrators are told.

When something goes wrong:

- I am the owner or last administrator: I must hand it over first.

Acceptance criteria:

1. Leaving needs no approval.
2. My additions stay.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Invite someone to a location

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a location administrator, I want to invite a person by email, so that someone who is not a member can help.

Why I want this: my sibling looks after our parent's kitchen from another household.

For residential users: A caregiver or relative.

For business users: A temporary event team; an outside bookkeeper with view access.

What I see: "Invite someone": email address, role, optional message, "Send invitation".

How it works:

1. I send it.
2. The status says who was invited and until when.
3. It waits in "Invitations" until answered.

Notifications: the person gets an email, and a notification if they have an account.

When something goes wrong:

- A bad address is refused.
- Already invited: I am offered to send again.
- The email cannot be sent: the invitation is shown as not delivered.
- People outside my organization need a design decision before this is built.

Acceptance criteria:

1. It never says whether an address has an account.
2. It expires after 5 days.
3. No access until accepted.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Accept or decline an invitation

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As an invited person, I want to see what I am offered and answer, so that nothing is added to my account without me.

Why I want this: I should know who is asking and what I would see.

For residential users: A relative invites me to their pantry.

For business users: A client invites me as a supplier or consultant.

What I see: who invited me, the location, the role in a sentence, the message, "Accept" and "Decline".

How it works:

1. I open the link and sign in or register.
2. I accept, and the location appears in my list.

Notifications: the inviter is told the answer.

When something goes wrong:

- Expired or withdrawn: I am told and can ask for a new one.
- Signed in as another address: I am told which address it was sent to.

Acceptance criteria:

1. Declining shares nothing about me.
2. I can leave later.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Manage the invitations I have sent

- Feature: FT-IM-002
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As an administrator, I want to see and withdraw invitations, so that no old offer is left open.

Why I want this: I may invite the wrong address.

For residential users: I withdraw an invitation to a relative.

For business users: A manager reviews open invitations monthly.

What I see: a list with address, role, sent date, state, "Send again" and "Withdraw".

How it works:

1. I choose "Withdraw" and confirm.
2. The link stops working.

Notifications: none to the invited person unless they had already seen it in the app.

When something goes wrong:

- It was accepted meanwhile: I am sent to the People page to remove the role.

Acceptance criteria:

1. Every state is written in words.
2. A withdrawn link gives no access.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Share an item to a chat

- Feature: FT-MS-003
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to share an item into a chat, so that I can ask about it where we talk.

Why I want this: "this expires tomorrow, who wants it?"

For residential users: A family chat.

For business users: A kitchen channel.

What I see: "Share" on the item, a channel choice, an optional message and "Send". The card is a link with name, amount, date and place as text.

How it works:

1. I choose Share, pick the family channel and send.

Notifications: chat notifications as usual.

When something goes wrong:

- Someone without access follows the link: they see that they have no access.
- Chat is down: only Share is unavailable.

Acceptance criteria:

1. The card never grants access.
2. The card is readable as text.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

## Alerts and subscriptions

### Subscribe to a location

- Feature: FT-IM-004
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a user, I want to subscribe to a location, so that I hear what happens there.

Why I want this: I want to know about the shared fridge, not about every shelf in the building.

For residential users: I follow the kitchen, not the garage.

For business users: A chef follows their coolers. Webhooks can feed another system.

What I see: "Notifications" on the location page: checkboxes for low stock, expiry, items added or removed, and how to reach me: in the app, push, email or webhook.

How it works:

1. I tick low stock and expiry, choose in the app, and save.
2. The page says "You are subscribed."

Notifications: these follow my choices. Several changes close together are gathered into one message.

When something goes wrong:

- A webhook address that fails is reported to me and paused.
- I lose access: the subscription ends.

Acceptance criteria:

1. I can unsubscribe in one step.
2. Only people with access can subscribe.
3. Nothing is sent that I did not choose.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Be told when my item runs low

- Feature: FT-IM-005
- Account types and role: Residential, Commercial
- Status: in progress
- Story: As a user, I want to be told when something I added drops to its low level, so that I buy more in time.

Why I want this: I notice we are out of coffee when I want coffee. The level and the "Low" note are built; no message is sent.

For residential users: Coffee, milk, medicine.

For business users: Staples before a service.

What I see: today, "Low" beside the item and in the overview note. I want a notification that says the item, amount left and place.

How it works:

1. I set "Tell me when the quantity is at or below" to 1.
2. The quantity drops to 1.
3. I get one notification.

Notifications: sent once when it crosses the level, not on every later change. Astri words it, with the same facts.

When something goes wrong:

- Level 0 turns it off.
- The alert service is down: the page note still shows, and the alert is sent when it returns.

Acceptance criteria:

1. Low means at or below a level above zero.
2. One alert per crossing.
3. It goes to the person who added the item.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Be told about low stock where I subscribe

- Feature: FT-IM-006
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a subscriber, I want low alerts for everything in a location, so that whoever is near a shop can pick it up.

Why I want this: it should not depend on who added the milk.

For residential users: The household shares the job.

For business users: A manager sees every low staple.

What I see: the same alert, naming the location and who added it.

How it works:

1. I subscribe with "low stock".
2. Any item there crosses its level.
3. Each subscriber gets one alert.

Notifications: one per person, even if they also added the item.

When something goes wrong:

- Many at once: one summary listing them.
- I lost access: nothing more is sent.

Acceptance criteria:

1. Only subscribers with access receive it.
2. No duplicate with the own-item alert.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Be told when my item will expire

- Feature: FT-IM-007
- Account types and role: Residential, Commercial
- Status: in progress
- Story: As a user, I want warning before something I added expires, so that I use it and waste less.

Why I want this: food at the back is forgotten. The page notes are built; no message is sent.

For residential users: Yogurt and leftovers.

For business users: Dated stock, where it is also a safety matter.

What I see: today, "Expired", "Expires today" or "Expires in 2 days". I want a message with the same words and the place, and a setting for how many days ahead, 3 to start.

How it works:

1. I enter an expiry date.
2. Three days before, I am told.
3. I am told again on the day.

Notifications: gathered into one daily message at a time I choose.

When something goes wrong:

- No date: no alert.
- The date was changed or the item removed: no stale alert.
- The scheduler was down: late alerts say they are late.

Acceptance criteria:

1. Warning days are mine to set.
2. Each item warns once ahead and once on the day.
3. My time zone decides the day.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Be told about expiry where I subscribe

- Feature: FT-IM-008
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a subscriber, I want expiry warnings for a whole location, so that the group uses things in time.

Why I want this: shared food spoils because everyone thinks someone else knows.

For residential users: The family fridge.

For business users: A kitchen team preparing the day's menu.

What I see: a daily list grouped by date, each item a link.

How it works:

1. I subscribe with "expiry".
2. Each morning I get what expires within my warning days.

Notifications: one daily summary per location; nothing when nothing is due.

When something goes wrong:

- Failure to send is retried, not silently dropped.

Acceptance criteria:

1. Only for locations I may see.
2. No duplicate with my own-item warnings.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

## Ordering

### Order items from a supplier

- Feature: FT-IM-009
- Account types and role: Residential, Commercial
- Status: planned
- Story: As a user, I want to reorder low items from a service provider, so that restocking takes a minute.

Why I want this: knowing I am low is half the job.

For residential users: I send my low list to a grocery service.

For business users: A kitchen orders from its usual supplier, with an approval step.

What I see: "Order" on a low item and "Order low items" on the overview: a basket with item, quantity, supplier, price and any substitution, then "Review" and "Place order".

How it works:

1. I choose "Order low items".
2. I check and change the basket.
3. I choose the supplier and place the order.
4. I get a confirmation and later a delivery message. Receiving offers to add the items to inventory.

Notifications: order placed, changed, delivered or failed.

When something goes wrong:

- The supplier is down: my basket is kept.
- Out of stock: I approve substitutes, never silently.
- No confirmation: I am told not to order again until checked.

Acceptance criteria:

1. Nothing is ordered without my explicit confirmation.
2. The total is shown first.
3. One press can never order twice.
4. There is no fee to me; the supplier pays.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

## Acting for another person

### Add and change items for another person as a contributor

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a contributor, I want to add and change items on behalf of someone, so that their record is right when I do the putting away.

Why I want this: I unpack groceries for a relative who cannot easily use the app.

For residential users: Caring for a parent.

For business users: A prep cook records a delivery for the station chef.

What I see: "Acting for" and a person choice, and a banner "You are adding for Ana" that stays on the page.

How it works:

1. I choose Ana.
2. I add milk.
3. The item records "added by Jack for Ana".
4. Ana's alerts apply to it.

Notifications: Ana is told, gathered into one message per session.

When something goes wrong:

- Ana has not allowed it, or I may not change this location: refused.
- The permission ends while I work: my text stays and I am told.

Acceptance criteria:

1. Only people who allowed it are listed.
2. Both names are recorded.
3. I can change only what a contributor may.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Create and change locations and shelves for another person

- Feature: FT-IM-001
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a manager or administrator, I want to set up locations and shelves on behalf of someone, so that they start with a working inventory.

Why I want this: setting up is the hardest part.

For residential users: I set up a parent's kitchen.

For business users: An administrator sets up a new site for its manager.

What I see: the usual forms with an "Owner" choice and the banner.

How it works:

1. I choose the person as owner.
2. I add locations and shelves.
3. They own them from the start.

Notifications: the owner is told what was set up and by whom.

When something goes wrong:

- The person is outside the workspace: invite them first.
- I am not allowed: the choice is not offered.

Acceptance criteria:

1. The owner is the other person.
2. I keep only my own role.
3. Both names are recorded.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Add and change items for another person as a manager or administrator

- Feature: FT-IM-003
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a manager or administrator, I want to correct anyone's items on their behalf, so that stock records are accurate.

Why I want this: counts drift and someone has to fix them.

For residential users: I fix a child's entry.

For business users: A manager corrects a count after an audit.

What I see: the item pages with "Added by" shown, and a reason field on changes to others' items.

How it works:

1. I change the quantity and give a reason.
2. The history shows old value, new value, who and why.

Notifications: the person who added it is told.

When something goes wrong:

- Changed meanwhile: I see the new value before saving over it.

Acceptance criteria:

1. The original adder stays recorded.
2. Business changes keep a history.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).

### Change location settings and subscriptions for another person

- Feature: FT-IM-002, FT-IM-004
- Account types and role: Residential, Commercial, Supplier
- Status: planned
- Story: As a manager or administrator, I want to change location settings and notification choices for someone, so that they hear what they need without doing the setup.

Why I want this: a relative should get expiry warnings but will not find the settings.

For residential users: I set up warnings for a parent.

For business users: A manager subscribes a new hire to their station.

What I see: the settings pages with the banner "You are changing settings for Ana".

How it works:

1. I choose the person and set their subscription.
2. They are told and can change or turn it off.

Notifications: the person is always told.

When something goes wrong:

- They have no access to the location: grant it first.
- Their private contact details are never shown to me.

Acceptance criteria:

1. Their own later choice wins.
2. I cannot add a new email or webhook for them.
3. Each change is recorded.

Note: The signals, API calls and examples are in [Inventory: signals and API](inventory-interfaces.md).
