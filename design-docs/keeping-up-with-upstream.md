---
title: Keeping up with upstream
summary: How each new PLANKA release is merged into the build every week, the checks it must pass, and how the server receives the result.
weight: 3
lastmod: 2026-12-05
---

## The rule

The build's changes live on its `main` branch, and each upstream release of
PLANKA is merged into that branch. A release is never rebased onto the
changes, so `main` is never rewritten. The build therefore receives every
upstream fix and feature, and the history shows exactly which release each
change was merged with.

## The weekly sync

Every Monday morning, Melbourne time, a scheduled workflow in the repository
looks for upstream's newest release. The workflow takes the highest version
among upstream's published releases, and skips pre-releases and the
releases of upstream's deployment charts. When `main` already contains that
release, the run ends there.

Otherwise the workflow makes a branch from `main` named after the release,
such as `upstream/v2.3.2`, and merges the release into it. Upstream's own
build workflows are dropped in the merge, because they publish upstream's
images and the build replaces them with its own.

| Outcome | What the workflow does |
|---|---|
| The merge is clean | The workflow pushes the branch, opens a pull request named "Merge upstream PLANKA" with the version, and starts the build's checks on the branch. |
| The merge conflicts | The workflow abandons the merge and opens an issue that lists the conflicting files and gives the commands to merge by hand. |
| A release has been out for seven days without reaching `main` | The workflow opens a reminder issue. |

Nothing is merged automatically. The owner reads upstream's release notes,
checks that the build's changes are intact and that the checks have passed,
and then merges the pull request. Once a release's branch exists, later runs
leave it alone, so closing a pull request without merging stops the workflow
from opening it again. The owner can also start the workflow by hand.

A conflicting merge is resolved by hand on the same kind of branch. The rule
for each conflict is to keep the build's changes alongside upstream's, to
take upstream's lockfiles, and to keep upstream's deleted workflows deleted.

## The checks

Every push and every pull request runs the same checks, in order.

1. The unit tests for the build's own code run: the reading of the gateway's
   headers and the role rules, the per-request check, the board sync's plan,
   and the notification emails.
2. The image is built and labelled with the commit it came from, so that the
   server can trace a running image back to its source.
3. The end-to-end check first runs upstream PLANKA 2.1.1 to make a database,
   then upgrades that database to the new image, so that every upgrade step
   since 2.1.1 runs. The check confirms that password sign-in and a request
   without the shared secret are both refused, signs people in through
   simulated gateway headers, changes a role and
   confirms that the change applies on the next request. A headless browser
   then confirms that a person created by the gateway can open a card, save
   its description and stay signed in while idle, that an administrator can
   add a person without a password or role, and that signing out hands over
   to the gateway's sign-out.

## Reaching the server

When a change reaches `main` and the checks pass, the workflow publishes the
image to GitHub's container registry. Each image is tagged with upstream's
version and the build's run number, with its commit, and as `latest`.

The department's server names the image as `latest` together with its exact
digest, so the server never picks up a new image by itself. Renovate, the
platform's update bot, notices a new digest and opens a pull request on the
server's repository that moves to it. The server then deploys that change as
it deploys any other, as [how a change reaches a server](../platform/how-a-change-reaches-a-server.md)
describes.

Renovate also keeps the build's own pinned base images current in this
repository, through pull requests that pass the same checks.
