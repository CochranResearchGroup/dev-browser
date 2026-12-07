# Browser skill PR review

Work item: #7; plans LOCAL-0008 and LOCAL-0009.
Review owner: primary agent, serial Standards and Spec review; no delegated
review or independent maintainer approval is claimed.

## Frozen scope

Comparison: `git diff 2b3cc6980ee673c2266004bc05e12955d2526f13...27a50e238f1769ae86332836cd95d30153374195`.
Reviewed skill commits a9d65f5 and 27a50e2. Unpublished policy rollouts
3b0f200, ce00356 and 9331d8a remain on local main, excluded by rebasing this
previously unpublished skill topic. Backup ref preserves original 6ac4476.
The separate v1 assessment is outside this PR.

## Standards

Sources: AGENTS.md, CONTRIBUTING.md, policies 0005, 0008, 0010, 0014,
0016, 0021, 0023; writing-for-agents. No blocking findings. Source is a
bounded skill/documentation change with plans and copy-sync receipts.
Host-specific installed skill references resolve on the intended workstation;
portability to other operators is not established. No runtime code changes.

## Spec

Sources: operator requests and plans 0008/0009. No blocking findings. Skill
prefers headed ChromiumQ, reserves and verifies an empty agent-pool desktop,
defaults to one working tab with bounded expansion, and separates owned cleanup
from borrowed sessions. First-time Google sign-in is CDP-free even where generic
service policy permits CDP. Native control and explicit mode conversion are
distinguished from QuickJS/CDP scripts. SiteGuides are consulted and qualified
reusable observations are captured without private data or extra effects.

## Validation

- `git diff --check origin/main...HEAD`: passed.
- Full and active-only `audit_planning_contract.py --repo-root . --json`: passed.
- Link targets and four installed skill paths match canonical bytes: passed;
  SHA-256 cd259b34bb00e4af6abee9a9b0c0b662952aa38000a8f2f81348663102357dcd.
- `python3 scripts/check-repo-policy.py`: known nonblocking baseline failure
  at the repo_default assertion (task-conditional versus use), reproduced on
  unchanged main and topic. Internal planning/selection validation is otherwise
  successful. This is retained policy-check debt, not a newly passing check.
- Browser login/smoke, Rust/daemon build and suites: not run; prose-only source
  changes. No runtime deployment or behavior acceptance claimed.
- Hosted Actions skipped per operator cost policy; local checks are the review
  evidence. Python 3.12 hosted environment was not reproduced exactly.

## Delivery boundary

Operator requested PR, review and merge. Publish the reviewed topic against
fork main. Policy 0016 additionally requires approving maintainer review and
forbids auto-merge on agent self-review; this artifact is review evidence, not
that approval. Keep PR ready for approval, then merge with a merge commit once
the gate is satisfied or the operator explicitly waives it for this PR.

Installed skill copies are already active and backed up. The CLI's embedded
install-skill payload remains older; a separate rebuild is needed to refresh it.
