# Pull Request Merge Readiness

Updated: 2026-12-08  
Repository: `useagenthq/useagent`

## Current status

| PR | Head | Mergeable | Required checks | CLA | Migration coordination | Readiness |
|---|---|---|---|---|---|---|
| #642 | `adbcfbf4c4e06f83310d229b37cf090634d09898` | `MERGEABLE`, state `CLEAN` | CI run `48026546187` passed all required jobs; Proof skipped | Passed | None introduced by this PR | Checks are green; may merge independently. |
| #643 | `9cfbb7c64f88973d09dd0269956392a0d8179dc4` | `MERGEABLE`, state `CLEAN` | CI and axe passed; Proof skipped | Passed | `0116_*` migration collides with #644 and #645 if merged sequentially unchanged | Checks are green. Merge only with migration sequencing agreement. |
| #644 | `4370e25f24b4ea6656ee98ff6e5162fbc62091a9` | `MERGEABLE`, state `CLEAN` | CI and axe passed; Proof skipped | Passed | `0116_*` migration collides with #643 and #645 if merged sequentially unchanged | Checks are green. Merge only with migration sequencing agreement. |
| #645 | `4b670a7583565a5469cc1afc563385f8544e42f5` | `MERGEABLE`, state `CLEAN` | CI, Docs, and axe passed; Proof skipped | Passed | `0116_*` migration collides with #643 and #644 if merged sequentially unchanged | Checks are green. Merge only with migration sequencing agreement. |

## Migration sequencing

The upstream journal tail is `0115_skill_source_repo_id` (`idx: 110`, `when: 1792800000025`). PRs #643, #644, and #645 each currently add an expansion-safe `0116_*.sql` stamped `idx: 111`, `when: 1792800000026`. Only one can be merged against the current tail without creating duplicate journal ordering. After the first lands, rebase the remaining branches, reread the journal tail, and restamp each migration strictly above that tail before merging it.

PR #642 adds no migration and can be considered independently once all required checks pass.

## Other findings

- No inline review threads exist, so there are no thread-resolution actions pending.
- The CLA check passed on all four open PRs.
- PR #646 is already merged by an external maintainer. This session did not merge any PR.
- `Proof` is skipped on these runs and is not counted as a pass.
- Local Postgres authentication prevented the focused backend test files for #644 and #645 from initializing. Hosted CI passed for both.
- PR #642 has green checks and no migration coordination dependency. PRs #643, #644, and #645 have green checks but require migration sequencing agreement.
