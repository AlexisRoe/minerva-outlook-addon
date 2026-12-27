---
type: API Interface
title: "Server interface"
description: "What the Minerva backend provides for the add-in: endpoints, session, error format and error catalogue."
resource: openapi/outlook.openapi.json
tags: [api, errors, sentry]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R39
    resource: https://develop.sentry.dev/sdk/foundations/envelopes/event-payloads/
    title: "Sentry: event payloads"
  - id: R40
    resource: https://docs.sentry.io/platforms/javascript/guides/react/apis/
    title: "Sentry for React: APIs"
  - id: R40-2
    resource: https://docs.sentry.io/platforms/javascript/guides/react/enriching-events/tags/
    title: "Sentry for React: tags"
  - id: R40-3
    resource: https://docs.sentry.io/platforms/javascript/guides/react/enriching-events/context/
    title: "Sentry for React: context"
  - id: R40-4
    resource: https://docs.sentry.io/platforms/javascript/guides/react/data-management/sensitive-data/
    title: "Sentry for React: sensitive data"
  - id: R41
    resource: https://spec.openapis.org/oas/v3.1.1.html
    title: "OpenAPI Specification 3.1.1"
  - id: R42
    resource: https://www.rfc-editor.org/rfc/rfc9457.html
    title: "RFC 9457: Problem Details for HTTP APIs"
  - id: R43
    resource: https://learn.microsoft.com/en-us/javascript/api/outlook/office.diagnostics
    title: "Office.Diagnostics (Outlook)"
  - id: R44
    resource: https://learn.microsoft.com/en-us/javascript/api/office/office.platformtype
    title: "Office.PlatformType"
  - id: R65
    resource: https://www.rfc-editor.org/rfc/rfc9110.html
    title: "RFC 9110: HTTP Semantics"
---

# Server interface

Describes what the Minerva backend must provide for the Outlook add-in.

Related: [Architecture](architecture.md) · [User flows](user-flows.md) · [Data model](data-model.md) · [Examples](examples.md) · [Decisions and open points](decisions.md) · [Local setup](local-setup.md) · [References](references.md)

The binding definition is the OpenAPI 3.1 file **[outlook.openapi.json](openapi/outlook.openapi.json)** [^R41]. It contains every endpoint with input, output, errors and examples. This document explains it.

## 1. Conventions

**Base path:** `/api/outlook/v1`. The backend also serves other clients, so all routes for the add-in are below `/outlook`. The version belongs to the Outlook interface only and can change independently of the others.

**IDs:** all Minerva IDs are UUID v4.

| ID | Created by | Meaning |
|---|---|---|
| `sessionId` | Server, with the first request | Identifies the session. Not secret |
| `reportId` | Server, with the message check | Reporting reference of an email, one per user and email |
| `user.id` | Server | Minerva user |
| `correlationId` | Add-in, for every request | Connects add-in, API and worker in the logs |

**`sessionId` is not the `sessionToken`:** the token is the secret that grants access. It must never appear in errors, logs or Sentry. The ID can.

**Request headers:**

| Header | Required | Content |
|---|---|---|
| `Authorization` | Yes | `Bearer` with the Microsoft token for `POST /session`, with the session token for everything else |
| `X-Correlation-Id` | Recommended | UUID v4. The server creates one if it is missing and always returns it |
| `X-Addin-Version`, `X-Outlook-Type`, `X-Outlook-Version` | Recommended | Lets the server add the client's system to its own Sentry events. Never used for access decisions |
| `Accept-Language` | For settings and lessons | Language from the user preferences |

## 2. Session

```mermaid
stateDiagram-v2
    [*] --> link_required: First request, account not linked
    [*] --> active: First request, account linked
    link_required --> active: Username and password correct
    active --> [*]: Logout or 1 hour
    link_required --> [*]: 1 hour
```

- The **very first request** is `POST /session`. Every valid Microsoft token gets a session, even if the account is not linked yet. Errors during login can therefore already be assigned to a session.
- In the state `link_required`, only `POST /session/link` is allowed. Everything else returns `403 LINK_REQUIRED`.
- After linking, the `sessionId` stays the same, but the `sessionToken` is replaced. A token issued before the login never gains more rights.
- If the Microsoft token is rejected, no session is created and `sessionId` is `null` in the error.
- `401` always means: get a new session with `POST /session`, at most once per request. Wrong Minerva credentials therefore return `403`.

