# Skills

Kobold Codex is a set of skills. A session uses the one whose description matches the task. This page is the map. The spec linked from each skill is the record of the decision that shipped. Later wording lives in the skill file.

## Which skill applies

The skills sit in groups, in the order a piece of work moves. Each skill folder sits directly under `skills/`, and its group is the `group` field in its frontmatter `metadata`. These headings are the list of groups.

### Ground

Writing a reply, a diff, a commit message, or a document uses [skills/kobold-codex/SKILL.md](../skills/kobold-codex/SKILL.md). That skill is the voice and the engineering principles.

Changing a file, or making a commit, uses [skills/scope-the-edit/SKILL.md](../skills/scope-the-edit/SKILL.md). The scope of the edit decides the plan and the proof.

A commit, a push, a pull request, a merge, a force-push, an unattended stretch, or a named tool uses [skills/set-the-bounds/SKILL.md](../skills/set-the-bounds/SKILL.md). Resolve the bounds before the action.

### Investigate

A failure that can be run again uses [skills/debug-the-failure/SKILL.md](../skills/debug-the-failure/SKILL.md).

Reading a subsystem before changing it uses [skills/how-it-fits/SKILL.md](../skills/how-it-fits/SKILL.md).

A behavior or a threshold that needs a reason uses [skills/why-it-is/SKILL.md](../skills/why-it-is/SKILL.md).

A rewrite or a port that needs specs from an existing system, from its source or clean-room from docs and a running instance, uses [skills/spec-the-source/SKILL.md](../skills/spec-the-source/SKILL.md).

Reading code to answer how it works, writing back what was verified, and rechecking saved findings before a review or a ship uses [skills/keep-the-findings/SKILL.md](../skills/keep-the-findings/SKILL.md).

### Plan

An architectural change, or a request for a plan, uses [skills/write-the-plan/SKILL.md](../skills/write-the-plan/SKILL.md).

A task that should follow a playbook uses [skills/run-the-play/SKILL.md](../skills/run-the-play/SKILL.md).

A large audit, a large migration, or cross-checked research uses the matching playbook beside [skills/run-the-play/SKILL.md](../skills/run-the-play/SKILL.md) under `playbooks/`.

A change whose first shape would stick uses [skills/try-several-shapes/SKILL.md](../skills/try-several-shapes/SKILL.md).

Work that passes between skills or agents along more than one path uses [skills/map-the-handoffs/SKILL.md](../skills/map-the-handoffs/SKILL.md).

### Build

An approved plan uses [skills/carry-out-the-plan/SKILL.md](../skills/carry-out-the-plan/SKILL.md).

Feature work, or the execution of a plan, in its own checkout uses [skills/isolate-the-work/SKILL.md](../skills/isolate-the-work/SKILL.md).

Work that does not share state uses [skills/fan-out/SKILL.md](../skills/fan-out/SKILL.md).

Changing and checking until a stated goal holds uses [skills/loop-to-the-goal/SKILL.md](../skills/loop-to-the-goal/SKILL.md).

Reading or changing code in a workspace whose tools look up symbols uses [skills/edit-by-symbol/SKILL.md](../skills/edit-by-symbol/SKILL.md).

A repo with no scripted way to drive the app the way a user does uses [skills/prove-the-product/SKILL.md](../skills/prove-the-product/SKILL.md).

### Review

A review before a merge, or a request to review a diff, uses [skills/review-the-diff/SKILL.md](../skills/review-the-diff/SKILL.md).

Review notes to check against the code use [skills/take-the-review/SKILL.md](../skills/take-the-review/SKILL.md).

Several independent passes over one diff use [skills/stress-the-change/SKILL.md](../skills/stress-the-change/SKILL.md).

A small diff, before it ships, uses [skills/measure-the-blast/SKILL.md](../skills/measure-the-blast/SKILL.md).

### Ship

Integrating a branch after its checks pass uses [skills/ship-the-branch/SKILL.md](../skills/ship-the-branch/SKILL.md).

Adding a dependency, a bundled file, or a tool, or cutting a release, uses [skills/check-the-licenses/SKILL.md](../skills/check-the-licenses/SKILL.md).

### Session

A long run or an unattended run uses [skills/leave-a-trail/SKILL.md](../skills/leave-a-trail/SKILL.md).

A new session continuing work already in progress uses [skills/pick-up-the-work/SKILL.md](../skills/pick-up-the-work/SKILL.md).

### Learn

A lesson from a session that stumbled, or from a preference worth keeping, uses [skills/learn-from-the-session/SKILL.md](../skills/learn-from-the-session/SKILL.md).

