---
type: Configuration Guide
title: "Microsoft applications"
description: "Definition and setup of the two Microsoft Entra applications and their permissions."
tags: [entra, permissions, setup]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R1
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in
    title: "Enable SSO with nested app authentication"
  - id: R2
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens
    title: "NAA FAQ and legacy Exchange tokens"
  - id: R3
    resource: https://learn.microsoft.com/en-us/samples/officedev/office-add-in-samples/outlook-add-in-sso-naa-identity/
    title: "Sample: send identity claims using NAA"
  - id: R4
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/publish/publish-nested-app-auth-add-in
    title: "Publish an add-in that uses NAA"
  - id: R19
    resource: https://learn.microsoft.com/en-us/graph/outlook-get-mime-message
    title: "Get MIME content of a message"
  - id: R19-2
    resource: https://learn.microsoft.com/en-us/graph/api/message-get?view=graph-rest-1.0
    title: "Get message"
  - id: R22
    resource: https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0
    title: "message: move"
  - id: R24
    resource: https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0
    title: "message: permanentDelete"
  - id: R27
    resource: https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item
    title: "Import an Exchange mailbox item"
  - id: R28
    resource: https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0
    title: "mailbox: exportItems"
  - id: R29
    resource: https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac
    title: "RBAC for Applications in Exchange Online"
  - id: R35
    resource: https://learn.microsoft.com/en-us/entra/identity-platform/reference-microsoft-graph-app-manifest
    title: "App manifest (Microsoft Graph format)"
  - id: R36
    resource: https://learn.microsoft.com/en-us/graph/api/usersettings-list-exchange?view=graph-rest-1.0
    title: "List Exchange settings"
  - id: R37
    resource: https://learn.microsoft.com/en-us/graph/api/mailbox-list-folders?view=graph-rest-1.0
    title: "List folders in a mailbox"
  - id: R38
    resource: https://learn.microsoft.com/en-us/graph/api/mailfolder-list-messages?view=graph-rest-1.0
    title: "List messages in a folder"
  - id: R60
    resource: https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference
    title: "Optional claims reference"
  - id: R66
    resource: https://learn.microsoft.com/en-us/graph/api/user-translateexchangeids?view=graph-rest-1.0
    title: "user: translateExchangeIds"
---

# Microsoft applications

The solution uses two applications in Microsoft Entra ID. Both are created in the customer's own tenant, once per Minerva installation.

Related: [Architecture](architecture.md) · [User flows](user-flows.md) · [Data model](data-model.md) · [Examples](examples.md) · [Decisions and open points](decisions.md) · [Server interface](server-interface.md) · [Local setup](local-setup.md) · [References](references.md)

```mermaid
flowchart LR
    addin["Outlook add-in"]
    api["Add-in API"]
    worker["Mail action worker"]

    subgraph entra["Microsoft Entra ID"]
        app1["App 1<br/>Minerva Add-in<br/>signs in the user"]
        app2["App 2<br/>Minerva Mail Handler<br/>reads and moves the email"]
    end

    graphApi["Microsoft Graph"]

    addin -->|"Sign-in as user"| app1
    app1 -->|"Backend token"| addin
    addin -->|"Backend token"| api
    worker -->|"Certificate"| app2
    app2 -->|"App-only token"| worker
    worker -->|"Read, move, export, import, delete"| graphApi
```

| | App 1: Minerva Add-in | App 2: Minerva Mail Handler |
|---|---|---|
| Purpose | Authenticates the user | Reads, moves, quarantines, deletes and restores emails |
| Acts as | The signed-in user (delegated) | Itself, without a user (application) |
| Used by | Add-in and Add-in API | Mail action worker only |
| Can access | No mailbox and no Graph data | Mailboxes in its assigned scope, and the profiles of all users |
| Credential | None | Certificate or federated credential |

They stay separate so that nothing running in the user's Outlook is connected to the application that can change mailboxes.

## App 1: Minerva Add-in

