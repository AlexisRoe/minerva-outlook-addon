---
type: Architecture
title: "Architecture of the Minerva Outlook add-in"
description: "System, components, sign-in, message access, security and platform support of the Minerva Outlook add-in."
tags: [architecture, security, authentication]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R1
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in
    title: "Enable SSO with nested app authentication"
  - id: R2
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens
    title: "NAA FAQ and legacy Exchange tokens"
  - id: R5
    resource: https://learn.microsoft.com/en-us/javascript/api/requirement-sets/common/nested-app-auth-requirement-sets
    title: "NestedAppAuth requirement sets"
  - id: R6
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/authentication
    title: "Authentication options in Outlook add-ins"
  - id: R7
    resource: https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens
    title: "Access tokens"
  - id: R8
    resource: https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference
    title: "Access token claims reference"
  - id: R9
    resource: https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation
    title: "Claims validation"
  - id: R10
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/initialize-add-in
    title: "Initialize your Office Add-in"
  - id: R11
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/browsers-used-by-office-web-add-ins
    title: "Browsers and webviews used by Office Add-ins"
  - id: R12
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/itp-and-third-party-cookies
    title: "ITP and third-party cookies"
  - id: R13
    resource: https://learn.microsoft.com/en-us/javascript/api/outlook/office.messageread
    title: "Office.MessageRead"
  - id: R14
    resource: https://learn.microsoft.com/en-us/javascript/api/requirement-sets/outlook/outlook-api-requirement-sets
    title: "Outlook API requirement sets"
  - id: R16
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-addins
    title: "Add-ins for Outlook on mobile"
  - id: R17
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-apis
    title: "Outlook APIs supported on mobile"
  - id: R18
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/use-rest-api
    title: "Outlook REST APIs from an add-in"
  - id: R19
    resource: https://learn.microsoft.com/en-us/graph/outlook-get-mime-message
    title: "Get MIME content of a message"
  - id: R20
    resource: https://learn.microsoft.com/en-us/graph/outlook-immutable-id
    title: "Immutable IDs for Outlook resources"
  - id: R21
    resource: https://learn.microsoft.com/en-us/graph/api/resources/message?view=graph-rest-1.0
    title: "message resource"
  - id: R22
    resource: https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0
    title: "message: move"
  - id: R24
    resource: https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0
    title: "message: permanentDelete"
  - id: R25
    resource: https://learn.microsoft.com/en-us/graph/api/resources/mailfolder?view=graph-rest-1.0
    title: "mailFolder resource"
  - id: R26
    resource: https://learn.microsoft.com/en-us/graph/mailbox-import-export-concept-overview
    title: "Mailbox import and export overview"
  - id: R27
    resource: https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item
    title: "Import an Exchange mailbox item"
  - id: R28
    resource: https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0
    title: "mailbox: exportItems"
  - id: R29
    resource: https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac
    title: "RBAC for Applications in Exchange Online"
  - id: R30
    resource: https://learn.microsoft.com/en-us/graph/throttling
    title: "Throttling guidance"
  - id: R31
    resource: https://learn.microsoft.com/en-us/graph/throttling-limits
    title: "Service-specific throttling limits"
  - id: R32
    resource: https://learn.microsoft.com/en-us/javascript/api/outlook/office.roamingsettings
    title: "Office.RoamingSettings"
  - id: R34
    resource: https://learn.microsoft.com/en-us/javascript/api/office/office.officetheme
    title: "Office.OfficeTheme"
  - id: R36
    resource: https://learn.microsoft.com/en-us/graph/api/usersettings-list-exchange?view=graph-rest-1.0
    title: "List Exchange settings"
  - id: R55
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions
    title: "Outlook add-in permissions"
  - id: R59
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-add-ins-overview
    title: "Outlook add-ins overview"
  - id: R60
    resource: https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference
    title: "Optional claims reference"
  - id: R61
    resource: https://learn.microsoft.com/en-us/graph/api/resources/exportitemresponse?view=graph-rest-1.0
    title: "exportItemResponse"
  - id: R66
    resource: https://learn.microsoft.com/en-us/graph/api/user-translateexchangeids?view=graph-rest-1.0
    title: "user: translateExchangeIds"
  - id: P1
    resource: "Internal research PDF of the project owner, not in this repository"
    title: "Production Authentication for an Outlook Add-in: NAA → Your Backend"
