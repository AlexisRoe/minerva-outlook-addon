---
type: User Flow
title: "User flows"
description: "Every step from opening the add-in to handling the email on the server, including undo, settings and errors."
tags: [user-flow, reporting, errors]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R10
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/initialize-add-in
    title: "Initialize your Office Add-in"
  - id: R30
    resource: https://learn.microsoft.com/en-us/graph/throttling
    title: "Throttling guidance"
---

# User flows

Related: [Architecture](architecture.md) · [Data model](data-model.md) · [Microsoft applications](entra-applications.md) · [Examples](examples.md) · [Decisions and open points](decisions.md) · [Server interface](server-interface.md) · [Local setup](local-setup.md) · [References](references.md)

The step numbers match the original requirements.

## 1. Overview

```mermaid
flowchart TD
    open(["User opens the add-in"]) --> load["Step 1: Loading screen"]
    load --> ready{"Office.js ready<br/>within 10 s?"}
    ready -->|No| err["Error screen"]
    ready -->|Yes| verify{"Outlook, message open,<br/>NAA supported?"}
    verify -->|No| err
    verify -->|Yes| token["Step 2: Get backend token<br/>from Microsoft"]
    token --> valid{"Step 3: Token valid?"}
    valid -->|No| err
    valid -->|Yes| known{"User linked?"}
    known -->|No| login["Step 3a: Minerva login<br/>and linking"]
    known -->|Yes| session["Step 3b: 1-hour session"]
    login --> session
    session --> check["Step 4a: Check message"]
    session --> settings["Step 4b: Load settings"]
    check --> join{"Step 5: Which case?"}
    settings --> join
    join -->|"Deactivated"| off["5b: Deactivated screen"]
    join -->|"Already reported"| done["Already reported screen"]
    join -->|"Automatic"| collect["Step 7: Collect<br/>client information"]
    join -->|"Manual"| form["5c and 6: Report form"]
    form --> collect
    collect --> send["Step 8: Send report<br/>optional micro learning"]
    send -->|Failed| err
    send -->|Success| confirm["Step 9: Confirmation screen"]
    confirm -.-> handle["Step 10: Server reads and<br/>handles the email"]
    confirm -->|"Automatic only"| undo["Undo: restore email,<br/>delete stored data"]
```

If several cases apply in step 5, the first match wins: **deactivated → already reported → automatic → manual**.

## 2. Start and sign-in (steps 1 to 3)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Add-in
    participant O as Office.js
    participant E as Entra ID
    participant B as Minerva API

    U->>A: Opens add-in
    A->>U: Loading screen
    A->>O: Office.onReady()
    alt Not ready after 10 seconds
        A->>U: Error OFFICE_TIMEOUT
    else Ready
        O-->>A: Host and platform
        A->>A: Check host, open message, NAA 1.1
        A->>O: roamingSettings.get(preferences)
        O-->>A: Language, font size, colour mode
        A->>A: Apply preferences or defaults
    end

    A->>E: acquireTokenSilent (Access.AsUser)
    opt Interaction required
        A->>U: Sign-in button
        U->>A: Click
        A->>E: acquireTokenPopup
    end
    E-->>A: Backend access token

    A->>B: POST /session (backend token)
    B->>B: Validate token
    alt Token invalid
        B-->>A: 401 AUTH_TOKEN_REJECTED
        A->>U: Error screen
    else Valid and linked (3b)
        B-->>A: 201 Session, state active, 1 hour
    else Valid but not linked (3a)
        B-->>A: 201 Session, state link_required
        A->>U: Login form
        U->>A: Username and password
        A->>B: POST /session/link (session + credentials)
        alt Credentials wrong
            B-->>A: 403 LINK_CREDENTIALS_INVALID
            A->>U: Message in the form, try again
        else Credentials correct
            B->>B: Link tid + oid to user
            B-->>A: 200 New session token, state active
        end
    end
```

- "Ready" is not enough: outside Outlook, `Office.onReady()` also resolves, with `null` for host and platform [^R10].
- Until the preferences are loaded, the loading screen uses the browser language and system colours. Every later screen, including login and errors, uses the preferences.
- The sign-in button gives the popup a user click, so popup blockers are less likely to interfere.

## 3. Message check and settings (steps 4 and 5)

```mermaid
sequenceDiagram
    autonumber
    participant A as Add-in
    participant O as Office.js
    participant B as Minerva API

    A->>O: Read open message
    O-->>A: itemId, internetMessageId
    par 4a Message check
        A->>B: POST /reports/check
        B->>B: Deactivated? Then stop here
        B->>B: Find or create report
        B-->>A: Status and reportId
    and 4b Settings
        A->>B: GET /settings
        B-->>A: User settings
    end
    A->>A: Choose case (step 5)
