# Execution Plans

plan_schema_version: 2

Use this file for active, blocked, ready-for-closure, or recently completed execution work. The canonical lifecycle is the installed `engineering-workflow` planning reference.

## Active Plan: Preserve Markdown Targets During Archive Closure

Status: active
Owner: root
Last Updated: 2026-12-17

### Goal

Keep relative links pointing to the same targets after closing a plan into any supported archive directory.

### Plan Origin

external_handoff

### Requested Scope

- Reproduce the 0.12.0 defect, fix the shared lifecycle, test both layouts, and publish the reviewed patch through the marketplace.
- Reduce redundant privacy token requests without transferring approvals between snapshots, versions or repositories.

### Requirement Traceability

| Requirement | Complete outcome | Source | Work queue | Acceptance or validation | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-001 | Archive links resolve without altering root or compact semantics | owner handoff | WQ-01 | Link, code, index, state and rollback regressions | done |
| REQ-003 | Request a migration token only when actionable | user follow-up | WQ-03 | Current, blocked, retry and changed-snapshot tests | done |
| REQ-002 | Deliver a stable verified patch | owner handoff | WQ-02 | Review, full checks, security, CI, source and catalog parity | in_progress |

### Explicit Non-Goals

- Do not change Toolkit, user projects, old archive records, unrelated plugins or existing release tags.

### Constraints

- Use local fixtures. Prepare bytes before the existing atomic write. Preserve labels, fragments, external URLs, code examples and local anchors.

### Inputs And Sources

- Owner handoff on archive closure in 0.12.0. Consequences were repaired in https://github.com/xeonvs/open-code-review-toolkit/pull/439 and https://github.com/xeonvs/open-code-review-toolkit/pull/440.

### User Decisions And Answers

- Repair the source and release a patch if confirmed. Leave Toolkit unchanged.

### Completed Baseline State

- [x] WQ-00 — Installed 0.12.0 returned success but the archive had two missing links. The original targets resolved at the root.

### Current Work Queue

- [x] WQ-01 — Implement and verify REQ-001 on default and custom layouts. `done`
- [x] WQ-03 — Verify privacy approval routing for REQ-003 before release. `done`
- [ ] WQ-02 — Review and deliver REQ-002 through the source and marketplace. `in_progress`

### Locked Decisions

- Use patch versions 0.12.1 and 1.0.16 after checking tag availability. Keep navigation checks and release protections intact.

### Verification

- WQ-01 covers nested and same-directory links, reference definitions, images, protected syntax, compact closure and rollback. WQ-02 covers generated package parity, security, CI, provenance and delivered CLI behavior.

### Latest Validation Results

- 2026-12-17 — Baseline failure reproduced in an isolated target. Lifecycle, navigation, migration and adoption regressions passed.

### Risks And Recovery

- Limit rewriting to destination spans. Preserve prior releases and inspect remote state before retrying publication.

### Resume Point

- WQ-02 — Complete package verification and publish both releases.

### Plan Fidelity Check

- [x] Scope, sources, decisions, checks and ordered work are mapped.

### Reconciliation Check

- [ ] Reconcile final checks and delivery.

### Closure Gate

- [ ] All requirements are terminal and verified.

### Post-Close Delivery

- Publish the closure record after verification.

### Handoff Notes

- Follow the resume point.

## Recently Completed

- [x] 2026-12-17: Completed Workflow 0.12.0 And Target Adoption. [PR #31](https://github.com/xeonvs/codex-engineering-workflow/pull/31) shipped twelve validated routes, nine-file setup, reviewed upgrades and optional GPT-6.3 Astra selection. Full checks, CI, security and fresh, customized and 0.11.1 upgrade scenarios passed. Marketplace 1.0.15 delivered identical enabled copies to Codex and Claude Code. The terminal card is text-only and the directory icon passed validation. GitHub accepted log cleanup for 69 older runs.
- [x] 2026-11-17: Completed Align Target Route Guidance And Publish Patch. The shipped router and canonical reference now agree on route presentation, guard identifiers, and runnable validation. A fresh generated target passed both checks. [Source PR #29](https://github.com/xeonvs/codex-engineering-workflow/pull/29) and [marketplace PR #30](https://github.com/xeonvs/xeonvs-engineering/pull/30) passed exact-head CI, with source checks and pre-push scans green. [Workflow 0.11.1](https://github.com/xeonvs/codex-engineering-workflow/releases/tag/v0.11.1) and [marketplace 1.0.14](https://github.com/xeonvs/xeonvs-engineering/releases/tag/v1.0.14) are published. Verified the release archive, recorded source trees, and both enabled local plugin installs in Codex and Claude Code.
- [x] 2026-11-17: Completed GPT-6.2 Profiles And Release 0.11.0. Reviewed maintainer instructions and every shipped target template, corrected generated routing and subagent guidance, and exercised opt-in model migration in a disposable target. Both Sol profiles passed the two comparison scenarios. Full checks, public-content and secret scans, package validation and exact-head CI passed. [Source PR #27](https://github.com/xeonvs/codex-engineering-workflow/pull/27), [source release](https://github.com/xeonvs/codex-engineering-workflow/releases/tag/v0.11.0), and [catalog release](https://github.com/xeonvs/xeonvs-engineering/releases/tag/v1.0.13) delivered. Enabled Codex and Claude Code installations match the catalog bytes.
- [x] 2026-10-12: Completed Documentation Navigation And Release Adoption 0.10.0; [full archived plan](docs/archive/plans/2026-10-12-documentation-navigation-and-release-adoption-0-10-0.md).
- [x] 2026-09-25: Completed Repair Custom Archive Upgrade And Add Claude Subagent Profiles; [full archived plan](docs/archive/plans/2026-09-25-repair-custom-archive-upgrade-and-add-claude-subagent-profiles.md).
- [x] 2026-09-23: Completed Privacy Preflight Exact Review V2 And Release; [full archived plan](docs/archive/plans/2026-09-23-privacy-preflight-exact-review-v2-and-release.md).
- [x] 2026-09-23: Completed GPT-6 Model Profiles And Marketplace Release; [full archived plan](docs/archive/plans/2026-09-23-gpt-6-model-profiles-and-marketplace-release.md).
- [x] 2026-09-20: Completed Publish Repository Audit Fix 0.9.7; [full archived plan](docs/archive/plans/2026-09-20-publish-repository-audit-fix-0-9-7.md).
- [x] 2026-09-20: Completed Bounded Git-Aware Repository Audit 0.9.7; [full archived plan](docs/archive/plans/2026-09-20-bounded-git-aware-repository-audit-0-9-7.md).
- [x] 2026-09-15: Completed Context Discipline And Bounded Delegation 0.9.6; [full archived plan](docs/archive/plans/2026-09-15-context-discipline-and-bounded-delegation-0-9-6.md).
