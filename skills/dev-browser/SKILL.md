---
name: dev-browser
description: "Automate websites with the installed QuickJS/Playwright dev-browser CLI. Use for navigation, forms, screenshots, extraction and browser testing; prefer headed ChromiumQ on an empty Remote View desktop."
---

# Dev Browser

Use the locally installed `dev-browser` CLI on this machine for sandboxed browser automation.

## Local Setup

- Binary path: `/home/ecochran76/.cargo/bin/dev-browser`
- If `dev-browser` is not on PATH in the current shell, run `. "$HOME/.cargo/env"` first.
- The embedded runtime is already installed under `~/.dev-browser`.

## Before launch: read the SiteGuide and choose the mode

Look for a SiteGuide for the target domain and operation before interacting:
check the project's documented guide registry/files and the connected browser
service's reviewed playbooks (`browser_discover`, category `playbooks`). Read
its account/workspace prerequisites, login route, required browser mode,
known failure states and success assertions. Use the existing guide rather
than rediscovering the workflow. A missing guide does not authorize extra effects.

| Mode | Use when | Control surface |
| --- | --- | --- |
| CDP-free headed ChromiumQ | First-time Google sign-in/profile seeding; a guide requires it; or the site rejects remote debugging | Native Remote View observation/input or operator assistance; no dev-browser scripts |
| CDP headed ChromiumQ | The site's guide allows CDP and the requested workflow supports it | Installed QuickJS/Playwright dev-browser attached to the exact endpoint |

**CDP-free means no remote-debugging port or pipe and no CDP attachment**,
including background discovery/attachment by another client. Merely disconnecting
an automation client or hiding the port is insufficient. Select this posture
before launch. First-time Google login defaults to CDP-free even if a generic
service policy permits attached sign-in; this operator instruction takes
precedence. Preserve the intended persistent profile, then verify the intended
account/service after sign-in. A ready desktop or visible login window is not
proof of authentication. Some sites need CDP-free for the whole task, not just login.

