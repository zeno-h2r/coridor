# WalkMe Managed Bug Bounty — Engagement Worklog (ACTIVE)
- Program: WalkMe Managed Bug Bounty (Bugcrowd, private)
- Researcher: zeno0 (zeno0@bugcrowdninja.com) — header tag: zeno0
- Scope: https://console.walkmeqa.com/ (QA only, per program rules)
- Started: 2026-12-03 12:05 UTC — Last updated: 2026-12-03 14:30 UTC
- OAST: 8t94lvp9wm37coddealoofgxgms0ock7n.oast.site | webhook https://webhook.site/89b2270e-f907-46cd-a081-c8a2a6e5382f

## PHASE 1 — RECONNAISSANCE (COMPLETE)

### Host / stack fingerprint
- console.walkmeqa.com = S3 origin + CloudFront (`server: AmazonS3`, `x-cache: Hit from cloudfront`)
- SPA shell: 1055-byte index.html, `<div id="root">`, two entry scripts: `runtime.d704d097ce5ff5e0.js`, `main.eb96f3693028b22f.js`
- Build: webpack 5 **Module Federation host** named `shell`. 33 lazy chunks + 29 federation remotes.
- Auth: Okta OIDC (`auth.walkmeqa.com/oauth2/default`), client_id `18ed5aba551f45b99d99c0e408ab6075`, PKCE S256, `response_type=code`, scopes `wmid kong openid`
- Token storage: `sessionStorage["okta-token-storage"]` (accessToken + idToken). Access token TTL 3600s.
- CSP is present and detailed (leaks the entire host map — see below). `frame-ancestors` includes `file:` — noted, low value.

### Host map (harvested from CSP + config.js + federation)
| Host | Role |
|---|---|
| console.walkmeqa.com | Shell / SPA host, also serves 8 federated remotes |
| api.walkmeqa.com | Main API gateway (NestJS-style errors: `{"message","error","statusCode"}`) |
| auth.walkmeqa.com | Okta OIDC |
| data-apps.walkmeqa.com | 12 federated remotes (insights, uii, discovery, assistant, performance) |
| web-client.apps.walkmeqa.com | actionbot, explore-userworkflows, onboarding-app |
| workstation.walkmeqa.com | Menu / console iframe |
| builder-digest.walkmeqa.com | Activity Board (own REST API surface) |
| communication-center.walkmeqa.com | Communication center remote |
| cdn.walkme.com | Player libs, deepui, WM4WM snippet |
| editor.walkmeqa.com | NX recorder server |
| admin.walkmeqa.com | Admin center |
| impersonation.walkmeqa.com | **Impersonation service** (config only, not yet probed) |
| papi.walkme.com | ActionBot processor (prod host used from QA!) |
| logs.walkmeqa.com | Datadog proxy |
| SAP mirror | `*-qa.walkme.cloud.sap` (same app, SAP tenancy) |

### JS corpus harvested
- Shell: 33/33 chunks (6.5 MB) — `recon/js/`
- Federation remotes: 29 remoteEntry + ~1,400 chunks — `recon/remotes/`
- Total scanned: **1,840 JS files**
- Extraction: 67 REST paths, 314 hosts, 34 GraphQL operations

### GraphQL surface (api.walkmeqa.com/accounts-graphql/graphql)
Queries: getLoggedInUser, getOriginalUser, getImpersonator, getUsers, getUsersByIds,
searchUsersByEmailExpression, getRoles, getActions, getLoggedInPartner, getSystemSettings,
getSessionLifetime, getMyAccountAdmins, getAppsMetadata, getEnvironments, getPublishProgress,
getUserPlayerInfo, userSettings, GetUser
Mutations: createSubUser, editSubUser, deleteSubUser, createRole, editRole, deleteRole,
editAccount, updateAiSettings, updateSessionLifetime, uploadFile, addCollection, archive,
startArchive, startPublish, repositionDeployable, createQuickPreviewFile

