# Pull Request Review Audit

Audit captured: 2026-12-08  
Repository: https://github.com/useagenthq/useagent  
PR heads and status checked against GitHub; upstream `main` is `4c5c1df7968cda1ed7c3d0fe0d2fff88e41b6941`.

## Scope and initial audit state

| PR | Issue | Branch | General comments | Inline review threads | Submitted reviews | Merge status | CLA | CI at audit |
|---|---:|---|---:|---:|---:|---|---|---|
| [#642](https://github.com/useagenthq/useagent/pull/642) | #602 | `feat/602-github-pr-review-ci-autofix` | 4 | 0 | 0 | `MERGEABLE`, state `UNSTABLE` | Passed | CI is `action_required`; Proof skipped |
| [#643](https://github.com/useagenthq/useagent/pull/643) | #607 | `feat/607-engine-fallback` | 4 | 0 | 0 | `MERGEABLE`, state `UNSTABLE` | Passed | CI and a11y are `action_required`; Proof skipped |
| [#644](https://github.com/useagenthq/useagent/pull/644) | #603 | `feat/603-sandbox-snapshot-reuse` | 4 | 0 | 0 | `MERGEABLE`, state `UNSTABLE` | Passed | CI and a11y are `action_required`; Proof skipped |
| [#645](https://github.com/useagenthq/useagent/pull/645) | #600 | `feat/600-pr-verification-proof` | 4 | 0 | 0 | `MERGEABLE`, state `UNSTABLE` | Passed | CI and a11y are `action_required`; Proof skipped |
| [#646](https://github.com/useagenthq/useagent/pull/646) | #126 | `feat/126-new-thread-starter-tasks` | 3 | 0 | 0 | `MERGEABLE`, state `CLEAN` | Passed | CI and a11y passed; Proof skipped |

At the time of the initial audit, the target PR branches were in separate worktrees under `.worktrees/`, with PR heads in `KunjMaheshwari/useagent` and target base `useagenthq/useagent:main`. No code changes had been made yet. The pre-existing untracked `PR_FEEDBACK_AUDIT.md` and `PR_FEEDBACK_RESOLUTION_REPORT.md` in the main checkout were left untouched.

## Feedback inventory

Comment URLs below point to general PR conversation comments. There are no inline threads to resolve and no submitted review objects at the time of this audit. The inventory includes bot comments, contributor summaries, CLA acknowledgements, and actionable maintainer feedback.

### PR #642

| Author | Classification | Comment | Resolution plan |
|---|---|---|---|
| `github-actions` | Informational / CLA | [CLA status](https://github.com/useagenthq/useagent/pull/642#issuecomment-7508034700): all contributors have signed the CLA. | No action; CI confirms passed. |
| `KunjMaheshwari` | Informational | [Implementation summary](https://github.com/useagenthq/useagent/pull/642#issuecomment-7508046361): describes opt-in PR review and CI repair, fail-closed repository/event checks, bounded redacted logs, tests, and local verification. | No requested change; independently verify the new feedback. |
| `KunjMaheshwari` | Informational / CLA | [CLA signature](https://github.com/useagenthq/useagent/pull/642#issuecomment-7508603366). | No action. |
| `github-actions` | **SECURITY / MUST FIX / TESTING** | [Maintainer feedback](https://github.com/useagenthq/useagent/pull/642#issuecomment-7510804490): redact logs before trimming so truncation cannot hide a secret; trust opt-out HTML markers only when authored by the bot; replace an em dash in new user-facing text with a hyphen. | Implement both security fixes, add regression tests for truncated-secret redaction and forged markers, remove the em dash, then run relevant GitHub Action tests/typecheck. |

### PR #643

| Author | Classification | Comment | Resolution plan |
|---|---|---|---|
| `github-actions` | Informational / CLA | [CLA status](https://github.com/useagenthq/useagent/pull/643#issuecomment-7508037468): all contributors have signed the CLA. | No action; CI confirms passed. |
| `KunjMaheshwari` | Informational | [Implementation summary](https://github.com/useagenthq/useagent/pull/643#issuecomment-7508047116): describes usage-limit detection, continuation endpoint, engine selection, UI, and prior local verification. | No requested change; independently verify the new feedback. |
| `KunjMaheshwari` | Informational / CLA | [CLA signature](https://github.com/useagenthq/useagent/pull/643#issuecomment-7508626961). | No action. |
| `github-actions` | **BUG / MUST FIX / TESTING** | [Maintainer feedback](https://github.com/useagenthq/useagent/pull/643#issuecomment-7510806661): after switching engines, the composer still submits the old engine/model; retain Resend when no alternative engine is available; replace two em dashes with hyphens. | Fix composer engine/model state and the no-alternative Resend state, add focused regression tests, remove both em dashes, and run relevant frontend/backend checks. |

### PR #644

| Author | Classification | Comment | Resolution plan |
|---|---|---|---|
| `github-actions` | Informational / CLA | [CLA status](https://github.com/useagenthq/useagent/pull/644#issuecomment-7508036110): all contributors have signed the CLA. | No action; CI confirms passed. |
| `KunjMaheshwari` | Informational | [Implementation summary](https://github.com/useagenthq/useagent/pull/644#issuecomment-7508047677): describes provider-neutral prepared snapshots, organization-scoped cache keys, fallback behavior, persistence, UI, and prior local verification. | No requested change; independently verify the new feedback. |
| `KunjMaheshwari` | Informational / CLA | [CLA signature](https://github.com/useagenthq/useagent/pull/644#issuecomment-7508622469). | No action. |
| `github-actions` | **SECURITY / BUG / MUST FIX / TESTING** | [Maintainer feedback](https://github.com/useagenthq/useagent/pull/644#issuecomment-7510808486): run repository setup/install scripts as the agent user, fetch before restoring a snapshot to avoid stale code, prevent attachments from entering reusable snapshots, and treat snapshot-store read errors as cache misses. | Address each isolation, freshness, attachment, and cache-failure concern through existing sandbox owners; add regression tests for each and run relevant backend/package suites. |

### PR #645

| Author | Classification | Comment | Resolution plan |
|---|---|---|---|
| `github-actions` | Informational / CLA | [CLA status](https://github.com/useagenthq/useagent/pull/645#issuecomment-7508048023): all contributors have signed the CLA. | No action; CI confirms passed. |
| `KunjMaheshwari` | Informational | [Implementation summary](https://github.com/useagenthq/useagent/pull/645#issuecomment-7508052618): describes verification proof collection/redaction, idempotent PR publication, durable persistence, API and UI, and prior local verification. | No requested change; independently verify the new feedback. |
| `KunjMaheshwari` | Informational / CLA | [CLA signature](https://github.com/useagenthq/useagent/pull/645#issuecomment-7508617425). | No action. |
| `github-actions` | **BUG / MUST FIX / TESTING** | [Maintainer feedback](https://github.com/useagenthq/useagent/pull/645#issuecomment-7510810073): strip ANSI escape codes from command output before including it in PR text; enforce proof-size limits on the generated proof section without truncating the author's existing PR description. | Implement ANSI sanitization and proof-only truncation with focused tests; run relevant publisher/backend tests. |

### PR #646

| Author | Classification | Comment | Resolution plan |
|---|---|---|---|
| `github-actions` | Informational / CLA | [CLA status](https://github.com/useagenthq/useagent/pull/646#issuecomment-7508049462): all contributors have signed the CLA. | No action; CI confirms passed. |
| `KunjMaheshwari` | Informational | [Implementation summary](https://github.com/useagenthq/useagent/pull/646#issuecomment-7508053134): describes four starter suggestions, visibility gating, composer population/focus without auto-submit, and prior local verification. | No requested change. Preserve the PR unchanged unless new actionable feedback appears during final audit. |
| `KunjMaheshwari` | Informational / CLA | [CLA signature](https://github.com/useagenthq/useagent/pull/646#issuecomment-7508635384). | No action. |
| `github-actions` | Informational | [Merge notice](https://github.com/useagenthq/useagent/pull/646#issuecomment-7510948953): “Thanks! Merged: new threads now suggest starter tasks.” | No action. GitHub confirms the PR was merged by maintainer `abhishekgahlot2`; this session did not merge it. |

## CI and approval findings

- The CLA check passed on all five PRs. The CLA bot messages confirm the signatures.
- At initial audit, PRs #642-#645 had CI/a11y checks in `action_required` state, not executed; those initial checks were not treated as passing. The Proof check is skipped. Final hosted outcomes are listed under [Latest pushed heads](#latest-pushed-heads).
- PR #646's latest CI and a11y jobs passed, including typecheck, backend-test, package tests, frontend, lint, release-lane, and axe. Proof is skipped.
- At initial audit, GitHub reported all five PRs as mergeable; #642-#645 had `UNSTABLE` merge state and #646 was `CLEAN`. Final merge states are summarized below.
- No PR descriptions were changed and no review threads were resolved during audit.

## Migration audit

The current upstream journal tail is `0115_skill_source_repo_id` (`idx: 110`, `when: 1792800000025`). Each of PRs #643, #644, and #645 currently adds an expansion-safe `0116_*.sql` migration, stamped `idx: 111`, `when: 1792800000026`. The three branches therefore collide with each other if merged unchanged after another one lands. Leave each branch unchanged against the current main until merge order is known; after the first migration merges, rebase the remaining PRs and restamp each strictly above the new journal tail before its merge.

The existing upstream journal also contains a duplicate `idx: 109` on entries `0113_runtime_artifact_verifications` and `0114_schedule_zones`; their `when` values are distinct and ordered. This predates these PRs and was not changed as part of this review audit.

## Post-audit updates

- PR #646 was merged by maintainer `abhishekgahlot2` at `2026-12-08T08:28:36Z` in merge commit `30d1ec4e9fc915a3518285d0816e82cb3e2c518c`. This was an external action; this session did not merge it. Its CI and a11y checks passed.
- Upstream `main` is now `30d1ec4e9fc915a3518285d0816e82cb3e2c518c`; the migration journal tail remains `0115_skill_source_repo_id` (`idx: 110`, `when: 1792800000025`).
- The four remaining PR branches were rebased onto the updated `upstream/main` and pushed with explicit `--force-with-lease` expectations after confirming their remote heads. Current heads: #642 `29c8ffdce00539f1148b3d0d5cd5f74ed443d677`; #643 `f9646f7c638a233e1fa054bf8dae83ac2fa89a1d`; #644 `4370e25f24b4ea6656ee98ff6e5162fbc62091a9`; #645 `89314f22852ea6e1e59327c951495a90d8e1f236`.
- The prior CI failures on the old heads of #643 and #645 were API-reference completeness failures in `backend/src/app.test.ts`. The corresponding routes were added to `docs-site/docs/api/runs.mdx`; targeted route tests passed. New post-rebase CI runs are being checked separately.
- The new #644 warning for a snapshot-store lookup failure is intentionally generic so logs do not disclose organization, repository, or error payload data; lookup still degrades to a cache miss.
- The earlier comment re-audit found no new maintainer requests on #642-#645 and no inline review threads. A later maintainer pass added one more actionable conversation comment each on #642, #643, and #645; those are recorded below. PR #646 has the informational merge notice above.

## Additional follow-up feedback

| PR | Comment | Finding | Resolution |
|---|---|---|---|
| #642 | [Follow-up](https://github.com/useagenthq/useagent/pull/642#issuecomment-7511706470) | Redact the complete PR description before applying the 4,000-character prompt bound, and scope the repair-attempt limit to the current commit rather than the PR lifetime. | Fixed in `adbcfbf4`; added regressions for a truncated private key and attempts on a new commit. Local typecheck and all 76 GitHub Action tests passed. Hosted CI passed; maintainer reply posted at [comment 7512063862](https://github.com/useagenthq/useagent/pull/642#issuecomment-7512063862). |
| #643 | [Follow-up](https://github.com/useagenthq/useagent/pull/643#issuecomment-7511707864) | Keep the composer engine controlled after fallback selection and test a normal reply on the selected engine. | Fixed in `60d45063`; the reply wrapper now passes the current engine to the composer. The mounted interaction regression was isolated in `9cfbb7c6` to avoid changing global fetch state. The full frontend suite (2,537 tests), lint, build, and root typecheck passed. Hosted CI and axe passed; maintainer reply posted at [comment 7512192826](https://github.com/useagenthq/useagent/pull/643#issuecomment-7512192826). |
| #645 | [Follow-up](https://github.com/useagenthq/useagent/pull/645#issuecomment-7511709985) | Strip a dangling ESC after output truncation and redact artifact names before public proof publication. | Fixed in `4b670a75`; added regressions for both cases. Root typecheck and a direct database-free sanitizer check passed. The focused backend test could not initialize because the local Postgres rejected authentication (`28P01`); hosted CI, Docs, and axe checks passed on the pushed head. |

These are general PR conversation comments, not inline review threads. No review-thread resolution action is available or was taken.

## Latest pushed heads

| PR | Head | Status |
|---|---|---|
| #642 | `adbcfbf4c4e06f83310d229b37cf090634d09898` | CI passed; maintainer reply posted at [comment 7512063862](https://github.com/useagenthq/useagent/pull/642#issuecomment-7512063862). |
| #643 | `9cfbb7c64f88973d09dd0269956392a0d8179dc4` | CI and axe passed; maintainer reply posted at [comment 7512192826](https://github.com/useagenthq/useagent/pull/643#issuecomment-7512192826). |
| #644 | `4370e25f24b4ea6656ee98ff6e5162fbc62091a9` | CI and axe passed; maintainer reply posted at [comment 7512063925](https://github.com/useagenthq/useagent/pull/644#issuecomment-7512063925). |
| #645 | `4b670a7583565a5469cc1afc563385f8544e42f5` | CI, Docs, and axe passed; maintainer reply posted at [comment 7512063856](https://github.com/useagenthq/useagent/pull/645#issuecomment-7512063856). |

GitHub reports PRs #642-#645 as `MERGEABLE` with `CLEAN` merge state. No PR was merged in this session.
