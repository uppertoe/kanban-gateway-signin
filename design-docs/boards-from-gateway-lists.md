---
title: Boards from gateway lists
summary: How the server's board lines link a board to lists held by the gateway, and the rules PLANKA follows when it gives and removes places on that board.
weight: 2
lastmod: 2026-12-05
---

## The board lines

A board can take its members from one or more of the gateway's lists of
people, such as the registrars or the fellows. The board lines and PLANKA's
settings call these lists groups. Each linked board is written once, as a
line in the server's Caddy snippet for PLANKA:

```
# scaffold-members: rch-registrars -- board "RCH Registrars" in "RCH Registrars" as editor
# scaffold-members: rch-registrars, rch-fellows, rch-consultants -- board "Anaesthesia" in "Anaesthesia" as editor
```

Each line names the lists, the board, the project that holds the board, and
the place that members of the lists receive. The server's tooling reads the
same lines to give PLANKA a private network to the gateway's members service,
and to tell the gateway that PLANKA may read those lists, so nothing is
written twice. PLANKA reads the snippet from a read-only copy that the server
mounts into its container.

| Place on the line | Place on the board |
|---|---|
| `editor` | An editor, who may change cards |
| `commenter` | A viewer who may comment |
| `viewer` | A viewer who may not comment |

A person in more than one list linked to the same board receives the
strongest place. A line that is not a valid board line is ignored, and PLANKA
logs a warning about it at start-up.

## Reading the lists

PLANKA reads each linked list from the gateway's members service, which
answers with the email addresses on the list. PLANKA presents its own token
to the members service, and the gateway answers only after an administrator
has approved PLANKA and that list on the gateway's App feeds page. Until the
approval is given, the gateway refuses PLANKA's reads, and PLANKA leaves the
board's places as they are.

PLANKA reads the lists 15 seconds after it starts, then every five minutes by
default, and also three seconds after it creates an account at sign-in. When
the snippet cannot be read, a board line cannot be used, or PLANKA's token is
missing or too short, PLANKA logs the problem, keeps running, and leaves the
board sync off.

## Accounts and boards

Every person on a linked list who has no PLANKA account receives one, named
from their address, so that colleagues can put them on cards before they
first sign in. The account starts as a Board User with no password. When the
person first signs in, PLANKA matches them by email and the gateway's roles
set their role. To sign in at all, the person must also hold a PLANKA role on
the gateway.

PLANKA only ever uses a project and board that it created itself. For a new
line, PLANKA creates the project and the board, and records both. From then
on PLANKA uses the recorded board whatever it is called, so renaming the
board does no harm, and a board that someone deletes is created again in the
recorded project. PLANKA creates the project and its record together in one
transaction, so an interrupted run cannot leave an unrecorded project.

PLANKA needs a real account as the creator, so the longest-standing active
administrator owns what the sync creates and is an editor on each new board.
A line creates nothing until at least one of its lists can be read, so no
project or board appears before the gateway has approved the list.

When a project of the line's name already exists and PLANKA did not create
it, PLANKA never takes it over. The line waits, with an error in the log
naming the project, until someone renames that project. For the same reason,
each line needs a project of its own. Several lists can share one board by
being named on one line.

## Places on the board

PLANKA records every place that a list gives, and only those places are ever
changed or removed. The rules follow from that record.

| Situation | What PLANKA does |
|---|---|
| A person joins a linked list | PLANKA gives them a place on the board at the next run. |
| A person leaves every linked list for the board | PLANKA removes the place that the list gave. |
| Someone added a person to the board by hand | PLANKA leaves that place alone, even when the person is also on the list. |
| Someone removes a list's place by hand | PLANKA gives the place back at the next run. To take a person off for good, remove them from the list. |
| Someone changes the role on a list's place by hand | PLANKA sets the role back to the line's at the next run. |
| An administrator deactivates a person in PLANKA | PLANKA removes the places that lists gave that person. |
| A list cannot be read | PLANKA leaves that list's places exactly as they are. |
| A list that has given places comes back empty | PLANKA removes nobody and logs a warning, because an empty answer is far more likely a fault than a whole list leaving at once. |
| A recorded board cannot be found or created | PLANKA holds its places as they are. |
| A line is removed from the snippet | PLANKA keeps the places it gave, which then count as places added by hand. |

PLANKA never deletes a board, a project or an account. Changes made by the
sync are recorded against a gateway actor, are logged, and send PLANKA's
usual webhooks.

## Limits

A person can be put on cards before they can sign in, because PLANKA creates
accounts for everyone on a linked list whether or not the gateway yet admits
them to PLANKA. This is deliberate.

Because PLANKA never takes over a project it did not create, nobody can
prepare a board in advance for the sync to hand to a list. It also means that
someone who creates a project with a line's name first can stop that line
from being served until the project is renamed.

Undoing the database change that added the sync's records would remove the
record of which places the lists gave. After the change was applied again,
every existing place would count as one added by hand.
