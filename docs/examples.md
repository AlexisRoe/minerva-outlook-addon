---
type: Reference
title: "Examples"
description: "Example requests, responses, tokens and errors, with invented data."
tags: [api, examples]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R2
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens
    title: "NAA FAQ and legacy Exchange tokens"
  - id: R7
    resource: https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens
    title: "Access tokens"
  - id: R19
    resource: https://learn.microsoft.com/en-us/graph/outlook-get-mime-message
    title: "Get MIME content of a message"
  - id: R19-2
    resource: https://learn.microsoft.com/en-us/graph/api/message-get?view=graph-rest-1.0
    title: "Get message"
  - id: R24
    resource: https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0
    title: "message: permanentDelete"
  - id: R27
    resource: https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item
    title: "Import an Exchange mailbox item"
  - id: R28
    resource: https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0
    title: "mailbox: exportItems"
  - id: R28-2
    resource: https://learn.microsoft.com/en-us/graph/api/mailbox-createimportsession?view=graph-rest-1.0
    title: "createImportSession"
  - id: R38
    resource: https://learn.microsoft.com/en-us/graph/api/mailfolder-list-messages?view=graph-rest-1.0
    title: "List messages in a folder"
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

# Examples: what is sent and received

Related: [Architecture](architecture.md) · [User flows](user-flows.md) · [Data model](data-model.md) · [Microsoft applications](entra-applications.md) · [Server interface](server-interface.md) · [Local setup](local-setup.md) · [References](references.md)

