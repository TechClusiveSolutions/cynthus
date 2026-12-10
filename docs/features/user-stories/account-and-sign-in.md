# User stories: accounts and sign-in

Registration, email verification, sign-in, Google sign-in, forgotten passwords, lockout, web sessions and account details (FT-AM). Part of cynthus issue 107, written under issue 111. These stories are written as the project owner asking a developer for a feature. Stories are listed by title.

## Where things stand

- Built, with web pages: creating an account with email and password, verifying the address, sending the verification email again, signing in, "Remember me", signing in with Google, forgotten and reset passwords, lockout, staying signed in, signing out, and a small Account page.
- Not built: changing contact details, changing a password while signed in, changing an email address, linking Google to an existing account, a list of signed-in devices, closing an account, subscriptions, and the business and partner profile pages (FT-AM-001, 003 to 007).
- Tenants, workspaces, roles and access requests are in the issue 112 stories. Food preferences and the medical profile (FT-AM-002) are in the issue 113 stories.
- Page layouts, wording and rules are proposals wherever a story does not say they are built.

## Known problems in what is built

Found by reading the code, not by running it. It needs an issue.

1. A new account has no workspace, and the web has no way to make one or switch to one. The services refuse requests that need a workspace, so a person who has just signed up and signs in should not be able to use inventory.

## How every account page behaves

These are requirements of every story below.

### Layout

1. Pages for visitors (sign in, create account, check your email, verify, forgot password, new password) have no navigation. Each has a "Skip to main content" link, one level 1 heading, a short explanation, one form, and links to the next sensible places.
2. The Account page is a signed-in page: header, navigation as a list of links, main area, footer.
3. Every field has a visible label. Hints and errors are tied to their fields. Password fields work with password managers, and paste is never blocked.
4. Focus goes to the first thing I need to do, or to the heading when a page reports a result.
5. Everything works with the keyboard alone and with a screen reader, to WCAG 2 AA. There is no puzzle, picture test or time limit that I cannot extend.

### What I see while I wait

The button I pressed cannot be pressed twice and a status message says what is happening. The answer is announced. If I am refused, what I typed stays, except that a password is never kept anywhere.

### When something is down

- **The sign-in service cannot be reached:** I am told it is not available. I am not told my password is wrong, and it does not count toward a lock.
- **The email cannot be sent:** my account is still made, and I can ask for the email again.
- **The audit system or the message bus is down:** signing in still works. Built.
- **Services behind the site are down:** signed-in pages show "Service unavailable" with "Try again". Built.
- **My connection drops:** a message says I am offline and my text stays. Proposed.

### What I am told, and what strangers are not

Account messages go to my email address as plain text with any link on its own line. A stranger must not learn whether an address has an account from the forgotten password or resend pages. Registration is the one exception: it says an address is already registered, which was chosen so that forgetful people are not left guessing.

### Residential, business, supplier, provider and partner users

Every person has their own sign-in, whatever kind of account they work in. A household, a restaurant, a supplier or a partner organization is a tenant with workspaces, not a shared password. Staff leaving a business lose access to it and keep their own account. Provider and partner accounts hold health or commercial data, so I want a second sign-in step required for them (proposed).

### Helping another person

An administrator or support person never sees, sets or asks for anyone's password. They can only send the same emails the person could send themselves, and the person is told who asked.

## Creating an account

### Create an account with email and password

- Feature: FT-AM-001
- Account types and role: Residential, Commercial, Supplier, Provider, Partner; a visitor
- Status: implemented
- Story: As a visitor, I want to create an account with my email address and a password, so that I can start using Cynthus Life.

Why I want this: signing up is the first thing anyone does, and if it is confusing they never come back. It must be short and it must be fully usable without sight.

What I see: from the sign-in page, "Create an account". The heading says "Create your Cynthus Life account". A sentence tells me a link will be emailed and that I can sign in once I have used it. The form has Email address, Password with a hint, Confirm password and "Create account". Below are "Continue with Google" when it is available, and a link to sign in.

How it works:

1. Focus is in the email field.
2. I type my address and a long password, twice, and submit.
3. I land on "Check your email", which names the address the link went to.
4. I am not signed in yet.

Notifications: one email, "Verify your email address for Cynthus".

When something goes wrong:

- The passwords differ: "The two passwords do not match." Focus moves to Confirm.
- The password is weak: the reasons are listed in words and focus moves to the password.
- The address is not valid: "Enter a valid email address."
- The address has an account: "That email address already has an account. Sign in instead."
- The service is down: "The registration service is not available." My address stays.
- The email could not be sent: the account exists, and "Send it again" works later.