---

# Architecture

Minerva Outlook Add-on: lets a user report a suspicious or spam email from Outlook to the Minerva backend, which then handles the message in Exchange Online.

Related: [User flows](user-flows.md) · [Data model](data-model.md) · [Microsoft applications](entra-applications.md) · [Examples](examples.md) · [Decisions and open points](decisions.md) · [Server interface](server-interface.md) · [Data retention](data-retention.md) · [Local setup](local-setup.md) · [References](references.md)

`[R…]` points to a source in [references.md](references.md). Statements without a reference are design choices of this project.

## 1. System overview

```mermaid
flowchart LR
    user(["User"])

    subgraph outlook["Outlook: web, Windows, Mac"]
        addin["Minerva add-in<br/>React task pane<br/>Office.js + MSAL.js"]
    end

    subgraph m365["Customer Microsoft 365 tenant"]
        entra["Microsoft Entra ID"]
        graphApi["Microsoft Graph"]
        userMbx[("User mailbox")]
        quarMbx[("Quarantine mailbox")]
    end

    subgraph minerva["Minerva backend"]
        api["Add-in API"]
        db[("Database")]
        blob[("MIME storage")]
        queue["Job queue"]
        worker["Mail action worker"]
    end

    sentry["Error tracking<br/>e.g. Sentry"]

    user --> addin
    addin -->|"1. NAA: access token"| entra
    addin -->|"2. Session, settings, reports"| api
    api -->|"Signing keys"| entra
    api --> db
    api --> queue
    queue --> worker
    worker --> db
    worker --> blob
    worker -->|"App-only token"| entra
    worker -->|"Read, junk, quarantine, delete<br/>application permissions"| graphApi
    graphApi --- userMbx
    graphApi --- quarMbx
    addin -.->|"Scrubbed errors"| sentry
    api -.-> sentry
    worker -.-> sentry
```

| Part | Responsibility |
|---|---|
| Add-in | UI, silent sign-in, sending the ID of the open email and the user's input. Holds no secrets and does not read the email content. |
| Add-in API | Validates Entra tokens, links users, issues sessions, stores reports. Never calls Graph. |
| Mail action worker | Reads the reported email, moves, quarantines or deletes it, and runs the daily cleanup. The only part with access to mailboxes. |
| Entra ID | Issues tokens for the add-in (delegated) and the worker (app-only). |
| Microsoft Graph | Access to mailboxes, for the worker only. |
| Error tracking | Provides the error reference shown to the user. |

Separating the API from the worker keeps the certificate with the powerful mailbox permission away from the internet-facing component. It does not protect against everything: someone who takes over the API could still give the worker false orders. The worker therefore only carries out the few operations described here and only takes orders from the job queue.

## 2. Add-in components

```mermaid
flowchart TB
    subgraph ui["Screens"]
        loading["Loading"]
        login["Login and linking"]
        form["Report form"]
        lesson["Micro learning"]
        info["Confirmation, already reported,<br/>deactivated"]
        error["Error"]
    end

    flow["Flow controller<br/>state machine"]

    subgraph services["Services"]
        office["Office service<br/>onReady, item, language"]
        prefs["Preferences service<br/>language, font size, theme"]
        auth["Auth service<br/>MSAL NAA"]
        apiClient["Minerva API client<br/>session in memory"]
        errors["Error service<br/>codes and references"]
    end

    ui <--> flow
    flow --> office
    ui <--> prefs
    prefs --> office
    flow --> auth
    flow --> apiClient
    flow --> errors
    apiClient --> auth
```

Screens contain no business logic: the flow controller is the only place that decides which screen comes next.

### 2.1 Personal preferences

Language, font size and colour mode (light, dark, system) are stored with Office.js in `Office.context.roamingSettings`. They are separate from the Minerva settings: the backend never receives or controls them.

| Topic | Behaviour |
|---|---|
| Scope | Per user and per add-in, stored in the user's mailbox. Changes also reach the user's other Outlook clients after a restart or reload there [^R32] |
| Reading | `get()` reads the copy loaded when the add-in starts, so preferences are available before sign-in [^R32] |
| Saving | `set()` only changes that copy. `saveAsync()` writes it to the server, so it is called after every change [^R32] |
| Limits | 32 KB per add-in. Not secure storage: no tokens, passwords or email content [^R32] |
| Missing or invalid value | The default applies: Outlook display language, medium font size, `system` |
| Saving fails | The change stays active for this session and a short notice appears. Reporting is never blocked |