```

- `POST /reports/check` returns the existing draft if the user opened the add-in before but did not finish. It never creates duplicates.
- Both requests run in parallel, so the API also checks the settings itself. For a deactivated user it creates **no** entry.
- The draft remembers the settings that apply now. If an administrator changes them while the form is open, the report is still accepted. Reasons that no longer exist are ignored and logged.
- **Email moved in the meantime:** see [Moved emails](architecture.md#41-finding-and-reading-the-email). In doubt, the report form appears instead of an automatic report.

## 4. Reporting (steps 6 to 9)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Add-in
    participant B as Minerva API
    participant Q as Job queue

    alt Manual (5c)
        A->>U: Report form
        U->>A: Suspicious or spam, optional reasons and free text
    else Automatic (5a)
        A->>A: Use default report type
    end
    A->>U: Sending
    opt Micro learning active
        A->>B: GET /micro-lessons/next
        B-->>A: Lesson
        A->>U: Lesson
    end
    A->>A: Collect language, screen, platform
    A->>B: PUT /reports/{id}/details
    B->>B: Status received, create job
    B->>Q: Read email and run mail action
    B-->>A: 200 Status, undoUntil if automatic
    A->>U: Confirmation screen, automatic reports with Undo
```

- The add-in does not send the email itself. The server reads it from the mailbox, see [section 5](#5-server-side-handling-step-10).
- If sending fails, the add-in repeats the request. The form input is kept.
- **Report already sent**, for example on a second device: on `REPORT_ALREADY_SUBMITTED`, the add-in repeats the message check and shows the "already reported" screen.
- **Not finished:** after 24 hours, the report gets the status `expired`. It is kept for the statistics. If the user sends it later or opens the email again, the same entry is used.
- The confirmation means "report received", not "email already moved". Step 10 runs independently and continues when the user closes Outlook.
- An open micro learning lesson is not interrupted: the confirmation appears alongside it. If the lesson cannot be loaded, the report continues without it.

### Report form

| Element | Shown when |
|---|---|
| Report as suspicious | Always |
| Report as spam | `spamEnabled` |
| Reasons (multiple choice, up to 50) | `reasonsEnabled` |
| Free text, up to 4,000 characters with a counter | `freeTextEnabled` |
| Micro learning (after submitting) | `microLearningEnabled` |

## 5. Server-side handling (step 10)

```mermaid
sequenceDiagram
    autonumber
    participant Q as Job queue
    participant W as Worker
    participant D as Database
    participant G as Microsoft Graph

    Q->>W: Report ID
    W->>D: Load report and action from settings
    W->>G: GET message in reporter mailbox
    G-->>W: Metadata, internetMessageId, parentFolderId
    W->>W: Compare internetMessageId
    W->>D: Search report with the same immutable ID
    Note over W,D: Already reported: status duplicate, stop here
    W->>D: Save metadata and, only if empty, the original folder
    W->>G: GET message/$value
    G-->>W: Raw email, at most 50 MB
    W->>D: Raw email stored, visible to staff
    opt Automatic report
        W->>W: Wait until 30 seconds after the report
    end
    alt Message not found or not readable
        W->>D: Status action_failed
    else none
        W->>D: No change to the mailbox
    else junk
        W->>G: move to junkemail
    else delete
        W->>G: move to deleteditems
    else quarantine
        opt Automatic report
            W->>G: move to deleteditems
            W->>W: Continue when undo time is over
        end
        W->>G: exportItems from user mailbox
        G-->>W: Item data
        W->>G: createImportSession for quarantine mailbox
        G-->>W: importUrl
        W->>G: POST item to importUrl with quarantine folder ID
        G-->>W: New item ID
        W->>D: Save quarantine item ID
        W->>G: permanentDelete original
    end
    W->>D: Save result and audit entry
```

- **Timing:** every report is read immediately and is then visible to staff. Manual reports are also moved immediately, automatic ones after 30 seconds, see [Undo](#6-undo-an-automatic-report).
- **Duplicate:** the user reported the same email before it was moved to another folder. The new entry keeps the user's feedback and refers to the first report. No second mail action runs.
- **After every move,** the worker saves the new item ID, so the next message check recognizes the email.
- **Raw email above 50 MB:** it is not stored and marked as too large for staff. The mail action still runs.
- **Retries:** the worker saves each step before it calls Graph. A repeated job continues there and first checks whether the message is already in the target folder. The original folder is never overwritten. If there is a saved quarantine item ID, only the deletion of the original is repeated.
- **Remaining gap:** if the worker stops after the import but before saving the ID, a retry can create a second copy in quarantine. That is acceptable, since no email is lost.
- **Permanent failure:** the report stays valid with status `action_failed`, and administrators are notified. The user is not, because they cannot do anything about it.

### Daily cleanup

A scheduled job in the worker runs once a day and enforces the [retention period](architecture.md#51-retention).

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduler
    participant W as Worker
    participant D as Database
    participant F as MIME storage
    participant G as Microsoft Graph

    S->>W: Start daily
    W->>D: Set drafts older than 24 hours to expired
    W->>D: Find expired reports
    W->>F: Delete raw emails
    W->>D: Delete report details

    loop Expired quarantine copies
        W->>G: permanentDelete in quarantine mailbox
        alt Deleted or already gone
            W->>D: Save quarantineDeletedAt
        else Error
            W->>D: Save error, retry next day
        end
    end

    W->>G: List quarantine folder, older than 1 year
    G-->>W: Messages
    loop Every message found
        W->>D: Search reports by internetMessageId
        opt No matching report is within the period
            W->>G: permanentDelete
        end
    end
    W->>D: Anonymize expired reports
    W->>D: Save result and audit entry
```

- **First part:** deletes what Minerva knows has expired.
- **Second part:** checks the quarantine folder itself. It finds copies without a valid report, for example duplicates created by an interrupted import.
- **Unfinished reports** are never deleted. They count in the statistics and are anonymized 1 year after they were created.
- **Anonymizing** comes last, see [Retention](architecture.md#51-retention). A report whose quarantine copy could not be deleted yet keeps only the ID of that copy until the next attempt succeeds.
- If several users reported the same email, a leftover copy stays until the **last** matching report has expired.
- The job can be repeated safely. If it fails on several days in a row, administrators are notified.
- Only one instance runs at a time, and it respects the Graph limits [^R30].

## 6. Undo an automatic report

Undo is offered on the confirmation screen. If the user opens the add-in again on the same message during the undo time, the "already reported" screen offers it too.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Add-in
    participant B as Minerva API
    participant W as Worker
    participant G as Microsoft Graph

    U->>A: Clicks Undo
    A->>B: POST /reports/{id}/undo
    alt Undo time is over
        B-->>A: 409 UNDO_EXPIRED
        A->>U: Message: can no longer be undone
    else Still possible
        B->>B: Status undoing, no further actions start
        B-->>A: 202 Accepted
        B->>W: Queue undo
        opt Message already moved
            W->>G: move back to original folder
            G-->>W: Moved
        end
        W->>B: Delete raw email, details, feedback
        W->>B: Status undone
        loop Every 2 seconds, at most 1 minute
            A->>B: GET /reports/{id}
            B-->>A: Status
        end
        A->>U: Report withdrawn, email restored
    end
```

- **Not finished after 1 minute:** the add-in says that the email is still being restored and that the user can close the window. Opening the email again shows the current status.
- **What staff have already seen:** the report is visible to staff at once, so they may have read the email before it was withdrawn. Undo deletes the stored data, not this knowledge.
- **Undo while the worker is acting:** both use a lock per report. The running step finishes first and is then reversed.
- **Original folder no longer exists:** the message is moved to the inbox.
- **Message no longer found,** for example because the user emptied Deleted Items: status `undo_failed`, and the user sees `UNDO_FAILED`. The stored copy is kept so that an administrator can help.
- **Opening the message again after undo** shows the normal report form. It is not reported automatically a second time.
- **Closing Outlook** does not stop an undo that has started.

## 7. Settings panel

The panel is available from every screen after loading, through a settings icon. It contains the personal preferences and, for signed-in users, the logout.

### Changing preferences

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Add-in
    participant O as roamingSettings

    U->>A: Changes language, font size or colour mode
    A->>A: Apply immediately
    A->>O: set(preferences)
    A->>O: saveAsync()
    alt Saved
        O-->>A: Succeeded
    else Failed
        O-->>A: Error
        A->>U: Notice: applies to this session only
    end
    opt Language changed
        A->>A: Reload translated content (reasons, lesson)
    end
```

A change never discards what the user has already entered in the report form.

### Logout

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Add-in
    participant B as Minerva API

    U->>A: Clicks Logout
    A->>U: Asks for confirmation, shows the Minerva account
    U->>A: Confirms
    A->>B: DELETE /session/link
    alt Successful
        B->>B: Delete link, end its sessions
        B-->>A: 204
        A->>A: Remove session from memory
        A->>B: POST /session (backend token)
        B-->>A: 201 Session, state link_required
        A->>U: Login form
    else Failed
        B-->>A: Error
        A->>U: Error message, user stays signed in
    end
```

- Only the link between this Microsoft account and this Minerva account is removed, see [Logout](architecture.md#37-logout).
- An unfinished report form is discarded. The confirmation says so.
- Undo needs a signed-in user. After a logout, the user has to sign in again with the same Minerva account within the undo time.

## 8. Errors

Every error screen shows: what happened, what the user can do, the **error code** (`errorKey`) and an **error reference** (`sentryId`). If nothing was sent to Sentry, the `correlationId` is shown instead. The structure and the complete catalogue are in [Server interface](server-interface.md#4-errors-from-the-server).

```mermaid
flowchart LR
    e["Error"] --> c["Map to error code"]
    c --> s["Send scrubbed event<br/>to error tracking"]
    s --> r{"Can the user<br/>fix it?"}
    r -->|Yes| a["Error screen with<br/>instruction or retry"]
    r -->|No| b["Error screen with<br/>contact IT + reference"]
```

| Code | Cause | What the user sees or can do | Retry |
|---|---|---|---|
| `OFFICE_TIMEOUT` | Office.js not loaded within 10 s | Check the connection, reopen the add-in | Yes |
| `OFFICE_WRONG_HOST` | Not running in Outlook | Open it in Outlook | No |
| `OFFICE_NO_MESSAGE` | No received message is open | Open an email first | Yes |
| `CLIENT_UNSUPPORTED` | NAA not supported by this version | Update Outlook or use Outlook on the web | No |
| `MAILBOX_UNSUPPORTED` | Mailbox type not supported, e.g. shared | Open the email in the own mailbox | No |
| `AUTH_CANCELLED` | Popup closed or blocked | Sign in again, allow popups | Yes |
| `AUTH_CONSENT_REQUIRED` | Admin consent missing | Contact IT | No |
| `AUTH_FAILED` | Other Microsoft sign-in error | Try again later | Yes |
| `AUTH_TOKEN_REJECTED` | Backend rejected the token | Contact IT | No |
| `TENANT_UNKNOWN` | Microsoft account belongs to a different organization | Contact IT | No |
| `LINK_CREDENTIALS_INVALID` | Wrong username or password | Shown in the form | Yes |
| `LINK_LOCKED` | Too many attempts | Wait, then try again | Later |
| `LINK_CONFLICT` | This Microsoft account is already linked to another Minerva account | Reopen the add-in, log out there first | No |
| `USER_DISABLED` | Minerva account blocked | Contact IT | No |
| `REPORT_SEND_FAILED` | Sending failed after automatic retries | Try again, input is kept | Yes |
| `UNDO_EXPIRED` | Undo time is over | Contact IT if the email is needed | No |
| `UNDO_FAILED` | Email could not be restored | Contact IT with the reference | No |
| `SESSION_EXPIRED` | Silent login failed after session expiry | Sign in again | Yes |
| `SERVICE_UNAVAILABLE` | Backend unreachable or `503` | Try again later | Yes |
| `RATE_LIMITED` | Too many requests | Wait, then try again | Later |
| `ADDIN_DEACTIVATED` | Add-in was deactivated while in use | Contact IT | No |
| `UNDO_NOT_ALLOWED` | Undo of a manual report | No action needed | No |
| `REPORT_ALREADY_SUBMITTED` | Report was already sent, for example on a second device | No error screen: the "already reported" screen appears | No |
| `VALIDATION_FAILED`, `UNSUPPORTED_MEDIA_TYPE`, `REPORT_NOT_FOUND` | Error in the add-in, not caused by the user | Contact IT with the reference | No |
| `INTERNAL_ERROR` | Unexpected server error | Try again, then contact IT with the reference | Yes |
| `LINK_REQUIRED` | Link was removed, for example by a logout on another device | Login form is shown | No |
| `UNEXPECTED` | Anything else | Contact IT with the reference | Yes |

"Deactivated" and "already reported" are normal results with their own screens, not errors.

[^R10]: [Initialize your Office Add-in](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/initialize-add-in)
[^R30]: [Throttling guidance](https://learn.microsoft.com/en-us/graph/throttling)
