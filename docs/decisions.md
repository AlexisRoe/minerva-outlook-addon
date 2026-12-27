---
type: Decision Log
title: "Decisions and open points"
description: "What is decided, what is assumed, and what still has to be verified in a test tenant."
tags: [decisions, assumptions]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:15:59Z" }
sources:
  - id: R2
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens
    title: "NAA FAQ and legacy Exchange tokens"
  - id: R12
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/itp-and-third-party-cookies
    title: "ITP and third-party cookies"
  - id: R14
    resource: https://learn.microsoft.com/en-us/javascript/api/requirement-sets/outlook/outlook-api-requirement-sets
    title: "Outlook API requirement sets"
  - id: R17
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-apis
    title: "Outlook APIs supported on mobile"
  - id: R22
    resource: https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0
    title: "message: move"
  - id: R24
    resource: https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0
    title: "message: permanentDelete"
  - id: R26
    resource: https://learn.microsoft.com/en-us/graph/mailbox-import-export-concept-overview
    title: "Mailbox import and export overview"
  - id: R27
    resource: https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item
    title: "Import an Exchange mailbox item"
  - id: R28
    resource: https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0
    title: "mailbox: exportItems"
  - id: R28-2
    resource: https://learn.microsoft.com/en-us/graph/api/mailbox-createimportsession?view=graph-rest-1.0
    title: "createImportSession"
  - id: R32
    resource: https://learn.microsoft.com/en-us/javascript/api/outlook/office.roamingsettings
    title: "Office.RoamingSettings"
  - id: R33
    resource: https://learn.microsoft.com/en-us/javascript/api/office-runtime/officeruntime.storage
    title: "OfficeRuntime.Storage"
  - id: R55
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions
    title: "Outlook add-in permissions"
  - id: R58
    resource: https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md
    title: "Open Knowledge Format, version 0.3"
  - id: R58-2
    resource: https://okf.md/spec/
    title: "annotated guide"
  - id: P1
    resource: "Internal research PDF of the project owner, not in this repository"
    title: "Production Authentication for an Outlook Add-in: NAA → Your Backend"
---

# Decisions and open points

Related: [Architecture](architecture.md) · [User flows](user-flows.md) · [Data model](data-model.md) · [Microsoft applications](entra-applications.md) · [Server interface](server-interface.md) · [Local setup](local-setup.md) · [References](references.md)

## 1. Confirmed decisions

| # | Decision | Reason |
|---|---|---|
| D1 | Users are identified by `tid` + `oid` instead of the Exchange user ID | Legacy Exchange identity tokens are turned off [^R2] |
| D2 | The 1-hour session is a bearer token in memory instead of a cookie | Webviews can block third-party cookies [^R12] [^P1] (§1.5) |
| D3 | The add-in reads the raw email through Graph on all platforms | `getAsFileAsync` is missing on mobile [^R14] |
| D4 | The server handles emails with application permissions | Works after the user has closed Outlook |
| D5 | Quarantine is a folder in a dedicated mailbox, filled by export and import | Graph `move` stays within one mailbox [^R22] [^R26] |
| D6 | Exchange Online only | Required by NAA in Outlook and by Graph |
| D7 | Language, font size and colour mode are stored in Office.js `roamingSettings` | Asynchronous saving per user. `OfficeRuntime.storage` is not supported in Outlook on the web or Mac [^R33] |
| D8 | Two Microsoft applications: one signs in the user, one handles the email | The powerful mailbox permission stays out of the add-in and its API |
| D9 | Automatic reports can be undone. This restores the email and deletes the uploaded data | Opening the add-in is not a deliberate report |
| D10 | Micro learning is shown while the report is being sent | Confirmed by the project owner |
| D11 | No additional MFA when linking a Minerva account | The user is already authenticated by Microsoft |
| D12 | Raw emails up to 50 MB, enforced by the server | Emails above 25 MB are rare in practice |
| D13 | Logout in the settings panel only unlinks the current Microsoft account | Other linked accounts and existing reports are not affected |
| D14 | Raw emails are kept for 1 year | Deeper analysis and further use |
| D15 | One installation per customer, ideally on the customer's own servers | Minerva is a single-tenant application |
| D16 | Security and helpdesk can delete the raw email early if it was inspected and is harmless | Harmless emails do not need to be kept for a year |
| D17 | A daily job also deletes copies in the quarantine mailbox after 1 year and checks the folder for leftovers | Otherwise emails would remain there indefinitely |
| D18 | The add-in uses its own routes below `/api/outlook/v1` | The backend also serves other clients |
| D19 | The first request always creates a session, even if the account is not linked yet | Errors during login can be assigned to a session |
| D20 | Server and add-in share one error format and one error catalogue | Every error can be traced, also without Sentry |
| D21 | New app in this repository; parts of the existing Outlook button are adapted | The new design differs in session, sign-in and permissions |
| D22 | UI library `minerva-ui-lib` from npm, with its code style and its tests in real Chromium | Built for TypeScript 7 and Node 26 |
| D23 | npm instead of pnpm, with a waiting time of 7 days for new package versions | Comes with Node, and hijacked releases have time to be discovered |
| D24 | Outlook versions without NAA get the error `CLIENT_UNSUPPORTED`, no separate sign-in window | One sign-in path to build and secure |
| D25 | The manifest requests `ReadWriteMailbox` | Chosen by the project owner, same as the existing button. The current design needs only `ReadItem` [^R55] |
| D26 | Eight languages from the start: `en`, `de`, `es`, `fr`, `nl`, `pt`, `ar`, `zh` | Same as the existing button |
| D27 | The documents follow the Open Knowledge Format 0.3 [^R58] | People and agents can read them without special tools |

