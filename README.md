# omaego

**One browser identity per context, side by side on your desktop. Every link
opens in the right one.**

Your employer, two customers and your private life each want their own
Microsoft or Google login, cookies, extensions and bookmarks. Chrome profiles
almost get you there, until a link you click outside the browser opens in
whichever profile you touched last, and the customer's SharePoint greets you as
the wrong person.

omaego gives each context its own **ego**, a fully separate browser profile with
its own colour, and routes every link you click to the one it belongs to. It is built
for [Omarchy](https://omarchy.org) and Hyprland.

![Two egos sharing a workspace. The omaego panel is open, and every window is outlined in its ego's colour](docs/media/hero.png)

- **Links land in the right place.** A link opens in the ego that owns the
  workspace you are on, as a tab in a window that ego already has there. It never
  pulls you onto another desktop.
- **Customer URLs know their owner.** `acme.sharepoint.com` belongs to Acme
  wherever you click it. omaego asks once, then remembers.
- **Web apps for each ego.** Outlook for Work and Outlook for Acme are two
  launcher entries and two windows, each signed in to its own account, each
  badged with its ego.
- **You can see who owns what.** The bar shows which ego owns the workspace you
  are on. Open the panel, and every window is outlined in its ego's colour.
- **The same egos on every machine.** Keep your rules, egos and web apps in a
  private git repo. One click commits, pulls, pushes and applies - with a
  commit message read off the diff, not written by anyone. Only a conflict two
  machines made goes to the default agent. See [Your egos in a private
  repo](#your-egos-in-a-private-repo).
- **Agent sessions on any machine.** Pin a herdr session, any TUI or an agent
  gateway (OpenClaw, Hermes) on any machine on your tailnet to an ego. It opens
  directly where it runs and over ssh everywhere else, and reconnects when the
  connection drops. See [Sessions and gateways on your
  machines](#sessions-and-gateways-on-your-machines).
- **Truly separate.** Each ego is its own browser `--user-data-dir`, with its own
  process, cookie jar, extensions and Google sync account. Logins and cookies
  are never shared between egos.

## Links that find their way

Click a link outside the browser: in a terminal, an editor, a PDF. If it names an
account (a SharePoint tenant, an Atlassian site, an Azure DevOps organisation),
omaego asks which ego it belongs to and offers to remember the answer. Every
other link opens in the ego of the workspace you clicked it from — or, on a
workspace you have given to an ego, in that one.

![A SharePoint link: omaego asks which ego owns it, remembers the answer, and opens it as a tab in the Acme window](docs/media/route.gif)

## The same app, once per ego

```bash
omaego app add work outlook teams
omaego app add acme outlook teams slack
```

Each web app is its own window, signed in as that ego, and its launcher icon
carries the ego's badge. Type "outlook" in the launcher, and you get every
tenant's Outlook at once.

![Outlook, Teams, Slack, Gmail and Calendar icons, each stamped with a coloured badge for its ego](docs/media/badges.png)

## Everything from the bar

The [bar widget](https://github.com/lcorneliussen/omaego-bar) names the egos on
the current workspace. A pill marks the ego that owns the focused window.
Clicking it opens a card for every ego: launch its browser or one of its web
apps here, add an app from the catalogue or from any URL, and see the routing
rules.

![Adding Figma to the Acme ego from the panel: search the catalogue, press Enter, and it appears on the card](docs/media/add-app.gif)

## Get started

Everything, in one chain pinned to a reviewed commit:

```bash
git clone https://github.com/lcorneliussen/omaego && \
  cd omaego && \
  git checkout 2bf50bf3926a90d64392847b500e7dc1da0a2317 && \
  ./install.sh --with-plugin && \
  omaego setup && \
  omarchy restart shell
```

Then make your first ego and sign in:

```bash
omaego add "Acme"            # its own browser profile, colour and window class
omaego launch acme           # sign in to Google/Microsoft in the window it opens
```

It needs Omarchy, Hyprland, and Chrome, Chromium or another Chromium-family
browser ([details](#requires)). Packaging,
the widget on its own, and running from a checkout are covered under
[Install](#install).

---

The rest of this README is the reference.

```
omaego list                     # the egos you have
omaego space                    # which ego owns this workspace
omaego home acme here           # this workspace is Acme's
omaego add "Acme"               # a new ego (or: omaego new, or the bar panel)
omaego <url>                    # what the desktop entry calls
```

There is deliberately **no "active ego"**. An ego is not a mode you switch the
system into; it is an identity that happens to have windows on a workspace. A
workspace usually belongs to one ego, and links resolve inside the workspace
they were clicked from.

## Vocabulary

| term | means |
|---|---|
| **ego** | one identity: its own Chrome `--user-data-dir`, window class, cookie jar, extensions and sync account |
| **ego card** | one ego's row in the bar panel — its colour chip, name, web apps, and the actions that apply to it *on the current workspace* (`+app`, `✕`) |
| **the mark** | the split-person icon in the bar; the label beside it names the egos on this workspace |
| **the panel** | the popout from the mark, listing every ego card and the rules |
| **pill** | the tint behind an ego's name in the bar when it owns the focused window |
| **badge** | the ego-coloured disc stamped bottom right on a web app's icon |
| **fallback ego** | the one that owns the launcher's plain browser entry ("Chrome") and web apps launched without an ego. Not an "active" ego — there is no such thing |
| **home desktop** | a workspace you have given to an ego (`omaego home acme here`, or the ego card). It says *whose space this is*, and is never somewhere links are sent: nothing omaego does switches workspace |

## Setting up an ego

```bash
omaego add "Acme"            # a new --user-data-dir, its own class, own sync
omaego launch acme           # sign in to Google/Microsoft in the window it opens
omaego app add acme teams outlook
omaego rule add 'https://acme.atlassian.net/*' Acme
```

To make the profile your browser already has into an ego, as it is and
without copying anything:

```bash
omaego add "Personal" --existing     # also what "New ego" in the panel offers
```

It becomes the fallback ego. Restart the browser once afterwards so its windows
carry the ego's class.

Each ego runs in one browser, shown on its card. `omaego add "Acme"
--browser=brave` picks another than the default; `omaego engine acme chromium`
(or the browser row on the card) moves an ego later, backing up what it held.

`omaego add` prints those next steps for you. Nothing else on the machine shares
that ego's cookies, extensions or sync account.

To lift an existing Chrome-internal profile out into its own ego (keeping its
history, bookmarks and logins), quit Chrome fully and:

```bash
omaego import google-chrome          # lists what is inside
omaego import google-chrome "Acme"   # copies it out; the original stays as a rollback
```

## How a link is routed

1. **A rule in `~/.config/omaego/rules.toml`** → that ego, forced.
2. **A URL that names an account** — `acme.sharepoint.com`,
   `acme.atlassian.net`, `dev.azure.com/acme` — belongs to an ego rather than
   to a desktop, so omaego **asks** whose it is, then offers to remember it.
   Enter accepts "Always open … in Acme" and writes the rule; "Just this once"
   does not. The service list is built in; add suffixes of your own, one per
   line, to `~/.config/omaego/account-hosts`. `OMAEGO_NO_ASK=1` turns it off.
3. **The browser window you clicked the link in** → the same ego, as a tab.
   Following a link never changes who you are.
4. **The ego whose home this workspace is** (`omaego home acme here`) → a new
   window of that ego, on this workspace. Ahead of step 5 on purpose: a home
   desktop is a decision, an open window is only where something was left.
5. **A browser window of some ego already on this workspace** → reuse it,
   as a tab. If the workspace holds several egos, the one whose window comes
   **first in the tiling** wins — no prompt.
6. **Otherwise** → ask, with a picker of your egos, this workspace's own ego
   first.

Whatever the answer, the link opens **here**: on the workspace it was clicked
on. A new window that Chrome drags to another workspace — it raises its own
last-used window before opening a new one — is moved back.

A web-app window (Teams, Outlook, Chat) counts for step 5 as a *hint* about
which ego is here, but never receives the link: Chrome cannot put a tab in an
`--app` window and silently opens a whole new browser window instead.

**Super+Shift+B** asks the same question without a URL: it focuses the browser
already on this workspace, else starts the one whose home it is, else asks. Only
when nothing answers does the fallback ego get it. Pressed while that browser is
*already the focused window* it has nothing left to do, so the second press is
the one that means "a different ego": it asks, and picking the ego already in
front opens a second window of it.

```toml
[[rule]]
url = "https://bitbucket.org/acme/*"        # glob; '*' spans anything
profile = "Work"

[[rule]]                                     # Zoom: rewrite, and open as an app window
url = "https://*zoom.us/j/*"
rewrite = ["^https?://[^/]*zoom\\.us/j/(\\d+)([?#].*)?$", "https://app.zoom.us/wc/join/\\1\\2"]
app = true
```

Keys: `url` (glob) or `match` (host, or `re:` for a regex) · `profile` ·
`rewrite` · `app` · `source`. First match wins. A rule without `profile` still
goes through workspace/picker resolution.

## Why one data dir per ego

Chrome runs **one process per `--user-data-dir`**, and a launch naming a data dir
that is already running is handed to that process over the singleton socket. So
two Chrome-internal profiles inside one data dir are indistinguishable from
outside — same window class, same title, and `--class` is dropped. Verified on
Chrome 152 and Chromium 151:

```
chrome --profile-directory=Default / "Profile 1"
   →  BOTH class 'google-chrome', both titled 'about:blank - Google Chrome'
```

Separate data dirs are the only arrangement where the outside world can tell
which identity a window belongs to. The cost is no in-browser profile switcher
between egos; the gain is that each ego syncs to its own Google account.

A window is **titled** after its ego too: omaego launches browser windows with
Chrome's `--window-name`, so one says `Chrome Acme` where it would have said
`Inbox - Google Chrome`. Hyprland draws no titlebar, so a window's title is what
a groupbar tab shows, and two egos grouped together were two identical strings.
The name holds for that window's life, through navigation and new tabs, and it
replaces the page title rather than joining it: everything that shows a title -
the groupbar, the bar, alt-tab - says the ego instead of the page. Web apps keep
their own title (`Slack`, not `Chrome Work`): an `--app` window ignores the flag,
and its page title is what names it. A window the browser opens by itself, from
Ctrl+N or a link in a web app, is titled Chrome's way - omaego never saw that
command line.

Inside its data dir, each ego's profile directory is named after the ego rather
than left at Chrome's `Default` — because a web app's window is classed
`chrome-<host><path>-<ProfileDir>`, and that directory is the only thing of ours
in it. Egos that all keep their profile in `Default` open the same URL as the
same window, and the launcher, the dock and the titlebars then cannot tell one
ego's Calendar from another's. New egos are named from the start; a machine set
up before this runs `omaego restructure` once, with those browsers closed.

A window's ego is resolved from its process's `--user-data-dir`, not its class —
see `docs/gotchas.md`, which is the part worth reading before changing anything.

## Install

Everything at once is the pinned chain under [Get started](#get-started).

Or packaged, which pins the released tarball by checksum:

```bash
cd omaego/packaging && makepkg -si && omaego setup
```

The widget alone, if you already have the CLI:

```bash
omarchy plugin add https://github.com/lcorneliussen/omaego-bar.git --enable
omarchy restart shell
```

To run from a checkout instead, `./install.sh` symlinks `bin/` into
`~/.local/bin` and does the same wiring.

### Versions and updates

`omaego version` says which release you run; the panel shows it under Sync.
A release is a tag on GitHub, made by the release workflow from the version in
the code. A checkout is a local build of the next release and says so, with
its time: `0.8.2-local.202612121130`.

omaego updates itself. Hourly, the background tick asks GitHub for the newest
release tag (`git ls-remote`, tag names only - nothing about your machine),
downloads a newer one into `~/.local/share/omaego/releases/<version>` and runs
that release's `install.sh`, which points the binaries there; the bar widget
is updated with it. A local build counts as the release it was built on, so
the next release replaces it too; `./install.sh` in the checkout makes it the
local build again. `omaego update` does the same at once.
`OMAEGO_NO_AUTO_UPDATE=1` stops the tick from updating, and
`OMAEGO_NO_UPDATE_CHECK=1` stops asking GitHub at all. A packaged install is
left to the package manager.

Idempotent, and backs up anything it replaces. It links `bin/` into
`~/.local/bin`, migrates `~/.config/urlrouter/rules.toml` if present, installs
the `chromium.desktop` shim, registers omaego as the default browser, and
relinks native-messaging hosts into every ego.

On Chromium, `omaego setup` also lets it sign in to Google accounts. Arch's
Chromium has no Google API keys, so out of the box it cannot. Setup runs
Omarchy's `omarchy-install-chromium-google-account`, which adds Chrome's OAuth
client to `~/.config/chromium-flags.conf`. That file is read by every Chromium
launch, so it is one switch for the whole device, and every Chromium ego made
later gets it too. It is optional:

```bash
omaego setup --no-google-signin   # remove the flags, and keep them off on this device
omaego setup --google-signin      # turn it back on
```

A profile can still have sign-in switched off in its own settings, which the
flags do not override. `omaego setup` and `omaego add --existing` say so when
one does: turn on **Allow Chromium sign-in** under Settings → You and Google →
Sync and Google services.

Egos run in **omarchy's default browser** — whatever `omarchy default browser`
said when omaego took over, remembered in `~/.config/omaego/engine`. Chrome,
Chromium, Brave and Edge can be the engine; Firefox cannot (no
`--user-data-dir`, `--class` or `--app`). `omaego engine` shows which it is. To
move to another, run `omarchy default browser <x>` and then `omaego setup`.
That changes where new egos go; an existing ego stays in its browser until you
move it with `omaego engine <ego> <browser>` (or the browser row on its card).
Between Chrome and Chromium a move keeps the ego signed in: cookies, saved
passwords and the browser's own Google sign-in come along, because omaego
hands the new browser the old one's keyring key, or encrypts each value again
where the new browser already has a key of its own. Other browsers need you to
sign in again. `urlrouter` and `chrome-webapp`
stay as compatibility symlinks so launchers written against the old names keep
working — `omaego-webapp` still accepts `--profile=` as well as `--ego=`.

The binaries are symlinks **into the repo**, so do not delete the checkout.

## Web apps, pinned to an ego

```bash
omaego app list                           # the catalogue
omaego app add work teams outlook         # -> "Teams Work", "Outlook Work"
omaego app add personal gmail gcal gchat
omaego app add work --url https://jira.acme.io      # name offered: "Jira"
omaego app add work --name "Acme Wiki"              # asks for the URL
omaego app add work --url wiki.example.com --name Wiki --icon ./wiki.png
omaego app probe work wiki.example.com    # name ideas and the site's icon, as JSON
omaego app edit work "Outlook Work" --name Mail --icon ./mail.png
omaego app remove work outlook            # by name or key; none given: pick one
```

Each app becomes its own window, signed into that ego, with a real icon. The
launcher name is `{app} {ego}` by default (`OMAEGO_APP_NAME` to change it), so
typing "teams" in the launcher finds every tenant's Teams at once. The ego is
appended for you — the panel's form shows the whole name as you type it — and a
name that already carries the ego is left as it is, so "Acme Wiki" never
becomes "Acme Wiki Acme".

Icons are normalised on the way in: sites serve JPEGs under a `.png` name and
64px favicons into the 256px directory, both of which look wrong on a dark bar.

`--rule` additionally routes that host to the ego — offered only for hosts one
ego can plausibly own outright. **Teams, Outlook, Gmail and Meet deliberately
have no rule**: several egos share those hosts, so a rule would send a
customer's link to the wrong identity.

Under the hood this is `omarchy webapp install` with its fourth argument, the
only one that keeps a whole command line — `omarchy-launch-webapp` otherwise
truncates `Exec=` to its first token, which is why the ego must be chosen inside
a wrapper script.

## Learning routes from use

Every routed link is recorded with which ego took it and why (`rule`,
`focused`, `home`, `workspace`, `picked`). `omaego learn` reads that back and proposes rules for
hosts that consistently went to one ego:

```
omaego learn            # suggestions you can paste
omaego learn --agent    # let the default omarchy agent suggest and add rules
```

**Suggest rules** in the panel does the second. The agent gets those routes,
your rules, and what each ego's browser has visited in the last 90 days, as
hosts and visit counts. Hosts shared by many orgs (GitHub, GitLab, Bitbucket,
Azure DevOps) are counted per org, such as `github.com/acme`. A host several
egos use gets its first path segments too, when they tell the egos apart
(`example.com/acme`), but only ones that read like a name, recur in at least
three different URLs, and mostly belong to one ego. Anything that looks like an
ID or a token is left out. It gets no full URLs, page titles or query strings,
and none of the sign-in pages or local addresses no rule could use. It suggests rules grouped by ego, with the
evidence and the ambiguous ones apart, and asks which to add. It runs
`omaego rule add` only for the ones you approve, and asks before reading more
of a browser's history. `omaego learn --agent --print` shows exactly what it
would be given.

A host-wide suggestion is withheld when a rule already pins part of that host —
`bitbucket.org/<customer>/*` existing means `bitbucket.org/*` would quietly
swallow every other customer on the same host.

**What is stored:** host and the first two path segments only, in
`~/.local/state/omaego/routes.jsonl`. Enough to propose
`https://git.example.com/acme/*`, short of recording what you read. Query
strings and fragments are dropped — they carry tokens. Delete the file to
forget; `OMAEGO_NO_ROUTE_LOG=1` never writes it.

## Your egos in a private repo

Make `~/.config/omaego` a git repo with a private remote, and every device can
share the same egos, rules and web apps. Click **Keep your egos and rules in a
private repo…** at the bottom of the panel, or:

```bash
omaego sync --remote https://github.com/you/myomaego.git
```

What is synced: `rules.toml`, `account-hosts`, and `egos.toml` (each ego's name
and colour, the accounts it signs in with if you keep any, its web apps, and
the sessions and gateways pinned to it), plus each app's unbadged icon under
`icons/`.

**Accounts are optional.** An ego works the same without them. When it has
some, a device setting that ego up is told which one to sign in with. Google
accounts are read from the browser on each sync. Anything else, such as a
Microsoft account, you note yourself:

```bash
omaego account                                  # every ego and its accounts
omaego account add acme you@acme.example         # also for egos not on this device
omaego account remove acme you@acme.example
```

A sync adds the accounts a browser is signed in to, and never drops one
because a device is signed out. Removing one is always `omaego account
remove`. `OMAEGO_NO_ACCOUNTS=1` stops omaego from reading the browser at all,
so `egos.toml` only holds the accounts you add.

What stays on the device: the browser data itself (logins, cookies, history),
which browser each ego runs in (Chrome on one machine, Chromium on another),
the fallback ego, and the remembered default browser (`engine`, git-ignored).

**Each device opts in to each ego.** An ego from the repo that this device has
not set up shows as a faded card, "in your repo, not on this device", with its
apps and rules. **Set up here** creates it, in this device's default browser and
with the repo's colour, and opens it so you can sign in. From then on it syncs
like any other ego. `omaego add <name>` does the same from a terminal.

Its web apps are not installed up front. They show **blurred** on its card, and
the first click installs one, with its icon from the repo, and opens it.
Removing a blurred app drops it from the repo.

Syncing runs by itself. `install.sh` sets up a user timer (systemd, or launchd
on a Mac) that runs `omaego tick` every two minutes: when this device or the
remote has something new, it syncs; otherwise it does nothing. `omaego service
remove` turns it off. Nothing in it ever prompts: git gets no password prompt
and, without a terminal, ssh gets no agent - so 1Password is never asked from
the background. A GitHub remote over ssh is moved to https when `gh` is signed
in, and fetched with gh's credentials.

Until the next tick, the bar shows the difference next to the ego names: `↑2`
for changes here, `↓1` for changes from another device, or both. Clicking it
syncs at once. The panel's **Sync** row says the same in words ("2 changes
here", "1 change to pull").
A sync, from the tick, a click or `omaego sync`, does this:

1. It writes what this device changed into `egos.toml` and `icons/`. A change
   is measured against the file as this device last applied it, so a change
   another device made, and this one has not applied yet, is never mistaken
   for an edit here and undone.
2. It commits what changed, with a message read off the diff itself - "Acme:
   add Teams; route https://github.com/acme/* -> Acme", and the whole list in
   the body. The same change always writes the same message.
3. It rebases onto the remote, pushes, and runs `omaego apply --prune` so this
   device matches what came back.
4. Last it exports again and commits whatever that rewrites. `egos.toml` is
   generated, so a merge that disagrees with what omaego writes has to give
   way - otherwise that one line comes back as a change on every device, after
   every sync, for ever. Then it checks: a sync that does not end `clean` says
   which file is still pending instead of claiming success.

`egos.toml` is merged as data, not as lines: ego by ego, app by app, field by
field. Two devices adding apps or remotes next to each other is no conflict,
and a field both changed takes the newer change. Icons both added keep the
one already in the repo.

None of that needs judgement, so none of it asks anyone. **One thing can**:
an edit git still cannot merge - `rules.toml`, say, which you write by hand.
git stops the rebase there, and that - only that - goes to the **default
omarchy agent**, in a
terminal, with the rebase left where it stopped. It resolves, asks you when
both sides are real, continues the rebase and runs `omaego sync` again for the
deterministic rest. Until it is resolved, every sync hands the same conflict
back and writes nothing over it. With no agent configured, the conflict is
yours to resolve in `~/.config/omaego`, and `omaego sync` finishes it.

The order in `egos.toml` is the order on the panel, on every device: the
cards, and each card's apps and remotes. Drag a card by its name, or an app or
remote row, to rearrange them (or move the blocks in the file). A new ego, app
or remote goes last until you move it.

An app is the same app on every device when its ego and URL match. Renaming,
re-icon-ing and removing it carry over. Removing an *ego* does not, because a
sync never deletes browser data. An edit to `egos.toml` by hand stands: the
next sync applies it here and pushes it, because this device did not change
those fields itself. `omaego apply` applies it at once.

```bash
omaego sync --status [--fetch]   # drift, read-only: clean, local, behind, diverged
omaego sync --export             # write this device into the repo, nothing else
omaego apply [--prune]           # make this device's egos match egos.toml
omaego app open acme Teams       # launch, installing a declared app first
```

Every write of `egos.toml` stamps the omaego version that made it
(`omaego = "0.5.0"` at the top). A device whose omaego is older than that
still pulls and applies your egos, but writes nothing back - no export, no
commit, no edit of the file - since it may not know fields the newer one
added and would drop them. The panel says so, and the next sync after you
update goes through as usual.

## Sessions and gateways on your machines

A herdr session, a herdr-core session, a Rex session, any TUI, or an agent's
web gateway runs on one machine.
omaego lets you pin it to an ego, so it sits on that ego's card next to its web
apps, in the launcher as "herdr compose Work" with herdr's icon and the ego's
badge, and syncs through your
egos repo like everything else. Keep things apart the way you keep egos apart:
each herdr session and each gateway is its own entry, never one shared session
for everything.

omaego knows which machine it is on (its Tailscale name, or the hostname
without Tailscale), so one entry opens the right way on every device:

| kind | On the machine it runs on | From any other machine |
|---|---|---|
| `herdr` session | `herdr --session <name>` | `herdr --remote <machine> --session <name>` |
| `hc`: a herdr-core session, in a terminal | `HC_SESSION=<name> hc` | the same, in a login shell over `ssh -t` |
| `herdr-app`: the same core, as the herdr window | `herdr-app`, its own window | the window opens here, with a space bound to that machine |
| `rex`: a Rex session | the client, on the local Rex server | the client, on `ssh://<machine>` |
| `tui` | the command, in a login shell | `ssh -t <machine>`, the command in a login shell there |
| `web`: a gateway | `http://127.0.0.1:<port>` as a web app of the ego | that machine's Tailscale serve URL if it serves the port, else an ssh tunnel to its `127.0.0.1:<port>` |

The two herdr generations are both here and stay apart. `herdr` is the
standalone TUI with sessions of its own. `hc` and `herdr-app` are two
surfaces on **herdr-core**, which owns the terminals and keeps them running
whether or not anything is watching: `hc` is its TUI in a terminal,
`herdr-app` its window. Pinning the same session both ways is fine - they are
two views of the one thing.

**Rex** has no Linux client of its own yet, so omaego opens a rex remote with
`omarex` (Omarchy's package of the same name), a native client for the same
server. The pin is the session, not the client: when Rex ships one, name it in
`REX_CLIENTS` - or give that one remote its client after `--` - and every
pinned Rex session opens in it. The client runs here and reaches the machine's
Rex server over ssh itself, so nothing is tunnelled and nothing is installed
there but the server you already run.

TUIs run under `omaego-remote`. When the connection drops, it does not leave
a dead terminal: it says so, waits with backoff (and for the machine to answer
again), and reattaches. A clean exit, such as detaching from herdr, closes it.
The terminal's window class is `TUI.omaego.<ego>.<name>`, so the bar and the
panel's outlines count it as that ego's window.

Its **title** is the remote and the machine — `api @box` — and it stays
that. Hyprland draws no titlebar, so the title is what a groupbar shows, and on
a tabbed stack of terminals it is the only thing that tells them apart. herdr
names its windows `{hostname}: {workspace}`, resolved on the server, so every
session reached over ssh comes out named after the far host and two of them look
identical. `omaego-title` runs the TUI on a pty of its own and rewrites the
title sequences coming back; nothing else in the stream is touched.

The kinds that bring a window of their own - `herdr-app`, `rex` - have no
terminal and no wrapper: they run here and talk to the machine themselves, and
a second click raises the window they already opened. Their class is
`omaego.<ego>.<name>`, which the bar and the outlines read the same way, but
which the window rules written for `TUI.*` leave alone. A herdr window gets
its own home under `~/.local/state/omaego/herdr-app/<ego>-<name>` - its
settings, layout, mods and control socket - which is what makes each pinned
remote one window rather than another tab in somebody else's. Unpinning leaves
that home alone, so the window comes back as you left it; delete the directory
if you want it gone. Pinned to a
machine that is not this one, the window asks herdr-core to add that machine
(`hc machine add`, once) and opens one space bound to it; the terminals run,
and stay, in that machine's core.

A gateway tunnel always uses the same local port for the same machine and
port, so the gateway's origin, and the login it stores, stay the same. The
tunnel reconnects by itself and closes after ten idle minutes. Nothing new is
exposed on the tailnet.

Every ssh omaego makes to a machine shares one connection: the probe, the
terminal it opens and the gateway tunnel ride the same master. On a machine
whose key wants approving per signature — 1Password's agent, `ssh-add -c`, a
FIDO key — that is one approval instead of one per connection, and the panel
warms the masters when it opens, so the approval comes up with nothing waiting
on it rather than from inside a menu, which the dialog would dismiss.
`omaego remote warm` does it by hand, and is the answer if a machine has
dropped out of **Add session or gateway**. If your `~/.ssh/config` already sets
`ControlMaster`, omaego uses your master and adds nothing of its own.

**Add session or gateway** on a card looks at your machines that are online
and offers what they have: their herdr sessions by name, their herdr-core
sessions (as a **window** and as a **TUI**), **Rex** where a Rex server runs,
a new session of either kind, any TUI over ssh, and an OpenClaw (18789) or
Hermes (9119) gateway answering on its default port. An agent is offered both ways: **web** opens its gateway's
control UI as a web app of the ego, **TUI** runs `openclaw tui` or
`hermes --tui` on its machine. Offline machines' entries stay on the card,
faded.

Each entry gets the tool's own icon (herdr's, the herdr app's, your Rex
client's, OpenClaw's, Hermes', or your terminal's for any other TUI) with the
ego's badge, on the card and in the
launcher. The machine is in the launcher entry's keywords, so typing it finds
the entry too.

```bash
omaego remote machines                         # this machine and your tailnet
omaego remote add work herdr box compose       # a herdr session on "box"
omaego remote add work hc box compose          # a herdr-core session, in a terminal
omaego remote add work herdr-app box compose   # the same session, as the herdr window
omaego remote add work rex box "T3 Code"       # a Rex session on "box"
omaego remote add work web box 18789           # its OpenClaw gateway
omaego remote add work tui box -- openclaw tui  # its OpenClaw, as a TUI
omaego remote add acme tui box --name btop -- btop
omaego remote list                             # every remote, and where it is
omaego remote open work "herdr compose"
omaego remote remove work "herdr compose"
omaego remote warm                             # open the ssh master to each machine
```

In `egos.toml` a remote is one table under its ego:

```toml
[[ego.remote]]
name = "herdr compose"
kind = "herdr"            # herdr | hc | herdr-app | rex | tui | web
machine = "box"           # its tailnet name; `ssh = "user@host"` overrides the target
session = "compose"
```

Gateways also take `port`, `path` and a fixed `url`; TUIs take `command`, and
so does a `rex` remote whose client is not one omaego knows. A `herdr-app`
remote takes `folder`, where its space on another machine starts.

A machine running an older omaego ignores a kind it has never heard of - the
remote is simply not on its cards - and, being older than the version in the
file, writes nothing back, so nothing is dropped. Update it and the remote
appears.

## Agents in your signed-in egos

`omaego browse` sets up a browser signed in as one ego and hands it to an
agent's own browser tool - chrome-devtools-mcp, Playwright, Puppeteer - which
it knows far better than any command set omaego could invent. omaego does the
part only it can: it picks the ego, copies its profile (a reflink on btrfs:
instant, no space until it changes) so your own windows are never touched,
and runs the ego's browser on the copy, headless, with Chrome's DevTools
protocol on 127.0.0.1. Several agents can work in one ego at once, each in its
own copy; `stop` deletes it.

```bash
omaego browse start acme https://portal.acme.example.com
#   acme-1
#   DevTools: http://127.0.0.1:9222
#   chrome-devtools-mcp: npx -y chrome-devtools-mcp@latest --browserUrl=http://127.0.0.1:9222
#   Playwright: chromium.connectOverCDP('http://127.0.0.1:9222')
omaego browse stop acme-1
```

The first session is always on port 9222, so a chrome-devtools-mcp set up
once with `--browserUrl=http://127.0.0.1:9222` finds it; more sessions take
9223 and up. A URL alone picks the ego your rules name. `start` refuses when
nothing on the machine can attach, and says how to install chrome-devtools-mcp
or Playwright (`omaego browse tools`). Extensions are left out of the copy, so
a password manager never fills anything in an agent's session; an ego that is
signed out stays signed out until you sign in yourself.

**From a Mac.** The browser and the profile stay on the Omarchy machine:
`omaego browse start acme --on <machine>` starts it there over ssh and
forwards its port to the Mac through the shared connection, so the address it
prints - `http://127.0.0.1:9222` - works on the Mac, and the agent's tools
attach as if the browser were local. The Mac needs a checkout with `bin/omaego`
on its PATH and Python 3.11 or newer (`OMAEGO_BROWSE_ON=<machine>` saves the
`--on`).

`omaego skill install` links the **omaego-browse** skill into
`~/.claude/skills`, `~/.codex/skills` and `~/.agents/skills` where they exist
(`install.sh` and `omaego setup` do it for you; `omaego skill` shows where it
is, `omaego skill remove` takes it out). It tells an agent how to pick the
ego, attach, delegate one sub-agent per ego, ask before anything that sends,
buys or deletes, and never to sign in itself.

Two things to know: Chrome writes new cookies to disk about every 30 seconds,
so a copy started right after you signed in can miss that sign-in; and a few
sites rotate a session token when it is used, which can sign out your own
window after an agent used the copy.

## The bar widget

The label shows the ego owning the current workspace, dimmed when there is none
and in the urgent colour when a workspace has gone **mixed** (more than one ego),
which is usually worth noticing.

Clicking opens a panel with **one column per ego**. Egos on this desktop are
tinted. Each column shows the ego (click to open its browser here; hovering
outlines its windows), its web apps (click to launch), the hosts that always
open in it, and `+ Add app` / `+ Add rule`. Hover a rule to reveal its ✕. The last
column, **New ego**, runs `omaego new`: name it in the menu, and its window
opens so you can sign in. Rules that name no ego, such as the Zoom rewrites, are
listed underneath.

`+ Add app` turns the panel into one search for that ego: the catalogue with its
icons, filtered as you type. A pasted URL finds the catalogue app on that host.
Apps the ego already has are listed dimmed, so you do not add a duplicate.
Below the matches there is always a **Custom app** row, labelled by what you
typed: **Custom app from wiki.example.com** for a URL, **Custom app “Jira”** for
a name. Enter takes the highlighted row and nothing else. A single match is
never added by itself.

The Custom row opens one form with what you typed already filled in: URL, name
(suggestions from the URL are one click), and the icon found at the site, shown
before anything is installed. Paste an image URL to override it, or let the
default omarchy agent find a better one. Enter creates. Esc steps back, and on
the search it clears the text before it leaves. Naming an ego or a rule still
goes through the desktop menu.

Hover an app on its card for its **edit** and **remove** buttons. Remove takes
the launcher and its icons, nothing else of the ego. Edit opens the same form
for that app, with its URL fixed. Rename it, paste an image URL to replace its icon, or let the agent
find a better one. The form's Remove asks once more before it removes the app.

From a keybinding or the launcher, `omaego app pick <ego>` is the same search in
the desktop menu. Enter on a row adds it, and nothing is ever picked for you.
**Custom app…** asks for a URL or a name: a URL asks for a name next, a name
asks for its URL. With walker as the menu, text that matches no row does the
same on Enter. Esc adds nothing.

Every ego has a colour. Names in the bar carry it, the panel shows it as a chip,
and **while the panel is open every ego's windows are outlined in that colour** —
so the mapping between a name and the tiles on screen is readable at a glance.
Override one with a `.ego-color` file (`rrggbb`) in the ego's directory.

It gets everything from one `omaego panel` call, and never logs its polling.

**After enabling or moving the widget, run `omarchy restart shell`** — a hot
reload will not re-instantiate it in a new bar section, and it simply will not
appear, with nothing in the logs to say so.

**If you build on this:** a third-party bar widget's QML file *must* be named
`BarWidget.qml`. Any other name fails with Qt's "File name case mismatch",
which points nowhere near the cause. First-party widgets use other names only
because they live inside the shell's own module tree.

## Requires

Omarchy (tested 4.0.2 → 4.0.4), Hyprland, a Chromium-family browser as
omarchy's default, and Python 3.11+ for `tomllib`. The picker and prompts use
the menu the desktop already has: Omarchy 4's own (`omarchy-menu-select`), or
`walker` on Omarchy 3. `./install.sh` and `omaego setup` say which one they
found, or that neither is there. Tested
with Chrome and Chromium; Brave and Edge are wired up but untested. Arch's
Chromium cannot sign in to Google accounts on its own. `omaego setup` turns that
on unless you opt out (see [Install](#install)). Use Chrome if each ego should
sync to its own account for certain.

## Regenerating the screenshots

`scripts/readme-media.sh` rebuilds everything in `docs/media/` by driving a
contained Omarchy desktop ([omabox](https://github.com/omacom-io/omabox)) seeded
with the invented egos Acme, Personal and Work. Every page shown is a local
mock under `example.com`, so a published image can never contain a real
identity, customer or account. Rerun it after a UI change:

```bash
OMAEGO_BAR=../omaego-bar scripts/readme-media.sh
```

## Origin

Built over 2026-09-04…09 and documented in two tries, which remain the long-form
record:

- `~/Work/tries/2026-10-01-urlrouter-chrome-profile-routing` — how and why it was
  built, and every trap hit on the way.
- `~/Work/tries/2026-09-24-chrome-profiles` — adding Outlook per-tenant egos, and
  the Google visitor-session wall.