All names, IDs and tokens are invented. Long values are shortened with `...`. The types are defined in the [data model](data-model.md#3-data-objects).

## 1. The tokens

`Bearer` only describes **how** a token is sent: whoever holds it may use it. It says nothing about the format. Three different tokens are sent this way:

| Token | Format | Issued by | Sent from → to | Valid for |
|---|---|---|---|---|
| Backend token | JWT | Microsoft Entra ID | Add-in → Minerva API, only for `POST /session` | Set by Microsoft, about 60 to 90 minutes [^P1] (§1.5) |
| Minerva session token | **Not a JWT**, random text | Minerva API | Add-in → Minerva API, all other requests | 1 hour |
| Graph token (app-only) | Treated as unreadable | Microsoft Entra ID | Worker → Microsoft Graph | Set by Microsoft |

Graph tokens have a proprietary format that only Microsoft Graph may interpret [^R7]. Minerva passes them on without reading them. The ID token, which MSAL also returns, never leaves the add-in [^R2].

### 1.1 Backend token (JWT)

A JWT has three Base64URL parts separated by dots: `header.payload.signature`. It is **signed, not encrypted**: anyone who has it can read it, but nobody can change it unnoticed.

```text
eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6Ii4uLiJ9.eyJhdWQiOiIzMzMzMzMzMy0uLi4ifQ.Qm9ndXNTaWduYXR1cmU...
```

Decoded header:

```json
{
  "typ": "JWT",
  "alg": "RS256",
  "kid": "exampleKeyId"
}
```

Decoded payload:

```json
{
  "aud": "33333333-3333-4333-8333-333333333333",
  "iss": "https://login.microsoftonline.com/11111111-1111-4111-8111-111111111111/v2.0",
  "iat": 1799744100,
  "nbf": 1799744100,
  "exp": 1799748600,
  "azp": "33333333-3333-4333-8333-333333333333",
  "name": "Anna Example",
  "oid": "22222222-2222-4222-8222-222222222222",
  "preferred_username": "anna@example.com",
  "scp": "Access.AsUser",
  "sub": "exampleSubjectValue",
  "tid": "11111111-1111-4111-8111-111111111111",
  "ver": "2.0"
}
```

| Claim | Meaning | Used by Minerva for |
|---|---|---|
| `aud` | Who the token is for | Must be App 1 |
| `iss` | Who issued it | Must be Microsoft, for the customer's tenant |
| `iat`, `nbf`, `exp` | Issued, valid from, valid until (seconds since 1970) | Rejects expired tokens |
| `azp` | Application that requested it | Must be App 1. Same value as `aud`, because the add-in and API share App 1 |
| `tid` | Microsoft tenant | Must be the configured tenant, part of the user key |
| `oid` | User in this tenant | Part of the user key |
| `scp` | Granted scope | Must contain `Access.AsUser` |
| `ver` | Token version | Must be `2.0` |
| `sub` | User, specific to this application | Not used |
| `name`, `preferred_username` | Name and sign-in name, can change | Display only, never for finding the user |

Real tokens contain further claims, which Minerva ignores. The complete check is described in [Token validation](architecture.md#33-token-validation-in-the-backend).

### 1.2 Minerva session token (not a JWT)

```text
mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
```

It consists of the prefix `mns_` and 32 random bytes in Base64URL. It contains **no information**. The prefix only makes leaked tokens easy to recognize, for example in logs.

The server stores the SHA-256 hash in a cache and finds the user with it on every request. After 1 hour, the cache removes the entry:

```json
{
  "sessionId": "3f2b8c1e-9d47-4a60-b5e2-7c1a0d9f6e34",
  "state": "active",
  "tokenHash": "03e3c81883bb3a029068742fdd0d05eea2b8d2409ce0c2d7045c0c8389e8dcab",
  "userId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "identityLinkId": "0f8fad5b-d9cb-469f-a165-70867728950e",
  "expiresAt": "2027-01-12T10:00:00Z"
}
```

Why not a JWT? A JWT stays valid until it expires, even after a logout, unless the server keeps a list of blocked tokens. The random token can be ended immediately by removing one cache entry, and there is no signing key to protect.

## 2. Sign-in (step 3)

### 2.1 Silent login

```http
POST /api/outlook/v1/session HTTP/1.1
Host: minerva.example.com
Authorization: Bearer eyJ0eXAiOiJKV1Qi...
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
X-Addin-Version: 1.0.0
X-Outlook-Type: web
X-Outlook-Version: 15.20.0.0
```

The request has no body: everything needed is in the token. The three `X-Addin` and `X-Outlook` headers are sent with every request and left out in the following examples.

Response `201 Created`.

Type: `SessionResponse`

```json
{
  "sessionId": "3f2b8c1e-9d47-4a60-b5e2-7c1a0d9f6e34",
  "sessionToken": "mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk",
  "state": "active",
  "expiresAt": "2027-01-12T10:00:00Z",
  "user": {
    "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "displayName": "Anna Example"
  }
}
```

Response `201 Created` if the Microsoft account is not linked yet:

Type: `SessionResponse`

```json
{
  "sessionId": "3f2b8c1e-9d47-4a60-b5e2-7c1a0d9f6e34",
  "sessionToken": "mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk",
  "state": "link_required",
  "expiresAt": "2027-01-12T10:00:00Z",
  "user": null
}
```

### 2.2 Linking with username and password

```http
POST /api/outlook/v1/session/link HTTP/1.1
Host: minerva.example.com
Authorization: Bearer mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
Content-Type: application/json
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
```

Type: `LinkRequest`

```json
{
  "username": "anna.example",
  "password": "example-password"
}
```

The successful response `200 OK` looks like the first one in 2.1. The `sessionId` stays the same, the `sessionToken` is new. Response `403 Forbidden` for wrong credentials:

Type: `ApiError`

```json
{
  "sessionId": "3f2b8c1e-9d47-4a60-b5e2-7c1a0d9f6e34",
  "errorName": "Username or password is wrong",
  "errorKey": "LINK_CREDENTIALS_INVALID",
  "errorReferenceCode": "fc12f8ee-216d-4bd3-a368-0e4159df6360",
  "errorReferenceId": "061c0c82-ddc0-47a8-92e2-e76082222492",
  "sentryId": null,
  "correlationId": "c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61",
  "timestamp": "2027-01-12T09:02:10Z",
  "userActionable": true,
  "userAction": "fix_input",
  "retryable": true
}
```

## 3. Message check and settings (steps 4 and 5)

### 3.1 Message check

The add-in sends the two IDs from Office.js:

```http
POST /api/outlook/v1/reports/check HTTP/1.1
Host: minerva.example.com
Authorization: Bearer mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
Content-Type: application/json
```

Type: `CheckRequest`

```json
{
  "itemId": "AAMkAGI2example-rest_id=",
  "internetMessageId": "<20270112084211.7F3A@mail.parcel-service.example>"
}
```

Response `200 OK`, the message can be reported.

Type: `CheckResponse`

```json
{
  "result": "open",
  "reportId": "5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10",
  "automaticAllowed": true
}
```

Response `200 OK`, already reported and undo still possible.

Type: `CheckResponse`

```json
{
  "result": "already_reported",
  "reportId": "5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10",
  "reportedAt": "2027-01-12T09:02:10Z",
  "undoUntil": "2027-01-12T09:12:10Z"
}
```

Response `200 OK`, add-in deactivated.

Type: `CheckResponse`

```json
{
  "result": "deactivated"
}
```

### 3.2 Settings

```http
GET /api/outlook/v1/settings HTTP/1.1
Host: minerva.example.com
Authorization: Bearer mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
Accept-Language: en
```

Response `200 OK`.

Type: `AddinSettings`

```json
{
  "mode": "manual",
  "automaticReportType": "suspicious",
  "spamEnabled": true,
  "reasonsEnabled": true,
  "reasons": [
    {
      "id": "a1f0c3d2-7b64-4e19-8c05-3d2e1f4b5a69",
      "label": "Unknown sender"
    },
    {
      "id": "b2e1d4c3-8a75-4f20-9d16-4e3f2a5c6b70",
      "label": "Suspicious link"
    }
  ],
  "freeTextEnabled": true,
  "microLearningEnabled": true
}
```

## 4. Reporting (steps 6 to 9)

### 4.1 Micro learning

```http
GET /api/outlook/v1/micro-lessons/next HTTP/1.1
Host: minerva.example.com
Authorization: Bearer mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
Accept-Language: en
```

Response `200 OK`.

Type: `MicroLesson`

```json
{
  "id": "e4d909c2-90d0-4b1c-a068-ffaddf22cbd0",
  "title": "Check links before you click",
  "content": "Move the mouse over a link to see where it really leads."
}
```

### 4.2 Sending the report

```http
PUT /api/outlook/v1/reports/5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10/details HTTP/1.1
Host: minerva.example.com
Authorization: Bearer mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
Content-Type: application/json
```

Manual report.

Type: `ReportDetails`

```json
{
  "type": "suspicious",
  "automatic": false,
  "feedback": {
    "reasonIds": [
      "a1f0c3d2-7b64-4e19-8c05-3d2e1f4b5a69",
      "b2e1d4c3-8a75-4f20-9d16-4e3f2a5c6b70"
    ],
    "freeText": "I am not expecting a parcel."
  },
  "client": {
    "language": "de-DE",
    "screen": {
      "width": 1920,
      "height": 1080,
      "pixelRatio": 2
    },
    "platform": "OfficeOnline",
    "outlookVersion": "15.20.0.0",
    "addinVersion": "1.0.0"
  }
}
```

For an automatic report, `automatic` is `true` and `feedback` is missing. Response `200 OK`, here for an automatic report. For a manual one, `undoUntil` is missing.

Type: `ReportStatusResponse`

```json
{
  "reportId": "5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10",
  "status": "received",
  "undoUntil": "2027-01-12T09:12:10Z"
}
```

### 4.3 Status and undo

```http
POST /api/outlook/v1/reports/5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10/undo HTTP/1.1
Host: minerva.example.com
Authorization: Bearer mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
```

Response: `202 Accepted` with the status `undoing`. The add-in then asks for the status with `GET /api/outlook/v1/reports/5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10`.

Type: `ReportStatusResponse`

```json
{
  "reportId": "5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10",
  "status": "undone"
}
```

### 4.4 Logout

```http
DELETE /api/outlook/v1/session/link HTTP/1.1
Host: minerva.example.com
Authorization: Bearer mns_4pX2vK9sQ7bTfR1mZc8YhW3nLd6JgE0aUoVi5NtBqSk
X-Correlation-Id: c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61
```

Response: `204 No Content`. The session token is invalid from this moment.

## 5. Reading and handling by the worker (step 10)

The worker uses the app-only Graph token of App 2.

### 5.1 Reading the email

First the metadata [^R19-2]. The request uses the item ID from the add-in, and the response contains the immutable ID, which the worker uses from then on:

```http
GET /v1.0/users/22222222-2222-4222-8222-222222222222/messages/AAMkAGI2example-rest_id=?$select=id,internetMessageId,parentFolderId,subject,from,toRecipients,receivedDateTime HTTP/1.1
Host: graph.microsoft.com
Authorization: Bearer <app-only-graph-token>
Prefer: IdType="ImmutableId"
```

Response `200 OK`:

```json
{
  "id": "AAkALgAAAAAAHYQDEapmEc2byACqAC-EWg0A_example",
  "internetMessageId": "<20270112084211.7F3A@mail.parcel-service.example>",
  "parentFolderId": "AQMkAGInboxFolder...",
  "subject": "Your parcel could not be delivered",
  "receivedDateTime": "2027-01-12T08:42:15Z",
  "from": {
    "emailAddress": {
      "name": "Parcel Service",
      "address": "info@parcel-service.example"
    }
  },
  "toRecipients": [
    {
      "emailAddress": {
        "name": "Anna Example",
        "address": "anna@example.com"
      }
    }
  ]
}
```

Then the raw email, with the same headers and `/$value` after the message ID [^R19]:

```text
MIME-Version: 1.0
Received: from mail.parcel-service.example (203.0.113.25) by ...
From: Parcel Service <info@parcel-service.example>
To: Anna Example <anna@example.com>
Subject: Your parcel could not be delivered
Message-ID: <20270112084211.7F3A@mail.parcel-service.example>
Date: Tue, 12 Jan 2027 08:42:11 +0000
Content-Type: text/html; charset="utf-8"

<p>Please confirm your address: <a href="https://parcel-service.example/x">Confirm</a></p>
```

### 5.2 Move to Junk or Deleted Items

```http
POST /v1.0/users/22222222-2222-4222-8222-222222222222/messages/AAkALgAAAAAAHYQDEapmEc2byACqAC-EWg0A_example/move HTTP/1.1
Host: graph.microsoft.com
Authorization: Bearer <app-only-graph-token>
Prefer: IdType="ImmutableId"
Content-Type: application/json
```

```json
{
  "destinationId": "junkemail"
}
```

Response `201 Created` with the moved message. For Deleted Items the value is `deleteditems`, and for undo it is the ID of the original folder.

The item ID that Office.js will show from now on is different. The worker gets it with `POST /v1.0/users/22222222-2222-4222-8222-222222222222/translateExchangeIds` [^R66] and saves it with the report:

```json
{
  "inputIds": ["AAkALgAAAAAAHYQDEapmEc2byACqAC-EWg0A_example"],
  "sourceIdType": "restImmutableEntryId",
  "targetIdType": "restId"
}
```

### 5.3 Quarantine

1. Export from the user's mailbox: `POST /v1.0/admin/exchange/mailboxes/MBX:user.../exportItems` [^R28]. The worker first has to know the item ID in the format of this API, which is different from the message ID above. Whether it accepts the message ID is still open (V1).

```json
{
  "itemIds": [
    "EDSVrdi3lRAADmpnf1AAA="
  ]
}
```

Response `200 OK`. `data` is a format only Exchange understands, not the raw email. If an item could not be exported, it has an `error` property instead [^R61], and the worker stops here:

```json
{
  "value": [
    {
      "itemId": "EDSVrdi3lRAADmpnf1AAA=",
      "changeKey": "EwAAABYAAAB...",
      "data": "AQAAAAgAAAA..."
    }
  ]
}
```

2. Create an import session for the quarantine mailbox: `POST /v1.0/admin/exchange/mailboxes/MBX:quarantine.../createImportSession`, without a body [^R28-2]

```json
{
  "importUrl": "https://outlook.office365.com/...",
  "expirationDateTime": "2027-01-12T10:02:40Z"
}
```

3. `POST` to exactly this `importUrl`, **without** an `Authorization` header, because the URL itself grants access. It must therefore never be logged [^R27].

```json
{
  "FolderId": "AAMkAGQuarantineFolder...",
  "Mode": "create",
  "Data": "AQAAAAgAAAA..."
}
```

Response `200 OK`, with the ID of the copy:

```json
{
  "itemId": "AAMkAGQuarantinedItem...",
  "changeKey": "CQAAABYAAAC..."
}
```

4. Delete the original: `POST /v1.0/users/22222222-2222-4222-8222-222222222222/messages/AAkALgAAAAAAHYQDEapmEc2byACqAC-EWg0A_example/permanentDelete`, without a body, with the header `Prefer: IdType="ImmutableId"`. Response: `204 No Content` [^R24].

### 5.4 Daily cleanup of the quarantine folder

Search for old copies [^R38]:

```http
GET /v1.0/users/<quarantine-user-id>/mailFolders/<quarantine-mail-folder-id>/messages?$filter=receivedDateTime lt 2026-01-12T00:00:00Z&$select=id,internetMessageId,receivedDateTime HTTP/1.1
Host: graph.microsoft.com
Authorization: Bearer <app-only-graph-token>
Prefer: IdType="ImmutableId"
```

Response `200 OK`:

```json
{
  "value": [
    {
      "id": "AAkALgAAAAAAHYQDEapmEc2byACqAC-EWg0A_copy",
      "internetMessageId": "<20260105101500.1B2C@mail.old-sender.example>",
      "receivedDateTime": "2026-01-05T10:15:03Z"
    }
  ]
}
```

The received date only preselects messages. The worker then checks the matching reports and deletes the copy with `permanentDelete` only if all of them have expired.

## 6. Errors

All fields are explained in [Server interface](server-interface.md#4-errors-from-the-server).

`403 Forbidden`, Microsoft account from another organization.

Type: `ApiError`

```json
{
  "sessionId": null,
  "errorName": "This organization is not allowed",
  "errorKey": "TENANT_UNKNOWN",
  "errorReferenceCode": "f15f3a1f-621a-4bf1-b443-cc34302db627",
  "errorReferenceId": "e3371451-bb93-4b65-ba37-c2b7e9dd7547",
  "sentryId": "fc6d8c0c43fc4630ad850ee518f1b9d0",
  "correlationId": "c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61",
  "timestamp": "2027-01-12T09:02:10Z",
  "userActionable": false,
  "userAction": "contact_it",
  "retryable": false
}
```

`429 Too Many Requests`, too many login attempts.

Type: `ApiError`

```json
{
  "sessionId": "3f2b8c1e-9d47-4a60-b5e2-7c1a0d9f6e34",
  "errorName": "Too many failed login attempts",
  "errorKey": "LINK_LOCKED",
  "errorReferenceCode": "a48ecf1d-42f6-49c2-844a-e20192059126",
  "errorReferenceId": "ebdc7fc8-b9c1-4a29-9ef0-be99529dba25",
  "sentryId": null,
  "correlationId": "c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61",
  "timestamp": "2027-01-12T09:02:10Z",
  "userActionable": true,
  "userAction": "wait",
  "retryable": true,
  "retryAfterSeconds": 300
}
```

### 6.1 Errors in the add-in

These objects go to Sentry, not to the Minerva API.

Office.js did not load in time. At this point there is no session and nothing is known about Outlook except what the browser reveals:

Type: `AddinError`

```json
{
  "sessionId": null,
  "errorName": "Outlook did not respond in time",
  "errorKey": "OFFICE_TIMEOUT",
  "errorReferenceCode": "01d85e85-ba54-4ab0-a661-f9f32426bdc6",
  "errorReferenceId": "ef8f764f-59a8-4bbf-943a-393c4c6d994e",
  "sentryId": "fc6d8c0c43fc4630ad850ee518f1b9d0",
  "correlationId": "c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61",
  "timestamp": "2027-01-12T09:02:10Z",
  "userActionable": true,
  "userAction": "retry",
  "retryable": true,
  "source": "addin",
  "context": {
    "outlookType": "classic_windows",
    "outlookVersion": null,
    "operatingSystem": "Windows 11",
    "addinVersion": "1.0.0",
    "requirementSet": null,
    "nestedAppAuth": null,
    "step": "office_ready",
    "online": true,
    "attempts": 1
  }
}
```

The connection was lost while the report was being sent, also on the third attempt:

Type: `AddinError`

```json
{
  "sessionId": "3f2b8c1e-9d47-4a60-b5e2-7c1a0d9f6e34",
  "reportId": "5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10",
  "errorName": "The report could not be sent",
  "errorKey": "REPORT_SEND_FAILED",
  "errorReferenceCode": "e84a06ce-e052-40ab-aa1e-ab9331c3b4df",
  "errorReferenceId": "660f4053-0ab8-4c2b-b3ec-cf2b6493e513",
  "sentryId": "fc6d8c0c43fc4630ad850ee518f1b9d0",
  "correlationId": "c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61",
  "timestamp": "2027-01-12T09:02:10Z",
  "userActionable": true,
  "userAction": "retry",
  "retryable": true,
  "source": "addin",
  "context": {
    "outlookType": "mac",
    "outlookVersion": "16.100.0",
    "operatingSystem": "macOS 26",
    "addinVersion": "1.0.0",
    "requirementSet": "1.14",
    "nestedAppAuth": true,
    "step": "send_report",
    "online": true,
    "attempts": 3
  }
}
```

## 7. Stored in Outlook

The personal preferences in `Office.context.roamingSettings`, key `preferences`. They are never sent to Minerva as an object.

Type: `UserPreferences`

```json
{
  "version": 1,
  "language": "de",
  "fontSize": "medium",
  "colorMode": "system"
}
```

[^R2]: [NAA FAQ and legacy Exchange tokens](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens)
[^R7]: [Access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens)
[^R19]: [Get MIME content of a message](https://learn.microsoft.com/en-us/graph/outlook-get-mime-message)
[^R19-2]: [Get message](https://learn.microsoft.com/en-us/graph/api/message-get?view=graph-rest-1.0)
[^R24]: [message: permanentDelete](https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0)
[^R27]: [Import an Exchange mailbox item](https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item)
[^R28]: [mailbox: exportItems](https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0)
[^R28-2]: [createImportSession](https://learn.microsoft.com/en-us/graph/api/mailbox-createimportsession?view=graph-rest-1.0)
[^R38]: [List messages in a folder](https://learn.microsoft.com/en-us/graph/api/mailfolder-list-messages?view=graph-rest-1.0)
[^R61]: [exportItemResponse](https://learn.microsoft.com/en-us/graph/api/resources/exportitemresponse?view=graph-rest-1.0)
[^R66]: [user: translateExchangeIds](https://learn.microsoft.com/en-us/graph/api/user-translateexchangeids?view=graph-rest-1.0)
[^P1]: "Production Authentication for an Outlook Add-in: NAA → Your Backend", PDF dated 2026-08-29, provided by the project owner, not in this repository