**System mode:** where available, the add-in follows the Outlook theme colours (`officeTheme`, Mailbox 1.14). Outlook does not support `isDarkTheme`, so dark mode is derived from the background colour. On mobile and older clients, where `officeTheme` is missing, it uses the CSS setting `prefers-color-scheme` [^R34].

## 3. Authentication

The add-in signs in with MSAL.js and nested app authentication (NAA), which Microsoft recommends for Outlook add-ins that need the user's identity [^R6].

### 3.1 Applications

| Application | Purpose | Permissions |
|---|---|---|
| App 1: Minerva Add-in | Signs in the user | Delegated: `Access.AsUser` |
| App 2: Minerva Mail Handler | Reads, moves, quarantines, deletes and restores emails | Application: `Mail.ReadWrite`, `MailboxItem.ImportExport.All`, `MailboxFolder.Read.All`, `User.Read.All` |

The full definition, including the restriction to selected mailboxes, is in [Microsoft applications](entra-applications.md).

### 3.2 One token for the backend

The add-in requests one access token with `acquireTokenSilent`. It has no access to Microsoft Graph.

| Token | Scope | Sent to | Used for |
|---|---|---|---|
| Backend token | `api://<app-1-client-id>/Access.AsUser` | Minerva API only | Proving who the user is |

- The backend must reject Graph tokens. Microsoft calls accepting them a confused deputy problem, and they cannot be validated by third parties [^R7].
- The ID token must never leave the add-in [^R2].
- If silent acquisition throws `InteractionRequiredAuthError`, the add-in calls `acquireTokenPopup` [^R1].
- NAA support is checked at runtime with `isSetSupported("NestedAppAuth", "1.1")`. For Outlook it cannot be declared in the manifest [^R5].

### 3.3 Token validation in the backend

All checks must pass before any user lookup. Rejection returns a generic `401`; the exact reason is only logged. The one exception is a token with a different `tid`: it is rejected with `403 TENANT_UNKNOWN` before the signature is checked, so that the user gets a helpful message.

| # | Check | Expected | Source |
|---|---|---|---|
| 1 | Algorithm | `RS256` only | [^P1] (§8.2) |
| 2 | Signature | Key from the tenant's JWKS, cached, with key rollover | [^R7] |
| 3 | `iss` | `https://login.microsoftonline.com/{tid}/v2.0`, matching `tid` | [^R7] |
| 4 | `aud` | Client ID of App 1 | [^R7] [^P1] (§8.2) |
| 5 | `exp`, `nbf` | Valid, at most 60 s clock skew | [^R8] [^P1] (§8.2) |
| 6 | `ver` | `2.0` | [^P1] (§8.2) |
| 7 | `tid` | The one tenant ID configured for this installation | [^R9] |
| 8 | `scp` | Contains `Access.AsUser` | [^R8] |
| 9 | `azp` | Client ID of App 1 (defence in depth) | [^P1] (§8.2) |
| 10 | `idtyp` | Not `app`. An additional check: Microsoft only sends this claim if App 1 requests it [^R60]. App-only tokens already fail check 8 | [^P1] (§8.2) |
| 11 | `oid` | Present | [^R8] |

### 3.4 User identity

The user key is **`tid` + `oid`**, as Microsoft recommends [^R9]. It replaces the "Exchange user ID" from the original brief: legacy Exchange user identity tokens are turned off in all Microsoft 365 tenants [^R2]. Email address and UPN can change, so they are stored for display only and never used for lookup [^R9].

### 3.5 Minerva session