A weekly pass over the session transcripts since the last review uses [skills/review-the-week/SKILL.md](../skills/review-the-week/SKILL.md).

Authoring or revising a skill in this plugin uses [skills/write-a-skill/SKILL.md](../skills/write-a-skill/SKILL.md).

### Write

A pass over prose or a diff for narration, stock phrasing, and comments that restate the code uses [skills/cut-the-slop/SKILL.md](../skills/cut-the-slop/SKILL.md).

A README, a spec, a pull request, or a commit message uses [skills/write-the-doc/SKILL.md](../skills/write-the-doc/SKILL.md).

### Setup

Adding Kobold to a repository uses [skills/adopt-the-repo/SKILL.md](../skills/adopt-the-repo/SKILL.md). The skill converts the repository's instructions into project skills and playbooks, or lays the folder and bounds foundation when the repository has none.

## Records

- [skills/kobold-codex/SKILL.md](../skills/kobold-codex/SKILL.md) is recorded in [docs/specs/2026-10-01-kobold-codex-design.md](specs/2026-10-01-kobold-codex-design.md).
- [skills/scope-the-edit/SKILL.md](../skills/scope-the-edit/SKILL.md) is recorded in [docs/specs/2026-10-01-scope-the-edit-design.md](specs/2026-10-01-scope-the-edit-design.md).
- [skills/set-the-bounds/SKILL.md](../skills/set-the-bounds/SKILL.md) is recorded in [docs/specs/2026-10-02-set-the-bounds-design.md](specs/2026-10-02-set-the-bounds-design.md).
- [skills/debug-the-failure/SKILL.md](../skills/debug-the-failure/SKILL.md) is recorded in [docs/specs/2026-10-02-debug-the-failure-design.md](specs/2026-10-02-debug-the-failure-design.md).
- [skills/how-it-fits/SKILL.md](../skills/how-it-fits/SKILL.md) is recorded in [docs/specs/2026-10-02-how-it-fits-design.md](specs/2026-10-02-how-it-fits-design.md).
- [skills/why-it-is/SKILL.md](../skills/why-it-is/SKILL.md) is recorded in [docs/specs/2026-10-02-why-it-is-design.md](specs/2026-10-02-why-it-is-design.md).
- [skills/write-the-plan/SKILL.md](../skills/write-the-plan/SKILL.md) is recorded in [docs/specs/2026-10-02-write-the-plan-design.md](specs/2026-10-02-write-the-plan-design.md).
- [skills/carry-out-the-plan/SKILL.md](../skills/carry-out-the-plan/SKILL.md) is recorded in [docs/specs/2026-10-02-carry-out-the-plan-design.md](specs/2026-10-02-carry-out-the-plan-design.md).
- [skills/review-the-diff/SKILL.md](../skills/review-the-diff/SKILL.md) is recorded in [docs/specs/2026-10-03-review-the-diff-design.md](specs/2026-10-03-review-the-diff-design.md).
- [skills/take-the-review/SKILL.md](../skills/take-the-review/SKILL.md) is recorded in [docs/specs/2026-10-03-take-the-review-design.md](specs/2026-10-03-take-the-review-design.md).
- [skills/stress-the-change/SKILL.md](../skills/stress-the-change/SKILL.md) is recorded in [docs/specs/2026-10-03-stress-the-change-design.md](specs/2026-10-03-stress-the-change-design.md).
- [skills/ship-the-branch/SKILL.md](../skills/ship-the-branch/SKILL.md) is recorded in [docs/specs/2026-10-03-ship-the-branch-design.md](specs/2026-10-03-ship-the-branch-design.md).
- [skills/run-the-play/SKILL.md](../skills/run-the-play/SKILL.md) is recorded in [docs/specs/2026-10-03-run-the-play-design.md](specs/2026-10-03-run-the-play-design.md).
- [skills/isolate-the-work/SKILL.md](../skills/isolate-the-work/SKILL.md) is recorded in [docs/specs/2026-10-03-isolate-the-work-design.md](specs/2026-10-03-isolate-the-work-design.md).
- [skills/fan-out/SKILL.md](../skills/fan-out/SKILL.md) is recorded in [docs/specs/2026-10-03-fan-out-design.md](specs/2026-10-03-fan-out-design.md).
- [skills/try-several-shapes/SKILL.md](../skills/try-several-shapes/SKILL.md) is recorded in [docs/specs/2026-10-03-try-several-shapes-design.md](specs/2026-10-03-try-several-shapes-design.md).
- [skills/measure-the-blast/SKILL.md](../skills/measure-the-blast/SKILL.md) is recorded in [docs/specs/2026-10-03-measure-the-blast-design.md](specs/2026-10-03-measure-the-blast-design.md).
- [skills/prove-the-product/SKILL.md](../skills/prove-the-product/SKILL.md) is recorded in [docs/specs/2026-10-03-prove-the-product-design.md](specs/2026-10-03-prove-the-product-design.md).
- [skills/leave-a-trail/SKILL.md](../skills/leave-a-trail/SKILL.md) is recorded in [docs/specs/2026-10-03-leave-a-trail-design.md](specs/2026-10-03-leave-a-trail-design.md).
- [skills/pick-up-the-work/SKILL.md](../skills/pick-up-the-work/SKILL.md) is recorded in [docs/specs/2026-10-03-pick-up-the-work-design.md](specs/2026-10-03-pick-up-the-work-design.md).
- [skills/learn-from-the-session/SKILL.md](../skills/learn-from-the-session/SKILL.md) is recorded in [docs/specs/2026-10-03-learn-from-the-session-design.md](specs/2026-10-03-learn-from-the-session-design.md).
- [skills/write-a-skill/SKILL.md](../skills/write-a-skill/SKILL.md) is recorded in [docs/specs/2026-10-03-write-a-skill-design.md](specs/2026-10-03-write-a-skill-design.md).
- [skills/cut-the-slop/SKILL.md](../skills/cut-the-slop/SKILL.md) is recorded in [docs/specs/2026-10-03-cut-the-slop-design.md](specs/2026-10-03-cut-the-slop-design.md).
- [skills/write-the-doc/SKILL.md](../skills/write-the-doc/SKILL.md) is recorded in [docs/specs/2026-10-03-write-the-doc-design.md](specs/2026-10-03-write-the-doc-design.md).
- [skills/adopt-the-repo/SKILL.md](../skills/adopt-the-repo/SKILL.md) is recorded in [docs/specs/2026-10-04-adopt-the-repo-design.md](specs/2026-10-04-adopt-the-repo-design.md).
- The model tier routing revision of `set-the-bounds`, `write-the-plan`, `carry-out-the-plan`, `fan-out`, `try-several-shapes`, `ship-the-branch`, `adopt-the-repo`, and `write-a-skill` is recorded in [docs/specs/2026-10-11-model-tier-routing-design.md](specs/2026-10-11-model-tier-routing-design.md).
- The adversarial review revision of `stress-the-change`, `review-the-diff`, `take-the-review`, `carry-out-the-plan`, `set-the-bounds`, and `adopt-the-repo` is recorded in [docs/specs/2026-10-11-adversarial-review-design.md](specs/2026-10-11-adversarial-review-design.md).
- The surgical changes revision of `kobold-codex` and `review-the-diff` is recorded in [docs/specs/2026-10-11-surgical-changes-design.md](specs/2026-10-11-surgical-changes-design.md).
- [skills/review-the-week/SKILL.md](../skills/review-the-week/SKILL.md) is recorded in [docs/specs/2026-10-12-review-the-week-design.md](specs/2026-10-12-review-the-week-design.md). The same spec records the `commit-reviews` key and the `commit-plans` default in `set-the-bounds`, `adopt-the-repo`, and `ship-the-branch`.
- The past specs and review window revision of `write-a-skill`, `learn-from-the-session`, `set-the-bounds`, and `review-the-week` is recorded in [docs/specs/2026-10-12-past-specs-and-review-window-design.md](specs/2026-10-12-past-specs-and-review-window-design.md).
- The status and plan opening revision of `carry-out-the-plan`, `leave-a-trail`, `pick-up-the-work`, `write-the-plan`, `set-the-bounds`, and `review-the-week` is recorded in [docs/specs/2026-10-12-status-and-plan-opening-design.md](specs/2026-10-12-status-and-plan-opening-design.md).
- The isolate-the-work trigger lesson is recorded in [docs/specs/2026-10-13-isolate-the-work-trigger-design.md](specs/2026-10-13-isolate-the-work-trigger-design.md).
- The carry-out-the-plan noted-bug lesson is recorded in [docs/specs/2026-10-13-carry-out-the-plan-noted-bug-design.md](specs/2026-10-13-carry-out-the-plan-noted-bug-design.md).
- The changes-off-the-tree heading in `ship-the-branch` is recorded in [docs/specs/2026-10-13-changes-off-the-tree-design.md](specs/2026-10-13-changes-off-the-tree-design.md).
- [skills/spec-the-source/SKILL.md](../skills/spec-the-source/SKILL.md) is recorded in [docs/specs/2026-10-24-spec-the-source-design.md](specs/2026-10-24-spec-the-source-design.md).
- The tracker requirements and one source of truth revision of `kobold-codex`, `adopt-the-repo`, `set-the-bounds`, `spec-the-source`, `ship-the-branch`, `write-the-plan`, `review-the-diff`, and `write-a-skill` is recorded in [docs/specs/2026-10-31-tracker-requirements-design.md](specs/2026-10-31-tracker-requirements-design.md).
- The live system trigger lesson in `set-the-bounds` is recorded in [docs/specs/2026-10-31-live-system-trigger-design.md](specs/2026-10-31-live-system-trigger-design.md).
- [skills/edit-by-symbol/SKILL.md](../skills/edit-by-symbol/SKILL.md) is recorded in [docs/specs/2026-11-02-edit-by-symbol-design.md](specs/2026-11-02-edit-by-symbol-design.md).
- The preview-then-apply heading in `carry-out-the-plan` is recorded in [docs/specs/2026-11-02-plan-then-apply-design.md](specs/2026-11-02-plan-then-apply-design.md).
- The repo map heading in `scope-the-edit` is recorded in [docs/specs/2026-11-02-repo-map-design.md](specs/2026-11-02-repo-map-design.md).
- The allowed checks paragraph in `ship-the-branch` is recorded in [docs/specs/2026-11-02-allowed-checks-design.md](specs/2026-11-02-allowed-checks-design.md).
- [skills/check-the-licenses/SKILL.md](../skills/check-the-licenses/SKILL.md) is recorded in [docs/specs/2026-11-02-check-the-licenses-design.md](specs/2026-11-02-check-the-licenses-design.md).
- The edit log and excluded paths paragraph in `review-the-diff` is recorded in [docs/specs/2026-11-02-audit-and-excluded-paths-design.md](specs/2026-11-02-audit-and-excluded-paths-design.md).
- The screen checks heading in `prove-the-product` is recorded in [docs/specs/2026-11-03-ui-checks-design.md](specs/2026-11-03-ui-checks-design.md).
- The few turns, cited claims heading in `kobold-codex` is recorded in [docs/specs/2026-11-03-turn-budget-design.md](specs/2026-11-03-turn-budget-design.md).
- [skills/keep-the-findings/SKILL.md](../skills/keep-the-findings/SKILL.md) is recorded in [docs/specs/2026-11-03-keep-the-findings-design.md](specs/2026-11-03-keep-the-findings-design.md).
- [skills/loop-to-the-goal/SKILL.md](../skills/loop-to-the-goal/SKILL.md) is recorded in [docs/specs/2026-11-03-loop-to-the-goal-design.md](specs/2026-11-03-loop-to-the-goal-design.md).
- [skills/map-the-handoffs/SKILL.md](../skills/map-the-handoffs/SKILL.md) is recorded in [docs/specs/2026-11-03-map-the-handoffs-design.md](specs/2026-11-03-map-the-handoffs-design.md).
- The flat skills layout and the manifests for other hosts, with the revision of `write-a-skill`, are recorded in [docs/specs/2026-11-03-flat-skills-design.md](specs/2026-11-03-flat-skills-design.md).
- The large named lists, verify-before-report, and optional child work items revision of `fan-out` is recorded in [docs/specs/2026-11-09-fan-out-large-lists-design.md](specs/2026-11-09-fan-out-large-lists-design.md).
- The discovery-until-stable stop in `loop-to-the-goal` is recorded in [docs/specs/2026-11-09-loop-discovery-stop-design.md](specs/2026-11-09-loop-discovery-stop-design.md).
- The colliding parallel pieces heading in `isolate-the-work` is recorded in [docs/specs/2026-11-09-isolate-colliding-pieces-design.md](specs/2026-11-09-isolate-colliding-pieces-design.md).
- The optional work-item notes paths in `keep-the-findings` and `map-the-handoffs` are recorded in [docs/specs/2026-11-09-optional-tracker-notes-design.md](specs/2026-11-09-optional-tracker-notes-design.md).
- The large-audit, large-migration, and cross-checked-research playbooks, with the matching revision of `run-the-play`, are recorded in [docs/specs/2026-11-09-orchestration-playbooks-design.md](specs/2026-11-09-orchestration-playbooks-design.md).
- The Status block list-item format in `write-the-plan`, `leave-a-trail`, `carry-out-the-plan`, and `review-the-week` is recorded in [docs/specs/2026-11-19-status-block-format-design.md](specs/2026-11-19-status-block-format-design.md).
- The migration parity habits revision of the `large-migration` playbook is recorded in [docs/specs/2026-11-28-migration-parity-habits-design.md](specs/2026-11-28-migration-parity-habits-design.md).