Acceptance criteria:

1. A password has 12 to 1000 characters and is not my address, the part before the @, or a very common password. Digits and symbols are not required.
2. Capital letters and spaces around an address do not make a second account.
3. No sign-in is given until the address is verified.
4. A refused registration creates nothing.

### Verify my email address

- Feature: FT-AM-001
- Account types and role: all; a new account holder
- Status: implemented
- Story: As a new account holder, I want to confirm my address by opening a link, so that nobody can make an account in my name.

Why I want this: the address is how I recover my account, so it has to really be mine.

What I see: the link opens a page that says it is verifying, then changes its heading to "Email address verified", says which address, and offers "Sign in". Focus goes to the heading.

How it works:

1. I open the link in the email.
2. The code is removed from the address bar.
3. The account can now sign in.

Notifications: none after verifying.

When something goes wrong:

- The link is old, already used or incomplete: "This link did not work", with "Send a new verification email".
- The service is down: the same heading with the reason and "Try again in a moment". My link is not used up.

Acceptance criteria:

1. A link works once and for 24 hours.
2. Asking for a new link ends the older ones.
3. The page does not say why a link failed beyond what is safe to know.

### Send the verification email again

- Feature: FT-AM-001
- Account types and role: all; a new account holder
- Status: implemented
- Story: As a new account holder, I want the verification email sent again, so that a lost email does not lock me out.

Why I want this: mail goes to spam, gets deleted or arrives late.

What I see: on "Check your email", a note to look in spam and "Send it again". If the page does not know my address it asks for it. A sign-in that is refused for an unverified address links here.

How it works:

1. I choose "Send it again".
2. I read "If an account is waiting for this address, we have sent a new link. A new email can be sent once a minute."

Notifications: the new email.

When something goes wrong: if the service is down I am told the email could not be requested.

Acceptance criteria:

1. The answer is the same whether or not the address has an account.
2. At most one email a minute is sent to an address.

### Create an account by signing up with Google

- Feature: FT-AM-001
- Account types and role: all; a visitor
- Status: implemented
- Story: As a visitor, I want to use my Google account to join, so that I do not have to remember another password.

Why I want this: fewer passwords means fewer lockouts.

What I see: "Continue with Google", shown only when it will work.

How it works:

1. I choose it and approve at Google.
2. If Google has verified my address, an account is made and I am signed in, on the inventory page.
3. If it has not, I get a verification email and must use it first.
4. My Google name is offered as my display name.

Notifications: a verification email only when needed.

When something goes wrong, the sign-in page says why in words and takes focus: cancelled, not available, no email address from Google, account cannot sign in, or "An account with the email address of your Google account already exists. Sign in with your password instead."

Acceptance criteria:

1. Google is never linked silently to an account that already exists.
2. Nothing is stored from Google that lets Cynthus act as me there.

### Join through an invitation

- Feature: FT-AM-001
- Account types and role: all; an invited person
- Status: planned
- Story: As someone who has been invited, I want to create my account from the invitation, so that I arrive where I was invited without hunting for it.

Why I want this: an invitation to a family or a kitchen is the most common way someone new arrives.

What I see: the invitation email says who invited me, to what, and as which role. Its link opens the account form with my address filled in.

How it works:

1. I open the link and create my account, or sign in if I have one.
2. I see the invitation again with Accept and Decline. Nothing is granted until I accept.
3. The inviter is told what I chose.

Notifications: the invitation, and the answer to the inviter.

When something goes wrong: an expired or withdrawn invitation says so and names who to ask.

Acceptance criteria:

1. An invitation works only for the address it was sent to.
2. Opening it grants nothing.
3. Inviting someone from another organization needs an architecture decision first.

## Signing in and staying signed in

### Sign in with my email and password

- Feature: FT-AM-001
- Account types and role: all
- Status: implemented
- Story: As an account holder, I want to sign in, so that I reach my own things and nobody else does.

Why I want this: this is done more often than anything else, so it must be quick.

What I see: "Sign in to Cynthus Life", Email address, Password, "Remember me on this device", "Sign in", then "Continue with Google", "Forgot your password?" and "Create an account".

How it works:

1. Focus is in the email field, or in the password field when my address is remembered.
2. I submit and land on the inventory page.

Notifications: none for an ordinary sign-in.

When something goes wrong:

- Wrong address or password: "invalid username or password", without saying which.
- Not verified: I am told to verify, with a link to send the email again.
- Locked: I am told for how long, with a link to reset the password.
- Service down: "The sign-in service is not available".

Acceptance criteria:

1. A wrong address and a wrong password give the same answer.
2. The session is kept where page scripts cannot read it.
3. Another site cannot sign me in or out.

### Be remembered on my own device

- Feature: FT-AM-001
- Account types and role: all
- Status: implemented
- Story: As an account holder on my own device, I want to be remembered, so that I sign in less often.

Why I want this: I use my own phone and computer every day.

What I see: the checkbox with a hint saying it keeps my address, never my password, and keeps me signed in longer. Next time the address is filled in and the password field is read to me as "Signing in as" my address.

How it works:

1. I tick the box and sign in. I stay signed in for up to 30 days instead of 12 hours.
2. I clear the box and sign in to forget the address.

Notifications: none.

When something goes wrong: nothing extra; the sign-in rules apply.

Acceptance criteria:

1. No password or token is kept where it can be read.
2. The remembered address is changed only after a successful sign-in.

### Stay signed in while I work

- Feature: FT-AM-001
- Account types and role: all
- Status: implemented
- Story: As a signed-in user, I want my session to renew itself, so that I am not thrown out in the middle of a task.

Why I want this: losing a half-written recipe because a timer ran out is unacceptable.

What I see: nothing. The Account page says until when I stay signed in.

How it works:

1. The short-lived access is renewed shortly before it runs out, in one tab at a time.
2. When the whole sign-in ends I am sent to the sign-in page.

Notifications: none. Proposed: a warning some minutes before the end, with a way to keep my unsent text.

When something goes wrong: if renewing fails because a service is down, it is tried again and I am not signed out for that reason.

Acceptance criteria:

1. A sign-in lasts at most 12 hours, or 30 days when remembered, and renewing does not extend it.
2. A copy of a used renewal token ends the whole sign-in.

### Sign out

- Feature: FT-AM-001
- Account types and role: all
- Status: implemented
- Story: As a signed-in user, I want to sign out, so that the next person at this device cannot see my information.

Why I want this: households and kitchens share screens.

What I see: "Sign out" on the Account page.

How it works:

1. I choose it and land on the sign-in page.
2. This sign-in can no longer be renewed.

Notifications: none.

When something goes wrong: if the sign-in service is down, this browser still forgets the session.

Acceptance criteria:

1. After signing out, Back does not show my data.
2. Signing out on one device leaves my other devices signed in.

### See and end my other sessions

- Feature: FT-AM-001
- Account types and role: all
- Status: planned
- Story: As an account holder, I want to see where I am signed in and end any of it, so that a lost phone does not stay open.

Why I want this: I lose things, and staff share counter tablets.

What I see: on Account, "Where you are signed in": a table with device and browser, when it started, when it ends, which one is this one, and "Sign out" on each, plus "Sign out everywhere else".

How it works:

1. I choose a session and confirm.
2. It can no longer be renewed, and I am told how long it may still work.

Notifications: an email when a new device signs in, which I can turn off.

When something goes wrong: if the list cannot be loaded, I can still change my password, which ends every session.

Acceptance criteria:

1. Only I see my sessions.
2. Ending a session takes effect within 15 minutes at most.

### Use a second step when signing in

- Feature: FT-AM-001
- Account types and role: all; required for Provider and Partner
- Status: planned
- Story: As an account holder, I want a second step at sign-in, so that a stolen password is not enough.

Why I want this: this account holds health information.

What I see: on Account, "Add a second step", with a passkey or a code from an authenticator app, and recovery codes as plain text I can save.

How it works:

1. I set it up and prove it works before it is turned on.
2. At sign-in I am asked for it after my password.

Notifications: an email whenever a second step is added or removed.

When something goes wrong: I use a recovery code. No method relies only on seeing a picture or hearing audio.

Acceptance criteria:

1. Wrong codes count toward the lock.
2. Removing the second step asks for it first.

## Passwords and lockout

### Reset a forgotten password

- Feature: FT-AM-001
- Account types and role: all
- Status: implemented
- Story: As someone who has forgotten the password, I want a link by email, so that I can get back in without calling anyone.

Why I want this: it happens to everyone.

What I see: "Forgot your password?", one email field and "Send the link". Then: "If an account is waiting for this address, we have sent a link to choose a new password." The link opens "Choose a new password" with the password rules.

How it works:

1. I ask for the link and open it.
2. I type a new password twice.
3. I read "Password changed" and that every signed-in device was signed out, then sign in.

Notifications: the reset email, and an email saying the password was changed.

When something goes wrong:

- Old or used link: "This link did not work", with "Send a new link".
- Weak password: the reasons, and the link still works.
- Service down: the link is not used up.

Acceptance criteria:

