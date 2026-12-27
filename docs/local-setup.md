---
type: Implementation Guide
title: "Local setup"
description: "How to build the local development environment with Vite, React, a NestJS dev server and HTTPS. Written for an agent."
tags: [local-development, setup, security]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:57:58Z" }
sources:
  - id: R1
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in
    title: "Enable SSO with nested app authentication"
  - id: R45
    resource: https://github.com/AlexisRoe/minerva-ui-lib/tree/main/packages/ui/docs
    title: "minerva-ui-lib: documentation"
  - id: R46
    resource: https://github.com/FiloSottile/mkcert
    title: "mkcert"
  - id: R47
    resource: https://docs.npmjs.com/cli/v11/using-npm/config
    title: "npm: config"
  - id: R48
    resource: https://biomejs.dev/reference/configuration/
    title: "Biome: configuration"
  - id: R49
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/add-mobile-support
    title: "Add support for add-in commands in Outlook on mobile"
  - id: R50
    resource: https://docs.nestjs.com/faq/multiple-servers
    title: "NestJS: HTTPS"
  - id: R51
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/sideload-outlook-add-ins-for-testing
    title: "Sideload Outlook add-ins for testing"
  - id: R52
    resource: https://developer.chrome.com/blog/local-network-access
    title: "Chrome: Local Network Access"
  - id: R53
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/testing/troubleshoot-manifest
    title: "Validate an Office add-in's manifest"
  - id: R54
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/develop/add-in-manifests
    title: "Office add-ins manifest"
  - id: R55
    resource: https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions
    title: "Outlook add-in permissions"
  - id: R56
    resource: https://vite.dev/config/server-options
    title: "Vite: server options"
  - id: R57
    resource: https://docs.nestjs.com/migration-guide
    title: "NestJS: migration guide to version 12"
  - id: R64
    resource: https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/add-ins-for-outlook/specify-who-can-install-and-manage-add-ins
    title: "Who can install and manage add-ins"
---

# Local setup

How to build the local development environment: the add-in, a small development server, and everything needed to test them over HTTPS. Written so that an agent can implement it step by step. **None of these files exist yet.**

Related: [Architecture](architecture.md) · [Server interface](server-interface.md) · [Data model](data-model.md) · [Examples](examples.md) · [Microsoft applications](entra-applications.md) · [Decisions and open points](decisions.md) · [References](references.md)

## 1. Overview

```mermaid
flowchart LR
    subgraph computer["Developer's computer"]
        browser["Browser mode<br/>fake Outlook"]
        addin["Add-in, Vite + React<br/>https://localhost:4601"]
        server["Dev server, NestJS<br/>https://localhost:4602"]
        memory[("Memory only")]
    end
    outlook["Outlook<br/>test mailbox"]
    entra["Microsoft Entra ID<br/>test tenant"]

    browser --> addin
    outlook -->|"Sideloaded manifest"| addin
    addin -->|"HTTPS, bearer token"| server
    server --> memory
    addin -.->|"Outlook mode only"| entra
    server -.->|"Outlook mode only: public keys"| entra
```

There are two modes. One command starts both programs in the same mode, so they cannot be mixed:

| | Browser mode (default) | Outlook mode |
|---|---|---|
| Command | `npm run dev` | `npm run dev:outlook` |
| Runs in | A normal browser tab | Outlook with the sideloaded manifest |
| Office.js data | Invented examples | The open email in a **test mailbox** |
| Microsoft sign-in | Test token from the dev server | Real, through NAA, in a test tenant |
| Minerva API | Dev server | Dev server |
| Needs an account | No | Microsoft 365 test tenant |

**The dev server never reads or changes a mailbox.** It only simulates the worker: the report status advances, but the email is neither read nor moved. App 2 and its certificate are not used locally.

## 2. Decisions