For a managed CDP-free session, follow the installed
[agent-browser manual-login workflow](/home/ecochran76/.codex/shared/skills/agent-browser/references/cli-and-service.md#manual-login):
`browser_open` with `mode: "manual_login"`, the selected persistent/existing
profile and a stable task key. Require its ready native handoff; use supported
`native_capture`/`native_input` only when current owner capabilities permit.
Use authorized private credential input; request operator help for an actual
factor or unsupported input gate. DOM snapshots, locators and dev-browser
`--connect` are unavailable in this mode.

Move to CDP only when the guide/site permits it and the task needs it. Use the
owner's explicit `mode_convert` prepare/review/relaunch flow, preserving the
profile and reconciling pending submissions first. Relaunch can lose unsaved
state; retain the operation ID and reconcile uncertain replies. Never attach
silently after login or open the same profile in two browser processes. On a
CDP-related rejection, inspect the existing state and choose a controlled
CDP-free relaunch rather than repeatedly retrying the blocked login/action.

## Start: reserve an empty desktop and launch headed ChromiumQ

Prefer **headed ChromiumQ on an empty Remote View desktop** for new browser
work. Use headless for an explicit requirement or concrete task constraint,
and record the reason. Agents select routine runtime/profile details themselves.

1. Discover desktops and pool assignments with `remote_view_discovery`. Choose
   an unassigned member of the appropriate agent pool and inspect it using
   `remote_view_desktop_inspect`. Ready state or a disconnected viewer alone
   does not establish availability. Preserve existing logged-in sessions when
   the task requires one; use their exact authorized profile and endpoint.
2. Reserve the eligible desktop with `remote_view_pool_acquire`, using its
   discovered registration/pool/desktop IDs, current lifecycle generation and
   a stable idempotency key. Record the returned assignment. Inspect windows
   or capture through Remote View using its current viewing identity/generation
   and required control status. Proceed only when no foreign application work
   is present. On contention or leftover windows, release only your allocation
   and select another eligible member. A full pool is a capacity gate; preserve
   other tasks' desktops and other consumers' allocations.
3. Launch native Linux `/home/ecochran76/.local/bin/chromiumQ` **headed** on that
   desktop, resolving the installed alias rather than pinning an old version.
   Use the desktop owner's supported launch mechanism, or launch on its host
   with the returned display and authorized display-access environment. Record
   one task-owned profile and process PID. In CDP mode, request an explicit
   loopback CDP port; in CDP-free mode, omit all remote-debugging flags. Verify
   executable, display, profile and mode before proceeding. Use service
   observations rather than guessing DISPLAY or borrowing the operator's desktop.
4. In CDP mode, attach dev-browser to that exact endpoint. In CDP-free mode,
   retain native Remote View control without probing a debug endpoint. Inventory
   initial tabs/windows through the selected mode and record owned identifiers
   available in that mode; reuse one desktop/browser across calls.
   Obtain viewer links from `remote_view_viewing_route` and return the complete
   service-provided URL. Keep lifecycle and viewing identities/generations distinct.

For service-owned agent-browser sessions, follow the installed
[agent-browser-service skill](/home/ecochran76/.codex/shared/skills/agent-browser-service/SKILL.md) for acquisition,
handoff and scoped release. Attach only to an explicitly exposed authorized
CDP endpoint. Attachment does not transfer browser ownership.

Keep the existing dev-browser config, shared Chromium aliases and running daemon
in place. The CDP path is external ChromiumQ launch plus explicit attachment;
daemon-managed launch can still select an older configured executable. Setting
DISPLAY on a CLI call does not relocate an existing daemon/browser. If Remote
View or launch fails, resolve/report that constraint; do not silently substitute
headless or another browser. v1/Puppeteer stays explicit evaluation only.

Scripts use QuickJS, not Node.js or v1's Puppeteer API. Named pages persist.
`--browser NAME` selects a separate browser/profile, not a tab. Avoid generating
fresh browser names on every call. `--profile-path` is a CDP discovery hint,
not an instruction to launch a new managed profile. Prefer an exact endpoint
for attachments when multiple sessions could be discovered.

Before browser work, record the selected runtime, browser name/profile or
endpoint, existing tabs, and which resources this task creates versus borrows.
Reuse one task-owned browser across steps. For a shared session, record owned
tab IDs separately; never equate a matching URL or process name with ownership.
Use status/browser inventory only while intentionally operating the runtime:
`dev-browser status` and `dev-browser browsers` can start an absent daemon.

## Record reusable SiteGuide findings

When a guide is missing, stale, or a task establishes a reusable site behavior,
use the installed [developing-site-guides skill](/home/ecochran76/.codex/shared/skills/developing-site-guides/SKILL.md).
Update the existing guide in its established format/storage; create one there
when none exists. If location is unclear, inspect the project/service guide
convention before choosing a destination. Keep account-specific evidence in
the authorized private store, not a shared guide.

Record the domain/operation, CDP or CDP-free requirement (separately for login
and normal work), browser/profile prerequisites, observed targets and states,
bounded steps, success evidence, recovery/stop conditions, tested date/version
and evidence locator. Label observed, inferred and untested behavior explicitly.
Capture failures such as CDP rejection without generalizing one result to every
account or site. Exclude credentials, cookies, tokens and private page contents.
Guide maintenance does not authorize extra submissions or exploratory effects.
At closeout name the guide consulted/updated and its qualification limits, or
state why no durable guide change was warranted.

## Tab and resource budget

- Default to one desktop, one active browser and one working tab per task. Reuse
  or navigate the working tab. Allow up to three task-owned tabs when comparison
  requires it; close a finished tab before opening another. Track owned tabs
  separately from pre-existing tabs. Raise that budget only for a concrete need
  after checking available memory and other active work, and record the reason.
- In CDP mode, prefer `browser.newPage()` for disposable work; anonymous pages are cleaned
  up when the script exits. Use `browser.getPage("task-purpose")` only when the
  page needs to persist across steps. Inspect `browser.listPages()` before
  creating another persistent page.
- Use finite script timeouts and serial browser operations by default. Do not
  spawn more browsers or daemons because a request timed out; inspect and
  reconcile the existing task-owned session first. Stop expanding work under
  memory pressure and close expendable owned tabs before retrying.
- In CDP mode, close owned named pages with `await browser.closePage("task-purpose")` on
  success, failure, or cancellation once they are no longer needed. Do not close
  pre-existing user tabs or another task's tabs, or delete profiles/cookies.
- For unattended work, use `--idle-timeout 5m` when starting an exclusively
  owned runtime or where that shared cleanup policy is already agreed. This
  updates the daemon's policy for all managed browsers; it is not a per-task
  lease. Do not silently override another task's retention policy, and do not
  use `0` merely for convenience. Idle reaping preserves profiles, does not
  reap running requests, and never closes attached external browsers.
- `dev-browser stop` is global: it stops the daemon and all its browser
  connections. There is no `stop NAME` CLI in this version. Use it at task end
  only when inventory establishes that the daemon has no other active owners
  and all managed work is finished. Otherwise close this task's tabs, retain
  shared connections needed by others, and explicitly report the remaining owner.
- Attachment does not transfer browser ownership. Preserve borrowed browsers
  and desktops; use their service's scoped release/detach workflow. Explicitly
  close only the external ChromiumQ process this task launched and owns.

## Completion and handoff

Use the selected mode to close owned tabs/windows; CDP-free cleanup uses native
controls or the launch owner, never attaches CDP just to clean up.
Capture required results, close expendable owned tabs, and stop an exclusively
owned idle runtime. Idle timeout is a backstop, not a substitute for cleanup.
Attached external ChromiumQ is never idle-reaped: explicitly close the browser you launched through
its owning launch mechanism after closing your tabs. Preserve borrowed browsers.
After cleanup, inspect OS processes by recorded PID, parentage and profile/path;
verify owned browser/daemon processes actually exited. A CLI success or empty
browser list alone does not prove cleanup. Do not run `status` after stopping
just to verify it: that command can recreate the daemon.

After owned browser work ends, verify Remote View windows and fresh OS processes
by recorded PID/profile, then release your assignment with
`remote_view_pool_release` using its current lifecycle generation and a stable
idempotency key. Verify release; preserve the pooled desktop itself. Leave
ownership-ambiguous processes intact and report the exact cleanup gate rather
than using broad process-name kills or restarting desktop services.

If work must remain open, record the desktop/assignment, browser/profile, owned
tabs/PIDs, reason, responsible owner, and next cleanup action.
Treat ambiguous ownership as a reason for bounded inspection, never blanket
termination. Finish with the selected runtime, resources closed, and anything
intentionally retained. Do not leave unused daemons, browsers, or tabs silently.

## Common Commands

For a site permitted to use CDP, after reserving a desktop and launching
headed ChromiumQ with debugging enabled, substitute its verified
endpoint below. Port 9333 is an example, not an endpoint to borrow blindly.

```bash
. "$HOME/.cargo/env"

dev-browser --browser task-example --connect http://127.0.0.1:9333 --timeout 30 <<'EOF'
const page = await browser.newPage();
await page.goto("https://example.com", { waitUntil: "domcontentloaded" });
console.log(await page.title());
EOF
```

The script's anonymous tab closes on exit. Close the task-owned browser and
release its desktop through the cleanup steps above. For an existing logged-in
session, list tabs first and select the exact authorized target ID.

## Operating Notes

- Prefer direct Playwright actions when the target is known
- Use persistent named pages to avoid re-navigation across turns
- Use `--connect` for the explicitly launched ChromiumQ endpoint or a requested
  existing session; inventory borrowed tabs before selecting a target
- For command details and API reference, run `dev-browser --help`
