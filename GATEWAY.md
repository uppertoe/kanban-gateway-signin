# Gateway sign-in (modified version of PLANKA)

This fork is a shared service of Backbar, a platform that lets small organisations run small, secure and inexpensive apps built largely with AI help. Any
Backbar instance may run it, and it holds no instance's content.
[How it fits together](https://github.com/uppertoe/vps-base-template/blob/main/design-docs/how-it-fits-together.md) describes the whole platform.

**This is a modified version of PLANKA.** It is not made or supported by PLANKA
Software GmbH. The modification lets PLANKA sign people in from the identity
headers of an authenticating reverse proxy (the "gateway"), and switches off
PLANKA's own password sign-in while it is enabled. Everything else is upstream
PLANKA, used under the [PLANKA Community Licence](LICENSE.md) for internal use
within one organisation.

## How sign-in works

The reverse proxy authenticates every request before it reaches PLANKA and
adds its headers: `Remote-Email`, `Remote-Roles` (the person's roles in
PLANKA, when the gateway guards PLANKA with app roles), `Remote-Groups`, and
`X-Gateway-Secret`, a value that only the proxy and PLANKA know. PLANKA
ignores the identity headers on any request without the right secret.

PLANKA can take a person's role in one of two ways. In the roles model,
which the servers use, `TRUST_REMOTE_ROLES=true` lets the gateway's
`Remote-Roles` decide the role, and the gateway's role guard decides who may
reach PLANKA at all. In the group model, the alternative, PLANKA picks the
role from the person's `Remote-Groups` through the `GATEWAY_*_GROUPS`
settings, and a person in none of those groups cannot use PLANKA.

1. The browser loads PLANKA. The login page asks the server for a session at
   `POST /api/access-tokens/exchange-with-gateway` instead of showing a form.
2. PLANKA reads the email, picks the role from the roles or the groups, and
   finds the account by email. A new person gets an account on the spot. An
   account that an administrator has deactivated is refused.
3. The usual login steps then run (terms acceptance, and PLANKA's own TOTP if
   the person has turned it on), and PLANKA issues its normal session.
4. On every later request PLANKA checks that the gateway still vouches for the
   same email. If it does not, the session is treated as signed out and the
   login page signs in afresh. The same check applies the role that the
   person's current roles or groups imply, so a promotion or demotion in the
   gateway takes effect on the next request. In the roles model, a person
   whose PLANKA roles the gateway removes is refused by the gateway's guard.
   In the group model, a person who has left every PLANKA group is treated as
   signed out. PLANKA writes to the database only when the role has changed.
5. Live updates and most of the client's requests travel over one websocket,
   which the gateway checks only when it connects. PLANKA trusts only the
   headers from that connection, never headers that the client adds to a
   socket request. When the role recorded for the account no longer matches
   the role from the connection, PLANKA refuses the request and the client
   signs in again on a new connection. Every page load and every reconnection
   also makes an ordinary request, which brings the role up to date.
6. Signing out of PLANKA also sends the browser to the gateway's sign-out
   page. Only a sign-out the person chose does this. When PLANKA refuses a
   stored token instead, for example one issued by an earlier PLANKA version,
   the client drops the token and the login page signs in afresh.

The role is set by the gateway at sign-in and on every later request, so it
cannot be changed in PLANKA's user screen. Project and board permissions are
managed in PLANKA as usual.

## Settings

| Variable | Meaning |
|---|---|
| `GATEWAY_AUTH` | `true` turns gateway sign-in on and password sign-in off. |
| `GATEWAY_AUTH_SECRET` | The shared secret the proxy sends as `X-Gateway-Secret`. At least 32 characters. |
| `TRUST_REMOTE_ROLES` | `true` lets the gateway's `Remote-Roles` header decide the role (the roles model, see below). Off by default. |
| `GATEWAY_ADMIN_GROUPS` | In the group model, gateway groups whose members become Admin. |
| `GATEWAY_PROJECT_OWNER_GROUPS` | In the group model, gateway groups whose members become Project Owner. |
| `GATEWAY_BOARD_USER_GROUPS` | In the group model, gateway groups whose members become Board User. |
| `GATEWAY_LOGOUT_URL` | Where the browser goes after signing out of PLANKA. |
| `GATEWAY_BOARDS_FILE` | The server's Caddy snippet for PLANKA, whose members markers link boards to gateway groups (see below). Optional. |
| `GATEWAY_MEMBERS_URL` | The gateway members endpoint. `http://auth-members:8081` by default. |
| `GATEWAY_MEMBERS_TOKEN` | PLANKA's token for the members endpoint. At least 32 characters. |
| `GATEWAY_BOARD_SYNC_INTERVAL` | Seconds between runs of the board sync. 300 by default, at least 5. |

PLANKA refuses to start when `GATEWAY_AUTH=true` and the secret is short, or
when no group is configured and `TRUST_REMOTE_ROLES` is off.

### The roles model

The servers guard PLANKA with app roles: the proxy's
`auth_gate_role "planka" "user"` lets through anyone who holds a role in
PLANKA on the gateway, and the gateway sends that person's PLANKA roles as
`Remote-Roles`. With `TRUST_REMOTE_ROLES=true` and that header present, the
roles alone decide: `admin` makes an Admin, `owner` a Project Owner, and any
other role, or none, a Board User. The group settings then play no part for
that person, and none needs to be set. Who holds each role is set on the
gateway's administration pages.

Turn the setting on only in the same server change that makes the proxy strip
a client-sent `Remote-Roles` on every route; behind an older proxy, anyone
signed in could otherwise name themselves an Admin.

### The group model

With `TRUST_REMOTE_ROLES` off, or when the gateway sends no `Remote-Roles`,
the groups decide and a `Remote-Roles` header is ignored. Group lists are
separated by commas or spaces, and a person in several groups gets the
highest role. A person in none of the configured groups cannot use PLANKA.

The proxy must strip any client-supplied `Remote-*` and `X-Gateway-Secret`
headers before it adds its own, and PLANKA must not be reachable except
through the proxy.

## Board places from gateway groups

A board can take its members from a gateway group. Each linked board is
written once, as a members marker in the server's Caddy snippet for PLANKA:

```
# scaffold-members: registrars -- board "Registrars" in "Teaching" as editor
# scaffold-members: consultants, fellows -- board "Registrars" in "Teaching" as commenter
```

The scaffold reads the same line to give PLANKA its private network to the
gateway and the gateway's permission to share those groups, so nothing is
entered twice. PLANKA reads the snippet from `GATEWAY_BOARDS_FILE` (the
server mounts it read-only). The role is `editor`, `commenter` (a viewer who
may comment) or `viewer`. A person in more than one group linked to a board
gets the strongest place.

PLANKA reads each linked group from the gateway's members endpoint 15 seconds
after start-up, then every `GATEWAY_BOARD_SYNC_INTERVAL` seconds (300 by
default), and a few seconds after the gateway creates an account. At each run:

- Every member of a linked group who has no PLANKA account gets one, named
  from the address (`tom.darling2@…` becomes "Tom Darling"), so that they can
  be put on cards before they first sign in. The account starts as a Board
  User with no password; at first sign-in the person is matched by email and
  the gateway sets the role. To sign in at all, the person must also be
  admitted to PLANKA: in the roles model by holding a PLANKA role on the
  gateway, and in the group model by belonging to a configured group, for
  example `planka-users`.
- PLANKA only ever uses a project and board it created itself. For a new
  marker it creates the project (shared) and the board, and records both in
  `gateway_board_link`; from then on it uses that board whatever it is
  called, so renaming it does no harm, and a board that someone deletes is
  created again in the recorded project. The longest-standing active
  administrator owns what the sync creates and is an editor on each new board,
  because PLANKA needs a real account as the creator. When a project of the
  marker's name already exists, PLANKA never takes it over, whoever made it:
  the marker waits, with an error logged, until that project is renamed. This
  means nobody can prepare a board, its members or its notification services
  in advance for the sync to give a group to. It also means that someone who
  creates a project with a marker's name first can stop that marker from
  being served; the error in the log names the project to rename.
- Each marker needs a project of its own. Two markers that name the same
  project with different boards cannot both be served, because the second
  finds a project the sync did not create for it, so it waits with an error.
  Several groups can share one board by naming them on one marker.
- The sync creates a new project and its record in one transaction, so a run
  cut short can never leave a project it made but did not record.
- A marker creates nothing until at least one of its groups can be read, so
  no project or board appears before the gateway has approved the group.
- Members of the group get a place on the board, and a place the group gave
  is removed once the person leaves the group.

Each place a group gives is recorded in `gateway_board_grant`, and only those
places are ever changed or removed:

- A place with no record was added by hand and is left alone, even when its
  holder is in the group.
- A group place that someone removes by hand is put back at the next run,
  because the group decides those places. To take someone off for good,
  remove them from the group.
- A role that someone changes by hand on a group place is set back to the
  marker's role at the next run, for the same reason.
- A person whom an administrator has deactivated loses their group places.
- When a group cannot be read, its places are left exactly as they are. When
  a group that has given places comes back empty, nobody is removed and
  PLANKA logs a warning, since an empty answer is far more likely a fault
  than a whole group leaving at once.
- When a recorded board cannot be found or created for a run, its group
  places are held as they are, so they never turn into places added by hand.
- Removing a marker keeps the places it gave, which then count as places
  added by hand. To take those people off, remove them in PLANKA. Boards,
  projects and accounts are never deleted.
- Accounts are created for every member of a linked group, whether or not the
  gateway admits them to PLANKA yet. This is deliberate: people can be put on
  cards before they first sign in. They can sign in once the gateway admits
  them to PLANKA, by a PLANKA role or by a configured group.
- Rolling back the migration removes the record of group places and links, so
  after re-applying it every existing place counts as added by hand.
- A members marker whose text after `--` is not a board line is ignored, with
  a warning at start-up.

Group names in a marker use the scaffold's rule: lower-case letters, digits,
hyphens and underscores, starting with a letter or digit.

Changes are made as the gateway actor (`_gateway`), are logged, and send the
usual webhooks. When the snippet cannot be read, a board line cannot be used,
or board lines are present without a members token of at least 32
characters, PLANKA logs the problem at start-up, keeps running, and leaves the
board sync off. The gateway serves a group to PLANKA only after an
administrator has approved that pair on the gateway's App feeds page
(`/admin/app-feeds`); until then
PLANKA's reads are refused and its places are left as they are.

## What the modification changes

All new files carry a header saying that they are a local modification.

- New: `server/utils/gateway-identity.js`, the header reader and role mapping,
  with tests in `server/test/utils/gateway-identity.test.js`, and
  `server/utils/gateway-actor.js`, the actor recorded for the gateway's changes.
- New: the `exchange-with-gateway` controller, the `getOrCreateOneWithGateway`
  and `applyGatewayRole` helpers, the `is-password-sign-in-allowed` policy, and
  the client's `GatewayContent` login screen.
- Changed: the settings (`config/custom.js`), routes and policies; the
  current-user hook (the per-request identity and role check, with tests in
  `server/test/hooks/current-user-gateway.test.js`); the user update
  controller (role edits refused); the user create controller and the
  administration's add-user form (no password and no role: an account added
  by an administrator has no password, like one the gateway creates, and its
  role starts at Board User until the person's groups set it at their first
  sign-in); the bootstrap response (`gateway` field);
  the client login saga, logout service and token API.
