---
type: Reference
title: "References"
description: "All external documentation used for the design, with the purpose of each source."
tags: [sources]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R16
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-addins
    title: "Add-ins for Outlook on mobile"
---

# References

All external documentation used for this design, accessed on **2026-12-27**. Microsoft changes these pages regularly, so check them again before implementation.

## 1. Authentication

| ID | Source | Used for |
|---|---|---|
| R1 | [Enable SSO with nested app authentication](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in) | NAA flow, MSAL functions, redirect URI |
| R2 | [NAA FAQ and legacy Exchange tokens](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens) | Access token for own services, legacy tokens turned off |
| R3 | [Sample: send identity claims using NAA](https://learn.microsoft.com/en-us/samples/officedev/office-add-in-samples/outlook-add-in-sso-naa-identity/) | Custom API scope, pre-authorization, token version |
| R4 | [Publish an add-in that uses NAA](https://learn.microsoft.com/en-us/office/dev/add-ins/publish/publish-nested-app-auth-add-in) | Admin consent |
| R5 | [NestedAppAuth requirement sets](https://learn.microsoft.com/en-us/javascript/api/requirement-sets/common/nested-app-auth-requirement-sets) | Supported clients and versions |
| R6 | [Authentication options in Outlook add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/authentication) | Recommendation of MSAL with NAA |
| R7 | [Access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens) | Token validation, Graph tokens |
| R8 | [Access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference) | Meaning of the claims |
| R9 | [Claims validation](https://learn.microsoft.com/en-us/entra/identity-platform/claims-validation) | `tid` + `oid` as user key |
| R60 | [Optional claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference) | `idtyp` only on request |
| R35 | [App manifest (Microsoft Graph format)](https://learn.microsoft.com/en-us/entra/identity-platform/reference-microsoft-graph-app-manifest) | Token version, pre-authorized applications |

## 2. Outlook and Office.js

| ID | Source | Used for |
|---|---|---|
| R10 | [Initialize your Office Add-in](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/initialize-add-in) | `Office.onReady()` behaviour |
| R11 | [Browsers and webviews used by Office Add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/browsers-used-by-office-web-add-ins) | Runtime per platform |
| R12 | [ITP and third-party cookies](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/itp-and-third-party-cookies) | Decision against cookies |
| R13 | [Office.MessageRead](https://learn.microsoft.com/en-us/javascript/api/outlook/office.messageread) | Item ID and its permission |
| R14 | [Outlook API requirement sets](https://learn.microsoft.com/en-us/javascript/api/requirement-sets/outlook/outlook-api-requirement-sets) | API support per client |
| R15 | [Office.Context](https://learn.microsoft.com/en-us/javascript/api/office/office.context) | Language and diagnostics |
| R16 | [Add-ins for Outlook on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-addins) | Mobile support, manifest type |
| R17 | [Outlook APIs supported on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-apis) | Missing APIs on mobile |
| R18 | [Outlook REST APIs from an add-in](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/use-rest-api) | Item ID formats. The page is marked deprecated; only its ID information is used |
| R32 | [Office.RoamingSettings](https://learn.microsoft.com/en-us/javascript/api/outlook/office.roamingsettings) | Storing personal preferences |
| R33 | [OfficeRuntime.Storage](https://learn.microsoft.com/en-us/javascript/api/office-runtime/officeruntime.storage) | Ruled out as preference storage |
| R34 | [Office.OfficeTheme](https://learn.microsoft.com/en-us/javascript/api/office/office.officetheme) | System colour mode, platform support |
| R59 | [Outlook add-ins overview](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-add-ins-overview) | Emails for which Outlook does not start add-ins |
| R63 | [EWS deprecation FAQ for Office Add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/concepts/faq-exchange-web-services) | End of Exchange Web Services in Exchange Online |
| R64 | [Who can install and manage add-ins](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/add-ins-for-outlook/specify-who-can-install-and-manage-add-ins) | Exchange roles for installing add-ins |

## 3. Microsoft Graph and Exchange Online

| ID | Source | Used for |
|---|---|---|
| R19 | [Get MIME content of a message](https://learn.microsoft.com/en-us/graph/outlook-get-mime-message) and [Get message](https://learn.microsoft.com/en-us/graph/api/message-get?view=graph-rest-1.0) | Raw email and metadata, read by the worker |
| R20 | [Immutable IDs for Outlook resources](https://learn.microsoft.com/en-us/graph/outlook-immutable-id) | Stable message ID |
| R21 | [message resource](https://learn.microsoft.com/en-us/graph/api/resources/message?view=graph-rest-1.0) | Message metadata |
| R22 | [message: move](https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0) | Junk and delete actions, undo |
| R24 | [message: permanentDelete](https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0) | Removing the quarantined original |
| R25 | [mailFolder resource](https://learn.microsoft.com/en-us/graph/api/resources/mailfolder?view=graph-rest-1.0) | Folder names `junkemail` and `deleteditems` |
| R26 | [Mailbox import and export overview](https://learn.microsoft.com/en-us/graph/mailbox-import-export-concept-overview) | Copying between mailboxes |
| R27 | [Import an Exchange mailbox item](https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item) | Import request and folder ID |
| R28 | [mailbox: exportItems](https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0) and [createImportSession](https://learn.microsoft.com/en-us/graph/api/mailbox-createimportsession?view=graph-rest-1.0) | Endpoints and permissions |
| R29 | [RBAC for Applications in Exchange Online](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac) | Limiting the app to selected mailboxes |
| R66 | [translateExchangeIds](https://learn.microsoft.com/en-us/graph/api/user-translateexchangeids?view=graph-rest-1.0) | New item ID after a move |
| R30 | [Throttling guidance](https://learn.microsoft.com/en-us/graph/throttling) | Handling `429` |
| R31 | [Service-specific throttling limits](https://learn.microsoft.com/en-us/graph/throttling-limits) | Per-mailbox limits |
| R36 | [List Exchange settings](https://learn.microsoft.com/en-us/graph/api/usersettings-list-exchange?view=graph-rest-1.0) and [exchangeSettings](https://learn.microsoft.com/en-us/graph/api/resources/exchangesettings?view=graph-rest-1.0) | Mailbox ID for import and export |
| R37 | [List folders in a mailbox](https://learn.microsoft.com/en-us/graph/api/mailbox-list-folders?view=graph-rest-1.0) | Quarantine folder ID |
| R38 | [List messages in a folder](https://learn.microsoft.com/en-us/graph/api/mailfolder-list-messages?view=graph-rest-1.0) | Daily check of the quarantine folder |
| R61 | [exportItemResponse](https://learn.microsoft.com/en-us/graph/api/resources/exportitemresponse?view=graph-rest-1.0) | Errors of single items during export |
| R62 | [List items in a mailbox folder](https://learn.microsoft.com/en-us/graph/api/mailboxfolder-list-items?view=graph-rest-1.0) | Permission for looking up item IDs of the import/export API |

## 4. Interface and error tracking

| ID | Source | Used for |
|---|---|---|
| R39 | [Sentry: event payloads](https://develop.sentry.dev/sdk/foundations/envelopes/event-payloads/) | Format of the Sentry ID |
| R40 | Sentry for React: [APIs](https://docs.sentry.io/platforms/javascript/guides/react/apis/), [tags](https://docs.sentry.io/platforms/javascript/guides/react/enriching-events/tags/), [context](https://docs.sentry.io/platforms/javascript/guides/react/enriching-events/context/), [sensitive data](https://docs.sentry.io/platforms/javascript/guides/react/data-management/sensitive-data/) | What is sent to Sentry and how |
| R41 | [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) | Format of the interface definition |
| R42 | [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html) | Considered for the error format, not used |
| R65 | [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) | `WWW-Authenticate` with every `401` |
| R43 | [Office.Diagnostics (Outlook)](https://learn.microsoft.com/en-us/javascript/api/outlook/office.diagnostics) | Outlook type and version |
| R44 | [Office.PlatformType](https://learn.microsoft.com/en-us/javascript/api/office/office.platformtype) | Platform |

## 5. Local development

| ID | Source | Used for |
|---|---|---|
| R45 | [minerva-ui-lib: documentation](https://github.com/AlexisRoe/minerva-ui-lib/tree/main/packages/ui/docs), version 1.0.0 | Installation, Vite and security header profile, tests |
| R46 | [mkcert](https://github.com/FiloSottile/mkcert) | Local certificate, warning about the root key |
| R47 | [npm: config](https://docs.npmjs.com/cli/v11/using-npm/config) | Waiting time, install scripts, allowed package sources |
| R48 | [Biome: configuration](https://biomejs.dev/reference/configuration/) | Shared preset, nested configuration, decorators |
| R49 | [Add support for add-in commands in Outlook on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/add-mobile-support) | Mobile part of the manifest, icon sizes |
| R50 | [NestJS: HTTPS](https://docs.nestjs.com/faq/multiple-servers). Read in the [source of the documentation](https://github.com/nestjs/docs.nestjs.com/blob/master/content/faq/multiple-servers.md) | HTTPS in the dev server |
| R51 | [Sideload Outlook add-ins for testing](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/sideload-outlook-add-ins-for-testing) | Installing the local add-in, mobile limits |
| R52 | [Chrome: Local Network Access](https://developer.chrome.com/blog/local-network-access) | Permission prompt for `localhost` |
| R53 | [Validate an Office add-in's manifest](https://learn.microsoft.com/en-us/office/dev/add-ins/testing/troubleshoot-manifest) | Manifest check |
| R54 | [Office add-ins manifest](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/add-in-manifests) | HTTPS for the addresses in the manifest |
| R55 | [Outlook add-in permissions](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions) | Permission levels in the manifest |
| R56 | [Vite: server options](https://vite.dev/config/server-options) | HTTPS, port and address of the dev server |
| R57 | [NestJS: migration guide to version 12](https://docs.nestjs.com/migration-guide). Read in the [source of the documentation](https://github.com/nestjs/docs.nestjs.com/blob/master/content/migration.md) | ES modules, TypeScript 6 in the code generators |

## 6. Documentation format

| ID | Source | Used for |
|---|---|---|
| R58 | [Open Knowledge Format, version 0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md), with the [annotated guide](https://okf.md/spec/) | Format of all documents in this folder |

## 7. Data protection

| ID | Source | Used for |
|---|---|---|
| R67 | [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng), official text | Retention periods, rights, duties |
| R68 | [BetrVG § 87](https://www.gesetze-im-internet.de/betrvg/__87.html), in German | Works council and technical systems |
| R69 | [EDPB: opinion on AI models](https://www.edpb.europa.eu/news/news/2024/edpb-opinion-ai-models-gdpr-principles-support-responsible-ai_en). Only this summary was read, not the full Opinion 28/2024 | Training of internal models |

## 8. Internal research

| ID | Source | Used for |
|---|---|---|
| P1 | "Production Authentication for an Outlook Add-in: NAA → Your Backend", PDF dated 2026-08-29, provided by the project owner, not in this repository | Validation checklist, no cookies, claims challenge |

Not adopted from P1:

| P1 proposal | Instead | Reason |
|---|---|---|
| Separate applications for add-in and API | One shared application (App 1) | The API needs no credential, and the owner asked for two applications in total |
| 15-minute session with refresh token | 1-hour session without refresh token | Matches the requirement; silent login replaces the refresh |
| On-behalf-of flow | App-only worker | Decision D4 |
| Automatic creation of new users | Linking with username and password | Requirement 3a |
| Unified manifest as an option | XML manifest | Mobile support [^R16] |

## 9. Consulted, not used in the design

| Source | Result |
|---|---|
| [Delete message](https://learn.microsoft.com/en-us/graph/api/message-delete?view=graph-rest-1.0) | Does not say where the message goes, so the design moves it to Deleted Items instead |
| [Integrated spam reporting](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/spam-reporting) | Not available on mobile, and its dialog cannot be customized freely |
| [On-behalf-of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow) | Replaced by application permissions |
| [ID tokens](https://learn.microsoft.com/en-us/entra/identity-platform/id-tokens) | Confirms that ID tokens must not be used to call an API |
| [Protected web API: app registration](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-protected-web-api-app-registration) | Background on token versions |
| [Persist add-in state and settings](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/persisting-add-in-state-and-settings) | Background on storage options |
| [Use Microsoft Graph from an Outlook add-in](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/microsoft-graph) | Confirms NAA for Graph |
| [Create message](https://learn.microsoft.com/en-us/graph/api/user-post-messages?view=graph-rest-1.0) | Creates only a draft from MIME, so unsuitable for quarantine |
| [analyzedEmail: remediate (beta)](https://learn.microsoft.com/en-us/graph/api/security-analyzedemail-remediate?view=graph-rest-beta) | Defender quarantine, seen in search results only |
| [Microsoft Q&A: full EML on mobile](https://learn.microsoft.com/en-us/answers/questions/5624660/what-are-the-api-options-for-retrieving-full-eml-i) | Community answer, not official documentation |
| [MDN: Partitioned cookies](https://developer.mozilla.org/en-US/docs/Web/Privacy/Guides/Privacy_sandbox/Partitioned_cookies) and [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) | Evaluated for the cookie option |

[^R16]: [Add-ins for Outlook on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/outlook-mobile-addins)
