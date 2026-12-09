---
title: The project boards (PLANKA, gateway build)
summary: A modified build of PLANKA, the project-board app, that signs people in through the department's gateway and fills chosen boards from the gateway's lists.
status: live
contact: Eamonn Upperton
decided-by: Eamonn Upperton, for the department's data lab
weight: 9
lastmod: 2026-12-05
---

The modified build is a shared service of Backbar, and any Backbar instance
may run it. The department's project boards run PLANKA, a board app of the
kind used to track work on cards. The server does not run PLANKA exactly as
published. It runs a modified build, kept in the repository
`kanban-gateway-signin`, which signs people in from
[the gateway](../gateway/_index.md) instead of asking them for a password.

**This is a modified version of PLANKA.** PLANKA Software GmbH did not make
this build, does not support it and has not endorsed it. The build is used
under the PLANKA Community License, for internal use within one organisation.
Questions about this build go to the contact named on this page, not to the
PLANKA project.

## What the build does

A person who opens the boards has already signed in at the gateway, as for
every other tool on the server. [How a request is answered](../platform/how-a-request-is-answered.md)
describes that path. PLANKA then signs the person in by their email address,
with no form to fill in, and gives them a role from what the gateway says
about them. PLANKA's own password sign-in is switched off.

The build also keeps chosen boards in step with lists of people held by the
gateway, so that a board for the registrars, for example, holds every
registrar without anyone adding them by hand. Each weekly run of the upstream
sync brings in PLANKA's newest release, and the owner merges it after review.

Everything else, including projects, boards, cards, comments, attachments and
the permissions inside a board, works as it does in upstream PLANKA.

## The pages

[Signing in and out](signing-in-and-out.md) explains how a person is signed
in, matched to an account and given a role, and what happens when they sign
out. [Boards from gateway lists](boards-from-gateway-lists.md) explains how
the server's board lines decide who holds a place on a board.
[Keeping up with upstream](keeping-up-with-upstream.md) describes the weekly
merge of PLANKA's releases and the checks each one must pass.
[What the build changes](what-the-build-changes.md) lists every change from
upstream PLANKA, and states what is left as upstream.
