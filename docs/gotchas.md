# Gotchas

Everything here silently did the wrong thing at least once while omaego was
built. Read before changing launch or window-identification code.

Found against Chromium 151 / Chrome 152 · omarchy 4.0.2; re-checked on
Chrome 154 / omarchy 4.0.4, where the two omarchy bugs below **still stand**.

## Chrome

| Thing | Reality |
|---|---|
| `--class` on a launch that gets forwarded | **Dropped.** The *first* launcher of a data dir fixes the class of every browser window that instance ever opens. `omaego-webapp` passes `--class` for exactly this reason: web apps often start an ego at login, and without it that ego's later browser windows come out as anonymous `google-chrome`. |
| Identify a window's ego | Read `--user-data-dir` from `/proc/<pid>/cmdline`. **Chrome rewrites its own argv, so that file is SPACE separated, not NUL separated** — `tr '\0' '\n'` then matching `^--user-data-dir=` finds nothing, for every window, and looks like "no ego owns this". |
| Web-app window class | `chrome-<host><path>-<ProfileDir>`. A URL with a path gives `chrome-outlook.office.com__mail_-Default`, which does **not** match a `^chrome-.+__-` shape test. Detect app windows **by elimination** (any `chrome-*` class that is not a known ego class), or Outlook/Teams get treated as ordinary browser windows. |
| Opening a link in an `--app` window | Impossible. Chrome silently opens a **new browser window** instead. Hence web apps are a hint, never a reuse target. |
| Focus before launching | Chrome drops the tab into whichever window of that ego it last considered active, possibly on another desktop. Focus the target first — and **wait for the compositor to confirm it**: `hyprctl dispatch` returns when the dispatch is queued, and launching milliseconds later races the activation. |
| Chrome opens `--app=` in its **last-used profile** | Pin the ego explicitly or a web app lands wherever you last were. |
| Links clicked **inside** Chrome | Never reach `xdg-open`, so omaego never sees them. Chrome routes them into an existing browser window of the same ego, wherever it lives. Not fixable from outside. |
| Native messaging hosts | Resolved **relative to the user-data-dir**. A new ego sees none of `~/.config/google-chrome/NativeMessagingHosts/`, which silently breaks 1Password desktop unlock and omarchy's copy-url / yt-dlp extensions. `omaego sync` symlinks each manifest in, per *file* — Chrome creates an empty `NativeMessagingHosts` directory itself, so linking the directory fails. **Do not delete `~/.config/google-chrome`**; the symlinks point into it. |
| Arch Chromium | `signin allowed: false` — no Google sync at all. Separate data dirs would be isolated islands. The engine follows omarchy's default browser, so this is a reason to make Chrome that default. |
| A browser that inherits a stripped env | A Chrome launched without `XDG_RUNTIME_DIR` / `WAYLAND_DISPLAY` / `DISPLAY` / `DBUS_SESSION_BUS_ADDRESS` (a web app started at login, a handler spawned without the session exported) still **draws a window**, but reaches neither PipeWire (enumerates no audio devices — a mic is "not found") nor the keyring (cannot decrypt cookies — the ego looks signed out), and nothing says so. `launch()` (`session_env`) and `omaego-webapp` fill any missing var from `systemctl --user show-environment` — which itself needs `XDG_RUNTIME_DIR` set **first** to reach the user manager, so set that before the query, not after. |
| Moving an ego to another browser | Cookies, saved passwords and the browser's own Google token are `v11` values: AES-128-CBC under a key derived from one keyring secret per browser (`secret-tool lookup application chromium` / `chrome`). Copy a data dir to another browser and it is **signed out of everything**, with no error. `carry_logins` gives the new browser the old one's secret when it has none yet (nothing of its own encrypted, so it costs nothing), else decrypts and encrypts each value again with `openssl`. In SQL the prefix test is `substr(col,1,3) = X'763131'`: the column is a BLOB, and a BLOB never equals the text `'v11'`. A browser killed with SIGTERM may not have flushed its cookies; close its windows, and test with persistent cookies. |
| Agent copies of a profile (`omaego browse`) | Chrome refuses `--remote-debugging-port` on its **default** data dir (136+), not on an ego's. A copy of a running ego: its SQLite files are held in exclusive locking mode, so they are read with `immutable=1` through the backup API, and **cookies set in the last ~30 s are not on disk yet**. The copy's cookies decrypt only with the keyring secret, so omaego passes `--password-store=gnome-libsecret` itself rather than trusting the store a headless browser would pick (not tested without it). `DevToolsActivePort` is written only for `--remote-debugging-port=0`; with a fixed port (9222, so a tool configured once finds it) wait for `/json/version` to answer instead. |
| Brave: closing a window | Asks **"Close all tabs?"** whenever the window has more than one tab, so a compositor close leaves the window standing with a dialog in it. omaego sets `brave.enable_window_closing_confirm: false` in a Brave ego's `Preferences` (`seed_prefs`) - only when the key is absent, and only while that ego is not running, since the browser rewrites the file from memory on exit. A Brave ego that was open the whole time gets it on the next `omaego sync` after it is closed. |

