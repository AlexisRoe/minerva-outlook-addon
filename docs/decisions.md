---
type: Decision Log
title: "Decisions and open points"
description: "What is decided, what is assumed, and what still has to be verified in a test tenant."
tags: [decisions, assumptions]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R2
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens
    title: "NAA FAQ and legacy Exchange tokens"
  - id: R11
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/browsers-used-by-office-web-add-ins
    title: "Browsers and webviews used by Office Add-ins"
  - id: R12
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/itp-and-third-party-cookies
    title: "ITP and third-party cookies"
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
  - id: R31
    resource: https://learn.microsoft.com/en-us/graph/throttling-limits
    title: "Service-specific throttling limits"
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
  - id: R59
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-add-ins-overview
    title: "Outlook add-ins overview"
  - id: R62
    resource: https://learn.microsoft.com/en-us/graph/api/mailboxfolder-list-items?view=graph-rest-1.0
    title: "List items in a mailbox folder"
  - id: R63
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/faq-exchange-web-services
    title: "EWS deprecation FAQ for Office Add-ins"
  - id: R64
    resource: https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/add-ins-for-outlook/specify-who-can-install-and-manage-add-ins
    title: "Who can install and manage add-ins"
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
| D2 | The 1-hour session is a bearer token in memory instead of a cookie. On the server, it is only stored in a cache | Webviews can block third-party cookies [^R12] [^P1] (§1.5) |
| D3 | The server reads the raw email itself. The add-in sends only the ID of the open email. **Changed 2026-12-27**, before that the add-in uploaded it | A manipulated add-in could have uploaded invented content |
| D4 | The server handles emails with application permissions | Works after the user has closed Outlook |
| D5 | Quarantine is a folder in a dedicated mailbox, filled by export and import | Graph `move` stays within one mailbox [^R22] [^R26] |
| D6 | Exchange Online only | Reading, moving and quarantining use Graph, and quarantine uses the import/export API of Exchange Online [^R26] |
| D7 | Language, font size and colour mode are stored in Office.js `roamingSettings` | Asynchronous saving per user. `OfficeRuntime.storage` is not supported in Outlook on the web or Mac [^R33] |
| D8 | Two Microsoft applications: one signs in the user, one handles the email | The powerful mailbox permission stays out of the add-in and its API. The first application has no access to emails at all |
| D9 | Automatic reports can be undone. This restores the email and deletes the stored data | Opening the add-in is not a deliberate report |
| D10 | Micro learning is shown while the report is being sent | Confirmed by the project owner |
| D11 | No additional MFA when linking a Minerva account | The user is already authenticated by Microsoft. See D30 for the risk |
| D12 | Raw emails up to 50 MB, enforced by the server while reading. Larger ones are reported without the raw email | Emails above 25 MB are rare in practice |
| D13 | Logout in the settings panel only unlinks the current Microsoft account | Other linked accounts and existing reports are not affected |
| D14 | Raw emails are kept for 1 year | Investigations by security or helpdesk, who need the complete original data, and training of internal models. The training needs its own legal check, see [Data retention](data-retention.md#3-training-of-internal-models) |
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
| D25 | The manifest requests `ReadItem`. **Changed 2026-12-27**, before that `ReadWriteMailbox` | Enough for the ID of the open email [^R55]. The additional access of `ReadWriteMailbox` mainly uses Exchange Web Services, which Exchange Online shuts down for good from April 1, 2027 [^R63], and companies can block users from installing such add-ins [^R64] |
| D26 | Six languages from the start: `en`, `de`, `es`, `fr`, `nl`, `pt`. Arabic and Chinese are left out until `minerva-ui-lib` supports them ([issue 170](https://github.com/AlexisRoe/minerva-ui-lib/issues/170)) | Same as the existing button, except for the two that need their own layout or font tests first |
| D27 | The documents follow the Open Knowledge Format 0.3 [^R58] | People and agents can read them without special tools |
| D28 | After 1 year, the report entry is anonymized: user, mailbox and email IDs are removed | Statistics still work, but no reporting history per employee builds up |
| D29 | Reported emails are visible to staff at once, also automatic reports | Fast reaction to attacks. Staff may already have seen an email that the user takes back |
| D30 | Linking accounts stays without notification and without a list of links | Accepted by the project owner. The risk is described in [Linking](architecture.md#36-linking-with-username-and-password) |
| D31 | The first version supports Outlook on the web, Windows and Mac. Phones follow after a successful test | Conditional Access is not supported for add-ins on iOS and Android [^R11] |
| D32 | For emails the add-in cannot open for, each company tells its users what to do | Outlook does not start add-ins there [^R59], see [the list](architecture.md#61-emails-the-add-in-cannot-open-for) |
| D33 | Sentry is built into the add-in but switched off in the local setup | The code is tested, and no test data leaves the computer |
| D34 | The add-in takes the item ID and `internetMessageId` from Office.js. Opening the add-in needs no request to Microsoft Graph | Office.js already provides both, so opening is fast and independent of Graph |
| D35 | Unfinished reports are kept and not deleted | Needed for the statistics. Anonymized after 1 year like all reports |
| D36 | The audit log is kept for 1 year | Same as the reports |

**Out of scope:** releasing quarantined emails back to the user.

## 2. Assumptions

These fill gaps in the requirements. Please correct them if they are wrong.

| # | Assumption |
|---|---|
| A1 | Report details are kept for 1 year, the same as raw emails. |
| A2 | Undo is only offered for automatic reports, because a manual report is a deliberate decision. |
| A3 | Automatic reporting uses the type "suspicious" unless configured otherwise. |
| A4 | An unfinished report gets the status `expired` after 24 hours. It can still be sent. |
| A5 | "Delete" moves the email to Deleted Items. Only the original of a quarantined email is permanently deleted. |
| A6 | The task pane is not pinnable, so the open message does not change while it is in use. |
| A7 | Shared and delegated mailboxes are not part of the first version. |
| A8 | Font size has three levels: small, medium and large. |
| A9 | Undo is possible for 10 minutes (configurable). The first action starts after 30 seconds. |
| A10 | Early deletion only removes the raw email from Minerva, not the report details or copies in mailboxes. |
| A11 | If the user moved an email after reporting it, the add-in may show the report form again. It never reports such an email automatically a second time, and the server recognizes the duplicate. |

## 3. Open points

The use of raw emails for training, and the periods the operator has to set: see [Data retention](data-retention.md#6-open-points).

## 4. To verify in a test tenant

The documentation read for this design does not settle these points:

| # | Check |
|---|---|
| V1 | Whether `exportItems` accepts the message ID from the mail API. It is documented for IDs of `mailboxItem` objects [^R28]; according to the documentation, looking those up needs `MailboxItem.Read.All` as well [^R62], in Exchange as the role `Application MailboxItem.Read`. Folder IDs must come from the import/export API's own folder list [^R27]. |
| V2 | Whether the task pane closes when the worker moves the open message, and whether 30 seconds are enough to see the undo button. |
| V3 | Whether RBAC for Applications covers the complete import, including the `POST` to `importUrl`, and whether this `POST` counts towards the limit of 150 MB in 5 minutes [^R31]. |
| V4 | Whether reading (`$value`), export and import work with emails of up to 50 MB. The documentation read gives no size limits for single emails. |
| V5 | How encrypted (S/MIME, Purview) emails behave when read and exported, in the clients where the add-in opens for them [^R59]. |
| V6 | **Needed before phones are supported:** NAA on real iOS and Android devices, including the popup path. |
| V7 | The sign-in with Conditional Access policies: MFA, compliant device and app protection, each on its own. First on web, Windows and Mac, and before phones are supported on iOS and Android too. Microsoft says that NAA does not support the policy "approved client app" [^R2]. |
| V8 | `roamingSettings` on iOS and Android. It belongs to Mailbox 1.1 and is not listed as unsupported on mobile, but support is not stated explicitly either [^R17] [^R32]. |
| V9 | Whether `permanentDelete` accepts the item ID returned by the import. If not, the cleanup has to find the copy in the quarantine folder first. |
| V10 | Whether the Content Security Policy of `minerva-ui-lib` works inside every Outlook client, and whether Outlook on the web frames the add-in from `outlook.cloud.microsoft`. |
| V12 | Whether the admin consent address accepts the scope of App 1 together with `openid`, `profile` and `offline_access`. |
| V13 | Whether an email keeps its received date when it is imported into the quarantine mailbox. The daily cleanup uses it to preselect old copies. |
| V14 | Whether the ID from `convertToRestId` works with app-only access in every client, and whether the ID from `translateExchangeIds` is the same one that Office.js shows after a move. |

`permanentDelete` and the import/export API are only available in the global Microsoft cloud, not in the US Government or China clouds [^R24] [^R28].

[^R2]: [NAA FAQ and legacy Exchange tokens](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens)
[^R11]: [Browsers and webviews used by Office Add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/browsers-used-by-office-web-add-ins)
[^R12]: [ITP and third-party cookies](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/itp-and-third-party-cookies)
[^R17]: [Outlook APIs supported on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-apis)
[^R22]: [message: move](https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0)
[^R24]: [message: permanentDelete](https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0)
[^R26]: [Mailbox import and export overview](https://learn.microsoft.com/en-us/graph/mailbox-import-export-concept-overview)
[^R27]: [Import an Exchange mailbox item](https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item)
[^R28]: [mailbox: exportItems](https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0)
[^R31]: [Service-specific throttling limits](https://learn.microsoft.com/en-us/graph/throttling-limits)
[^R32]: [Office.RoamingSettings](https://learn.microsoft.com/en-us/javascript/api/outlook/office.roamingsettings)
[^R33]: [OfficeRuntime.Storage](https://learn.microsoft.com/en-us/javascript/api/office-runtime/officeruntime.storage)
[^R55]: [Outlook add-in permissions](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions)
[^R58]: [Open Knowledge Format, version 0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
[^R59]: [Outlook add-ins overview](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-add-ins-overview)
[^R62]: [List items in a mailbox folder](https://learn.microsoft.com/en-us/graph/api/mailboxfolder-list-items?view=graph-rest-1.0)
[^R63]: [EWS deprecation FAQ for Office Add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/faq-exchange-web-services)
[^R64]: [Who can install and manage add-ins](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/add-ins-for-outlook/specify-who-can-install-and-manage-add-ins)
[^P1]: "Production Authentication for an Outlook Add-in: NAA → Your Backend", PDF dated 2026-08-29, provided by the project owner, not in this repository
