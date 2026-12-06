# Plan 0009: Browser modes and SiteGuide routing

State: CLOSED
Work item: LOCAL-0009
Ticket state: DONE
Owner: primary agent
Priority: normal
Branch: chore/headed-chromiumq-skill

## Current State

Continue the existing clean skill lane at 08e0917. User identifies missing
CDP-free guidance, first-time Google sign-in and SiteGuide discovery/authoring.
Installed agent-browser reference provides manual_login, native capture/input,
and explicit mode conversion; its generic attached-Google recommendation is
overridden here by the user's first-login CDP-free instruction.

## Scope and acceptance

Update and sync skill copies with backups. Distinguish no-debugging-port/pipe
native control from CDP scripts; require mode selection before launch, explicit
conversion and preserved profile/effect identity. Consult SiteGuides first;
write/update qualified reusable findings using developing-site-guides, with
private evidence excluded. Verify links, source/installed hashes, diff and
planning checks. No runtime launch, authentication, service mutation or rebuild.
Serial execution, no delegation, WIP limit one. Reuse existing checkout; retain
pending remote custody, with review at next publication/handoff.

## Outcome

Skill now selects the mode before launch: first-time Google sign-in is CDP-free,
native control remains available for sites that reject CDP, and conversion is
explicit rather than automatic after login. Guides are consulted before work;
reusable qualified findings trigger existing-guide updates or a new guide in
the established registry, using developing-site-guides. Three installed copies
and the Codex alias match source; backups and hashes are recorded in
`docs/dev/evidence/browser-modes-site-guides-sync.json`. Link, diff and full/active
planning checks passed. No live login, browser launch or runtime test occurred.
The pre-existing aggregate policy-check failure remains scoped to LOCAL-0008.
Source is locally committed for review; no publication/integration is claimed.
