# Execution Plans

plan_schema_version: 2

Use this file for active, blocked, ready-for-closure, or recently completed execution work. The canonical lifecycle is the installed `engineering-workflow` planning reference.

## Active Plan: Selective planning and coordinated release

Status: active
Owner: root
Last Updated: 2026-12-29

### Goal

Deliver selective planning with accurate handoffs, tgrep support and verified marketplace adoption.

### Plan Origin

direct_execution

### Requested Scope

Implement G+ and the refined G++ rule in canonical workflow, templates, upgrade paths and the three maintainer repositories. Publish 0.13.0 with tgrep-search 1.3.0 and marketplace 1.0.17, including the prepared research and tooling changes. Review each commit and the integrated release and verify local adoption.

### Requirement Traceability

| Requirement | Complete outcome | Source | Work queue | Acceptance or validation | Status |
| --- | --- | --- | --- | --- | --- |
| REQ-001 | Selective routing, exact handoff state and strict active check | user | WQ-01 | Lifecycle regressions and guidance review | done |
| REQ-002 | Templates, maintainer rules, safe target adoption | user | WQ-02 | Empty and existing targets, preserve customized rules | done |
| REQ-003 | Coordinated source releases including tgrep and tooling | user | WQ-03 | Full review, tests, security, PRs, CI and annotated tags | in_progress |
| REQ-004 | Publish catalog and refresh local installations | user | WQ-04 | Provenance, artifacts, installed bytes and enabled state | pending |

### Explicit Non-Goals

No Toolkit delivery or unsolicited migration of user projects. No historical tag changes or direct plugin cache edits.

### Constraints

Preserve prior work. Full planning for explicit formal requirements, migration, publication and high risk. Respect repository closure gates and privacy boundaries.

### Inputs And Sources

User request, [controlled recovery study](docs/workflow-planning-experiment.md#recovery-with-the-replacement-still-pending), [marketplace](https://github.com/xeonvs/xeonvs-engineering) and [tgrep](https://github.com/microsoft/tgrep/releases/tag/v1.3.4).

### User Decisions And Answers

Publish the combined set and update both clients. Supersedes the research-only hold.

### Completed Baseline State

- [x] WQ-00 — Verified previous releases 0.12.1, 1.2.0 and 1.0.16 and existing local work.

### Current Work Queue

- [x] WQ-01 — REQ-001. Implement contract and strict check. `done`
- [x] WQ-02 — REQ-002. Adopt across templates, upgrades and repositories. `done`
- [ ] WQ-03 — REQ-003. Validate, review and release both upstreams. `in_progress`
- [ ] WQ-04 — REQ-004. Import, verify, publish and update locally. `pending`

### Locked Decisions

Keep the existing plan schema. A designated task owner alone does not impose formal checks. Preserve exact pending requirements and distinguish authorization from acceptance.

### Verification

Run the full gate, real CLI fixtures, package and catalog checks, security scans and final range review. Verify remote versions, artifacts and installed bytes.

### Latest Validation Results

- 2026-12-29 — Empty and stock 0.12.1 targets reached planning contract v3 with schema v2. A customized mandate stopped for review before writes. Both source skills validated and 19 tgrep and 16 catalog tests passed.

- 2026-12-29 — Confirmed remote tag availability and scoped working changes.

### Risks And Recovery

Keep prior releases available. Stop at failed checks. Reconcile remote state before retrying any external action. Import only verified tags.

### Resume Point

- WQ-03 — Publish both sources after final integration checks. Catalog maintenance and tgrep changes merged.

### Plan Fidelity Check

- [x] All outcomes, decisions, checks and constraints mapped.

### Reconciliation Check

- [ ] Review observed outcomes.

### Closure Gate

- [ ] Confirm delivery and validation.

### Post-Close Delivery

- Publication and adoption required before closure.

### Handoff Notes

- Root owns release and integration.

## Recently Completed

- [x] 2026-12-29: Completed [recovery before editing](docs/workflow-planning-experiment.md#recovery-with-the-replacement-still-pending). Both arms recovered all five pending replacements. Full checks passed. No release.
- [x] 2026-12-29: Completed [G++ recovery comparison](docs/workflow-planning-experiment.md#g-plus-plus-after-a-changed-requirement). Ten interruptions after the README edit, no replay. Full checks passed. No release.
- [x] 2026-12-29: Completed [G+ comparison](docs/workflow-planning-experiment.md#g-plus-on-the-expanded-matrix). All 40 functional trials passed. Three of five README plans changed after the revised request. Full checks passed. No release.
- [x] 2026-12-29: Completed [expanded B, G and H comparison](docs/workflow-planning-experiment.md#expanded-b-g-and-h-comparison). All 120 functional outcomes passed. G and H preserved all five interrupted plans each. Full checks passed. No release.
- [x] 2026-12-29: Completed Align Ruff 0.17.8 in development tooling and local environment.
- [x] 2026-12-29: Completed [G comparison](docs/workflow-planning-experiment.md#g-on-mature-repositories). All nine outcomes passed with three valid interrupted plans. Full checks passed. No workflow release. Audited dependencies, merged tgrep-search PR 14 and handed Toolkit issue 497 to the release owner.
- [x] 2026-12-29: Completed [mature repository comparison](docs/workflow-planning-experiment.md#mature-repository-comparison). All 27 functional outcomes passed. Only one of nine interrupted Toolkit plans met the local contract. Full checks passed. No release.
- [x] 2026-12-29: Completed [F+ study](docs/workflow-planning-experiment.md#f-separate-write-experiment). Verified 33 main cases and 45 extra attempts. F+ recovered both APIs at all nine extra stops. Full checks passed. No release.
- [x] 2026-12-29: Completed [F comparison](docs/workflow-planning-experiment.md#f-follow-up). Verified 33 projects and 51 turns. F passed 32 outcomes and lost one interrupted task. Full checks passed. No release.
- [x] 2026-12-29: Completed [workflow safety replication](docs/workflow-planning-experiment.md#replication-and-safety-probes). Verified 99 projects and 153 turns. E lost all three unannounced handoffs. Full checks passed. No release.
