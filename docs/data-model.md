---
type: Data Model
title: "Data model"
description: "Entities, report states and typed data objects of the add-in and its server interface."
tags: [data, typescript]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R13
    resource: https://learn.microsoft.com/en-us/javascript/api/outlook/office.messageread
    title: "Office.MessageRead"
  - id: R15
    resource: https://learn.microsoft.com/en-us/javascript/api/office/office.context
    title: "Office.Context"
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
  - id: R27
    resource: https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item
    title: "Import an Exchange mailbox item"
  - id: R43
    resource: https://learn.microsoft.com/en-us/javascript/api/outlook/office.diagnostics
    title: "Office.Diagnostics (Outlook)"
  - id: R44
    resource: https://learn.microsoft.com/en-us/javascript/api/office/office.platformtype
    title: "Office.PlatformType"
---

# Data model

Related: [Architecture](architecture.md) · [User flows](user-flows.md) · [Microsoft applications](entra-applications.md) · [Examples](examples.md) · [Decisions and open points](decisions.md) · [Server interface](server-interface.md) · [Local setup](local-setup.md) · [References](references.md)

## 1. Entities

```mermaid
erDiagram
    USER ||--o| USER_SETTINGS : overrides
    USER ||--o{ IDENTITY_LINK : "signs in with"
    USER ||--o{ REPORT : submits
    REPORT ||--o| REPORT_DETAILS : contains
    REPORT ||--o| MIME_OBJECT : contains
    REPORT ||--o{ MAIL_ACTION : triggers
    REPORT_DETAILS }o--o{ REPORT_REASON : selects

    USER {
        uuid id PK
        string username UK
        string passwordHash
        boolean active
    }
    IDENTITY_LINK {
        uuid id PK
        uuid userId FK
        uuid entraTenantId "tid, unique with oid"
        uuid entraObjectId "oid, unique with tid"
        string displayEmail "display only"
        datetime linkedAt
    }
    INSTALLATION_SETTINGS {
        int id PK "always 1"
        json addinDefaults "see AddinSettings"
        enum suspiciousAction "none, junk, delete, quarantine"
        enum spamAction "none, junk, delete, quarantine"
        string quarantineMailboxId "for import"
        string quarantineFolderId "for import"
        uuid quarantineUserId "for cleanup"
        string quarantineMailFolderId "for cleanup"
        int retentionDays "default 365"
        int undoMinutes "automatic reports, default 10"
    }
    USER_SETTINGS {
        uuid userId PK
        json addinOverrides
    }
    REPORT {
        uuid id PK
        uuid userId FK "empty once anonymized"
        uuid mailboxTenantId "tid from the session"
        uuid mailboxObjectId "oid from the session"
        string itemId "from Office.js, updated after each move, unique with userId"
        string exchangeItemId "immutable ID, set by the worker"
        uuid duplicateOf FK "first report of the same email"
        string internetMessageId "indexed, not unique"
        enum status
        enum type "suspicious, spam"
        boolean automatic
        json settingsAtCheck "mode, spamEnabled"
        enum rawEmail "pending, stored, too_large, not_available, deleted"
        uuid correlationId
        datetime undoUntil "automatic reports only"
        datetime createdAt
        datetime receivedAt
        enum inspection "open, harmless, malicious"
        uuid inspectedBy "security or helpdesk"
        datetime inspectedAt
        datetime mimeDeletedAt "early deletion or expiry"
        datetime anonymizedAt "user and IDs removed"
    }
    REPORT_DETAILS {
        uuid reportId PK
        string freeText
        json email "subject, from, to, received, read by the worker"
        json client "language, screen, platform"
    }
    MIME_OBJECT {
        uuid reportId PK
        string storageKey
        string sha256
        int sizeBytes "max. 52428800"
        datetime deleteAfter "received + retentionDays"
    }
    MAIL_ACTION {
        uuid id PK
        uuid reportId FK
        enum action
        enum status "pending, done, failed"
        string step "saved before each Graph call"
        string originalFolderId "for undo, written once"
        string quarantineItemId
        datetime quarantineDeletedAt "set by daily cleanup"
        int attempts
        string errorCode
        datetime finishedAt
    }
    REPORT_REASON {
        uuid id PK
        json label "per language"
        boolean active
    }
```