## Omarchy

| Thing | Reality |
|---|---|
| `omarchy-launch-webapp` | Whitelists the default browser by `.desktop` name and falls back to **`chromium.desktop`** for anything unrecognised — `omaego.desktop` is not on the list. It also keeps only the **first token** of `Exec=`, discarding every flag, then appends `--app=<url>`. Hence the NoDisplay `chromium.desktop` shim pointing at `omaego-webapp`. **Omarchy 4.6** tries `google-chrome.desktop` first, then `chromium.desktop`, so every browser entry omaego writes starts with `omaego-webapp` - one that ran `omaego launch <ego>` turned X into the ego picker and a browser without the page. |
| Default browser on Omarchy 4.6 | `xdg-settings get default-web-browser` was seen answering `cups.desktop` while `mimeapps.list` said Chrome. Omarchy's launchers read `mimeapps.list` themselves (`omarchy-cmd-default-browser`); omaego asks that first. |
| `omarchy-launch-browser` | Probes the browser with `--help \| grep MOZ_LOG` to detect Firefox, then runs it with **no arguments** for a plain launch and `--incognito` for private. A default-browser handler must survive all three, or `SUPER+SHIFT+B` pops a picker and opens nothing. |
| `omarchy webapp install` 4th arg | Keeps the **whole** command line, unlike `omarchy-launch-webapp`. The only supported way to pin a web app to an ego. |
| Web-app icon fetch | Can return a **JPEG saved with a `.png` extension**, or a 512px file in the 256px directory. Check with `file`. To drop a white background without eating white *inside* the logo, flood-fill from the corner: `-fuzz 8% -fill none -floodfill +0+0 white`. |
| Moving a widget between bar sections — or any edit to it | Needs `omarchy restart shell`. A hot reload reloads plugin *code* only — the widget is never re-instantiated in its new section, so it silently does not render while the log cheerfully reports "Local plugin changed, reloading" and the plugin lists as enabled. Nothing in the logs says anything is wrong. |
| Checking a bar widget works | "Loads without errors" and "is polling its command" are both true of a widget that draws nothing. Screenshot the bar (`grim -g "0,0 900x36"`) and look. |
| Plugins | Six kinds (`bar`, `bar-widget`, `menu`, `overlay`, `panel`, `service`), all QML, with **no install hook** — a plugin cannot place a binary or claim `x-scheme-handler/https`. The CLI therefore cannot be a plugin; only the bar widget can. Symlinks anywhere inside a plugin folder are refused. The widget is its own repo, `omaego-bar`, and `install.sh --with-plugin` adds it through `omarchy plugin add`. |
| Quickshell `Component.onCompleted` in a bar widget | Runs **before** the bar injects `settings`, so anything it starts uses defaults — a bare `omaego` instead of the configured command path. Do start-up work after the first successful probe. |
| Reacting to focus and window changes | Do not poll. `ToplevelManager.activeToplevel` (`Quickshell.Wayland`) updates the instant focus moves, and Hyprland's `onRawEvent` reports `openwindow` / `closewindow` / `movewindow` / `activewindow` / `workspace`; coalesce bursts through a short timer. A web app's `appId` is the app's, not the ego's, so only browser windows match by `appId`. |
| A terminal window with its own class | Omarchy tags terminals **by class** (`default/hypr/apps/terminals.lua`), and SUPER+C / SUPER+V send Ctrl+Insert / Shift+Insert only to tagged windows. Any other class gets Ctrl+C / Ctrl+V: copy interrupts the program. Remote terminals are `TUI.omaego.<ego>.<remote>`, because `TUI.*` is on that list. |
| `omarchy webapp install` with no reachable icon | Exits non-zero with empty stderr and installs nothing. Internal hosts often serve no icon, so retry with a generic one. |
| `omarchy agent prompt` | A chain of execs ending in `setsid uwsm-app`, which hands the terminal to the systemd user manager and **returns success whatever becomes of it** - and the error, if any, goes to the caller's stderr, which a launch from the bar has nobody reading. A `Popen` that did not raise is therefore no evidence that an agent started: a sync claimed "the agent is syncing" for days with no agent anywhere. `run_agent` waits for an `org.omarchy.agent` window to appear instead. |

