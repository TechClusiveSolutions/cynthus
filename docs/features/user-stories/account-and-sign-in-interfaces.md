# Accounts and sign-in: signals and API

The interfaces behind [User stories: accounts and sign-in](account-and-sign-in.md). Part of cynthus issue 107, written under issue 111.

## How to read this document

- Built means code on the `dev` branch of cynthus-trust and cynthus-core and a class in cynthus-shared. Proposed means it exists nowhere yet.
- Identifiers, dates, addresses and values are illustrations. Secrets are shown as placeholders.
- Built signal examples were made with the cynthus-shared classes. API examples were written from the code and not run.

## Findings that need a decision

- A new account has no workspace and the web has no way to make or switch one, so services refuse its requests with `workspace_required`. cynthus-core issue 96 covers switching; creating one needs to be added there or in a new issue.
- Sign-in, registration and verification publish audit signals only. No signal tells another service that a new, verified user is ready.
- Lockouts, password resets and sign-outs publish no signal, so `cynthus-audit` cannot record them.
- There is no limit per client address on the forgotten password request, only one email a minute per address.
- An access token cannot be revoked before it expires (15 minutes by default).
- Joining by invitation from another organization needs an ADR.

## Signals list

Built, published by cynthus-auth:

- `audit.identity.user.registered`
- `audit.identity.email.verified`
- `audit.identity.user.authenticated`
- `audit.identity.user.rejected`
- `audit.identity.token.issued`
- `public.auth.workspace_role.created` and `.updated` (issue 112 stories)

Built, published by the services that check tokens:

- `audit.identity.access.granted`, `.rejected`, `.denied`

Proposed:

- `audit.identity.account.locked`
- `audit.identity.password.reset` and `.changed`
- `audit.identity.session.ended`
- `audit.identity.email.changed`
- `public.identity.account.closed`, so every service removes or hands over what the person owned

## Producer and consumer matrix

By signal:

- All `audit.identity.*` signals
  - Producer: cynthus-auth, or the service that checked the token for `access`.
  - Consumers: cynthus-audit (planned; none consumes them in the built code).

- `public.auth.workspace_role.created` and `.updated`
  - Producer: cynthus-auth.
  - Consumers: cynthus-audit and a notification service (planned).

By service:

- cynthus-auth: produces the identity and workspace role signals.
- cynthus-session: produces and consumes none; it calls cynthus-auth over HTTP.
- cynthus-core-api: produces and consumes none of these.

## Emails

Built, plain text, sent by cynthus-auth:

- "Verify your email address for Cynthus": link `/verify?token=...`, 24 hours.
- "Reset your Cynthus password": link `/reset?token=...`, one hour.
- "Your Cynthus password was changed": no link.
- "Your Cynthus account is locked": no link.

## Signal payload examples

### audit.identity.user.registered

Built. A person created an account, with a password or through Google.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000001",
  "event_type": "audit.identity.user.registered",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "00000000-0000-0000-0000-000000000000",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T20:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T20:00:00Z",
    "metadata": {},
    "user_id": "33333333-0000-4000-8000-000000000001",
    "username": "jack@example.com"
  }
}
```

### audit.identity.email.verified

Built. A person used the verification link.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000002",
  "event_type": "audit.identity.email.verified",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000002",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "00000000-0000-0000-0000-000000000000",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T20:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T20:00:00Z",
    "metadata": {},
    "user_id": "33333333-0000-4000-8000-000000000001",
    "username": "jack@example.com"
  }
}
```

### audit.identity.user.authenticated

