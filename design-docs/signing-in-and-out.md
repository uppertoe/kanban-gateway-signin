---
title: Signing in and out
summary: How the boards sign a person in from the gateway, match them to an account, keep their role current and sign them out.
weight: 1
lastmod: 2026-12-05
---

## Who PLANKA believes

Caddy, the server's reverse proxy, asks the gateway about every request
before the request reaches PLANKA. When the gateway admits the person, Caddy
deletes any identity headers the browser sent and adds the gateway's own: the
person's email address, and the roles they hold in PLANKA. Caddy also adds a
shared secret that only Caddy and PLANKA know.

PLANKA reads the identity headers only on a request that carries the correct
secret, which it compares in constant time. A request without the secret
cannot name anyone, so PLANKA must never be reachable except through Caddy.
PLANKA refuses to start with gateway sign-in turned on if the secret is
shorter than 32 characters.

PLANKA also refuses an email address that does not look like an ordinary
address. A break-glass session from the gateway arrives without a person's
address, so PLANKA does not admit it, and the server issues no break-glass
cards for the boards in any case.

## Signing in

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Caddy
    participant G as Gateway
    participant P as PLANKA
    B->>C: Opens the boards
    C->>G: Is this person admitted?
    G-->>C: Admitted, with email and roles
    C->>P: Request, with identity headers and the shared secret
    P-->>B: Login page, which asks for a session at once
    B->>C: Session request
    C->>P: Session request, with identity headers and the shared secret
    P-->>B: PLANKA session
```

The login page shows no form. The page asks PLANKA straight away for a
session, and PLANKA answers from the identity headers on that request.

PLANKA finds the account whose email address matches the gateway's, ignoring
case. A person with no account gets one on the spot, named from their address,
so that `jane.citizen@…` becomes "Jane Citizen". The person can change the
name afterwards. An account that an administrator has deactivated in PLANKA is
refused, even while the gateway still admits its owner.

PLANKA's usual steps then run. A person who has not yet accepted the terms of
use is asked to accept them, and a person who has turned on PLANKA's own
two-factor code is asked for it. PLANKA then issues its normal session.

## The role

PLANKA has three roles: Admin, Project Owner and Board User. The gateway's
roles for PLANKA decide which one a person holds.

| Gateway role | PLANKA role |
|---|---|
| Administrator (`admin`) | Admin |
| Board owner (`owner`) | Project Owner |
| Any other role that admits the person | Board User |

The build can instead take the role from the person's gateway lists, through
settings that name the lists for each role. The department's server uses the
gateway's roles, as the table shows, and the lists play no part in the role
there. The build ignores a roles header unless the server has turned on the
setting that trusts it, because a proxy older than the gateway's roles would
pass a browser's copy of that header straight through.

Because the gateway decides the role, an administrator cannot change a
person's role in PLANKA's user screen. To change a role, change it on the
gateway.

## Every later request

PLANKA checks every later request against the gateway's headers. The session
counts only while the gateway still vouches for the same email address. When
the headers name someone else, or name nobody, PLANKA treats the request as
signed out, and the login page signs the person in afresh from whatever the
gateway now says.

The same check applies the role that the gateway's headers now imply, so a
promotion or demotion on the gateway takes effect on the person's next
request. PLANKA writes to its database only when the role has changed.

Most of PLANKA's traffic travels over one live connection per page, which the
gateway checks only when the connection opens. PLANKA trusts only the headers
from that opening, never headers that the page adds to a later message. When
the role recorded for the account no longer matches the role from the
opening, PLANKA refuses the message, and the page signs in again on a new
connection.

PLANKA's own sign-out after a period without activity is turned off, and its
setting is not shown in a person's preferences. The gateway's session decides
how long a person stays signed in.

## Signing out

When a person chooses to sign out of PLANKA, PLANKA ends its own session, then
sends the browser to the gateway's sign-out page, which ends the gateway
session as well. Without that second step, the login page would simply sign
the person straight back in.

PLANKA sends the browser to the gateway only when the person chose to sign
out. When PLANKA refuses a stored session for its own reasons, for example
one issued by an earlier version, the page drops that session and signs the
person in afresh, and they stay signed in at the gateway. Signing out in one
browser tab still signs out the others.

## Settings that no longer apply

While gateway sign-in is on, PLANKA refuses password sign-in, and refuses any
change to a person's email address or password. An administrator who adds a
person by hand gives no password and no role. The new account starts as a
Board User, and the person's gateway roles set its role when they first sign
in. An account added by hand is matched by email at sign-in, exactly as one
created by the gateway is.
