---
type: Playbook
title: Publishing a release
description: When a release is due, which version it gets, and how it is published.
tags: [release]
status: draft
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-27T22:15:59Z" }
---

# Publishing a release

One file for each version, `docs/releases/vX.Y.Z.md`. Its text is also the text of the GitHub release. There is no second changelog.

The workflow [release.yml](../../.github/workflows/release.yml) publishes the release as soon as the version tag arrives on GitHub.

## When

| Changed | Release |
| --- | --- |
| The add-in, its manifest, or packages that ship with it | Yes |
| Only documentation, tests, the local dev server or tools | No. The only exception is `v0.1.0`, which contains the design |

## Which version

| Change | Version |
| --- | --- |
| An installation must change something: the server interface, Microsoft permissions or the manifest | major |
| Something new | minor |
| Anything else that changes the add-in | patch |

The highest one counts. The manifest's `Version` is raised together with it, as soon as there is a manifest.

## Prepare, in the pull request

1. Raise the version in `package.json` and, once it exists, in the manifest.
2. Copy [TEMPLATE.md](TEMPLATE.md) to `docs/releases/vX.Y.Z.md` and fill in every section. Remove the comments and set `status: stable`.

## Publish, after the merge

The tag belongs on the commit on `main`, never on the branch.

```bash
git fetch origin main
git switch --detach origin/main
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

The workflow then checks the following and creates the GitHub release:

- The tag has the form `vX.Y.Z`, and its commit is on `main`
- `package.json` contains the same version
- `docs/releases/vX.Y.Z.md` exists and contains no template comments

The header between the two `---` lines is left out of the release text. If a check fails, nothing is published. If the cause is outside the tagged commit, run the workflow again. Otherwise fix it and release the next patch version.

**Never move or delete a published tag.** If a version is broken, release the next patch version and say so in both texts.
