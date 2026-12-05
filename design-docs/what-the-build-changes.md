---
title: What the build changes
summary: Every change this build makes to upstream PLANKA, and what it deliberately leaves as upstream.
weight: 4
lastmod: 2026-12-05
---

Every file the build adds carries a header saying that it is a local
modification, and the repository's `GATEWAY.md` lists each changed file. The
repository's README opens with a notice that the build is a modified version
of PLANKA and is not made or supported by PLANKA Software GmbH.

## Sign-in

| Change | Effect |
|---|---|
| Gateway sign-in | PLANKA signs people in from the gateway's headers, as [Signing in and out](signing-in-and-out.md) describes. |
| Password sign-in | PLANKA refuses password sign-in, and refuses changes to a person's email address or password. |
| Roles | The gateway's roles set each person's PLANKA role at sign-in and on every request, and PLANKA's user screen cannot change a role. |
| Adding a person | An administrator adds a person with no password and no role. The account starts as a Board User until the person first signs in. |
| Automatic sign-out | PLANKA's sign-out after a period without activity is off, and its setting is hidden. |
| Signing out | A sign-out the person chooses also ends their gateway session. |
| Single sign-on accounts | Upstream's database change that removed single sign-on no longer deactivates the accounts that had used it. Those accounts keep signing in, matched by email. |

## Boards and accounts from gateway lists

The build adds the board sync that [Boards from gateway lists](boards-from-gateway-lists.md)
describes. The sync adds two tables to PLANKA's database: one records which
project and board PLANKA created for each board line, and one records each
place that a list gave.

## Other changes

| Change | Effect |
|---|---|
| Project backgrounds | An uploaded background is stored as a WebP image, no more than 2560 pixels on its longer side, with a small WebP copy for the picker. A smaller image is not enlarged, and an animated image stays animated. Backgrounds uploaded before the change are left as they were. |
| Notification emails | Each email carries the deployment's name and colour, names the card in its subject, quotes the comment, links to the card with a button, and threads with other emails about the same card. The footer tells the reader why they received it, for example as a card subscriber or a mentioned person. The wording is in English only. |
| Australian English | The build adds an Australian English translation of PLANKA's screens, which a person can choose in their preferences. |
| Pro promotion | PLANKA's banner and menu item promoting its paid edition are not shown. No licensing or copyright notice is affected. |
| Build and checks | Upstream's build workflows are replaced by the build's own, which test, check and publish the image as [Keeping up with upstream](keeping-up-with-upstream.md) describes. The base images in the Dockerfile are pinned to exact digests. |

## What is left as upstream

Everything else is upstream PLANKA. Projects, boards, lists, cards, labels,
comments, attachments and webhooks behave as upstream publishes them.
Permissions inside a project or board, including places that someone adds by
hand, are managed in PLANKA as usual. PLANKA's terms of use and its own
optional two-factor code still apply at sign-in.

The build is used under the PLANKA Community License, which allows internal
use within one organisation. PLANKA Software GmbH has not endorsed the build.