**Out of scope:** releasing quarantined emails back to the user.

## 2. Assumptions

These fill gaps in the requirements. Please correct them if they are wrong.

| # | Assumption |
|---|---|
| A1 | Report details are kept for 1 year, the same as raw emails. |
| A2 | Undo is only offered for automatic reports, because a manual report is a deliberate decision. |
| A3 | Automatic reporting uses the type "suspicious" unless configured otherwise. |
| A4 | A draft expires after 24 hours. |
| A5 | "Delete" moves the email to Deleted Items. Only the original of a quarantined email is permanently deleted. |
| A6 | The task pane is not pinnable, so the open message does not change while it is in use. |
| A7 | Shared and delegated mailboxes are not part of the first version. |
| A8 | Font size has three levels: small, medium and large. |
| A9 | Undo is possible for 10 minutes (configurable). The first action starts after 30 seconds. |
| A10 | Early deletion only removes the raw email from Minerva, not the report details or copies in mailboxes. |

## 3. Open points

None at the moment.

## 4. To verify in a test tenant

The documentation read for this design does not settle these points:

| # | Check |
|---|---|
| V1 | Whether `exportItems` accepts the message ID from the mail API. It is documented for IDs of `mailboxItem` objects [^R28]; looking those up could need `MailboxItem.Read.All` as well. Folder IDs must come from the import/export API's own folder list [^R27]. |
| V2 | Whether the task pane closes when the worker moves the open message, and whether 30 seconds are enough to see the undo button. |
| V3 | Whether RBAC for Applications covers the complete import, including the `POST` to `importUrl`. |
| V4 | Whether reading (`$value`), export and import work with emails of up to 50 MB, also on mobile. The documentation read gives no size limits for them. |
| V5 | How encrypted (S/MIME, Purview) emails behave when read and exported. |
| V6 | NAA and the Graph call on real iOS and Android devices, including the popup path. |
| V7 | The complete flow with a Conditional Access policy that requires MFA. |
| V8 | `roamingSettings` on iOS and Android. It belongs to Mailbox 1.1 and is not listed as unsupported on mobile, but support is not stated explicitly either [^R17] [^R32]. |
| V9 | Whether `permanentDelete` accepts the item ID returned by the import. If not, the cleanup has to find the copy in the quarantine folder first. |
| V10 | Whether the Content Security Policy of `minerva-ui-lib` works inside every Outlook client, and whether Outlook on the web frames the add-in from `outlook.cloud.microsoft`. |
| V11 | Right-to-left layout with Arabic in the components of `minerva-ui-lib`. |

`permanentDelete` and the import/export API are only available in the global Microsoft cloud, not in the US Government or China clouds [^R24] [^R28].

[^R2]: [NAA FAQ and legacy Exchange tokens](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens)
[^R12]: [ITP and third-party cookies](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/itp-and-third-party-cookies)
[^R14]: [Outlook API requirement sets](https://learn.microsoft.com/en-us/javascript/api/requirement-sets/outlook/outlook-api-requirement-sets)
[^R17]: [Outlook APIs supported on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-apis)
[^R22]: [message: move](https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0)
[^R24]: [message: permanentDelete](https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0)
[^R26]: [Mailbox import and export overview](https://learn.microsoft.com/en-us/graph/mailbox-import-export-concept-overview)
[^R27]: [Import an Exchange mailbox item](https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item)
[^R28]: [mailbox: exportItems](https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0) and [createImportSession](https://learn.microsoft.com/en-us/graph/api/mailbox-createimportsession?view=graph-rest-1.0)
[^R32]: [Office.RoamingSettings](https://learn.microsoft.com/en-us/javascript/api/outlook/office.roamingsettings)
[^R33]: [OfficeRuntime.Storage](https://learn.microsoft.com/en-us/javascript/api/office-runtime/officeruntime.storage)
[^R55]: [Outlook add-in permissions](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions)
[^R58]: [Open Knowledge Format, version 0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md), with the [annotated guide](https://okf.md/spec/)
[^P1]: "Production Authentication for an Outlook Add-in: NAA → Your Backend", PDF dated 2026-08-29, provided by the project owner, not in this repository