| Topic | Choice | Reason |
|---|---|---|
| Code base | New app in this repository. Parts of the [existing button](https://github.com/AlexisRoe/minerva/tree/main/apps/frontend/minerva-button) are adapted, see [section 11](#11-what-to-borrow-from-minerva) | The new design differs in session, sign-in and permissions |
| UI library | `minerva-ui-lib` from npm | Built for TypeScript 7 and Node 26, has an Outlook profile [^R45] |
| Package manager | npm with workspaces | Comes with Node. pnpm is not needed for two small packages |
| Waiting time for new package versions | 7 days, `minerva-ui-lib` exempt | Time to discover hijacked releases |
| Data storage | JavaScript `Map`s in memory | Nothing to install, nothing left behind. Restart means reset |
| Code style | Biome preset of `minerva-ui-lib` | Includes its security rules |
| Interface tests | Vitest in real Chromium | The library's own setup |
| Ports | 4601 add-in, 4602 dev server | Free next to the Minerva stack (4101 to 4502) |
| Manifest permission | `ReadItem` | The add-in only needs the ID of the open email [^R55] |
| Error tracking | Sentry built in, switched off | Without an address nothing is sent. Errors show the correlation ID instead |
| Outlook without NAA | Error `CLIENT_UNSUPPORTED` | One sign-in path |
| Languages | `en`, `de`, `es`, `fr`, `nl`, `pt` | Same as the existing button, without Arabic and Chinese (D26) |
| Nest CLI | Not used, `tsc` builds the server | Version 12.1 of the CLI depends on its own TypeScript 6, according to its npm package. The code generators need it too [^R57] |

## 3. Requirements

| Tool | Version | Note |
|---|---|---|
| Node.js | 26.15.1, in `.nvmrc` | |
| npm | 11.17 or newer | Older versions do not know the safety settings [^R45]. Node 26.15.1 brings 11.21.3 |
| mkcert | Current | Creates the local certificate [^R46] |

Steps only a person can do:

1. Run `mkcert -install` once in their own terminal. It adds a local certificate authority to the system trust store and asks for the computer's password.
2. For Outlook mode: provide a test tenant and create the application from [section 9](#9-outlook-mode).

**Never copy or share mkcert's `rootCA-key.pem`.** It can be used to intercept all secure connections of this computer [^R46].

## 4. Structure

```text
.
├── .cert/                      certificate and key, never committed
├── .env.example                names and explanations, no real values
├── .npmrc  .nvmrc  biome.json  package.json  package-lock.json
├── AGENTS.md
├── apps/
│   ├── addin/                  @minerva-outlook/addin
│   │   ├── manifest/manifest.local.xml
│   │   ├── public/             icons, keep-history.js
│   │   ├── src/
│   │   │   ├── adapters/       office, auth, minerva
│   │   │   ├── demo/           fake adapters for browser mode
│   │   │   ├── errors/         add-in errors from the catalogue
│   │   │   ├── locales/        one file per language
│   │   │   ├── platform/       sentry
│   │   │   ├── screens/        one per step of the user flow
│   │   │   ├── app.css  app.tsx  main.tsx
│   │   ├── biome.json  index.html  support.html
│   │   └── tsconfig.json  tsconfig.node.json  vite.config.ts  vitest.config.ts
│   └── dev-server/             @minerva-outlook/dev-server
│       ├── src/
│       │   ├── auth/           token check, test issuer, sessions
│       │   ├── contract/       OpenAPI file as validation
│       │   ├── dev/            test token, scenarios, reset
│       │   ├── reports/  settings/  lessons/
│       │   ├── errors/         exception filter
│       │   └── app.module.ts  config.ts  main.ts
│       └── tsconfig.json  vitest.config.ts
├── packages/contract/          @minerva-outlook/contract, types only
├── scripts/                    certs.ts, dev.ts
└── docs/
```

`packages/contract` holds the types from [data-model.md](data-model.md#3-data-objects), with their JSDoc. It exports types only, so nothing has to be built. Both apps import from it with `import type`. The OpenAPI file stays the binding definition.

## 5. Root configuration

### Versions

Tested together on 2026-12-27, all at least 7 days old except `minerva-ui-lib`. Exact versions only, no `^` or `~`.

| Where | Packages |
|---|---|
| Root, dev | `typescript` 7.1.2, `@types/node` 26.6.12, `@biomejs/biome` 2.6.11, `office-addin-manifest` 3.0.1 |
| Add-in | `minerva-ui-lib` 1.0.0, `react` and `react-dom` 19.3.1, `i18next` 27.2.16, `react-i18next` 18.0.4, `zustand` 5.1.0, `@azure/msal-browser` 5.32.0, `@sentry/react` 11.28.0 (chosen later, not part of the test) |
| Add-in, dev | `vite` 8.4.4, `@vitejs/plugin-react` 6.3.1, `tailwindcss` and `@tailwindcss/vite` 4.3.5, `vitest` and `@vitest/browser-playwright` 5.1.2, `playwright` 1.66.1, `@types/office-js` 1.0.618, `@types/react` 19.3.4, `@types/react-dom` 19.3.0 |
| Dev server | `@nestjs/common`, `@nestjs/core` and `@nestjs/platform-express` 12.7.3, `reflect-metadata` 0.2.2, `rxjs` 7.8.2, `jose` 6.3.1, `ajv` 8.20.0, `ajv-formats` 3.0.1 |
| Dev server, dev | `@nestjs/testing` 12.7.3, `vitest` 5.1.2, `@types/express` 5.0.6 |

### `.npmrc`

Create it **before** the first install, so that the rules already apply [^R47].

```ini
save-exact=true
engine-strict=true
# Days a version must have been public. Own library exempt.
min-release-age=7
min-release-age-exclude[]=minerva-ui-lib
# Install scripts run only after a review. Dependencies of dependencies cannot come from git or web addresses.
strict-allow-scripts=true
allow-git=root
allow-remote=root
```

The 7 days only apply when npm **chooses** a version. `npm ci` installs what is in `package-lock.json`, even if it is younger [^R45]. Check changes to this file in every review.

### `package.json`

The file already exists with name, version and license. Extend it and keep its current version:

```json
{
  "name": "minerva-outlook-addon",
  "version": "0.1.0",
  "private": true,
  "license": "MIT",
  "type": "module",
  "workspaces": ["apps/*", "packages/*"],
  "engines": { "node": ">=26.0.0", "npm": ">=11.17.0" },
  "scripts": {
    "certs": "node scripts/certs.ts",
    "dev": "node scripts/dev.ts browser",
    "dev:outlook": "node scripts/dev.ts outlook",
    "build": "npm run build -w @minerva-outlook/addin",
    "typecheck": "npm run typecheck --workspaces --if-present",
    "lint": "biome ci .",
    "format": "biome check --write .",
    "test": "npm run test --workspaces --if-present",
    "manifest:check": "office-addin-manifest validate apps/addin/manifest/manifest.local.xml",
    "security": "npm audit && npm audit signatures",
    "verify": "npm run lint && npm run typecheck && npm test && npm run build"
  },
  "allowScripts": { "fsevents": false }
}
```

`npm run manifest:check` sends the manifest to a Microsoft service for checking [^R53]. It must not contain secrets, which a manifest never should. The page does not mention the transfer; it is visible in the source code of the package `office-addin-manifest`.

### `biome.json`

```json
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "extends": ["minerva-ui-lib/biome"],
  "vcs": { "enabled": true, "clientKind": "git", "useIgnoreFile": true },
  "files": { "includes": ["**", "!docs", "!package-lock.json"] },
  "overrides": [
    {
      "includes": ["apps/dev-server/**"],
      "javascript": { "parser": { "unsafeParameterDecoratorsEnabled": true } }
    }
  ]
}
```

`apps/addin/biome.json` contains only `{ "root": false, "extends": ["minerva-ui-lib/biome"] }`. The library's `doctor` command expects it there. The parser option is needed for NestJS's `@Inject()` in constructors [^R48].

### `.gitignore`

The existing file already covers `node_modules`, `dist` and `.env*`. Add `.cert/`, `dist-headers/`, `.vitest-attachments/` and `__screenshots__/`.

## 6. HTTPS

Outlook on the web requires HTTPS, and Microsoft strongly recommends it everywhere [^R54]. Both programs use the same certificate. It is made for this repository and not shared with the Minerva repository, so one leaked key does not affect both.

`scripts/certs.ts`:

```ts
import { spawnSync } from 'node:child_process'
import { X509Certificate } from 'node:crypto'
import { chmodSync, existsSync, mkdirSync, readFileSync } from 'node:fs'

const CERT = '.cert/localhost.pem'
const KEY = '.cert/localhost-key.pem'
const DAY = 86_400_000

const daysLeft = existsSync(CERT) && existsSync(KEY) ? (Date.parse(new X509Certificate(readFileSync(CERT)).validTo) - Date.now()) / DAY : 0
if (daysLeft > 30) {
  console.log(`The certificate is valid for ${Math.floor(daysLeft)} more days.`)
} else {
  mkdirSync('.cert', { recursive: true, mode: 0o700 })
  const { status } = spawnSync('mkcert', ['-cert-file', CERT, '-key-file', KEY, 'localhost', '127.0.0.1', '::1'], { stdio: 'inherit' })
  if (status !== 0) {
    console.error('mkcert failed. Install it, then run "mkcert -install" once in your own terminal.')
    process.exit(1)
  }
  chmodSync(KEY, 0o600)
}
```

Rules:

- **No fallback to HTTP.** Without a certificate, both programs stop with a message that names `npm run certs`. The existing button falls back to HTTP; that is not adopted.
- **Only `localhost`.** Both programs listen on `localhost`, never on `0.0.0.0`. Other devices in the network cannot reach them.
- **Never disable certificate checks**, for example with `NODE_TLS_REJECT_UNAUTHORIZED=0`. For scripts, use `NODE_EXTRA_CA_CERTS` with mkcert's `rootCA.pem`.

`scripts/dev.ts` does the following:

1. Stop if the certificate is missing.
2. Build the dev server once with `tsc -p apps/dev-server`. Stop on errors.
3. Set `VITE_HOST` to `browser` or `outlook`, and `AUTH_MODE` to `mock` or `entra`. Only this script sets them. In Outlook mode, stop if `.env.local` is missing.
4. Start three processes: `tsc --watch` for the server, `node --env-file-if-exists=.env.local --watch-path=apps/dev-server/dist apps/dev-server/dist/main.js`, and `vite`.
5. When one of them ends, or on `SIGINT` and `SIGTERM`, stop all of them.

## 7. Add-in

### `vite.config.ts`

```ts
import { readFileSync } from 'node:fs'
import { fileURLToPath } from 'node:url'
import { defineMinervaConfig } from 'minerva-ui-lib/vite'
import { defineConfig, loadEnv } from 'vite'

const root = fileURLToPath(new URL('../..', import.meta.url))
const cert = (name: string) => readFileSync(new URL(`../../.cert/${name}`, import.meta.url))

export default defineConfig(({ command, mode }) => {
  const sentryDsn = loadEnv(mode, root).VITE_SENTRY_DSN
  // "serve" covers the dev server and the preview. A build needs no certificate.
  const https = command === 'serve' ? { cert: cert('localhost.pem'), key: cert('localhost-key.pem') } : undefined
  return defineMinervaConfig({
    profile: 'outlook-addin',
    connectSrc: ['https://localhost:4602', ...(sentryDsn ? [new URL(sentryDsn).origin] : [])],
    frameAncestors: ['https://outlook.cloud.microsoft'],
    overrides: {
      envDir: root,
      ...(https && { server: { port: 4601, https }, preview: { port: 4601, https } }),
    },
  })
})
```

- `defineMinervaConfig` sets the Content Security Policy and the other security headers, listens on `localhost` only, stops if the port is taken [^R56], and refuses `VITE_` variables whose names look like secrets [^R45].
- `outlook.cloud.microsoft` is a newer address of Outlook on the web that the library's list does not contain. Microsoft's documentation read for this design does not name it for add-ins, so check it in [step 8](#12-implementation-steps).
- `https://localhost:4602` is only for local use. For deployments, the API address has to come from the build environment.

### `tsconfig.json`

```json
{
  "extends": "minerva-ui-lib/tsconfig/app.json",
  "compilerOptions": {
    "types": ["vite/client", "office-js"],
    "erasableSyntaxOnly": true
  },
  "include": ["src"]
}
```

`tsconfig.node.json` extends `minerva-ui-lib/tsconfig/node.json` and includes the two config files.

### `index.html`

```html
<script defer src="/keep-history.js"></script>
<script defer src="https://appsforoffice.microsoft.com/lib/1/hosted/office.js"></script>
```

- Office.js comes from Microsoft's address, never from the bundle.
- Office.js removes `history.pushState` and `history.replaceState`. `public/keep-history.js` saves both before Office.js loads, and `main.tsx` restores them. The existing button does this with an inline script, which the Content Security Policy blocks here.
- Add the icon and web manifest links from the library's installation guide, otherwise `minerva-ui-lib doctor` fails.

### Adapters

Everything outside the add-in is behind three interfaces. The screens do not know which implementation they use.

| Adapter | Outlook mode | Browser mode |
|---|---|---|
| `office` | Office.js: ready check, ID and `internetMessageId` of the open item, user, `roamingSettings`, close | Invented IDs, preferences in memory |
| `auth` | MSAL with NAA: backend token | Test token from `POST /dev/token` |
| `minerva` | Dev server over HTTPS | The same |

All of them are chosen **together, at one place**:

```ts
const adapters =
  import.meta.env.DEV && import.meta.env.VITE_HOST === 'browser'
    ? (await import('./demo/adapters.ts')).createDemoAdapters()
    : createOutlookAdapters()
```

Because of `import.meta.env.DEV`, the fake adapters are **not part of a production build**. The existing button activates its demo mode with an address parameter; that is not adopted.

### Rules for the code

| Topic | Rule |
|---|---|
| Tokens | Only in memory. MSAL with `cacheLocation: 'memoryStorage'`. The existing button uses `localStorage`; that is not adopted |
| Authority | The tenant's own address, not `/common` |
| Foreign text | The add-in shows no email content. Should a text from an email ever be displayed, use only `UntrustedText`, `UntrustedEmailAddress` and `UntrustedUrl` from `minerva-ui-lib/security` |
| Texts | All in `locales/`, none in components. `en` is bundled, the others are loaded on demand from the own build |
| Choice of language | First the exact language from Outlook (`de-DE`), then the base language (`de`), then `en`. Calculate this **before** calling `createI18n` and pass the result as `language`. The library only accepts an exact match and otherwise uses the language of the browser |
| Library words | `minerva-ui-lib` has its own words only in `en`, `de` and `es`. In the other three languages they stay English until the library adds them ([issue 170](https://github.com/AlexisRoe/minerva-ui-lib/issues/170)) |
| Arabic and Chinese | Not offered until the library supports them ([issue 170](https://github.com/AlexisRoe/minerva-ui-lib/issues/170)). Do not take over `ar` and `zh` from the existing button. Still use logical classes such as `ms-4` instead of `ml-4`, so that Arabic can be added later without rebuilding the layout |
| Colour mode | `useGround` and `useSystemGround` from the library, driven by the preference |
| Sentry | One module in `platform/sentry`, with the rules from [Server interface](server-interface.md#51-what-is-sent-to-sentry). Without `VITE_SENTRY_DSN` it is not started and sends nothing |
| Navigation | `MemoryRouter`, or one state for the current screen. The task pane has no address bar |
| Missing components | Open an issue in `minerva-ui-lib`, no workaround in the add-in |

### Manifest

`manifest/manifest.local.xml`, add-in-only XML:

| Element | Value |
|---|---|
| `Id` | A new UUID v4, created once and then never changed. Not the ID of the existing button |
| `DisplayName` | `Minerva (local)`, so it cannot be confused with the real add-in |
| `Permissions` | `ReadItem` |
| `Requirements` | `Mailbox` 1.5 |
| Desktop | `MessageReadCommandSurface` with one button and `ShowTaskpane`, icons 16, 32 and 80 px |
| Mobile | **Not included in the first version** (D31). Later: `VersionOverridesV1_1` inside `VersionOverridesV1_0`, with `MobileFormFactor`, `MobileMessageReadCommandSurface` and its own icons [^R49] |
| All addresses | `https://localhost:4601/…` |
| `SupportsSharedFolders` | Not set, because shared mailboxes are not supported (A7) |

## 8. Dev server

### Start

```ts
const app = await NestFactory.create<NestExpressApplication>(AppModule, {
  httpsOptions: { cert: readFileSync(certFile), key: readFileSync(keyFile) },
})
app.disable('x-powered-by')
app.enableCors({
  origin: ['https://localhost:4601'],
  credentials: false,
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Authorization', 'Content-Type', 'Accept-Language', 'X-Correlation-Id', 'X-Addin-Version', 'X-Outlook-Type', 'X-Outlook-Version'],
  exposedHeaders: ['X-Correlation-Id', 'Retry-After', 'WWW-Authenticate'],
  maxAge: 600,
})
await app.listen(4602, 'localhost')
```

HTTPS works with NestJS's `httpsOptions` [^R50].

### TypeScript and NestJS

| Setting | Value | Reason |
|---|---|---|
| `module`, `moduleResolution` | `nodenext` | ES modules |
| `experimentalDecorators` | `true` | NestJS decorators |
| `emitDecoratorMetadata` | Not set | Not needed when every injection is explicit |
| `verbatimModuleSyntax`, `isolatedModules` | `true` | Type imports are removed safely |
| `rewriteRelativeImportExtensions` | `true` | Imports end in `.ts` |
| `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` | `true` | Same strictness as the add-in |
| `outDir`, `rootDir` | `dist`, `src` | |

**Always inject explicitly:** `constructor(@Inject(SessionStore) private readonly sessions: SessionStore)`. This way neither SWC nor decorator metadata is needed, Vitest works without a plugin, and Biome's `useImportType` rule cannot break the injection. Node cannot run these files directly, because it does not support this decorator syntax, so `tsc` builds them.

### Interface

The dev server implements all 9 operations of the [OpenAPI file](openapi/outlook.openapi.json) below `/api/outlook/v1`.

- **Input and output are checked against the OpenAPI file** with Ajv (`ajv/dist/2020.js`, `ajv-formats`, option `strict: false` because of the OpenAPI keywords). A wrong request returns `400 VALIDATION_FAILED`. A wrong response of the dev server itself fails loudly, so the mock cannot drift from the definition. The responses in the OpenAPI file allow additional fields, so a test also checks that the dev server sends none.
- **Errors** come from one exception filter that reads `x-error-catalogue` in the OpenAPI file. Error codes are not typed in a second time.
- **Emails** are never read, also in Outlook mode. The simulated worker derives an invented immutable ID from the item ID, always the same one.
- **Request size:** more than 64 KB is rejected.
- **Session tokens** are 32 random bytes. Only their SHA-256 hash is stored.
- **All responses** carry `Cache-Control: no-store` and `X-Content-Type-Options: nosniff`.

### Token check

The check is the one from [architecture.md](architecture.md), with the same code in both modes. Only the source of the keys differs:

| | `AUTH_MODE=mock` | `AUTH_MODE=entra` |
|---|---|---|
| Keys | RS256 key pair, created in memory at every start | Public keys of the test tenant |
| Issuer | `https://localhost:4602/test-issuer` | `https://login.microsoftonline.com/<tenant-id>/v2.0` |
| `/dev/token` | Available | Does not exist |

There is no switch that skips the check. A test token is worthless elsewhere, because its key only exists in this process.

### Test controls

These routes are outside `/api/outlook/v1` and only registered in mock mode, except `/dev/reset`:

| Route | Purpose |
|---|---|
| `POST /dev/token` | Test token for a person: `linked`, `unlinked`, `deactivated` |
| `POST /dev/scenario` | Next answers: a certain error from the catalogue, a delay, an expired session, an expired draft |
| `POST /dev/reset` | Empties the memory. In both modes |

They only accept `Content-Type: application/json` and the origin `https://localhost:4601`, so other websites cannot call them.

### Mock data

- Start with the values from [examples.md](examples.md).
- One Minerva account for linking: `test.user` with the password `local-test-only`. An invented fixture, not a secret.
- `CheckResponse` in all three variants: open, already reported, deactivated.
- Settings with each action: none, junk, quarantine, delete, and with automatic reporting on and off.
- Reports with a raw email that is stored, too large and not available.
- The simulated worker moves a report through the [states](data-model.md). With `DEV_FAST_TIMERS=true`, 30 seconds become 3 and 10 minutes become 1.

### Configuration

**Browser mode needs no configuration:** the defaults are in the code. Outlook mode needs `.env.local` in the root, which is not committed. `.env.example` shows its structure.

| Variable | Used by | Content | Default in browser mode |
|---|---|---|---|
| `VITE_API_BASE_URL` | Add-in | Address of the API | `https://localhost:4602/api/outlook/v1`, also in Outlook mode |
| `VITE_ENTRA_CLIENT_ID` | Add-in | Client ID of the local test application | Not used |
| `VITE_ENTRA_TENANT_ID` | Add-in | ID of the test tenant | Not used |
| `ENTRA_CLIENT_ID`, `ENTRA_TENANT_ID` | Dev server | The same two IDs | The invented IDs from [examples.md](examples.md#11-backend-token-jwt), for `aud` and `tid` of the test token |
| `VITE_SENTRY_DSN` | Add-in | Address of a Sentry test project | Empty, Sentry stays off |
| `DEV_FAST_TIMERS` | Dev server | `true` or `false` | `false` |

None of them is a secret, and the local setup needs none. Everything with `VITE_` ends up in the browser. In Outlook mode, both programs check their values at the start and stop if one is missing. These defaults are only used in development and are not part of a production build.

## 9. Outlook mode

**Only with a test tenant and test emails.** Never sideload the local manifest into a mailbox with real emails: every script on `https://localhost:4601` could read the open email.

1. **Create a separate Microsoft application** in the test tenant, following App 1 in [entra-applications.md](entra-applications.md#app-1-minerva-add-in). Use the redirect URI `brk-multihub://localhost:4601` with the platform "Single-page application" [^R1]. Never add `localhost` to the production application.
2. Enter the IDs in `.env.local`.
3. Run `npm run dev:outlook` and open `https://localhost:4601` once in the browser, to see that the certificate is trusted.
4. **Sideload the manifest** [^R51]. The test user needs the Exchange role "My Custom Apps", which is on by default [^R64]: open `https://aka.ms/olksideload`, then "My add-ins", "Custom Addins", "Add a custom add-in", "Add from File", and choose `manifest.local.xml`.
5. Afterwards, remove the add-in in the same place.

Good to know:

| Situation | Explanation |
|---|---|
| Chrome asks for access to devices in the local network | Since version 142, Chrome asks when a public website loads something from this computer [^R52]. Outlook on the web does that here. Allow it for Outlook only, and never switch the check off globally |
| The add-in is missing in classic Outlook on Windows | It can take up to 24 hours to appear [^R51] |
| iOS and Android | No direct sideloading. An add-in installed elsewhere appears there too [^R51], but `localhost` on a phone is the phone itself. Mobile tests need a deployed test version |
| Manifest changed | Raise `Version`, remove the add-in and sideload it again |

## 10. Security by design

Each rule has a check, so it does not depend on attention:

| Rule | Check |
|---|---|
| HTTPS only, no fallback | Test: both programs stop without a certificate |
| Reachable only from this computer | Test: listening address is `127.0.0.1` or `::1` |
| Only the add-in's origin gets access | Test: a foreign origin gets no `Access-Control-Allow-Origin` |
| Token check never skipped | Tests: wrong signature, issuer, audience, tenant, scope, and expired |
| Test routes only in mock mode | Test: `/dev/token` returns `404` in `entra` mode |
| Fake adapters not in the build | Test: a marker text from `demo/` is not in `dist/` |
| No tokens in browser storage | Biome rule of the library, and a test after the sign-in |
| No email content on the computer | The dev server has no route that accepts an email. Test: requests above 64 KB are rejected |
| Nothing sent to Sentry | Test: without `VITE_SENTRY_DSN`, an error causes no request to another address |
| No tokens, passwords or email content in logs | Test with a captured log |
| Strict Content Security Policy | `minerva-ui-lib doctor` |
| No unknown install scripts, exact versions | `.npmrc`, `minerva-ui-lib doctor` |
| No secrets in the repository | Biome's `noSecrets`, `.gitignore`, no secrets needed at all |

## 11. What to borrow from Minerva

From [`apps/frontend/minerva-button`](https://github.com/AlexisRoe/minerva/tree/main/apps/frontend/minerva-button). Adapt, do not copy blindly: its components come from an older library, and its interface to the server is different.

| Take over | From |
|---|---|
| Adapter pattern with a fake set for the browser | `src/adapters/` |
| Waiting for Office.js, reading item, user and platform | `src/adapters/office/` |
| MSAL client created once and reused, popup only for `InteractionRequiredAuthError` | `src/auth-dialog/utils/naa.util.ts` |
| Restoring the history functions | `src/adapters/office/utils/restore-history-api.util.ts` |
| One registry for all errors, one error screen | `src/domain/errors/`. Codes come from the [new catalogue](server-interface.md#6-error-catalogue) |
| Two error boundaries, and an error screen that works without React | `src/platform/sentry/`, `src/platform/boot/`, `index.html` |
| Sentry behind one module | `src/platform/sentry/` |
| Translations as a starting point | `src/platform/i18n/locales/` |
| Manifest texts | `manifest/manifest.local.xml` |

| Do not take over | Instead |
|---|---|
| Session cookie | Bearer token in memory |
| Sign-in window for Outlook without NAA (`auth-dialog.html`) | Error `CLIENT_UNSUPPORTED` |
| Graph permissions `Mail.ReadWrite` and `Mail.Send` | No Graph permission |
| MSAL cache in `localStorage`, authority `/common` | Memory, tenant address |
| HTTP without a certificate | Stop |
| Error log in `localStorage` | Sentry module, switched off locally, and the error reference |
| Demo mode with `?demo=true` | Separate command, not in the build |
| Mailbox 1.3 | Mailbox 1.5 |

The runtime configuration in `config.json` (`vite.runtime-config.ts`) is worth taking over later, for the deployment: one build can then serve several customers. The local setup does not need it.

## 12. Implementation steps

One step after the other. A step is done when its check succeeds.

| # | Step | Done when |
|---|---|---|
| 1 | Root files, workspaces, `.npmrc` first, `AGENTS.md` with `For UI work, read node_modules/minerva-ui-lib/docs/agents.md first.` | `npm ci`, `npm run lint` and `npm run security` succeed |
| 2 | `scripts/certs.ts` | A second run reports a valid certificate; the key has mode `600` and `git status` does not show it |
| 3 | `packages/contract` | `npm run typecheck` succeeds, and the types match the OpenAPI schemas |
| 4 | Dev server: start, CORS, OpenAPI check, error filter | All examples in the OpenAPI file pass the check; HTTPS, origin and `404` tests pass |
| 5 | Dev server: test issuer, token check, session, linking | The token tests from [section 10](#10-security-by-design) pass |
| 6 | Dev server: check, settings, report, status, undo, lessons | One test per operation and error. Two identical reports sent at the same time create one report. Item IDs with `../`, `%2f`, `?` or `#` return `400` |
| 7 | Add-in: shell, adapters, preferences, languages, all screens in browser mode | The complete flow from [user-flows.md](user-flows.md) works with `npm run dev`; `npx minerva-ui-lib doctor` in `apps/addin` reports no problem |
| 8 | Manifest and Outlook mode | `npm run manifest:check` succeeds. In a test mailbox: sign-in works, and the browser console shows no blocked request that the add-in needs |
| 9 | `npm run verify`, short instructions in `README.md` | A fresh clone starts with `npm ci`, `npm run certs`, `npm run dev` |

**Tests:** `*.test.ts` run in Node, `*.test.tsx` in Chromium (`defineMinervaTestConfig`). Install the browser once with `npx playwright install chromium`. Every screen is tested in English and German, light and dark.

## 13. What was tried

The critical parts were built as a throwaway on 2026-12-27, with Node 26.15.1 on macOS, and then discarded. The add-in still uploaded the email at that time, and the manifest still contained the mobile part and `ReadWriteMailbox`:

| Part | Result |
|---|---|
| Install with the 7-day rule and strict install scripts | Works, 0 known vulnerabilities |
| NestJS 12 with TypeScript 7, `@Inject()`, HTTPS, Vitest without a plugin | Works |
| Upload of exactly 50 MB, and one byte more | Accepted, and `413` |
| Foreign origin | No access header |
| All 24 schemas and 84 response examples of the OpenAPI file in Ajv | Valid |
| Vite with HTTPS, hot reload under the Content Security Policy, in Chrome | Works |
| Fake adapters in the production build | Not included |
| Manifest with desktop, mobile and `ReadWriteMailbox` | Valid according to Microsoft's checker |
| Component test in Chromium with Arabic text | Works. Right-to-left layout was not tested |

Office.js also tries to add an inline style and a telemetry frame, and the Content Security Policy blocks both. The page still worked in the browser.

**Not tried:** `ReadItem` in the manifest, the changed Vite configuration and Sentry, anything inside Outlook, the sign-in with NAA, and Windows. The Outlook profile of `minerva-ui-lib` is also marked as untested inside Outlook by its own documentation.

[^R1]: [Enable SSO with nested app authentication](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/enable-nested-app-authentication-in-your-add-in)
[^R45]: [minerva-ui-lib: documentation](https://github.com/AlexisRoe/minerva-ui-lib/tree/main/packages/ui/docs)
[^R46]: [mkcert](https://github.com/FiloSottile/mkcert)
[^R47]: [npm: config](https://docs.npmjs.com/cli/v11/using-npm/config)
[^R48]: [Biome: configuration](https://biomejs.dev/reference/configuration/)
[^R49]: [Add support for add-in commands in Outlook on mobile](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/add-mobile-support)
[^R50]: [NestJS: HTTPS](https://docs.nestjs.com/faq/multiple-servers)
[^R51]: [Sideload Outlook add-ins for testing](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/sideload-outlook-add-ins-for-testing)
[^R52]: [Chrome: Local Network Access](https://developer.chrome.com/blog/local-network-access)
[^R53]: [Validate an Office add-in's manifest](https://learn.microsoft.com/en-us/office/dev/add-ins/testing/troubleshoot-manifest)
[^R54]: [Office add-ins manifest](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/add-in-manifests)
[^R55]: [Outlook add-in permissions](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/understanding-outlook-add-in-permissions)
[^R56]: [Vite: server options](https://vite.dev/config/server-options)
[^R57]: [NestJS: migration guide to version 12](https://docs.nestjs.com/migration-guide)
[^R64]: [Who can install and manage add-ins](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/add-ins-for-outlook/specify-who-can-install-and-manage-add-ins)