## 3. Endpoints

| Method and path | Goes in | Comes out | Step |
|---|---|---|---|
| `POST /session` | Microsoft token | `201` `SessionResponse` | 3 |
| `POST /session/link` | `LinkRequest` | `200` `SessionResponse` with a new token | 3a |
| `DELETE /session/link` | – | `204` | Logout |
| `POST /reports/check` | `CheckRequest` | `200` `CheckResponse` with `reportId` | 4a |
| `GET /settings` | – | `200` `AddinSettings` | 4b |
| `GET /micro-lessons/next` | – | `200` `MicroLesson` or `204` | 8 |
| `PUT /reports/{reportId}/details` | `ReportDetails` | `200` `ReportStatusResponse` | 8 |
| `GET /reports/{reportId}` | – | `200` `ReportStatusResponse` | Undo |
| `POST /reports/{reportId}/undo` | – | `202` `ReportStatusResponse` | Undo |

The objects are described in the [data model](data-model.md#3-data-objects), complete requests and responses in the [examples](examples.md).

Rules:

- **Other users' reports** return `404`, not `403`, so nobody can find out which reports exist.
- **Message check:** it searches only the Minerva database, see [Finding and reading the email](architecture.md#41-finding-and-reading-the-email), and creates the `reportId`. For a deactivated user, no report is created.
- **Sending the report** is accepted in the status `draft` or `expired`, and in `undone` for a manual report. In any other status, repeating an identical `PUT` returns `200` and changes nothing. Different content returns `409`.
- **One transaction:** the details, the status `received` and the job for the worker are saved together. Two requests at the same time create only one job.
- **`automatic` and `type`** must fit the settings that applied at the message check, otherwise the answer is `400`. Unknown or inactive reasons are ignored and logged, so an outdated form does not block a report.
- **The email itself is never sent.** The server reads the raw email, at most 50 MB (52,428,800 bytes), from the mailbox.
- **Undo:** the server sets `undoUntil` when an automatic report is received. Repeating the request changes nothing.
- **Logout** removes only the link of the current session and ends all sessions of that link.
- **Micro learning:** an error never blocks a report.

## 4. Errors from the server

Every error response has the same JSON body. The HTTP status is only in the response itself.

```json
{
  "sessionId": "3f2b8c1e-9d47-4a60-b5e2-7c1a0d9f6e34",
  "reportId": "5d0c7a52-3c1e-4f0b-9a55-0e6c1f7d2b10",
  "errorName": "The report was not found",
  "errorKey": "REPORT_NOT_FOUND",
  "errorReferenceCode": "31d0251a-1c3a-4be3-a52d-5ed908cb7a2a",
  "errorReferenceId": "b118b9e4-a2bb-4d3f-b910-e8e585da2f74",
  "sentryId": "fc6d8c0c43fc4630ad850ee518f1b9d0",
  "correlationId": "c7e2b9f4-6a1d-4c58-8b3e-2f9d0a7c4e61",
  "timestamp": "2027-01-12T09:02:10Z",
  "userActionable": false,
  "userAction": "contact_it",
  "retryable": false
}
```

| Field | Requested as | Meaning |
|---|---|---|
| `sessionId` | Session uuid | `null` only if there is no session yet |
| `reportId` | Reporting email uuid, optional | Only if the error concerns a report |
| `errorName` | Error name | Human-readable, English |
| `errorReferenceCode` | Error reference code | Fixed UUID of the **error type**, see the catalogue |
| `errorReferenceId` | Error reference uuid | Fixed UUID of the **place in the code** that threw the error |
| `sentryId` | Sentry ID | UUID v4 **without dashes**, as Sentry defines it [^R39]. `null` if nothing was sent |
| `errorKey` | *Added* | Stable name for program logic and translations |
| `correlationId` | *Added* | This one request |
| `timestamp` | *Added* | Time of the error (UTC) |
| `userActionable`, `userAction` | *Added* | Whether and what the user can do |
| `retryable`, `retryAfterSeconds` | *Added* | Whether and when a retry makes sense |
| `fieldErrors` | *Added* | Which input fields are wrong, only for `VALIDATION_FAILED` |

### 4.1 Why the additional fields

The two reference IDs say **what** happened and **where**, but not **which occurrence** it was. Only the Sentry ID does, and it is missing when Sentry is unreachable or the error is not sent there. Even an ID from the SDK does not guarantee that the event arrived [^R40].

- `correlationId` and `timestamp` close this gap. Every error can always be found in the logs.
- `errorKey` keeps the add-in's code readable and allows translated messages. `errorName` is only for support and logs.
- `userAction` and `retryable` let the add-in react correctly to error types it does not know yet.
- `fieldErrors` name the field, but never repeat the rejected value.

### 4.2 Rules

- No stack traces, SQL, file paths, tokens or email content in the response.
- `errorReferenceId` is a constant written at each place that throws an error. An automated test checks that every ID exists only once.
- `errorReferenceCode` never changes once published. New error types get new UUIDs.
- Expected situations, such as a wrong password, are only logged and not sent to Sentry. Otherwise real problems get lost.
- Gateways and proxies can return errors without this JSON body, for example `502`. The add-in then uses `SERVICE_UNAVAILABLE`.

The standard format for HTTP errors would be Problem Details (`application/problem+json`) [^R42]. It could carry the requested fields as additional members. This design uses the field names requested by the project owner directly instead.

## 5. Errors in the add-in

The add-in uses the same fields and adds the user's environment. This object goes to Sentry and is never sent to the Minerva API. The type is `AddinError` in the [data model](data-model.md#3-data-objects).

| Field | Content | Source |
|---|---|---|
| `source` | `addin`, `server`, `microsoft` | Where the error originated |
| `context.outlookType` | `classic_windows`, `new_windows`, `web`, `mac`, `ios`, `android`, `unknown` | See below |
| `context.outlookVersion` | Version | `mailbox.diagnostics.hostVersion` [^R43] |
| `context.operatingSystem` | For example `Windows 11`, `iOS 19` | Browser |
| `context.addinVersion` | Version | Build |
| `context.requirementSet` | Highest supported Mailbox version | Office.js |
| `context.nestedAppAuth` | Whether NAA is supported | Office.js |
| `context.step` | Step in the user flow, for example `send_report` | Flow controller |
| `context.online` | Whether the device is online | Browser |
| `context.attempts` | Number of attempts | Add-in |
| `context.httpStatus`, `context.microsoftRequestId` | Response of the failed request | Server or Microsoft |
| `userActionable`, `userAction` | What the user can do | Catalogue |

**Outlook type:** `hostName` returns `Outlook` for both classic Windows and Mac [^R43]. The add-in therefore combines it with the platform (`PC` or `Mac`) [^R44].

**Outlook version:** on the web and in new Outlook on Windows, `hostVersion` is the version of the Exchange server, not of Outlook [^R43].

### 5.1 What is sent to Sentry

| Sentry | Fields | Why |
|---|---|---|
| Tags, searchable [^R40-2] | `errorKey`, `errorReferenceCode`, `errorReferenceId`, `source`, `outlookType`, `step`, `userActionable`, `sessionId`, `correlationId` | Searching and filtering |
| Context, only visible in the event [^R40-3] | All other fields of `context`, `reportId` | Details for analysis |
| User | Minerva user ID only | No name, no email address |

- **No duplicates:** if the server returned a `sentryId`, the add-in shows it and does not send its own event. The server event already contains the Outlook type and version from the request headers.
- **Scrubbing:** a `beforeSend` hook removes everything that is not on this list [^R40-4]. It only covers errors and messages, so tracing, logs and metrics stay switched off. Subject, addresses, free text, email content, tokens and passwords are never sent.
- **All three components:** these rules also apply to the API and the worker. Sentry can record outgoing requests automatically. This is switched off in the worker, because the `importUrl` of the quarantine grants access.
- **No flooding:** rejected Microsoft tokens (`AUTH_TOKEN_REJECTED`, `TENANT_UNKNOWN`) need no sign-in to trigger. They are counted and sent as a summary at most once per minute, with `sentryId: null` in the response if no event was sent.
- **Error screen:** shows the translated message, what the user can do, and one reference: `sentryId`, or `correlationId` if there is none.

## 6. Error catalogue

The same list is in the OpenAPI file as `x-error-catalogue`, so that server and add-in can generate their constants from it.

**Server errors**

| `errorKey` | HTTP | `errorName` | `userAction` | Retry | Sentry | `errorReferenceCode` |
|---|---|---|---|---|---|---|
| `VALIDATION_FAILED` | 400 | The request is invalid | `contact_it` | No | Yes | `9a620cd5-d7a9-4c35-94f0-13b098359f6f` |
| `AUTH_TOKEN_REJECTED` | 401 | Microsoft sign-in was not accepted | `contact_it` | No | Yes | `5d317557-eca7-41b8-bc67-8dad1ee07291` |
| `SESSION_EXPIRED` | 401 | The session has expired | `sign_in` | Yes | No | `e6cec808-a3bf-4d54-928f-b22dfef06385` |
| `TENANT_UNKNOWN` | 403 | This organization is not allowed | `contact_it` | No | Yes | `f15f3a1f-621a-4bf1-b443-cc34302db627` |
| `USER_DISABLED` | 403 | The Minerva account is disabled | `contact_it` | No | No | `78454cf7-e4f5-426a-bd21-0b70906ca23e` |
| `LINK_REQUIRED` | 403 | A Minerva login is required | `sign_in` | No | No | `7937c1c0-29cb-4a7e-a860-3ef93cc5c977` |
| `LINK_CREDENTIALS_INVALID` | 403 | Username or password is wrong | `fix_input` | Yes | No | `fc12f8ee-216d-4bd3-a368-0e4159df6360` |
| `ADDIN_DEACTIVATED` | 403 | The add-in is deactivated for this user | `contact_it` | No | No | `d6442fd8-8329-4874-ac24-133c90469f3f` |
| `REPORT_NOT_FOUND` | 404 | The report was not found | `contact_it` | No | Yes | `31d0251a-1c3a-4be3-a52d-5ed908cb7a2a` |
| `LINK_CONFLICT` | 409 | This Microsoft account is already linked | `sign_in` | No | No | `3742ab59-49d9-4980-92ef-95e1770a7a57` |
| `REPORT_ALREADY_SUBMITTED` | 409 | The report was already submitted | `none` | No | No | `d2f73c1c-1dfa-467d-b1c1-6e79930219df` |
| `UNDO_EXPIRED` | 409 | The report can no longer be undone | `contact_it` | No | No | `41138076-7a35-4291-8c72-f3edd8064d98` |
| `UNDO_NOT_ALLOWED` | 409 | This report cannot be undone | `none` | No | No | `4512657a-5897-4448-9b86-152055bef6d2` |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | The content type is not supported | `contact_it` | No | Yes | `d34d81bb-4d68-41a8-a039-efeca0c21f7b` |
| `LINK_LOCKED` | 429 | Too many failed login attempts | `wait` | Yes | No | `a48ecf1d-42f6-49c2-844a-e20192059126` |
| `RATE_LIMITED` | 429 | Too many requests | `wait` | Yes | No | `cdf5c7bb-a951-4aa5-a83b-e9896a19e8cc` |
| `INTERNAL_ERROR` | 500 | An unexpected server error occurred | `retry` | Yes | Yes | `ad96f65d-2e5d-4cc9-ad23-fb154d0cbc50` |
| `SERVICE_UNAVAILABLE` | 503 | The service is currently unavailable | `wait` | Yes | Yes | `f7aa7ee1-2b9c-452f-87ad-e37531373fec` |

**Add-in errors**

| `errorKey` | HTTP | `errorName` | `userAction` | Retry | Sentry | `errorReferenceCode` |
|---|---|---|---|---|---|---|
| `OFFICE_TIMEOUT` | – | Outlook did not respond in time | `retry` | Yes | Yes | `01d85e85-ba54-4ab0-a661-f9f32426bdc6` |
| `OFFICE_WRONG_HOST` | – | The add-in is not running in Outlook | `open_message` | No | No | `e52d98f7-a23f-4f68-8fbf-d26c98536299` |
| `OFFICE_NO_MESSAGE` | – | No email is open | `open_message` | Yes | No | `f5fb57ff-bd63-4329-a03d-795f54365574` |
| `CLIENT_UNSUPPORTED` | – | This Outlook version is not supported | `update_outlook` | No | Yes | `55a390a6-0e00-4346-ac87-1c6d564e17d4` |
| `MAILBOX_UNSUPPORTED` | – | This mailbox type is not supported | `open_message` | No | Yes | `49709346-77c3-4d8d-8bc0-3293240f5788` |
| `AUTH_CANCELLED` | – | Microsoft sign-in was cancelled or blocked | `sign_in` | Yes | No | `c226ab8e-0674-4a20-90ee-2083f16a0aab` |
| `AUTH_CONSENT_REQUIRED` | – | Administrator approval is missing | `contact_it` | No | Yes | `bbee41b9-0d33-4983-9fef-bd6eeef868e8` |
| `AUTH_FAILED` | – | Microsoft sign-in failed | `retry` | Yes | Yes | `33a4ddbe-f435-4772-a1f0-35f771fabd85` |
| `REPORT_SEND_FAILED` | – | The report could not be sent | `retry` | Yes | Yes | `e84a06ce-e052-40ab-aa1e-ab9331c3b4df` |
| `UNDO_FAILED` | – | The email could not be restored | `contact_it` | No | Yes | `3f128828-9fc5-4efa-8b69-959183c38224` |
| `UNEXPECTED` | – | An unexpected error occurred | `contact_it` | Yes | Yes | `b7ef4159-785e-4eeb-abf4-7a33087fa30e` |

## 7. Requirements for production

| Topic | Requirement |
|---|---|
| Rate limits | Per Microsoft account, not per session, because new sessions are easy to create. Also per IP address, and stricter for login attempts. Every report makes the worker read an email, so the number of reports per hour is limited too. `429` with `Retry-After` |
| CORS | Only the add-in's own origin. Allow the headers from section 1, and expose `X-Correlation-Id`, `Retry-After` and `WWW-Authenticate` |
| Caching | `Cache-Control: no-store` on all responses, because they contain personal data or tokens |
| Validation | Every request is checked against the OpenAPI schema. Unknown fields are rejected |
| Request size | At most 64 KB on all routes. Emails are never uploaded |
| `401` responses | Always with a `WWW-Authenticate` header, as HTTP requires [^R65] |
| Logging | Correlation ID, session ID, status and duration. Never the `Authorization` header or request bodies |
| Changes | New optional response fields and new error types are allowed within `v1`. Everything else needs `v2`. The add-in ignores unknown fields and treats an unknown `errorKey` like `UNEXPECTED` |
| Monitoring | Health checks are part of the general backend and not of this interface |
| Contract test | An automated test compares the running server with the OpenAPI file |

[^R39]: [Sentry: event payloads](https://develop.sentry.dev/sdk/foundations/envelopes/event-payloads/)
[^R40]: [Sentry for React: APIs](https://docs.sentry.io/platforms/javascript/guides/react/apis/)
[^R40-2]: [Sentry for React: tags](https://docs.sentry.io/platforms/javascript/guides/react/enriching-events/tags/)
[^R40-3]: [Sentry for React: context](https://docs.sentry.io/platforms/javascript/guides/react/enriching-events/context/)
[^R40-4]: [Sentry for React: sensitive data](https://docs.sentry.io/platforms/javascript/guides/react/data-management/sensitive-data/)
[^R41]: [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)
[^R42]: [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
[^R43]: [Office.Diagnostics (Outlook)](https://learn.microsoft.com/en-us/javascript/api/outlook/office.diagnostics)
[^R44]: [Office.PlatformType](https://learn.microsoft.com/en-us/javascript/api/office/office.platformtype)
[^R65]: [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
