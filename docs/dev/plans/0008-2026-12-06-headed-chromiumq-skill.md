# Plan 0008: Prefer headed ChromiumQ on an empty Remote View desktop

State: CLOSED
Work item: LOCAL-0008
Ticket state: DONE
Owner: primary agent
Priority: normal
Branch: chore/headed-chromiumq-skill

## Current State

User requests headed ChromiumQ, empty desktop selection, bounded tabs and cleanup.
Canonical and installed skills still prefer headless Chromium 150. Verified
ChromiumQ alias and Remote View discovery/inspection schemas read-only.

## Scope and acceptance

Update canonical skill; sync existing shared, Agents and Claude copies with
backups and hash readback. Use writing-for-agents. Preserve runtime/API and
borrowed-session boundaries. Check tool names, CLI examples, links and policy
audits. One desktop/browser/working tab; up to three tabs for concrete need;
cleanup on all exits. No launch, acquisition, config edit, runtime rebuild,
binary installation, publication or integration. Serial owner; no delegation.

## Custody

Dedicated topic worktree preserves main and its three unpublished policy commits.
Five checkouts after creation; four existing lanes untouched. WIP limit one.
Retain task checkout pending remote custody, reviewed at next handoff/publication.

## Outcome

Canonical skill now prefers headed ChromiumQ after pool reservation and empty
window verification. One browser/desktop/tab by default, up to three owned tabs
for comparison; explicit tab/browser/process/assignment cleanup on all exits.
Removed obsolete headless startup and version-pinned browser guidance, while
preserving QuickJS, borrowed-session protection and global-stop caveats.
Three installed copies plus Codex alias match SHA-256
`4bbf40f6c5fe14195a9efb764c349fee5648f9d79875bb870029a4b1b001ca86`.
Backups and validation are in `docs/dev/evidence/headed-chromiumq-skill-sync.json`.
Full/active planning audits and diff/link/hash checks passed. The aggregate
policy helper fails its existing memory-routing assertion on unchanged main
as well as the topic: selector returns task-conditional rather than use.
No runtime code or resources changed. Existing embedded installer remains
older; avoid install-skill until a separately scoped rebuild refreshes it.
Local checkpoint only; source integration and publication are not claimed.