1. A reset link works once and for one hour.
2. A reset signs out every device and lifts any lock.
3. An unverified address gets a verification email instead.

### Be protected when someone guesses my password

- Feature: FT-AM-001
- Account types and role: all
- Status: implemented
- Story: As an account holder, I want repeated wrong passwords to lock my account, so that guessing cannot succeed in the end.

Why I want this: the account holds health and household data.

What I see: when locked, how long to wait and a link to reset. For a lock that does not end by itself, that a reset is needed.

How it works:

1. Three wrong passwords in a row lock the account for an hour.
2. Six in six hours lock it for a day.
3. A further lock after that, or 20 failures in 30 days, lasts until I reset the password.
4. One address that fails 30 times in 15 minutes is refused for a while, whatever accounts it tries.

Notifications: an email when a lock starts, with no link that signs anyone in.

When something goes wrong: a reset is always the way out. If the email cannot be sent, the lock still stands.

Acceptance criteria:

1. While locked, even the right password is refused.
2. Wrong passwords never reveal whether an address is registered, until a lock starts.

### Change my password while signed in

- Feature: FT-AM-001
- Account types and role: all
- Status: planned
- Story: As a signed-in user, I want to change my password, so that I need not pretend to have forgotten it.

Why I want this: I change it when I think someone saw it.

What I see: on Account, "Change password": current password, new password, confirm.

How it works:

1. I submit all three.
2. Other devices are signed out and this one stays.

Notifications: an email saying it changed.

When something goes wrong: a wrong current password counts toward the lock.

Acceptance criteria:

1. The current password is always required.
2. An account made with Google can set a first password through the reset link.

### Help someone who cannot get in

- Feature: FT-AM-001
- Account types and role: Commercial, Supplier, Partner; workspace administrator
- Status: planned
- Story: As an administrator, I want to send a staff member a reset link, so that I can help without knowing their password.

Why I want this: a new cook is locked out at the start of a shift.

What I see: on the member's page, "Send password reset email", with a confirmation naming the person.

How it works:

1. I confirm.
2. The person gets the usual email, naming who asked.
3. I only see that it was sent.

Notifications: the email to the person.

When something goes wrong: the one-a-minute limit applies, and I am told when I can try again.

Acceptance criteria:

1. I cannot see, set or receive their password or link.
2. I cannot unlock or take over the account any other way.
3. It is recorded with both names.

## My account details

### Use the Account page

- Feature: FT-AM-001
- Account types and role: all
- Status: in progress
- Story: As a signed-in user, I want one Account page, so that everything about my sign-in is in one place.

Why I want this: I should not have to guess where settings live.

What I see today: the heading Account, until when I stay signed in, whether live updates are on, my role, "Sign out", and an About note.

What I want, in order, each under its own heading: Contact details, Sign-in and security, Notifications, Subscription, About.

How it works:

1. I open Account from the navigation.
2. Each section has its own Save, and says what happened.

Notifications: see each story.

When something goes wrong: a section that cannot load says so and the others still work.

Acceptance criteria:

1. Headings let me jump between sections.
2. Saving one section does not discard text in another.

### Manage my contact details

- Feature: FT-AM-001
- Account types and role: all
- Status: planned
- Story: As a user, I want to keep my name, phone number and contact preferences up to date, so that Cynthus and the people I share with can reach me properly.

Why I want this: the registry asks for name, email, phone and communication preferences. Only the display name exists today, and it belongs to the profile.

What I see: Name, Display name, Email address (changed separately), Phone number marked optional, and how I want to be contacted: email, in the app, or both, per kind of message.

How it works:

1. I change a field and save.
2. I can clear an optional field, and it is really cleared.

Notifications: an email when the phone number changes.

When something goes wrong: a bad phone number is explained next to the field and the rest of my text stays.

Acceptance criteria:

1. Only I can change my details.
2. People who share a workspace see my display name, not my phone number, unless I choose.

### Change my email address

- Feature: FT-AM-001
- Account types and role: all
- Status: planned
- Story: As a user, I want to change my email address safely, so that I keep my account when I change providers or jobs.

Why I want this: the address is my sign-in and my recovery route.

What I see: "Change email address": new address and current password.

How it works:

1. I submit. A link goes to the new address and a notice to the old one.
2. The change happens only when the link is used.

Notifications: both emails, and one when it completes. The old address can cancel for a few days.

When something goes wrong: an address that already has an account is refused only after the new address is proven, so strangers learn nothing.

Acceptance criteria:

1. Until verified, I sign in with the old address.
2. Other devices are signed out after the change.

### Link Google to my account