- New: board places from gateway groups: `server/utils/gateway-board-groups.js`
  (the board markers, the accounts to create and the plan for each run, with tests in
  `server/test/utils/gateway-board-groups.test.js`), the `gateway-board-sync`
  hook, which reads the members endpoint and applies the plan, and the
  migration `20261116120000_add_gateway_board_grants`, which adds the
  `gateway_board_link` and `gateway_board_grant` tables. The gateway sign-in helper asks for a run after
  creating an account, and `nameFromEmail` in `server/utils/gateway-identity.js`
  drops a trailing number and keeps a hyphenated surname's hyphen.
- Changed: upstream migration `20260807120000_remove_single_sign_on_support`
  no longer deactivates accounts that used single sign-on. Those accounts keep
  signing in, matched by email.
- New: an Australian English translation, shown as "English (Australia)",
  with Australian date and time formats (`client/src/locales/en-AU/*`,
  registered in `client/src/locales/index.js`, and
  `server/config/locales/en-AU.json`). The server accepts `en-AU` as a
  language through its entries in `server/config/i18n.js`, the `User` model
  and the user and terms controllers, so custom terms can be served as
  `en-AU.md`.
- Changed: the `Dockerfile` pins its Node base images by digest, and
  Renovate (`renovate.json`) keeps the digests current.