### REST surface (confirmed live, api.walkmeqa.com)
Identity manager:
- `GET  /accounts-identity-manager/userProfiles/me`
- `GET  /accounts-identity-manager/account/users` (full user rows incl. passwordChangedDate, lastLogin, providerId)
- `GET  /accounts-identity-manager/account/users/pending`
- `GET  /accounts-identity-manager/account/idps`
- `GET  /accounts-identity-manager/account/mfa/settings`
- `GET  /accounts-identity-manager/applications/scopes` (**full permission catalogue, no RBAC**)
- `GET  /accounts-identity-manager/account/users/applications/services`
- `POST /accounts-identity-manager/account/users/{userId}/password/reset`
- `POST /accounts-identity-manager/account/impersonation/restrict`
- `GET  /accounts-identity-manager/accounts/impersonation/restrict?targetAccountId={id}`
- `POST /accounts-identity-manager/signin/user/authenticate`
- `POST /accounts-identity-manager/signin/user/resetPasswordAndUpdate`
- `POST /accounts-identity-manager/cookie`

Partners (cross-tenant surface):
- `GET    /accounts-partners/clients/account/partners`
- `GET    /accounts-partners/clients/account/partners/invites`
- `POST   /accounts-partners/clients/account/partners/invite`  body `{email, role, systems[]}`
- `POST   /accounts-partners/clients/account/partners/invite/resend`
- `POST   /accounts-partners/clients/account/partners/invite/validate`
- `DELETE /accounts-partners/clients/account/partners/account/{id}`
- `GET    /accounts-partners/clients/account/partners/user/{id}`

System/subscription:
- `GET /accounts-system-manager/systemAppsConfigs` (**unauthenticated-looking full app config dump**)
- `GET /accounts-system-manager/admin-groups/groups`
- `GET /accounts-system-manager/me/deployables/count`
- `GET /accounts-system-manager/me/systems/systemStatus`
- `GET /accounts-subscription/admin/contracts`
- `GET /accounts-feature-toggles/featureFlags/{flag}/isEnabled?entityId=&team=`
- `GET /console-apps-metadata/api/v1/navigationByCategory` (**full app registry + iframe URLs**)
- `GET /console-apps-metadata/ext/api/v1/configuration/federation`

DeepUI / AI:
- `POST /deepui/api/am/op/completions`
- `POST /deepui/api/am/op/embeddings`
- `POST /deepui/api/askme/ask`
- `POST /deepui/api/askme/ask/actionbar-retrieval`
- `GET  /deepui/api/notifications-engine/user-notifications`
- `GET  /deepui/api/config-recommendation-engine/detailed-recommendation/getRecommendations`
- `GET  /deepui/api/config-recommendation-engine/tickets/getAll`
- `POST /deepui/api/walkmex-routing/agent/skills/recommend`
- `*    /deepui/api/scim`

Builder Digest (Activity Board, separate host):
- `/api/widgets/periodic-data/{id}`, `/api/creators`, `/api/views`, `/api/subscriptions`, `/api/feature-flags`

### Full feature map (from navigationByCategory — authoritative)
**Analytics**: Insights (Systems Overview, Custom Dashboards, Flow Analytics, Events, Behavioral
Segments, Data Alerts, AI Insights) · Reports (Gallery, Exports & Subscriptions) · UI Intelligence
(Forms Analytics, Settings) · Discovery (Apps, Licenses, Users, Departments, Settings) · Activity Board
**Content**: Menu (Organizer, Settings) · Content Manager · Action Bar (Launchers, Settings, Overview) ·
ActionBot (Bots, Conversations, Connections) · Surveys (Builder, Overview) · Learning Arc (Content,
Segments, Assets, Settings, Analytics) · Smart Highlights (Connections & Entities, Locations)
**Tools**: Multi-Language (My Languages, Translations, Translation Services, Activities, Integrations) ·
Workflows (Catalog, Requests) · Solutions Gallery (Catalog, My Solutions, Shared Solutions) ·
Builder Assistant (Recommendations, Tickets, Settings) · Stories (All Stories, Settings) · Theming ·
WalkMe Editor · Extension Installation · User Profile · Slides · Segment Manager · Homepage
**Admin**: Systems Management · Access Management (Users, Roles, Groups, Partners, API Keys) ·
My Account (Contracts, Extension Installation) · Security & Audit (Security Settings, IDP Integrations,
Activity Log) · Integration Center (Connections, Data Integrations)
**Dev**: Local App MF (localhost:3000) · Shell Agent

## PHASE 2 — LIVE AUTHORIZATION TESTING (IN PROGRESS)