- Feature: FT-AM-001
- Account types and role: all
- Status: planned
- Story: As a signed-in user, I want to link or unlink Google, so that I can choose how I sign in.

Why I want this: an existing account cannot use Google today.

What I see: under Sign-in and security, "Link Google" or "Unlink Google".

How it works:

1. I enter my password, then approve at Google.
2. Both ways then work.

Notifications: an email on linking and unlinking.

When something goes wrong: a Google account already linked elsewhere is refused.

Acceptance criteria:

1. Linking needs me to be signed in.
2. I cannot unlink my only way in.

### Close my account

- Feature: FT-AM-001
- Account types and role: all
- Status: planned
- Story: As a user, I want to close my account and take my data, so that I stay in control of it.

Why I want this: people have a right to leave.

What I see: "Download my data" and "Close my account", with a plain list of what is deleted, what a business keeps, and for how long I can change my mind.

How it works:

1. I confirm with my password.
2. If I own a workspace others use, I must hand it over or tell them first.
3. I am signed out everywhere and the account closes after the waiting time.

Notifications: an email now, and one when it is done. Members of my workspaces are told.

When something goes wrong: if any part cannot be deleted yet, I am told and it is finished later.

Acceptance criteria:

1. Business records stay with the business.
2. The legal retention rules are written down before this is built.

## Subscription

### Manage my subscription preferences

- Feature: FT-AM-003
- Account types and role: all; the account owner
- Status: planned
- Story: As the account owner, I want to see and change my plan and add-ons, so that I pay for what I use.

Why I want this: households and businesses grow and shrink.

What I see: the current plan, its price, renewal date and add-ons, then a table comparing plans in text, with no meaning shown by color alone.

How it works:

1. I choose a plan and see what changes, what it costs and when.
2. I confirm.

Notifications: a receipt, and a reminder before renewal.

When something goes wrong: a failed payment says so and keeps the current plan for a stated grace time. If billing is down, nothing changes.

Acceptance criteria:

1. Only the owner can change the plan.
2. A downgrade never deletes data without warning.

## Business and partner accounts

### Manage business contact details

- Feature: FT-AM-004
- Account types and role: Commercial, Supplier, Provider; owner or administrator
- Status: planned
- Story: As a business user, I want to manage my organization's contact details and public description, so that customers find correct information.

Why I want this: wrong hours or addresses lose business.

What I see: legal name, trading name, addresses, phone, email, regions served, and the public description, with a preview marked as what others see.

How it works:

1. I edit and save.
2. Public fields are marked as public before I save.

Notifications: other administrators are told what changed and by whom.

When something goes wrong: two people editing at once are told, and neither loses text.

Acceptance criteria:

1. Ordinary staff can read but not change these.
2. Every change records who and when.

### Open a partner account page

- Feature: FT-AM-005
- Account types and role: Partner
- Status: planned
- Story: As a partner, I want one place to manage my partner account, so that contributions, devices, promotions and reports are together.

Why I want this: partners are not households and should not wade through meal pages.

What I see: a partner navigation with Overview, Contributions, Devices, Promotions, Reports and Account. Overview lists what needs attention.

How it works:

1. I sign in as a partner member and land there.
2. Sections I may not use are not offered.

Notifications: items needing attention appear on Overview and by email.

When something goes wrong: a section whose service is down says so.

Acceptance criteria:

1. Only members of the partner organization get in.
2. Partners see no one's household data.

### Manage partner contact information

- Feature: FT-AM-006
- Account types and role: Partner; partner administrator
- Status: planned
- Story: As a partner, I want to keep our legal name, billing address and main contact up to date, so that agreements and invoices are right.

Why I want this: invoices to the wrong place are not paid.

What I see: a form with those fields.

How it works:

1. I edit and save.
2. Changing the legal name asks for a reason.

Notifications: the main contact is told of changes.

When something goes wrong: errors are shown next to their fields.

Acceptance criteria:

1. Changes are recorded.
2. Billing details are visible only to those who handle billing.

### Designate a partner account contact

- Feature: FT-AM-007
- Account types and role: Partner; partner administrator
- Status: planned
- Story: As a partner, I want to name one person as our contact, so that Cynthus knows whom to reach.

Why I want this: messages to a shared mailbox get lost.

What I see: "Account contact", with the current person and "Change", listing members of the organization or "Invite someone".

How it works:

1. I choose a person.
2. They accept before it takes effect.

Notifications: the new contact is asked; the old one and the administrators are told.

When something goes wrong: if the contact leaves, administrators are told to choose another.

Acceptance criteria:

1. There is exactly one contact once one is set.
2. Naming a contact grants no new access.
