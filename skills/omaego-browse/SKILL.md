---
name: omaego-browse
description: Do things on websites where the user is already signed in - read a ticket, check an invoice, fill in a form, look something up in a customer's portal - in the right browser identity (ego), without touching the user's own windows. Uses `omaego browse`, which drives a copy of the ego's profile, on this machine or on an Omarchy machine over the tailnet. Use for any task that needs the user's logged-in web sessions, and to delegate work per ego to sub-agents. Not for passwords or signing in: omaego only hands over sessions that already exist.
---

# Browsing as one of the user's egos

The user keeps work, private and customer contexts apart in **egos**: one
browser profile each, with its own logins (egos like Acme, Personal, Work).
`omaego browse` gives you a browser signed in as one ego. It runs on a **copy**
of that ego's profile, headless, so the user's own windows are never touched
and several agents can work in the same ego at once. The copy is deleted when
you stop the session.

## Where the egos are

Run `omaego list`. Egos listed: they are on this machine, use the commands as
written. On a Mac (or anywhere `omaego list` shows no egos) the egos live on an
Omarchy machine: add `--on <machine>` to `start`, or use the machine the user
set in `OMAEGO_BROWSE_ON`. Ask the user which machine if neither is known. The
session id then comes back as `<machine>/<id>`; pass it on as it is and every
command runs there.

## Which ego

- A URL alone picks the ego the user's rules name: `omaego browse start https://acme.example.com/tickets`.
- Otherwise name it: `omaego browse start acme https://…`. `omaego list` shows
  each ego with the accounts it signs in as.
- If no rule matches and the task does not say, ask. Never guess between
  customer egos: a page opened in the wrong ego is a session leak.

## The loop

```bash
omaego browse start acme https://portal.acme.example.com   # prints the id: acme-1
omaego browse snapshot acme-1      # title, URL, page text, and refs: [e3] button "Save"
omaego browse click acme-1 e3
omaego browse type acme-1 e5 "printer on fire" --submit
omaego browse press acme-1 Enter   # Tab, Escape, ArrowDown, …
omaego browse open acme-1 https://…
omaego browse shot acme-1          # prints a PNG path: read it when the layout matters
omaego browse eval acme-1 'document.querySelectorAll("tr").length'
omaego browse stop acme-1          # always, when done
```

- Take a snapshot after anything that changes the page; refs are only valid
  for the page they were read from. Act on one ref, then look again.
- Prefer the snapshot's text over screenshots: it is smaller and exact.
- `omaego browse list` shows sessions still running, yours or forgotten ones.
  Stop every session you started before you finish, also on failure.

## Delegating

For work in more than one ego, or a long task in one, delegate: one sub-agent
per ego, each starting and stopping its own session. Give it the ego, the
machine (if not this one), the task, and these rules. Have it return the
result as text - never cookies, tokens or session files - so one customer's
data does not end up in another's context.

## Ask before acting

Stop and ask the user, saying exactly what will happen, before anything that
cannot be taken back or that speaks for them: sending a message or an email,
submitting an order or a payment, deleting, publishing, changing account or
security settings, accepting terms, inviting people. Reading, searching,
filtering and drafting (without sending) need no approval.

## When it does not work

- **Signed out in the copy.** Do not sign in, and never ask for or type a
  password. Tell the user which ego and site; they sign in in their own window.
  Chrome writes new cookies to disk about every 30 seconds, so a copy started
  right after a sign-in can miss it: start a new session half a minute later,
  or after the user closed that ego's windows.
- **Logged out in the user's own window afterwards.** A few sites rotate a
  session token on use, so the copy's use can end the original. Tell the user;
  keep sessions on such a site short.
- **A page that needs a real window** (some video, some sign-in widgets):
  `omaego browse start <ego> <url> --visible` opens a window, on the machine
  the browser runs on. On the user's own desktop, ask first.
- Errors name the fix (`take a new snapshot`, `unknown ego`, `not running any
  more`). `omaego browse help` lists every command.