## Hyprland

| Thing | Reality |
|---|---|
| `set_prop` prop names | snake_case in the Lua API: `rounding`, `border_size`, `active_border_color`, `inactive_border_color`. The classic `bordercolor`/`bordersize` spellings are rejected as "Invalid prop name", and `hyprctl setprop` is gone entirely ("unknown request"). Setting `border_size` also **reflows the tiling and resizes windows** — for an outline, change colour only. |
| Clearing a `set_prop` colour | Only `value = 0` restores the theme's border. `'unset'` and `-1` both answer `ok` and change nothing, so a highlight "cleared" that way stays on the window for good. And colour **only** `inactive_border_color`: setting `active_border_color` too makes a focused window look like any other, which removes Hyprland's own focus marking. |
| Many dispatches | One `hyprctl dispatch` per window per property is a process each, and it lags visibly. `hyprctl --batch "dispatch … ; dispatch …"` accepts the Lua form and runs the lot in ~6ms. |
| Lua dispatch | `hyprctl dispatch closewindow address:0x…` **errors**. Use `hl.dsp.window.close({ window = 'address:0x…' })` and `hl.dsp.focus({ window = 'address:0x…' })`. |
| `hyprctl clients` | Has **no `focused` key** — it is `focusHistoryID`. Compare against `hyprctl activewindow`'s address instead, or the branch never fires. |

## walker

| Thing | Reality |
|---|---|
| `--dmenu` and typed text | Rows are filtered by what is typed. When **no** row is left, Enter returns the typed text (exit 0; checked on walker 2.17). Esc returns nothing with exit 130. So one prompt can be a list and a text field — but text that still fuzzy-matches a row (typing "Mail" with "Gmail" listed) returns that row. Keep an explicit row that opens `--inputonly` for that case. Older walker returned nothing on no match. |
| `-X` / `--selectsingle` | Picks the last remaining row **by itself** while you are still typing. Never use it on a search, where one row left is a filter result and not a choice. |
| `--inputonly` | Shows the input and nothing else, which looks identical to a broken picker. Say in the placeholder what Enter does. |

## herdr and remotes