| Setting | Value |
|---|---|
| Supported account types | Accounts in this organizational directory only (single tenant) |
| Platform | Single-page application |
| Redirect URIs | `brk-multihub://<add-in-domain>` (origin only) [^R1] and `https://<add-in-domain>/consent` for the admin consent page [^R4] |
| Application ID URI | `api://<app-1-client-id>` |
| Exposed scope | `Access.AsUser`, consent by admins and users |
| Pre-authorized client | App 1 itself, for `Access.AsUser` [^R3] |
| Access token version | 2 |
| Authority in the add-in | `https://login.microsoftonline.com/<tenant-id>` |
| Client secret or certificate | None |

Permissions (all delegated):

| API | Permission | Why |
|---|---|---|
| App 1 itself | `Access.AsUser` | Token for the Minerva backend |
| Microsoft Graph | `openid`, `profile`, `offline_access` | Added by MSAL by default [^R2]. They give no access to emails |

Relevant part of the app manifest [^R35]:

```json
{
  "signInAudience": "AzureADMyOrg",
  "identifierUris": ["api://<app-1-client-id>"],
  "spa": {
    "redirectUris": [
      "brk-multihub://<add-in-domain>",
      "https://<add-in-domain>/consent"
    ]
  },
  "api": {
    "requestedAccessTokenVersion": 2,
    "oauth2PermissionScopes": [
      {
        "id": "<new-guid>",
        "value": "Access.AsUser",
        "type": "User",
        "isEnabled": true,
        "adminConsentDisplayName": "Access Minerva as the user",
        "adminConsentDescription": "Allows the add-in to call the Minerva backend as the signed-in user.",
        "userConsentDisplayName": "Access Minerva as you",
        "userConsentDescription": "Allows the add-in to call the Minerva backend on your behalf."
      }
    ],
    "preAuthorizedApplications": [
      {
        "appId": "<app-1-client-id>",
        "delegatedPermissionIds": ["<new-guid>"]
      }
    ]
  },
  "optionalClaims": {
    "accessToken": [{ "name": "idtyp" }]
  }
}
```

`idtyp` marks app-only tokens, so the backend can recognize and reject them. Without this entry, Microsoft does not send the claim [^R60].

The add-in and its API share this application, as in Microsoft's sample, which does it for simplicity [^R3]. This project considers it safe because the API needs no credential and never calls Graph. If that changes, the API should get its own application.

## App 2: Minerva Mail Handler

This is the Graph application that is already deployed. **Every installation needs it**, because the server reads the reported emails with it.

| Setting | Value |
|---|---|
| Supported account types | Same as App 1 |
| Redirect URI | None, there is no user sign-in |
| Exposed scopes | None |
| Credential | Certificate or federated credential, available to the worker only. No client secret |

Permissions (all application, Microsoft Graph):

| Permission | Why | Where to grant |
|---|---|---|
| `Mail.ReadWrite` | Read the reported email [^R19] [^R19-2], move, restore and delete it, clean up the quarantine folder [^R22] [^R24] [^R38] | Exchange RBAC |
| `MailboxItem.ImportExport.All` | Copy into the quarantine mailbox [^R28] | Exchange RBAC |
| `MailboxFolder.Read.All` | Find the ID of the quarantine folder during setup. Import does not accept folder IDs from the mail API [^R27] [^R37] | Exchange RBAC |
| `User.Read.All` | Look up the mailbox ID that import and export need, with `GET /users/{id}/settings/exchange` [^R36], and get the new item ID after a move with `translateExchangeIds` [^R66] | Entra ID |

`Mail.Send` and access to calendars or contacts are not needed and must not be granted.

### Restricting the mailboxes

Granted in Entra ID, the three mailbox permissions apply to **every** mailbox in the organization. Exchange RBAC for Applications offers them as roles that can be limited to selected mailboxes [^R29]:

```powershell
# Register App 2 in Exchange Online
New-ServicePrincipal -AppId <app-2-client-id> -ObjectId <enterprise-app-object-id> -DisplayName "Minerva Mail Handler"

# Scope: reporting users and the quarantine mailbox
New-ManagementScope -Name "Minerva mailboxes" -RecipientRestrictionFilter "<filter>"

New-ManagementRoleAssignment -App <app-2-client-id> -Role "Application Mail.ReadWrite" -CustomResourceScope "Minerva mailboxes"
New-ManagementRoleAssignment -App <app-2-client-id> -Role "Application MailboxItem.ImportExport" -CustomResourceScope "Minerva mailboxes"
New-ManagementRoleAssignment -App <app-2-client-id> -Role "Application MailboxFolder.Read" -CustomResourceScope "Minerva mailboxes"

# Check
Test-ServicePrincipalAuthorization -Identity <app-2-client-id> -Resource <mailbox>
```

