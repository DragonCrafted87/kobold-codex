# Migration Parity Habits Implementation Plan

> **For agentic workers:** Steps use checkbox (`- [ ]`) syntax for tracking.

## Status

- **Current:** done
- **Blocker:** none
- **Next:** the review of this pull request

**Goal:** The `large-migration` playbook names the parity check, the baseline, the mapping table, the confirmation before running acquired code, the dependency-order landing, the remaining-gap record, and the optional performance measure, and the plugin is at `3.0.7`.

**Specs:**

- `docs/specs/2026-11-28-migration-parity-habits-design.md`

If a sentence in this plan disagrees with the spec, the spec wins.

### Task 1: Revise the playbook

Kind: docs-or-config

- [x] **Step 1:** Copy the playbook body from the spec into `skills/run-the-play/playbooks/large-migration.md`, with the spec's third-level headings as second-level headings.
- [x] **Step 2:** Add the record line to `docs/skills.md`.
- [x] **Step 3:** Bump the version to `3.0.7` in all four manifests.
- [x] **Step 4:** Run `python3 tests/check_plugin.py`.
