# Working on omaego

Read `docs/gotchas.md` before touching launch, window-identification, walker or
Hyprland code. This file covers what the code and that doc do not say.

## Two repos

| Repo | Holds |
|---|---|
| `omaego` (this one) | The CLI (`bin/omaego`, `bin/omaego-webapp`), `install.sh`, `packaging/PKGBUILD`. |
| `omaego-bar` (sibling checkout, `../omaego-bar`) | The bar widget and panel: `BarWidget.qml`, `manifest.json`, preview assets, `scripts/demo.sh`. |

The widget lives **only** in `omaego-bar`. There is no `plugin/` here any more;
a copy in both repos drifted once and the wrong one got patched. A widget change
that needs new data usually means a CLI change here (`omaego panel` is what the
widget reads) and a QML change there.

`omaego-bar` is the repo meant for the Omarchy plugin marketplace, which shapes
both:

- It must keep `manifest.json` at its root and ship **no installer**. The
  marketplace scanner marks any repo with one as `installer` / `remote-build`;
  without one it passes clear. The combined installer therefore stays here.
- The README install chain here must pin a **full 40-character SHA** and stay
  one fail-closed `&&` chain, or the scanner reports
  `remote-git-execution-unpinned`.
- A plugin with a companion CLI says so in its description — "powered by the
  omaego CLI" — which is the convention across the marketplace.

## Vocabulary

- **ego** — one identity: a Chrome user-data-dir, its colour, its web apps.
- **egocard** — one ego's card in the bar panel: name, its apps, `+app`, the
  close `x`. When someone says "egocard", they mean that card.
- **pill** — the tint behind an ego's name in the bar when it owns the focused
  window.
- **badge** — the ego-coloured disc stamped bottom right on a web app's icon.

Web apps are named **app first, ego last** ("Outlook Work"), and the ego is
always appended, the fallback ego included.

## omaego arranges nothing on its own

Features that group or place windows (the comms group, anything per-ego
layout) follow three rules:

- No fixed layouts. omaego offers units the user places, such as an ego's comms
  apps as one tabbed group, and commands that act on them. It does not enforce
  where they sit.
- Stay within the ordinary ten workspaces. No per-ego workspace sets, no named
  sub-workspaces.
- Prefer tabs (Hyprland groups) over switching to another workspace, above all
  on small screens.

## Nothing personal in either repo

Both repos are public. No real ego, customer, tenant or host names in code,
comments, docs, tests, commit messages or screenshots — history was rewritten
once to remove some. Use the invented set: egos **Acme / Personal / Work**,
hosts under `example.com`. Published images come from `scripts/demo.sh` in
`omaego-bar`, which seeds exactly those egos in a box, so nothing real can
appear in them. The images in this README come the same way from
`scripts/readme-media.sh`, which also serves every page it shows as a local
mock.

`scripts/install-hooks` makes that a check rather than a habit: a pre-commit,
commit-msg (the message is where one got through once) and pre-push hook run
`scripts/check-private-names`, which reads the identities off *this machine* -
your egos, `egos.toml`, the hosts your rules route, the machines your remotes
live on - and refuses anything that names one. The list is never written down
in the repo, so the check knows your identities without the repo containing
any. Run it once per clone; it also points `../omaego-bar` at the same hooks,
since that repo ships no scripts of its own. `--words` shows what it looks
for, `.git/info/private-names-allow` clears a false positive (one word a line,
never committed), `.git/info/private-names` adds words of your own, and
`--no-verify` is the way past it when you are sure.

## Releasing

Every machine updates itself from GitHub releases, hourly (`omaego tick`), so a
release is how a fix reaches them - not a checkout pulled by hand. Release as
soon as a change is verified to work: push it, then
`gh workflow run release.yml` (and `gh run watch`).

The version lives in the code. master always says the next release, marked
local: `VERSION = "0.8.2-local"`; a checkout runs as
`0.8.2-local.<UTC time>`, which the release replaces. The workflow releases
exactly that version: it drops `-local`, commits and tags `v0.8.2`, publishes
the release, updates the PKGBUILD and the README's pinned install chain, and
bumps master to `0.8.3-local`. Never tag or edit those by hand. For a minor or
major release, set `VERSION` to `0.9.0-local` on master before running it.

## Verifying changes

Anything that opens walker, the panel or a window gets driven in an **omabox**
box, not reasoned about and not run on the real desktop. Several flows here
were reported working without ever being exercised, and were broken.

- The panel launches the CLI detached, with no terminal: stderr goes nowhere
  and a traceback looks like "nothing happened". Run the same command in the
  foreground to see the error, and make every interactive outcome — success
  and failure — raise a notification.
- Every prompt must be gated to the interactive path. `omaego app add --url …
  --name …` has to return at once; an ungated walker prompt blocks a scripted
  call until walker times out.
- Kill stray detached pickers between box runs. They compete for keystrokes and
  produce results that look like code bugs.
- For the bar, look at a screenshot. "Loads without errors" is true of a widget
  that draws nothing.
