# Execution Plans

plan_schema_version: 2

Use this file for active, blocked, ready-for-closure, or recently completed execution work. The canonical lifecycle is the installed `engineering-workflow` planning reference.

## Active Plan: Workflow 0.12.0 And Target Adoption

Status: active
Owner: root
Last Updated: 2026-12-17

### Goal

Audit active instructions and templates, align empty bootstrap with migration, validate route completeness and reference resolution, improve upgrade precision and safe release adoption, and route exceptional GPT-6.3 Astra work by consent. Reuse the approved PNG in the Claude manifest.

### Plan Origin

plan_mode_approved

### Requested Scope

Audit active instructions and templates, align empty bootstrap with migration, validate route completeness and reference resolution, improve upgrade precision and safe release adoption, and route exceptional GPT-6.3 Astra work by consent. Reuse the approved PNG in the Claude manifest. Complete coordinated publication, native updates in both clients, acceptance on the delivered packages, and scoped post-release cleanup.

### Requirement Traceability

| Requirement | Complete outcome | Source | Work queue | Acceptance or validation | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-001 | Audited instructions, tested functionality, compatible Claude icon and verified Action pins | approved plan | WQ-01 | Local tests, client validation and reviewed package diff | done |
| REQ-002 | Immutable releases and local delivery | approved plan | WQ-02 | Security, exact candidate CI, source parity, archive and enabled installs | in_progress |
| REQ-003 | Delivered client checks and scoped cleanup | user choices | WQ-03 | Claude card, installed target scenarios and final inventory | pending |

### Explicit Non-Goals

- Public directory submission, global model configuration, migration of real user projects, history rewrites and scheduled monitoring.

### Constraints

- Self-review every commit and review the combined change before pushing. Run final public-tree and redacted Gitleaks checks. Preserve unrelated work, released tags, downloads, CI records and installed plugins.
- Root coordinates integration. Independent workers use bounded inputs and GPT-6.2 Sol. Keep ordinary roles on Sol and Luna. Escalate to Astra by user selection or consent only. Respect model exclusions and prior agent opt-ins.

### Inputs And Sources

- User-approved December release plan and follow-up decisions.
- https://learn.chatgpt.com/docs/models and https://learn.chatgpt.com/docs/long-running-work
- https://github.com/microsoft/tgrep/compare/v1.2.7...v1.3.2
- https://code.claude.com/docs/en/plugins/manifest-reference

### User Decisions And Answers

- Test on disposable copies. Inspect the actual custom marketplace in Claude Code and report its rendering separately from directory validation.
- After verification remove available completed-run logs older than 30 days, temporary Actions artifacts and caches, and task-owned temporary local materials.

### Completed Baseline State

- [x] WQ-00 — Clean main with 0.11.1, nine templated routes, two mandatory v3 routes and an eight-file bootstrap proposal. Current Claude validator reports ICON_MISSING for both packages.

### Current Work Queue

- [x] WQ-01 — Implement and verify REQ-001 with focused and final checks. `done`
- [ ] WQ-02 — Review, publish and verify REQ-002 through both source tags and catalog sync. `in_progress`
- [ ] WQ-03 — Verify REQ-003 on installed packages, reconcile and clean up. `pending`

### Locked Decisions

- Target workflow 0.12.0, search 1.2.0 and marketplace 1.0.15 after tag checks. Release sources first, then import immutable bundles and update through native clients.
- Preserve privacy preflight and rollback. Validate fresh and mature targets, custom archives, model availability, repeat execution and drift. Keep deterministic work on direct tools.

### Verification

- Validate source and generated packages, current Action SHAs, tests, client manifests and published checksums. Compare installed content, inspect the custom Claude card and reconcile cleanup counts.

### Latest Validation Results

- 2026-12-17 — Full gate passed all nine stages. Verified nine-file bootstrap, twelve routes, all twelve prior router fingerprints, upgrade from 0.11.1, custom archive navigation, drift, no-op behavior and both manifest validators.

### Risks And Recovery

