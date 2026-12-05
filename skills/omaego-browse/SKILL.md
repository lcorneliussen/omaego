---
name: omaego-browse
description: Get a browser signed in as one of the user's identities (egos) - to read a ticket, check an invoice, fill in a form, look something up in a customer's portal - without touching the user's own windows, then drive it with your usual browser tool (chrome-devtools-mcp, Playwright). `omaego browse` copies the ego's profile, starts its browser on the copy and hands you a DevTools address; with --on it does that on an Omarchy machine over the tailnet and forwards the address to this one. Use for any task that needs the user's logged-in web sessions, and to delegate work per ego to sub-agents. Not for passwords or signing in: omaego only hands over sessions that already exist.
---

# A browser signed in as one of the user's egos

The user keeps work, private and customer contexts apart in **egos**: one
browser profile each, with its own logins (egos like Acme, Personal, Work).
`omaego browse` gives you a browser signed in as one ego, as a DevTools
address you attach your own browser tool to. It runs on a **copy** of the
ego's profile, headless, so the user's own windows are never touched and
several agents can work in the same ego at once. omaego does not drive pages;
your tool does.

## 1. Where the egos are

`omaego list` shows egos: they are on this machine. On a Mac (or wherever it
shows none) they live on an Omarchy machine: `--on <machine>`, or the one the
user set in `OMAEGO_BROWSE_ON`. Ask the user if neither is known. The address
you get is forwarded to this machine either way.

## 2. Which ego

- A URL alone picks the ego the user's rules name: `omaego browse start https://acme.example.com/tickets`.
- Otherwise name it: `omaego browse start acme https://…`. `omaego list` shows
  each ego with the accounts it signs in as.
- If no rule matches and the task does not say, ask. Never guess between
  customer egos: a page opened in the wrong ego is a session leak.

## 3. Start, attach, stop

```bash
omaego browse start acme https://portal.acme.example.com
#   acme-1
#   DevTools: http://127.0.0.1:9222
omaego browse stop acme-1        # always, when done - also on failure
```

Attach with the browser tool you have:

- **chrome-devtools-mcp**: its server is set up with
  `--browserUrl=http://127.0.0.1:9222`; the first session is always there.
  For a second session at the same time (9223, …) use Playwright, or a
  sub-agent whose chrome-devtools-mcp points at that port.
- **Playwright**: `chromium.connectOverCDP('http://127.0.0.1:9222')`, then
  `browser.contexts()[0].pages()[0]` is the tab omaego opened. Closing the
  connection does not close the browser; `omaego browse stop` does.
- **Puppeteer**: `puppeteer.connect({browserURL: 'http://127.0.0.1:9222'})`.

`start` refuses when nothing here can attach, and says how to install
chrome-devtools-mcp or Playwright; `omaego browse tools` shows what is there.
Tell the user rather than installing tools into their agent yourself.

`omaego browse list` shows the sessions still running, with their addresses.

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
  `--visible` opens one, on the machine the browser runs on. On the user's own
  desktop, ask first.
- `omaego browse help` lists every command.
