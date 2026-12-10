# Herdr windows and herdr-core sessions in omaego

Status: **implemented**. Written against `herdr-core-bin 0.1.23`,
`herdr-app-bin 0.1.20` and `omarex 0.1.0`; the behaviours below were verified
live on those versions, not inferred — see
[Verification](#verification-what-was-actually-tested). Keep that check as a
regression test when bumping Herdr.

## The two generations, and three surfaces

omaego pins a *remote* — one thing on one machine — to one ego. Herdr now
answers to two different programs, so there are three kinds:

| kind | What it is | What omaego opens |
|---|---|---|
| `herdr` | the standalone herdr TUI (v0.9.x): one binary, client + server + TUI, its own sessions | a terminal under the `omaego-remote` reconnect wrapper, `herdr --session` here or `herdr --remote <m> --session` from elsewhere |
| `hc` | a **herdr-core** session, in a terminal | the same wrapper, running `HC_SESSION=<s> hc` in a login shell here, or over `ssh -t` there |
| `herdr-app` | the same core, as the desktop window | `bin/omaego-herdr-app`: a window of its own, no terminal, no wrapper |

`herdr-core` (`hc`) owns the terminals and keeps them alive with nothing
watching; `hc` and `herdr-app` are two views of one session, and pinning both
is fine. The names stay apart on a card — `herdr …`, `hc …`, `herdr app …` —
so one ego can hold all three.

Why not call the window kind `hc`: `hc` is the backend you run in a terminal,
and it is a TUI in its own right. `herdr-app` names what is launched.

## The app's axes (all three are real and independent)

| Axis | Mechanism | Scope |
|------|-----------|-------|
| **Window / instance** | `HERDR_APP_HOME=<dir>` | one window — its own `settings.json`, `keys.json`, `layouts/`, `mods/`, control socket. The only way to get a second window: bare `herdr-app` with the same home **raises** the one that is open. omaego gives each pinned remote a home under `~/.local/state/omaego/herdr-app/<ego>-<remote>`. |
| **Session** | `HC_SESSION=<name>` | the core namespace the window's own terminals live in (`~/.local/state/herdr-core/<name>/`). Unset → `default`. The direct analogue of legacy `--session`, and the only way to pick one: there is no flag. |
| **Window identity** | `HERDR_APP_ID=<class>` | Wayland `app_id` / X11 `WM_CLASS` (default `herdr-app`). omaego passes `omaego.<ego>.<remote>` — the GUI prefix, not `TUI.omaego.`, so Omarchy's window rules for terminals leave it alone. |
| **Machine** | `hc machine add` + a space `--machine` | a **space** inside the window, bound to a machine; its terminals run, and stay, in that machine's core. One window can hold spaces on several machines. |

### Local vs remote session — read this

`HC_SESSION` selects the session of the **local** core the window attaches to.
A remote machine's session is fixed when it is registered
(`hc machine add <target> --session <name>`); the window's local `HC_SESSION`
does not reach into a remote core. `omaego-herdr-app` passes the remote's
session both ways, so the two agree.

## What a click runs

`omaego remote open <ego> <remote>` raises the window if its class is already
on screen; otherwise, for `herdr-app`, it execs the helper with the three
variables set:

```sh
HERDR_APP_HOME="$HOME/.local/state/omaego/herdr-app/<ego>-<remote>"  \
HERDR_APP_ID="omaego.<ego>.<remote>"                                 \
HC_SESSION="<session>"                                               \
omaego-herdr-app --label "<name>" [--machine <m> --ssh <target>] [--folder <path>]
```

Every click comes through the helper, so everything it does is idempotent:

1. `herdr-app &` — opens, or raises the window of that home.
2. Poll `herdr-app status` until it answers (~200 ms). `do` and `ls` are
   refused until then.
3. A remote machine only: register it once (`hc machine ls` → `hc machine add
   <target> --name <m> --install --session <s>`), then `herdr-app do space.new
   --name <label> --machine <m> [--folder …]`, and only if `herdr-app ls`
   shows no space by that name — a second click must not add a second space.

## Rex, via omarex

`rex` is the fourth kind, and the first that is not herdr at all. Rex has no
Linux client yet; `omarex` is a native client for the same server, and omaego
opens a rex remote with the first of `REX_CLIENTS` the machine has, so the pin
outlives the stand-in. A remote may also name its own client after `--`.

```sh
omarex --class omaego.<ego>.<remote> --title "<name> @<machine>" \
       [--server ssh://<target>] ["<session>"]
```

`--server ssh://<host>` makes omarex run `rex __internal dial-stdio` on that
host over ssh, so a Rex session on a Mac opens in a window here with nothing
tunnelled and nothing installed there but the Rex server already running.
Without `--server` it talks to the local daemon's socket
(`$XDG_RUNTIME_DIR/rex/server.sock`) and starts one if it can. The session is
a positional argument — a name or an id, `"T3 Code"` — and omitting it leaves
the client on its own session list.

Rex identity is the server's, not the client's: pinning a Rex session to an
ego sorts it onto that card and gives the window the ego's class and badge. It
does not sign the client in as anyone, the way an ego's browser profile does.

## Discovery

The probe (`PROBE`, run in a login shell on each machine) now also reports:

```sh
has hc        # the machine has herdr-core
hc <session>  # one line per directory in ~/.local/state/herdr-core
has rex       # the machine runs a Rex server
```

`machine_offers` turns those into rows: every herdr-core session as a
**window** (where this machine has `herdr-app`) and as a **TUI**, a
**New herdr-core session…** prompt, and **Rex** plus **Rex session…** where a
Rex server answers and a client is installed here.

## Verification (what was actually tested)

On herdr-core 0.1.23 / herdr-app 0.1.20 / omarex 0.1.0, 7 December 2026:

1. `HERDR_APP_HOME=<scratch> HERDR_APP_ID=omaego.probe.herdrapp
   HC_SESSION=omaego-probe herdr-app` → `hyprctl clients` showed
   `class=omaego.probe.herdrapp`; `herdr-app status` answered after ~200 ms;
   `space.new --name omaego-probe` returned ids and `ls` listed the space with
   `"machine": null`; `HC_SESSION=omaego-probe hc ls` showed the window's
   terminal while the `default` session kept its own, untouched. → the three
   variables all do what the table says.
2. `hc` under `script` on a pty drew the herdr-core picker ("+ new · a shell
   here"), so bare `hc` is the TUI.
3. `omaego remote add lars hc lco-ser9 default` + `remote open` → a ghostty
   window classed `TUI.omaego.lars.hc` running
   `omaego-remote … -- bash -lc 'HC_SESSION=default; … exec hc'`, with `hc` in
   its process tree.
4. `omaego remote add lars herdr-app lco-ser9 default` + `remote open` → a
   window classed `omaego.lars.herdr-app` with its own home; opening it again
   raised that window instead of starting a second.
5. `omaego remote add lars rex lco-mbp-26-1 wtc-dogfood` + `remote open` →
   `omarex --class omaego.lars.rex-wtc-dogfood --server ssh://lco-mbp-26-1
   wtc-dogfood` drew the Mac's Rex sessions, in the session named.

Not run live: a `herdr-app` remote on **another** machine, because the first
click registers that machine in this machine's herdr-core (`hc machine add
--install`) and that is not a thing to do to someone's setup while testing.

## Open items / upstream (herdr) requests

- **Launch-time space and machine flags.** `herdr-app --space <name> --machine
  <m> --folder <p>` would remove the launch → poll → `space.new` dance in
  `omaego-herdr-app`. Still worth asking for.
- **A client-side title API.** herdr's socket API has
  `client.window_title.set` and `client.window_title.clear` (protocol 22, in
  `herdr api schema --json`), which looks like the supported way to do what
  `omaego-title` does by rewriting the stream. Neither is in `herdr api
  --help`, and nothing documents how to address one client's socket when
  several windows are open. Worth asking for, and for a `{session}` token in
  `window_title` while we are there.
- **`HC_SESSION` is undocumented.** It works for `hc` and for the app, but it
  is in neither `--help`. Ask herdr to document it rather than leaning on an
  env var that could change.
