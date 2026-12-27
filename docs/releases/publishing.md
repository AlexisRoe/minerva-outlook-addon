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

There is no release yet, and no workflow that publishes one. Until there is, the steps below are done by hand.

## When

| Changed | Release |
| --- | --- |
| The add-in, its manifest, or packages that ship with it | Yes |
| Only documentation, tests, the local dev server or tools | No |

## Which version

| Change | Version |
| --- | --- |
| An installation must change something: the server interface, Microsoft permissions or the manifest | major |
| Something new | minor |
| Anything else that changes the add-in | patch |

The highest one counts. The manifest's `Version` is raised together with it.

## Prepare, in the pull request

1. Raise the version in `package.json` and in the manifest.
2. Copy [TEMPLATE.md](TEMPLATE.md) to `docs/releases/vX.Y.Z.md` and fill in every section.

## Publish, after the merge

The tag belongs on the commit on `main`, never on the branch.

```bash
git fetch origin main
git switch --detach origin/main
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
awk 'n >= 2; /^---$/ { n++ }' docs/releases/vX.Y.Z.md | gh release create vX.Y.Z --verify-tag --title "vX.Y.Z" --notes-file -
```

`awk` leaves out the header between the two `---` lines, which does not belong in the release text.

**Never move or delete a published tag.** If a version is broken, release the next patch version and say so in both texts.