**Sessions are not part of the database.** They are only stored in a cache, with the hash of the token as key, and expire after 1 hour. An entry contains the session ID, the state, `tid`, `oid` and, once linked, the user and the link. An example is in [Examples](examples.md#12-minerva-session-token-not-a-jwt).

Each installation serves one customer, so there is no tenant table. `INSTALLATION_SETTINGS` has exactly one row, and the allowed Microsoft tenant ID is part of the server configuration.

When the raw email is deleted, its `MIME_OBJECT` row and the stored file are removed, `rawEmail` becomes `deleted`, and `mimeDeletedAt` is set. Security and helpdesk can do this early for harmless emails, see [Retention](architecture.md#51-retention). The staff interface and its API are not part of this document.

The quarantine folder is stored with two sets of IDs, because the import API does not accept folder IDs from the mail API [^R27], which the cleanup uses.

After the retention period, the report is anonymized: `userId`, the mailbox and email IDs, `correlationId`, `inspectedBy` and the IDs in `MAIL_ACTION` are emptied, see [Retention](architecture.md#51-retention).

A report stores the mailbox (`tid` and `oid`) itself instead of pointing to `IDENTITY_LINK`. A logout deletes the link, but reports already submitted must still be processed.

Personal preferences (language, font size, colour mode) are not part of this database. They are stored in the user's mailbox, see `UserPreferences` below.

### Why the message ID is not the unique key

"Already reported" is decided by **user + Exchange item ID**, not by the `Message-ID` header alone:

- The sender controls `Message-ID`. An attacker could reuse the ID of a reported email to make a new one appear "already reported".
- The same email sent to several people has the same `Message-ID`, but each copy has to be handled in its own mailbox.

What happens when an email is moved and gets a new item ID is described in [Finding and reading the email](architecture.md#41-finding-and-reading-the-email).

`internetMessageId` is still stored, to group reports of the same email and to verify the message before acting on it.

## 2. Report status

```mermaid
stateDiagram-v2
    [*] --> draft: Message checked
    draft --> received: Report sent
    draft --> expired: Not finished within 24 hours
    expired --> received: Sent later
    expired --> draft: Opened again
    received --> processing: Worker starts
    processing --> completed: Action done
    processing --> action_failed: Retries used up
    processing --> duplicate: Same email already reported
    action_failed --> processing: Admin retries
    received --> undoing: Undo
    processing --> undoing: Undo
    completed --> undoing: Undo
    action_failed --> undoing: Undo
    undoing --> undone: Restored, data deleted
    undoing --> undo_failed: Retries used up
    undo_failed --> undoing: Admin retries
    completed --> [*]
    undone --> received: Reported manually
```

- `draft`, `expired` and `undone` mean "not reported". All other states lead to the "already reported" screen.
- `expired` entries are kept for the statistics: they show how often the add-in was opened without a report.
- Undo is only possible for automatic reports and only until `undoUntil`.
- An automatic report with the action `quarantine` stays in `processing` until the undo time is over and the transfer is finished.
- For `undone`, `REPORT_DETAILS` and `MIME_OBJECT` are deleted and `internetMessageId` is cleared. The remaining entry only prevents a second automatic report. The next message check fills in `internetMessageId` again.

## 3. Data objects

```ts
/** How the user classifies the reported email. */
type ReportType =
  /** Possible phishing, fraud or malware. */
  | "suspicious"
  /** Unwanted advertising. Only available if `spamEnabled` is set. */
  | "spam";

/** Processing status of a report. See "Report status" for the transitions. */
type ReportStatus =
  /** Message was checked, but the report is not complete yet. */
  | "draft"
  /** Not finished within 24 hours. Kept for statistics, can still be sent. */
  | "expired"
  /** The report was sent. The server reads the raw email next. */
  | "received"
  /** The worker is handling the email, or waiting for the undo time to end. */
  | "processing"
  /** The configured action is done. */
  | "completed"
  /** The action failed after all retries. */
  | "action_failed"
  /** Undo was requested and is running. */
  | "undoing"
  /** Email is restored and the stored data deleted. */
  | "undone"
  /** The email could not be restored. The stored data is kept. */
  | "undo_failed"
  /** The user had already reported this email before it was moved. No action was taken. */
  | "duplicate";

/** Response of `POST /session` and `POST /session/link`. */
interface SessionResponse {
  /** Session ID (UUID v4). Not secret, used in errors and logs. */
  sessionId: string;
  /** Secret, opaque session token. Keep it in memory only and never log it. */
  sessionToken: string;
  /** `link_required`: the user must first log in with a Minerva account. */
  state: "link_required" | "active";
  /** End of the session, 1 hour after creation (ISO 8601, UTC). */
  expiresAt: string;
  /** The signed-in Minerva user, or `null` while `state` is `link_required`. */
  user: {
    /** Minerva user ID (UUID v4), not the Entra object ID. */
    id: string;
    /** Name shown in the add-in. */
    displayName: string;
  } | null;
}

/** Request of `POST /session/link`: connects the Microsoft identity to a Minerva account. */
interface LinkRequest {
  /** Minerva username. */
  username: string;
  /** Minerva password. Must never be stored, logged or sent to error tracking. */
  password: string;
}

/** Request of `POST /reports/check`. */
interface CheckRequest {
  /** Item ID from Office.js in REST format. Only letters, digits, `_`, `-` and `=`. */
  itemId: string;
  /** `Message-ID` header from Office.js. Set by the sender, so it is not a unique key. Can be empty. */
  internetMessageId: string;
}

/** Response of `POST /reports/check`. The `result` property tells the cases apart. */
type CheckResponse =
  /** The message can be reported. */
  | {
      /** Identifies this case. */
      result: "open";
      /** ID of the new or existing draft, used to send the report. */
      reportId: string;
      /** `false` after an undo, or if the user may already have reported the message before it was moved: show the report form instead of reporting automatically. */
      automaticAllowed: boolean;
    }
  /** The user has already reported this message. */
  | {
      /** Identifies this case. */
      result: "already_reported";
      /** ID of the existing report, used for undo. */
      reportId: string;
      /** Time of the report (ISO 8601, UTC). */
      reportedAt: string;
      /** End of the undo time (ISO 8601, UTC). Only set while undo is possible. */
      undoUntil?: string;
    }
  /** The add-in is deactivated for this user. No report was created. */
  | {
      /** Identifies this case. */
      result: "deactivated";
    };

/** Response of `GET /settings`: defaults of the installation combined with the user's overrides. */
interface AddinSettings {
  /** Behaviour on opening: show a notice, report immediately, or show the report form. */
  mode: "deactivated" | "automatic" | "manual";
  /** Report type used when `mode` is `automatic`. */
  automaticReportType: ReportType;
  /** Offers "spam" in addition to "suspicious". */
  spamEnabled: boolean;
  /** Shows the list of reasons in the report form. */
  reasonsEnabled: boolean;
  /** Reasons the user can choose from. Empty if `reasonsEnabled` is `false`. */
  reasons: {
    /** Reason ID, sent back in `feedback.reasonIds`. */
    id: string;
    /** Text in the language of the request's `Accept-Language` header. */
    label: string;
  }[];
  /** Shows the free text field in the report form. */
  freeTextEnabled: boolean;
  /** Shows a micro learning lesson while the report is being sent. */
  microLearningEnabled: boolean;
}

/** Response of `PUT /reports/{id}/details`, `GET /reports/{id}` and `POST /reports/{id}/undo`. */
interface ReportStatusResponse {
  /** Report ID. */
  reportId: string;
  /** Current processing status. */
  status: ReportStatus;
  /** End of the undo time (ISO 8601, UTC). Only set while undo is possible. */
  undoUntil?: string;
}

/**
 * Personal display preferences.
 * Stored in `Office.context.roamingSettings` under the key `preferences`, never sent to the backend as an object.
 */
interface UserPreferences {
  /** Format version, for later changes to this object. */
  version: 1;
  /** Language of the add-in, e.g. `de`. `null` uses the Outlook display language. */
  language: string | null;
  /** Font size of the add-in. Default: `medium`. */
  fontSize: "small" | "medium" | "large";
  /** Colour mode. `system` follows Outlook or the operating system. Default: `system`. */
  colorMode: "light" | "dark" | "system";
}

/** Request of `PUT /reports/{id}/details`: the user's input and information about the client. The server reads the email itself. */
interface ReportDetails {
  /** Classification chosen by the user, or the default for automatic reports. */
  type: ReportType;
  /** `true` if the report was sent without user input. */
  automatic: boolean;
  /** Optional user feedback. Missing for automatic reports. */
  feedback?: {
    /** IDs of the selected reasons, at most 50. Empty if none was selected. */
    reasonIds: string[];
    /** Free text entered by the user, at most 4,000 characters. */
    freeText?: string;
  };
  /** Information about the user's environment. */
  client: {
    /** Outlook display language, e.g. `de-DE`. Not the language from `UserPreferences`. */
    language: string;
    /** Screen of the device, not the size of the task pane. */
    screen: {
      /** Width in CSS pixels. */
      width: number;
      /** Height in CSS pixels. */
      height: number;
      /** Physical pixels per CSS pixel (`devicePixelRatio`). */
      pixelRatio: number;
    };
    /** Platform reported by Office.js, e.g. `PC`, `Mac`, `OfficeOnline`, `iOS`, `Android`. */
    platform: string;
    /** Outlook version reported by Office.js. */
    outlookVersion: string;
    /** Version of the Minerva add-in. */
    addinVersion: string;
  };
}

/** Response of `GET /micro-lessons/next`: a short lesson shown while sending. */
interface MicroLesson {
  /** Lesson ID. */
  id: string;
  /** Heading of the lesson. */
  title: string;
  /** Lesson text. Must be sanitized before it is displayed. */
  content: string;
}

/** What the user can do about an error. */
type UserAction =
  | "none" | "retry" | "wait" | "sign_in" | "fix_input"
  | "open_message" | "update_outlook" | "contact_it";

/** Errors returned by the Minerva API. More can be added, so treat unknown keys like `UNEXPECTED`. */
type ServerErrorKey =
  | "VALIDATION_FAILED"
  | "AUTH_TOKEN_REJECTED"
  | "SESSION_EXPIRED"
  | "TENANT_UNKNOWN"
  | "USER_DISABLED"
  | "LINK_REQUIRED"
  | "LINK_CREDENTIALS_INVALID"
  | "ADDIN_DEACTIVATED"
  | "REPORT_NOT_FOUND"
  | "LINK_CONFLICT"
  | "REPORT_ALREADY_SUBMITTED"
  | "UNDO_EXPIRED"
  | "UNDO_NOT_ALLOWED"
  | "UNSUPPORTED_MEDIA_TYPE"
  | "LINK_LOCKED"
  | "RATE_LIMITED"
  | "INTERNAL_ERROR"
  | "SERVICE_UNAVAILABLE";

/** Errors that occur in the add-in itself. */
type AddinErrorKey =
  | "OFFICE_TIMEOUT"
  | "OFFICE_WRONG_HOST"
  | "OFFICE_NO_MESSAGE"
  | "CLIENT_UNSUPPORTED"
  | "MAILBOX_UNSUPPORTED"
  | "AUTH_CANCELLED"
  | "AUTH_CONSENT_REQUIRED"
  | "AUTH_FAILED"
  | "REPORT_SEND_FAILED"
  | "UNDO_FAILED"
  | "UNEXPECTED";

/** Body of every error response of the Minerva API. */
interface ApiError {
  /** Session ID (UUID v4), never the session token. `null` if no session exists yet. */
  sessionId: string | null;
  /** Reporting reference of the email (UUID v4). Only if the error concerns a report. */
  reportId?: string;
  /** Human-readable name in English. */
  errorName: string;
  /** Stable key for program logic and translations. */
  errorKey: ServerErrorKey;
  /** Fixed ID of the error type (UUID v4), see the error catalogue. */
  errorReferenceCode: string;
  /** Fixed ID of the place in the code that threw the error (UUID v4). */
  errorReferenceId: string;
  /** Sentry event ID (UUID v4 without dashes). `null` if nothing was sent. */
  sentryId: string | null;
  /** ID of the failed request (UUID v4). Always present. */
  correlationId: string;
  /** Time of the error (ISO 8601, UTC). */
  timestamp: string;
  /** Whether the user can do something about it. */
  userActionable: boolean;
  /** What the user can do. */
  userAction: UserAction;
  /** Whether the same request can succeed later. */
  retryable: boolean;
  /** Seconds to wait before trying again. */
  retryAfterSeconds?: number;
  /** Invalid input fields. Only for `VALIDATION_FAILED`. */
  fieldErrors?: {
    /** Path of the field, e.g. `client.screen.width`. */
    field: string;
    /** Technical description, never contains the rejected value. */
    problem: string;
  }[];
}

/** Error object inside the add-in. Sent to Sentry, never to the Minerva API. */
interface AddinError extends Omit<ApiError, "errorKey"> {
  /** Error from the server or from the add-in. */
  errorKey: ServerErrorKey | AddinErrorKey;
  /** Where the error originated. */
  source: "addin" | "server" | "microsoft";
  /** The user's environment at the time of the error. */
  context: ErrorContext;
}

/** Type of Outlook, derived from the host name and platform. */
type OutlookType =
  | "classic_windows" | "new_windows" | "web"
  | "mac" | "ios" | "android" | "unknown";

/** Technical environment of an add-in error. Contains no personal data. */
interface ErrorContext {
  /** Type of Outlook. */
  outlookType: OutlookType;
  /** Version from Office.js. On the web and new Windows, the Exchange server version. */
  outlookVersion: string | null;
  /** Operating system, e.g. `Windows 11`. */
  operatingSystem: string;
  /** Version of the Minerva add-in. */
  addinVersion: string;
  /** Highest supported Mailbox requirement set, e.g. `1.14`. `null` before Office.js is ready. */
  requirementSet: string | null;
  /** Whether nested app authentication is supported. `null` before Office.js is ready. */
  nestedAppAuth: boolean | null;
  /** Step in the user flow, e.g. `office_ready`, `sign_in`, `send_report`. */
  step: string;
  /** Whether the device was online. */
  online: boolean;
  /** Number of attempts, including the first. */
  attempts: number;
  /** HTTP status of the failed request, if there was one. */
  httpStatus?: number;
  /** Correlation ID of a failed Microsoft sign-in, for Microsoft support. */
  microsoftRequestId?: string;
}
```

### Where the collected data comes from (step 7)

| Field | Source |
|---|---|
| Screen resolution | Browser: `window.screen`, `devicePixelRatio` |
| User language | Office.js: `Office.context.displayLanguage` [^R15], not the language chosen in the preferences |
| Platform | Office.js: `Office.context.diagnostics.platform` [^R15] [^R44] |
| Outlook version | Office.js: `Office.context.mailbox.diagnostics.hostVersion` [^R43] |
| `itemId` | Office.js: `item.itemId`, converted with `convertToRestId` [^R13] [^R18] |
| `internetMessageId` | Office.js: `item.internetMessageId` [^R13] |

The add-in sends only these values and the user's input. The worker reads the rest from the mailbox:

| Data | Source |
|---|---|
| `exchangeItemId` | Graph: `id` with `Prefer: IdType="ImmutableId"` [^R20] |
| Subject, sender, recipients, received date | Graph: message metadata [^R21]. Any of them can be missing in a malformed email, which does not prevent the report |
| Raw email | Graph: `/users/{oid}/messages/{id}/$value` [^R19] |

## 4. Minerva API

All endpoints, rules and errors are described in [Server interface](server-interface.md) and defined in [outlook.openapi.json](openapi/outlook.openapi.json).

[^R13]: [Office.MessageRead](https://learn.microsoft.com/en-us/javascript/api/outlook/office.messageread)
[^R15]: [Office.Context](https://learn.microsoft.com/en-us/javascript/api/office/office.context)
[^R18]: [Outlook REST APIs from an add-in](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/use-rest-api)
[^R19]: [Get MIME content of a message](https://learn.microsoft.com/en-us/graph/outlook-get-mime-message)
[^R20]: [Immutable IDs for Outlook resources](https://learn.microsoft.com/en-us/graph/outlook-immutable-id)
[^R21]: [message resource](https://learn.microsoft.com/en-us/graph/api/resources/message?view=graph-rest-1.0)
[^R27]: [Import an Exchange mailbox item](https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item)
[^R43]: [Office.Diagnostics (Outlook)](https://learn.microsoft.com/en-us/javascript/api/outlook/office.diagnostics)
[^R44]: [Office.PlatformType](https://learn.microsoft.com/en-us/javascript/api/office/office.platformtype)