Built. A successful sign-in. `method` is `password` or `google`.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000003",
  "event_type": "audit.identity.user.authenticated",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000003",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T20:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T20:00:00Z",
    "metadata": {},
    "user_id": "33333333-0000-4000-8000-000000000001",
    "username": "jack@example.com",
    "method": "password"
  }
}
```

### audit.identity.token.issued

Built. Published after a successful sign-in. The token itself is never included.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000004",
  "event_type": "audit.identity.token.issued",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000004",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T20:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T20:00:00Z",
    "metadata": {},
    "user_id": "33333333-0000-4000-8000-000000000001",
    "token_id": "example-token-id",
    "key_id": "example-key-id",
    "expires_in": 900,
    "roles": [
      "super_admin"
    ],
    "permissions": [
      "inventory:read",
      "inventory:write"
    ]
  }
}
```

### audit.identity.user.rejected

Built. A refused sign-in. It has no tenant or user, so those ids are all zeros.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000005",
  "event_type": "audit.identity.user.rejected",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000005",
  "organization_id": "00000000-0000-0000-0000-000000000000",
  "tenant_id": "00000000-0000-0000-0000-000000000000",
  "workspace_id": "00000000-0000-0000-0000-000000000000",
  "actor_id": "00000000-0000-0000-0000-000000000000",
  "timestamp": "2026-12-10T20:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T20:00:00Z",
    "metadata": {},
    "username": "jack@example.com",
    "reason": "invalid_credentials"
  }
}
```

### public.auth.workspace_role.created

Built. Jill asked for a role in Jack's workspace. Used by the issue 112 stories.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000006",
  "event_type": "public.auth.workspace_role.created",
  "lifecycle_action": "created",
  "correlation_id": "cccccccc-0000-4000-8000-000000000006",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000002",
  "timestamp": "2026-12-10T20:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T20:00:00Z",
    "metadata": {},
    "workspace_role_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "contributor",
    "status": "pending"
  }
}
```

### public.auth.workspace_role.updated

Built. A request was approved, rejected, revoked or expired.

```json
{
  "event_id": "eeeeeeee-0000-4000-8000-000000000007",
  "event_type": "public.auth.workspace_role.updated",
  "lifecycle_action": "updated",
  "correlation_id": "cccccccc-0000-4000-8000-000000000007",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "22222222-0000-4000-8000-000000000001",
  "actor_id": "33333333-0000-4000-8000-000000000001",
  "timestamp": "2026-12-10T20:00:00Z",
  "payload": {
    "schema_version": 1,
    "observed_at": "2026-12-10T20:00:00Z",
    "metadata": {},
    "workspace_role_id": "44444444-0000-4000-8000-000000000001",
    "user_id": "33333333-0000-4000-8000-000000000002",
    "role": "contributor",
    "status": "active",
    "previous_status": "pending"
  }
}
```

## API calls

The browser calls cynthus-session under `/session`. Session calls cynthus-auth under `/auth` and puts the tokens in cookies, so the page never sees them. A request from another site is refused with 403. Session answers 502 when cynthus-auth cannot be reached.

### Create an account

`POST /session/register`. Built. Nobody is signed in by it.

Request:

```json
{
  "email": "jack@example.com",
  "password": "<a long passphrase>"
}
```

Response `201`:

```json
{
  "user_id": "33333333-0000-4000-8000-000000000001",
  "email": "jack@example.com",
  "verification_sent": true
}
```

Refusals:

- `409 duplicate`
- `400 invalid_email`
- `400 weak_password`, with `problems`
- `502`

### Verify an address

`POST /session/verify`. Built. The token comes from the email link.

Request:

```json
{
  "token": "<token>"
}
```

Response `200`:

```json
{
  "verified": true,
  "email": "jack@example.com"
}
```

Refusals:

- `400` for an unknown, used or expired link
- `502`

### Send the verification email again

`POST /session/verify/resend`. Built. Same answer for every address.

Request:

```json
{
  "email": "jack@example.com"
}
```

Response `202`:

```json
{
  "accepted": true
}
```

Refusals:

- `502`

### Sign in

`POST /session/login`. Built. `remember` is optional. Sets the session, refresh and session end cookies, and the email cookie when remembered.

Request:

```json
{
  "username": "jack@example.com",
  "password": "<a long passphrase>",
  "remember": true
}
```

Response `200`:

```json
{
  "subject": "33333333-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "00000000-0000-0000-0000-000000000000",
  "roles": [
    "super_admin"
  ],
  "permissions": [
    "inventory:read",
    "inventory:write"
  ],
  "expires_at": 1796932800,
  "expires_in": 900
}
```

Refusals:

- `401` invalid username or password
- `403 email_not_verified`
- `423 locked`, with `retry_after`
- `423 hard_locked`
- `429 throttled`, with `retry_after`
- `502`

### Who am I

`GET /session/me`. Built. Renews the access token if it has expired and the sign-in has not ended.

Response `200`:

```json
{
  "subject": "33333333-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "00000000-0000-0000-0000-000000000000",
  "roles": [
    "super_admin"
  ],
  "permissions": [
    "inventory:read",
    "inventory:write"
  ],
  "expires_at": 1796932800
}
```

Refusals:

- `401` not signed in
- `503 service_unavailable` while a service reports an outage

### Renew the session

`POST /session/refresh`. Built. Uses the refresh cookie and replaces it.

Response `200`:

```json
{
  "subject": "33333333-0000-4000-8000-000000000001",
  "tenant_id": "11111111-0000-4000-8000-000000000001",
  "organization_id": "11111111-0000-4000-8000-000000000001",
  "workspace_id": "00000000-0000-0000-0000-000000000000",
  "roles": [
    "super_admin"
  ],
  "permissions": [
    "inventory:read",
    "inventory:write"
  ],
  "expires_at": 1796933700,
  "expires_in": 900
}
```

Refusals:

- `401` and the cookies are cleared
- `502` and the cookies are kept

### Sign out

`POST /session/logout`. Built. Clears the cookies even if cynthus-auth cannot be reached.

Response `204`, no body.

### Ask for a reset link

`POST /session/password/forgot`. Built. Same answer for every address.

Request:

```json
{
  "email": "jack@example.com"
}
```

Response `202`:

```json
{
  "accepted": true
}
```

Refusals:

- `502`

### Choose a new password

`POST /session/password/reset`. Built. Signs out every device and lifts any lock.

Request:

```json
{
  "token": "<token>",
  "password": "<a long passphrase>"
}
```

Response `200`:

```json
{
  "reset": true,
  "email": "jack@example.com"
}
```

Refusals:

- `400 invalid_link`
- `400 weak_password`, with `problems`; the link still works
- `502`

### Which providers are available

`GET /session/oauth/providers`. Built.

Response `200`:

```json
{
  "google": true
}
```

### Sign in with Google

`GET /session/oauth/google/start` redirects to the provider. `GET /session/oauth/callback?code=...&state=...` sets the cookies and redirects to `/inventory`. A refusal redirects to `/login?google=<code>`, where the code is `account_exists`, `email_not_verified`, `cancelled`, `unavailable`, `no_email`, `account_unavailable`, `state_invalid`, `exchange_failed` or `invalid_token`. Built.

### Make a workspace

`POST /auth/workspaces` on cynthus-auth with `{"name": "Home"}` and a bearer token. Built in cynthus-auth only; neither the session service nor the web calls it. See the issue 112 stories.

## Proposed API calls

None of these exist.

- `GET /session/sessions` and `DELETE /session/sessions/{id}`: list and end my sign-ins.
- `POST /session/password/change`: `{"current_password", "new_password"}`.
- `POST /session/email/change`: `{"email", "password"}`.
- `GET` and `PATCH /session/account`: contact details and contact preferences.
- `POST /session/oauth/google/link` and `DELETE /session/oauth/google`.
- `POST /session/account/export` and `DELETE /session/account`.
- `GET` and `PATCH /api/v1/subscription`.
- `GET` and `PATCH /api/v1/organization`: business and partner contact details and the account contact.