| Thing | Reality |
|---|---|
| `herdr --remote` on a lost connection | Exits **1** and leaves the terminal at a shell, or closes it. There is no reconnect of its own; `omaego-remote` loops on any non-zero exit and treats 0 (detach, quit) as done. A herdr client killed mid-draw leaves its alternate screen behind until the reattach redraws it. |
| Commands over ssh | `ssh host cmd` runs a non-login shell: `openclaw` in `~/.npm-global/bin`, mise shims, `~/.local/bin` are often not on its PATH. Remote TUIs run as `exec "$SHELL" -lc '<cmd>'`, local ones in `$SHELL -lc` (the bar's environment lacks them too). |
| Probing a machine over ssh | A non-login shell often lacks `~/.local/bin`, so `herdr` is "not found" on a machine that has it. The probe runs in `"$SHELL" -l` with the script on stdin. |
| Tailscale SSH "additional check" | A machine can ask for a login to be approved in the browser before ssh goes through. `BatchMode` does not stop it: ssh prints `To authenticate, visit: https://login.tailscale.com/a/…` on stderr and then **waits**, so a probe looks like a slow timeout and the machine silently drops out. The probe watches stderr for that URL and reports the machine as needing approval. |
| An ssh agent that approves per signature | 1Password's agent, `ssh-add -c`, a FIDO key: **every fresh handshake raises a dialog**, and `BatchMode` does not stop that either. The dialog is an ordinary toplevel window, so it takes the layer-shell menu with it — a probe from inside `remote pick` kills the menu it is feeding, the probe then times out while the human is still approving, and the machine is reported unreachable, for ever, because the connection that would have made a master never finished. Every ssh omaego spawns therefore multiplexes (`ssh_mux`), `omaego remote warm` takes the first signature where no menu is waiting, and a cold probe is given `COLD_PROBE` seconds rather than 12. Machines on Tailscale SSH never show this: tailnet identity means the agent is never asked to sign, so it only bites native sshd — every macOS machine on a tailnet. |
| A user who already multiplexes | `ControlMaster`/`ControlPath` under `Host *` in `~/.ssh/config` is the hand-rolled version of the same fix. Overriding `ControlPath` on the command line would open a **second** master beside theirs, and so ask for a second approval for the one machine. `ssh -G <host>` reports the effective settings with `~` and `%C` already expanded; when they multiplex, omaego adds no options and checks *their* socket (`ssh_master`). |
| Tailscale machine names | `HostName` is not unique: two Macs can both be `macbook-pro`. Use the MagicDNS label (`DNSName`'s first part), which is. |
| Two herdr generations | `herdr` (one binary: client, server and TUI, its own sessions) and **herdr-core** (`hc` runs the terminals, `herdr-app` is the window) are different programs with different session namespaces. `herdr session list` says nothing about `hc` sessions and the other way round. omaego pins them as different kinds for that reason: `herdr`, `hc`, `herdr-app`. |
| Picking a herdr-core session | There is no flag. `HC_SESSION=<name>` is the only way, for `hc` **and** for `herdr-app`, and it is the *local* core's session: a space on another machine runs in that machine's core, on the session fixed when it was registered (`hc machine add … --session`). Unset means `default`. Verified live on herdr-core 0.1.23 / herdr-app 0.1.20. |
| A second herdr window | Not from a second `herdr-app`: with the same `HERDR_APP_HOME` it **raises the one that is open**. One home per window is the only way to have two, and the home holds that window's settings, layout, mods and control socket. `HERDR_APP_ID` sets its Wayland `app_id`; neither is in `herdr-app --help`. |
| Driving a herdr window as it starts | `herdr-app do …` and `ls` answer "the window did not answer" until it is up - about 200 ms, but it is a socket, not a guess. `omaego-herdr-app` polls `herdr-app status` before it makes the space, and makes it only when `ls` shows none by that name: every launcher click runs the same script. |
| `hc` with no arguments | **Is** herdr-core's TUI (a picker over its terminals), not a usage message. omaego runs the first of `HC_TUIS` that the machine has, so a separate `hc-tui` binary would be used the day it exists, here and on the far side of an ssh. |
| Rex on Linux | There is no official client yet. `omarex` speaks to the same server: `--server ssh://<machine>` makes it run `rex __internal dial-stdio` over ssh, so a Rex session on a Mac opens in a window here with nothing tunnelled. `--class` sets the Wayland `app_id` and the session is a positional argument ("T3 Code"), name or id. Without `--server` it wants a local `rex` daemon and starts one. |
| Omarchy menu width | Rows are cut at about 25 characters by default. `omarchy-menu-select … -- --width 560` widens it (`pick(…, width=)`); still put what tells rows apart first ("box: compose", not "herdr compose · box"). |
| Showing a menu while something loads | A second `omarchy-menu-select` while one is open **replaces its rows in place**, and the choice goes to the second caller; the first never returns and has to be terminated. `remote pick` opens a "Looking at your machines…" menu at once this way, since a notification about a slow probe is easily missed. |

## The egos repo

| Thing | Reality |
|---|---|
| `egos.toml` is **generated** | Every `omaego sync` writes it from this machine (`export_repo`), so a value the file holds that omaego would write differently comes back changed on the next status - on every machine, for ever. It bit the account list: @googlemail.com and @gmail.com are one account, and a sync agent resolving a rebase by "what either side added stays" put the second spelling back as fast as the next export dropped it. A resolution that disagrees with omaego loses, and `omaego sync` now settles that itself: after the rebase it applies, exports again and commits whatever that rewrites, so a normalised value is never anyone's to put back. |
| "Always some change" on every machine | The bar's mark counts `export_repo(write=False)`, not `git status` - a machine with a committed, pushed, clean repo still shows a change when its own state disagrees with the file. So the thing to look at is not git but `omaego sync --status`, and the diff it means is what `omaego sync --export` would write. |
| A kind an older omaego has never heard of | `repo_state` keeps only remotes whose `kind` is in `REMOTE_KINDS`, so a machine on an older release simply does not show that remote - no error, no entry. It does not drop it from the file either: being older than the version the file names, it writes nothing back at all. Update the machine and the remote appears. |
| Version skew between machines | The repo is one file written by whatever omaego each machine runs. A machine on an older release writes what its omaego knows, which a newer one then rewrites - the same ping-pong, with no conflict and nothing in the log. Keep the machines on one release before chasing a sync that will not settle. |
| An `egos.toml` that does not parse | `load_declared` answers `{}` for a file it cannot read, and `{}` means "this machine declares nothing" to everything downstream - so an export would cheerfully write the file out again from this machine alone, **deleting every ego this machine has not set up**. Conflict markers are exactly such a file. `export_repo` therefore refuses to write while the file does not parse, and `omaego sync` hands an open rebase back before it writes anything at all. A second sync during a conflict used to wipe both sides of it. |
| A conflict is the only thing an agent is asked | Everything else a sync does is deterministic and done in-process: commit (message read off the diff by `sync_message`), rebase, push, `apply_repo(prune=True)`, export again, verify `clean`. `sync_hand_over` is reached from two places only - an open rebase found at the start, and a rebase that stops. Keep it that way: a step that needs judgement is a step whose rules were not written down. |

## Icons

| Thing | Reality |
|---|---|
| Badging | Always draw the badge from `<icon>.orig.png`, the unbadged original, or a second run stacks a disc on the first. A replacement icon replaces the `.orig` too. |
| Ring-shaped logos | A transparent centre takes on whatever is behind it and reads as a white blob in the launcher. Fill the hole, clipped to the logo's outline. |
| Chrome's own copies | App windows use icons Chrome caches from the site manifest under `Web Applications/Manifest Resources/<id>/Icons/`. The `.desktop` icon drives the launcher only, so the two can differ. |

## Working on this in an agent shell

`pkill -f <pattern>` matches the agent's own command line and kills the shell
(exit 144). Split the literal (`P="oc""-test"`) or kill by explicit PID.