## Other changes

- An uploaded project background is stored as WebP, no more than 2560
  pixels on its longer side (quality 80), with its 360-pixel picker copy
  also in WebP (quality 75), instead of as the uploaded file
  (`server/api/helpers/background-images/process-uploaded-file.js`). A
  smaller image is not enlarged, and an animated one stays animated.
  Backgrounds uploaded before this change are left as they are.

- PLANKA's automatic sign-out after a period without activity is off while
  gateway sign-in is on, and its setting is not shown in a person's
  preferences (`client/src/sagas/core/services/auto-logout.js`,
  `client/src/components/users/UserSettingsModal/PreferencesPane.jsx`). The
  gateway's session decides how long a person stays signed in, and PLANKA
  signs them straight back in while it lasts, so the timer only interrupted
  people, and it sent them to the gateway's sign-out page. Signing out in one
  tab still signs out the others.

- The "Discover PLANKA Pro" promotional banner at the top of the page is not
  shown (`client/src/components/common/Fixed/Fixed.jsx`), and nor is the
  "Discover PLANKA Pro" / "Upgrade team to Pro" item in the user menu
  (`client/src/components/users/UserActionsStep/UserActionsStep.jsx`). No
  licensing or copyright notice is affected.

- Notification emails are branded for the deployment and say why they were
  sent (`server/utils/notification-email.js`, called through
  `server/api/helpers/notifications/build-email.js` from both notification
  helpers). Each email names the project on a line above the opening
  sentence, names the card in its subject, quotes the comment,
  links to the card with a button, carries a plain-text part, and threads
  with the other emails about the same card. The footer tells the reader
  whether they were sent it as a card subscriber, a board subscriber, a
  mentioned person or a new card member. The wording is English only. Emails
  still need `SMTP_*` set; these settings only change how they look:

  | Variable | Meaning |
  |---|---|
  | `EMAIL_BRAND_NAME` | The name in the header and the footer. `PLANKA` by default. |
  | `EMAIL_ACCENT_COLOR` | The colour of the button, the top rule and the quote bar, as `#rgb` or `#rrggbb`. A dark blue by default. |
  | `EMAIL_LOGO_URL` | An `http(s)` image shown in the header in place of the name. Optional. |
  | `EMAIL_SUBJECT_PREFIX` | Text put before every subject. None by default. |

  A malformed colour or logo address is ignored in favour of the default.