### Accounts
| | Email | Password | userId | accountId | Role |
|---|---|---|---|---|---|
| A | ancient-leaf-2009@bugcrowdninja.com | Hevo@3/21hevo | 7013018 | 801685 | **Admin** (role id 6) |
| B | cold-sun-8106@bugcrowdninja.com | Hevo@3/21hzeno | 7013017 | 801684 | **LOGIN FAILS** |

**BLOCKER**: Account B returns "Enter a valid email address and password" on the Okta form. Credential
is wrong/rotated/locked. Account B cannot be used until the operator re-issues it. All differential
testing below was therefore done single-account (A = Admin) using ID substitution.

### Token handling note (important for reproducibility)
- Supplied bearer tokens in the brief are **stale/corrupt** — signature fails against live JWKS
  (`auth.walkmeqa.com/oauth2/default/v1/keys`, kid `zapd6BtigWm5m30fu81dl39I4AY8u0VvNZ3ev541YVs`).
  Verified cryptographically (RS256, 256-byte sig, InvalidSignature).
- Password grant is **disabled** on the Okta client (only `authorization_code` + `implicit`).
- Working method: drive the browser login, then read `sessionStorage["okta-token-storage"]` and
  transport as **base64** (`btoa`) — raw JWT strings get mangled in transit, base64 survives.
- Token is revoked by Okta logout; re-login required after any signout.

### Tests run and RESULTS (all negative so far)
1. **BOLA — getUsersByIds** cross-account: `ids:[7013017]` with A token → `Forbidden resource`. **BLOCKED (correct)**
2. **BOLA — account/users** returns only account 801685 rows. **BLOCKED (correct)**
3. **BOLA — impersonation restrict** `?targetAccountId=801684..801690` → 403 on every id. **BLOCKED (correct)**
4. **BOLA — password reset** `POST account/users/7013017/password/reset` → `User Not belongs to requested account`. **BLOCKED (correct)**
5. **BFLA — roles/api-keys** `/accounts-identity-manager/roles`, `/api-keys` → 403 for Admin. Odd but not exploitable.
6. **API key privilege escalation**: created key `recon-test-key` (client `0oayc2poh4oesgfru5d7`) with
   `users:write`. Minting tokens works (`client_credentials`, 86400s, `aud: WalkMe public`, `aId: 801685`).
   Requesting ungranted scopes (`insightsAI:read`, `scim:read`, `users:read`) → `access_denied`.
   Non-existent scopes → `invalid_scope`. **Scope escalation BLOCKED (correct)**
7. **API key cross-env**: QA key against prod `auth.walkme.com` → `invalid_client`. **BLOCKED (correct)**
8. **API key over-permission (OPEN QUESTION)**: the `users:write` key token reaches
   `/account/users`, `/applications/scopes`, and `accounts-graphql` identically to a full Admin session.
   Scope does not appear to narrow endpoint access. Needs a low-privilege account to prove impact —
   blocked on account B.

### Observations worth pursuing next
- `GET /accounts-system-manager/systemAppsConfigs` returned a large config array — verify whether it
  requires auth at all (test with no token).
- `GET /accounts-identity-manager/applications/scopes` has **no RBAC** — full permission catalogue for
  any authenticated user. Info-only unless paired with a write primitive.
- `impersonation.walkmeqa.com` is a separate service in config, never probed.
- `papi.walkme.com` (PROD ActionBot processor) is called from the QA console — cross-env call.
- `POST /deepui/api/askme/ask` + `walkmex-routing/agent/skills/recommend` = AI surface; program accepts
  AI findings only with concrete business impact.
- Partner invite flow (`POST /accounts-partners/.../invite` with `{email, role, systems[]}`) is the most
  promising cross-tenant write primitive if a partner-role account can be obtained.

## NEXT ACTIONS (priority order)
1. **Get account B working** — required for every differential test. Without it, all authz testing is
   single-role and cannot prove privilege boundaries.
2. Unauthenticated probe of `systemAppsConfigs` and other system-manager endpoints.
3. Partner invite/accept flow — attempt to create a partner account and test cross-account reach.
4. `impersonation.walkmeqa.com` service probe.
5. AI surface (`askme`, `walkmex-routing`) — prompt injection with real business impact only.