- Inspect remote state before retries. Preserve prior releases and protect customized targets. Unavailable client rendering is a reported host limitation. Limit irreversible cleanup to eligible objects after verification.

### Resume Point

- WQ-02 — Publish reviewed candidates after security checks, then verify immutable imports and native updates.

### Plan Fidelity Check

- [x] Outcomes, sources, constraints, decisions and checks are mapped.
- [x] Resume point identifies the first unfinished work.

### Reconciliation Check

- [x] Initial scope matches the observed baseline.
- [ ] Reconcile delivery and cleanup.

### Closure Gate

- [ ] All requirements are terminal and verified.
- [ ] Final release evidence and handoff agree.

### Post-Close Delivery

- Publish the reviewed closure record after release acceptance.

### Handoff Notes

- Continue from the current resume point.

## Recently Completed

- [x] 2026-11-17: Completed Align Target Route Guidance And Publish Patch. The shipped router and canonical reference now agree on route presentation, guard identifiers, and runnable validation. A fresh generated target passed both checks. [Source PR #29](https://github.com/xeonvs/codex-engineering-workflow/pull/29) and [marketplace PR #30](https://github.com/xeonvs/xeonvs-engineering/pull/30) passed exact-head CI, with source checks and pre-push scans green. [Workflow 0.11.1](https://github.com/xeonvs/codex-engineering-workflow/releases/tag/v0.11.1) and [marketplace 1.0.14](https://github.com/xeonvs/xeonvs-engineering/releases/tag/v1.0.14) are published. Verified the release archive, recorded source trees, and both enabled local plugin installs in Codex and Claude Code.
- [x] 2026-11-17: Completed GPT-6.2 Profiles And Release 0.11.0. Reviewed maintainer instructions and every shipped target template, corrected generated routing and subagent guidance, and exercised opt-in model migration in a disposable target. Both Sol profiles passed the two comparison scenarios. Full checks, public-content and secret scans, package validation and exact-head CI passed. [Source PR #27](https://github.com/xeonvs/codex-engineering-workflow/pull/27), [source release](https://github.com/xeonvs/codex-engineering-workflow/releases/tag/v0.11.0), and [catalog release](https://github.com/xeonvs/xeonvs-engineering/releases/tag/v1.0.13) delivered. Enabled Codex and Claude Code installations match the catalog bytes.
- [x] 2026-10-12: Completed Documentation Navigation And Release Adoption 0.10.0; [full archived plan](docs/archive/plans/2026-10-12-documentation-navigation-and-release-adoption-0-10-0.md).
- [x] 2026-09-25: Completed Repair Custom Archive Upgrade And Add Claude Subagent Profiles; [full archived plan](docs/archive/plans/2026-09-25-repair-custom-archive-upgrade-and-add-claude-subagent-profiles.md).
- [x] 2026-09-23: Completed Privacy Preflight Exact Review V2 And Release; [full archived plan](docs/archive/plans/2026-09-23-privacy-preflight-exact-review-v2-and-release.md).
- [x] 2026-09-23: Completed GPT-6 Model Profiles And Marketplace Release; [full archived plan](docs/archive/plans/2026-09-23-gpt-6-model-profiles-and-marketplace-release.md).
- [x] 2026-09-20: Completed Publish Repository Audit Fix 0.9.7; [full archived plan](docs/archive/plans/2026-09-20-publish-repository-audit-fix-0-9-7.md).
- [x] 2026-09-20: Completed Bounded Git-Aware Repository Audit 0.9.7; [full archived plan](docs/archive/plans/2026-09-20-bounded-git-aware-repository-audit-0-9-7.md).
- [x] 2026-09-15: Completed Context Discipline And Bounded Delegation 0.9.6; [full archived plan](docs/archive/plans/2026-09-15-context-discipline-and-bounded-delegation-0-9-6.md).
- [x] 2026-09-13: Completed Astra Workflow Instruction Efficiency; [full archived plan](docs/archive/plans/2026-09-13-astra-workflow-instruction-efficiency.md).