## Keeping up with upstream

The modification lives on `main`, and each upstream release is merged into
it, never rebased, so `main` is never force-pushed.

### The weekly sync

Every Monday morning (Melbourne time), the Upstream sync workflow
(`.github/workflows/upstream-sync.yml`, running
`.github/scripts/upstream-sync.sh`) looks for upstream's newest release. It
takes the highest `vX.Y.Z` tag among published releases, skipping
pre-releases and the `planka-X.Y.Z` chart tags. If `main` already contains
it, the run ends there.

Otherwise the workflow branches from `main` as `upstream/vX.Y.Z` and runs
`git merge vX.Y.Z`. Upstream workflows that this fork has deleted or that
upstream has added are dropped, since the fork replaces them.

- **A clean merge** is pushed, and a pull request "Merge upstream PLANKA
  vX.Y.Z" is opened. The workflow then starts the Gateway build on the
  branch, which runs the server tests, builds the image and runs the
  end-to-end check. Nothing is merged automatically: read upstream's release
  notes, check the build, and merge the pull request yourself.
- **A conflicting merge** is abandoned, and an issue "Upstream PLANKA vX.Y.Z
  needs a manual merge" lists the conflicting files. Resolve it by hand as
  described below.
- **A release still off `main` after 7 days** gets a reminder issue.

Once the branch `upstream/vX.Y.Z` exists, later runs leave it alone, so
closing the pull request without merging stops the workflow from reopening
it. The workflow can also be started by hand from the Actions tab. It uses
the workflow's own token, so no secret has to be set.

### Merging a release by hand

When the weekly sync reports a conflict, or to merge a release yourself:

```
git switch -c upstream/vX.Y.Z origin/main
git fetch https://github.com/plankanban/planka.git tag vX.Y.Z --no-tags
git merge vX.Y.Z
```

Resolve each conflict in favour of keeping the local modifications listed
above, alongside upstream's changes; take upstream's lockfiles, and keep
upstream's deleted workflows deleted. Then push the branch and open a pull
request. The Gateway build runs on it as on any pull request.

### The end-to-end check

`gateway-e2e/run.sh <image>` upgrades a real upstream 2.1.1 database to the
new image and exercises gateway sign-in and role changes with curl,
including a role change taking effect on the next request. It then drives a
headless browser:

- a gateway-created person, who has no username, opens a card, saves its
  description and stays signed in while idle past their own automatic
  sign-out time;
- an administrator adds a person through the add-user form, which asks for
  no password or role;
- signing out of PLANKA hands over to the gateway's sign-out.

Set `E2E_PORT` to run it beside another stack on the same machine.