- The scope must contain the quarantine mailbox as well as the users' mailboxes.
- Existing organization-wide grants of these three permissions in Entra ID must be **removed**, otherwise the restriction has no effect [^R29].
- **`Test-ServicePrincipalAuthorization` does not show such grants** [^R29], so its result can look correct although every mailbox is open. Setup step 4 therefore checks both.
- Changes can take between 30 minutes and 2 hours to apply [^R29].

## Setup per installation

App 1 and App 2 are first registered as described above. Then:

1. An administrator consents to App 1. Users are then not asked individually.
2. An administrator consents to App 2 (`User.Read.All`).
3. An Exchange administrator creates the scope and the role assignments for App 2.
4. **Check the restriction**, at the earliest 2 hours later:
   - In Entra ID, App 2 has only the application permission `User.Read.All`. Every other one is removed.
   - Reading a message with App 2 works in a mailbox inside the scope.
   - The same request **fails** in a mailbox outside the scope. If it succeeds, stop the setup.
5. The quarantine mailbox and its folder are created, and their IDs are stored in the Minerva settings, both for the import API and for the mail API.
6. The tenant ID and the client IDs of both applications are entered in the Minerva server configuration.
7. The add-in, with a manifest for the installation's own domain, is deployed to the users.

Admin consent URL for App 1 [^R4]:

```text
https://login.microsoftonline.com/<tenant-id>/v2.0/adminconsent
  ?client_id=<app-1-client-id>
  &scope=openid profile offline_access api://<app-1-client-id>/Access.AsUser
  &redirect_uri=https://<add-in-domain>/consent
```

Line breaks are for readability only, and the values must be URL-encoded. Microsoft's examples for this address show only Graph scopes, so try it in a test tenant first (V12).

[^R1]: [Enable SSO with nested app authentication](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in)
[^R2]: [NAA FAQ and legacy Exchange tokens](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/faq-nested-app-auth-outlook-legacy-tokens)
[^R3]: [Sample: send identity claims using NAA](https://learn.microsoft.com/en-us/samples/officedev/office-add-in-samples/outlook-add-in-sso-naa-identity/)
[^R4]: [Publish an add-in that uses NAA](https://learn.microsoft.com/en-us/office/dev/add-ins/publish/publish-nested-app-auth-add-in)
[^R19]: [Get MIME content of a message](https://learn.microsoft.com/en-us/graph/outlook-get-mime-message)
[^R19-2]: [Get message](https://learn.microsoft.com/en-us/graph/api/message-get?view=graph-rest-1.0)
[^R22]: [message: move](https://learn.microsoft.com/en-us/graph/api/message-move?view=graph-rest-1.0)
[^R24]: [message: permanentDelete](https://learn.microsoft.com/en-us/graph/api/message-permanentdelete?view=graph-rest-1.0)
[^R27]: [Import an Exchange mailbox item](https://learn.microsoft.com/en-us/graph/import-exchange-mailbox-item)
[^R28]: [mailbox: exportItems](https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-1.0)
[^R29]: [RBAC for Applications in Exchange Online](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac)
[^R35]: [App manifest (Microsoft Graph format)](https://learn.microsoft.com/en-us/entra/identity-platform/reference-microsoft-graph-app-manifest)
[^R36]: [List Exchange settings](https://learn.microsoft.com/en-us/graph/api/usersettings-list-exchange?view=graph-rest-1.0)
[^R37]: [List folders in a mailbox](https://learn.microsoft.com/en-us/graph/api/mailbox-list-folders?view=graph-rest-1.0)
[^R38]: [List messages in a folder](https://learn.microsoft.com/en-us/graph/api/mailfolder-list-messages?view=graph-rest-1.0)
[^R60]: [Optional claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims-reference)
[^R66]: [user: translateExchangeIds](https://learn.microsoft.com/en-us/graph/api/user-translateexchangeids?view=graph-rest-1.0)