- The first request of the add-in creates the session. For an account that is not linked yet, it can only be used for linking, see [Server interface](server-interface.md#2-session).
- After validation, the API issues a random opaque token valid for **1 hour**. It is not a JWT and contains no information, see [Examples](examples.md#12-minerva-session-token-not-a-jwt). The server stores only its hash, in a cache such as Redis that removes the entry after 1 hour. A session can be ended earlier at any time. If the cache is lost, the add-in simply signs in again.
- The add-in keeps it **in memory only** and sends it as `Authorization: Bearer`. There is no cookie: Outlook webviews can block third-party cookies [^R12], and without a cookie there is no CSRF surface.
- There is no refresh token. When the session has expired, the API returns `401` and the add-in repeats the silent login once.
- If Entra or the API demands extra verification (claims challenge), the add-in passes the challenge to MSAL and retries once [^P1] (§6.3).

### 3.6 Linking with username and password

The first sign-in links an Entra identity to a Minerva account. This endpoint accepts passwords, so it needs extra protection:

- It requires a session created with a valid Microsoft token, **and** the credentials. After linking, the session token is replaced.
- Rate limits per `tid`+`oid`, per username and per IP address, with one generic error for wrong username or password.
- A Microsoft account links to exactly one Minerva account. A Minerva account can have several linked Microsoft accounts. An existing link is never overwritten silently.
- There is no additional MFA step in Minerva. The user is already signed in with Microsoft, where the customer can require MFA through its own policies.
- Passwords are never logged or sent to error tracking. Every link is audited.
- `USER_DISABLED` is only returned after a correct password. Otherwise it would reveal which accounts exist.

**Accepted risk:** anyone who knows a Minerva password can link their own Microsoft account to that Minerva account. Their reports then appear under the name of the owner. The owner is not notified, and the link survives a password change. Only the audit log shows it. The project owner accepted this (D30).

### 3.7 Logout

The settings panel in the add-in offers a logout. It removes the link between **this** Microsoft account and the Minerva account:

- The link is deleted and all Minerva sessions of this link end immediately, on every device.
- Other Microsoft accounts linked to the same Minerva account stay linked.
- The Minerva account, its reports and the personal preferences are kept. Reports already submitted are still processed.
- The user stays signed in to Microsoft and Outlook. MSAL's logout functions are not available with NAA [^R1].
- The add-in then creates a new session, which is not linked, and shows the login form. The same or a different Minerva account can be linked there.
- Every logout is audited.

## 4. Message access

### 4.1 Finding and reading the email

The add-in only sends the ID of the open email. **The server reads the email itself**, so a manipulated add-in cannot submit invented content.

1. **Add-in:** gets the item ID and the `internetMessageId` from Office.js. It converts the item ID with `convertToRestId` [^R18]. On mobile it is already in REST format [^R17]. `ReadItem` is enough for this [^R13].
2. **API:** checks the format and searches its own database for a report of this user with this item ID. Microsoft Graph is not needed when the add-in opens.
3. **After the report was sent, the worker** immediately loads the metadata [^R21] and the raw email with `GET /users/{oid}/messages/{id}/$value` [^R19].

**Moved emails:** the item ID from Office.js changes when an email is moved to another folder. The immutable ID does not [^R20], but only Graph provides it, not Office.js. The design therefore covers both cases:

| Who moved the email | How it is recognized |
|---|---|
| Minerva, by a mail action or undo | The worker gets the new item ID with `translateExchangeIds` [^R66] and saves it with the report. The next message check finds it |
| The user or an Outlook rule | The item ID is unknown, but the user has already reported an email with the same `internetMessageId`. The add-in then shows the report form and never reports automatically. If the user sends it, the worker compares the immutable IDs. For the same email, it marks the new report as `duplicate` and does nothing else |

An equal `internetMessageId` alone never leads to the "already reported" screen, because the sender controls it.

The raw email and its metadata are available to analysis and staff as soon as they are stored, also for automatic reports. Staff may therefore already have seen an email when the user takes the report back (D29).

**Raw email above 50 MB:** the worker counts the bytes while reading and stops at 52,428,800. The report stays valid and shows staff that the raw email is missing because of its size. The mail action still runs.

### 4.2 Handling (worker)

| Action | Graph call | Result |
|---|---|---|
| `none` | None | Message stays where it is |
| `junk` | `POST /users/{oid}/messages/{id}/move` with `junkemail` | Message moves to Junk [^R22] [^R25] |
| `delete` | `POST /users/{oid}/messages/{id}/move` with `deleteditems` | Message moves to Deleted Items [^R22] [^R25] |
| `quarantine` | `exportItems`, `createImportSession`, import `POST`, then `permanentDelete` of the original | Copy in the quarantine mailbox, original removed [^R24] [^R26] [^R27] [^R28] |

Graph `move` only works within one mailbox [^R22]. Export and import is the documented way into a different one, and it preserves the item in full fidelity [^R26].

Import and export address mailboxes by their own ID. The worker looks it up with `GET /users/{id}/settings/exchange` [^R36].

**Safety rules:**

- The mail action only starts when the raw email is stored, or is larger than 50 MB. If it cannot be read, the email stays where it is.
- The original is only removed after the import has returned the new item ID. If anything fails before that, the original stays in place.
- `exportItems` can report an error for a single item [^R61]. The worker checks this before importing.

### 4.3 Undo for automatic reports

A user who only opened the add-in has not decided to report anything. Automatic reports can therefore be undone for a limited time (default: 10 minutes).

- **Every action can be reversed during this time.** `junk` and `delete` are plain moves. `quarantine` starts with a move to Deleted Items, and the transfer to the quarantine mailbox only follows when the undo time is over.
- **Undo is always the same step:** move the message back to its original folder, which the worker saves once before the first step and never overwrites. The worker uses the immutable ID, which stays the same in the process [^R20].
- **The first move waits 30 seconds,** so the confirmation with the undo button is not cut off by the message disappearing.
- **Afterwards the stored data is deleted:** raw email, details and feedback, and any analysis based on them. Only an entry without content remains, so the same message is not reported automatically again.
- **The email is restored first, and the data deleted second.** If restoring fails, the stored copy is kept.

The trade-off: with `quarantine`, the user can still open the message in Deleted Items during the undo time.

### 4.4 Preventing misuse of the worker

The worker can write to mailboxes, so a manipulated request must not be able to reach someone else's email:

- The mailbox always comes from the `oid` of the **session**, never from the request body. It is stored with the report, so pending actions still work after a logout.
- The item ID may only contain letters, digits, `_`, `-` and `=`. The API and the worker both check this. The worker inserts it into the Graph address as exactly one encoded path segment, so it cannot point to another mailbox or a folder.
- Before acting, the worker loads the message and compares its `internetMessageId` with the value from the message check. If they differ, nothing happens to the email.
- App 2 is limited to the intended mailboxes with Exchange RBAC for Applications [^R29], see [Microsoft applications](entra-applications.md#restricting-the-mailboxes).
- The server compares `automatic` and `type` with the settings that applied at the message check.
- Undo is only possible for the user's own reports, and only moves a message back to its saved folder.

## 5. Security and privacy

| Topic | Rule |
|---|---|
| Undone reports | Raw email, details and feedback are deleted. Copies in backups disappear with the normal backup rotation |
| Raw emails | Treated as potentially malicious: encrypted at rest, never sent to the add-in, analysed only in isolation |
| Manifest permission | `ReadItem`: the add-in can only access the open email [^R55] |
| Personal data | Reports contain third-party content. Raw emails and report details are deleted after 1 year, see [Retention](#51-retention) |
| Error tracking | Only the fields listed in [Server interface](server-interface.md#51-what-is-sent-to-sentry). No subject, addresses, MIME, tokens or passwords |
| API | Routes below `/api/outlook/v1`, see [Server interface](server-interface.md) |
| CORS | Exact allowlist containing only the add-in origin |
| Input | Everything from the add-in is untrusted. Raw email and metadata come from the mailbox, read by the server |
| Size | Raw emails up to 50 MB (52,428,800 bytes), counted while reading |
| Tenant isolation | Each customer has a separate installation with its own database. Tokens from any other Microsoft tenant are rejected |

### 5.1 Retention

All periods, their reasons and the GDPR rules are in **[Data retention](data-retention.md)**. In short: raw emails, report details and quarantine copies are deleted after 1 year, and the remaining report entry is anonymized. Withdrawn reports lose their content immediately.

**Anonymizing:** user, mailbox, email IDs, correlation ID and the name of the inspecting person are removed. Time, type, automatic or manual, action and result stay for statistics. Afterwards, nobody can see who reported an email, and if the user reports the same email again, it counts as a new report. Withdrawn reports are anonymized in the same way.

**Early deletion by staff:**

- Only users with the security or helpdesk role can do this, in the Minerva staff interface. The add-in does not offer it, and add-in sessions are not accepted for it.
- The report must first be marked as inspected and harmless, and its mail action must be finished (`completed` or `action_failed`).
- Only the raw email in Minerva is deleted, and this cannot be reversed. Report details and the inspection result stay until their normal deletion date.
- The email in the user's mailbox or in the quarantine mailbox is not changed.
- Who inspected and who deleted is recorded in the audit log.

**Daily cleanup job:** the worker deletes expired data in the database, the MIME storage and the quarantine mailbox. The steps are described in [Daily cleanup](user-flows.md#daily-cleanup). In the quarantine mailbox, these rules apply:

- Only the configured quarantine folder is touched, never another folder or mailbox.
- The age is counted from the **report**, not from the email's received date. Otherwise an old email that was reported today would be deleted immediately.
- `permanentDelete` moves the copy to an area that mail clients cannot access. Exchange removes it for good after its own period, or keeps it longer if a hold is set on the mailbox [^R24].

Because raw emails can be malicious and are kept for a year, access for analysis is limited to authorized staff and logged.

## 6. Platform support

| Client | NAA minimum [^R5] | Notes |
|---|---|---|
| Outlook on the web, new Outlook on Windows | Supported [^R14] | Runs in the browser or WebView2 [^R11] |
| Classic Outlook on Windows | Microsoft 365: 2409 · Retail: 2501 · LTSC 2024: 2408 | |
| Outlook on Mac | 16.89 | WKWebView [^R11] |
| Outlook on iOS and Android | 4.2433.0 | **Not in the first version**, see below. Mailbox API up to 1.5 [^R16] [^R17] |

- **Phones come later:** Microsoft states that Conditional Access is not supported for add-ins on iOS and Android [^R11]. Companies that use it to require MFA could get sign-in errors, or their rules might not apply. Version 1 therefore leaves the mobile part out of the manifest until V6 and V7 are tested successfully. The rest of the design already supports phones.
- **Manifest:** the add-in-only (XML) manifest, because the unified manifest is not supported on mobile [^R16].
- **Minimum requirement set:** Mailbox 1.5. Newer APIs are only used after a runtime check.
- **Not supported:** on-premises Exchange, and Outlook.com or Gmail mailboxes. NAA is unavailable in the latter two [^R5].

### 6.1 Emails the add-in cannot open for

Outlook does not start add-ins for some items [^R59]. The button is missing or inactive there, so the add-in cannot show an explanation. Each company tells its users what to do in these cases, for example call the helpdesk:

- Emails attached to another email, and `.eml` or `.msg` files
- Delivery reports, read receipts and similar notifications
- Emails in group, shared or archive mailboxes and in public folders
- Protected emails whose label forbids programmatic access
- On phones also encrypted and digitally signed emails

## 7. Reliability

- **Office.js:** `Office.onReady()` never resolves if the library is blocked by a firewall or extension [^R10]. The add-in therefore stops waiting after 10 seconds.
- **Sending:** the report is one idempotent `PUT` and can be repeated safely. The server sets the status and creates the job in one database transaction, so no report gets stuck.
- **Graph throttling:** the worker waits for `Retry-After` on `429` and otherwise uses exponential backoff [^R30].
- **Quarantine mailbox:** all quarantined emails go into one mailbox, so per-mailbox limits apply there first: 4 requests at the same time, 10,000 requests in 10 minutes and 150 MB of uploads in 5 minutes [^R31]. An email grows by about a third during the import, so only about two of 50 MB fit into 5 minutes. The worker therefore limits both concurrency and uploaded bytes, and the remaining jobs wait.
- **Tracing:** every request has a correlation ID that runs from the add-in through the API to the worker. The session ID connects all requests of one session.

## 8. Deployment

Minerva is a single-tenant application: one installation serves one customer and one Microsoft 365 tenant, ideally on the customer's own servers. Each installation has its own database, MIME storage, add-in domain, manifest and the two [Microsoft applications](entra-applications.md).

| Connection | Requirement |
|---|---|
| Outlook clients → add-in and API | HTTPS with a certificate all devices trust. For phones and home office, the servers must be reachable from the internet or through a VPN |
| API → `login.microsoftonline.com` | Signing keys for token validation |
| Worker → `login.microsoftonline.com`, `graph.microsoft.com` | App-only token, reading emails, mail actions |
| Worker → `outlook.office365.com` | Import into the quarantine mailbox [^R27] |
| Error tracking | Can run on the customer's servers as well. If it is turned off, the correlation ID is used as the error reference |

The database, MIME storage, job queue and worker are never reachable from outside.

App 2 is required in every installation, even if the configured action is `none`, because the server reads the reported emails with it.

### 8.1 Before the first use: data protection

Reports contain personal data of employees and third parties. The operator clarifies these points, with legal advice where needed:

- Legal basis and purpose of the 1-year retention, and whether a data protection impact assessment is needed
- Information for users: what is reported, who sees it, and that automatic reports are visible to staff at once
- In Germany, probably the participation of the works council
- How requests for access and erasure are handled, and what happens when employees leave
- Whether raw emails may be used to train internal models, see [Data retention](data-retention.md#3-training-of-internal-models)
- How long server logs, error reports and backups are kept
- A processing agreement, if error tracking is hosted externally

[^R1]: [Enable SSO with nested app authentication](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in)
[^R2]: [NAA FAQ and legacy Exchange tokens](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens)
[^R5]: [NestedAppAuth requirement sets](https://learn.microsoft.com/en-us/javascript/api/requirement-sets/common/nested-app-auth-requirement-sets)
[^R6]: [Authentication options in Outlook add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/authentication)
[^R7]: [Access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens)
[^R8]: [Access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
[^R9]: [Claims validation](https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation)
[^R10]: [Initialize your Office Add-in](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/initialize-add-in)
[^R11]: [Browsers and webviews used by Office Add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/browsers-used-by-office-web-add-ins)
[^R12]: [ITP and third-party cookies](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/itp-and-third-party-cookies)
[^R13]: [Office.MessageRead](https://learn.microsoft.com/en-us/javascript/api/outlook/office.messageread)
[^R14]: [Outlook API requirement sets](https://learn.microsoft.com/en-us/javascript/api/requirement-sets/outlook/outlook-api-requirement-sets)
[^R16]: [Add-ins for Outlook on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-addins)
[^R17]: [Outlook APIs supported on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-apis)
[^R18]: [Outlook REST APIs from an add-in](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/use-rest-api)
[^R19]: [Get MIME content of a message](https://learn.microsoft.com/en-us/graph/outlook-get-mime-message)
[^R20]: [Immutable IDs for Outlook resources](https://learn.microsoft.com/en-us/graph/outlook-immutable-id)
[^R21]: [message resource](https://learn.microsoft.com/en-us/graph/api/resources/message?view=graph-rest-1.0)
[^R22]: [message: move](https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0)
[^R24]: [message: permanentDelete](https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0)
[^R25]: [mailFolder resource](https://learn.microsoft.com/en-us/graph/api/resources/mailfolder?view=graph-rest-1.0)
[^R26]: [Mailbox import and export overview](https://learn.microsoft.com/en-us/graph/mailbox-import-export-concept-overview)
[^R27]: [Import an Exchange mailbox item](https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item)
[^R28]: [mailbox: exportItems](https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0)
[^R29]: [RBAC for Applications in Exchange Online](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac)
[^R30]: [Throttling guidance](https://learn.microsoft.com/en-us/graph/throttling)
[^R31]: [Service-specific throttling limits](https://learn.microsoft.com/en-us/graph/throttling-limits)
[^R32]: [Office.RoamingSettings](https://learn.microsoft.com/en-us/javascript/api/outlook/office.roamingsettings)
[^R34]: [Office.OfficeTheme](https://learn.microsoft.com/en-us/javascript/api/office/office.officetheme)
[^R36]: [List Exchange settings](https://learn.microsoft.com/en-us/graph/api/usersettings-list-exchange?view=graph-rest-1.0)
[^R55]: [Outlook add-in permissions](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions)
[^R59]: [Outlook add-ins overview](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-add-ins-overview)
[^R60]: [Optional claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference)
[^R61]: [exportItemResponse](https://learn.microsoft.com/en-us/graph/api/resources/exportitemresponse?view=graph-rest-1.0)
[^R66]: [user: translateExchangeIds](https://learn.microsoft.com/en-us/graph/api/user-translateexchangeids?view=graph-rest-1.0)
[^P1]: "Production Authentication for an Outlook Add-in: NAA → Your Backend", PDF dated 2026-08-29, provided by the project owner, not in this repository
