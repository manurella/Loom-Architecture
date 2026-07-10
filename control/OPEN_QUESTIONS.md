# Open Questions

| | |
|---|---|
| Artifact | control/OPEN_QUESTIONS.md |
| Authority | None — worklist (GOVERNANCE.md §9) |
| Maintained by | Chief Architect |

Entry fields: ID, question, priority, status, dependencies, owner. Question statuses: PLANNED, ACTIVE, BLOCKED, DEFERRED (reactivation condition required), CLOSED (link to resulting decision or artifact). Renumbered 2026-07-10 per D-0009 (former deferred Q-0003..Q-0006 are now Q-0007..Q-0010).

---

## Q-0001 — Loom problem hypothesis

- Question: What precise, falsifiable problem is Loom attempting to solve, and what observable conditions would show that existing agent harnesses already solve it sufficiently?
- Priority: 1 · Status: ACTIVE (revision phase) · Dependencies: Q-0002 outputs · Owner: Chief Architect
- State: DRAFT statement audited (verdict: revise substantially, accepted). Governing formulation: AUDIT_DISPOSITION.md §5 (conformance-and-assurance hypothesis). Final rewrite and acceptance follow Q-0002.

## Q-0002 — Composable baseline and residual-gap landscape

- Question: Can a low-complexity composition of current standards, repository conventions, configuration projectors, native platform controls, policy tools, runtimes, and assurance mechanisms cover the declared operating-invariant needs — and if not, what exact residual survives, and of what kind?
- Priority: 1 · Status: ACTIVE · Dependencies: D-0009 · Owner: Research Director (Sol)
- Constraints: research-only (no experiments, no interviews, no threshold-setting, no invariant design, no architecture). Must test H0 and H1 symmetrically. Brief: deliberation/Q-0002-composable-baseline-landscape/QUESTION.md.

## Q-0003 — Operating invariants and conformance semantics

- Status: BLOCKED · Dependencies: a residual surviving Q-0002 · Owner: Chief Architect
- Scope: typed invariants, permitted variation, degradation classes, evaluators, error budgets (per AA-003).

## Q-0004 — Cross-platform projection and conformance experiment

- Status: BLOCKED · Dependencies: Q-0003 · Owner: Chief Architect (design) / assigned agents (execution)
- Scope: neutral source → ≥2 platforms (incl. Kilo Code) with hand-authored native control; all experimental work excluded from Q-0002 lands here.

## Q-0005 — User significance and materiality

- Status: BLOCKED · Dependencies: Q-0002 (informs instruments) · Owner: Research Director (Sol)
- Scope: segmented operator study; measurement protocols for C-1..C-6; DEFINES the significance and materiality thresholds (Principal-approved) that gate any independent-Core path.

## Q-0006 — Domain transfer

- Status: DEFERRED · Dependencies: first Domain System exists · Owner: Chief Architect
- Reactivation condition: first Domain System accepted; tests D-0001's domain-generality watch.

## Q-0007 — Branch and review policy once executable code exists

- Status: DEFERRED · Reactivation: first executable code in the repository (per D-0008). · Owner: Chief Architect

## Q-0008 — Evidence-grading rubric for novelty claims

- Status: DEFERRED · Reactivation: first Class 5 novelty claim or evidence-proportionality dispute. · Owner: Chief Architect

## Q-0009 — Handoff artifact template

- Status: DEFERRED · Reactivation: first cross-agent handoff where ad-hoc structure proves insufficient. · Owner: Chief Architect

## Q-0010 — Family System import: scope, location, historical marking

- Status: DEFERRED · Reactivation: first deliberation requiring legacy material as input. · Owner: Project Principal
