# Q-0001 — Loom Problem Hypothesis

| | |
|---|---|
| Artifact | deliberation/Q-0001-loom-problem-hypothesis/QUESTION.md |
| Status | ACCEPTED (Principal approval, 2026-07-10) |
| Owner | Chief Architect |
| Priority | 1 |
| Dependencies | None |
| Downstream | Q-0002 (blocked on this question's accepted deliverable) |

## Question

What precise, falsifiable problem is Loom attempting to solve, and what observable conditions would show that existing agent harnesses already solve it sufficiently?

## Why This Must Be Resolved Now

Every downstream commitment — the canonical source model, the decomposition (D-0006), subsystem design, and any novelty claim — inherits its justification from this answer. Frontier Grounding (GOVERNANCE.md §3) is unfocused without a falsifiable target: a landscape survey conducted before the problem is stated precisely will confirm whatever framing it started with. This is also the cheapest moment to discover that Loom is misframed, redundant, or better pursued as a contribution to an existing system — an acceptable outcome per PROJECT_CORE.

## Scope

Produce a problem statement, not an architecture. The deliverable defines what Loom is for and what would falsify that framing. It makes no design decisions, selects no mechanisms, and validates nothing about D-0006.

**Exclusions:** no architecture or subsystem design; no technology selection; no novelty claims of any kind; no named baseline systems asserted as established fact — current, verifiable knowledge of specific systems is Q-0002's evidence to gather. Baseline *categories* may be hypothesized; named systems may appear only as unverified examples explicitly marked as such.

## Required Deliverable

`PROBLEM_STATEMENT.md` in this directory — a separate artifact from this brief — defining:

1. **Intended users or systems** — who or what Loom serves.
2. **Current pain or limitation** — the deficiency Loom hypothesizes in present practice.
3. **Observable consequences** — how that pain manifests in ways a third party could observe or measure.
4. **Candidate gap hypotheses** — the specific gaps Loom conjectures existing approaches leave open.
5. **Candidate baseline categories** — the classes of existing systems against which the gap must be tested.
6. **Falsification criteria** — observable conditions under which the problem statement must be rejected or narrowed.
7. **Explicit non-problems** — what Loom deliberately does not attempt to solve.
8. **Evidence required from Q-0002** — the exact questions the landscape investigation must answer to confirm, narrow, or falsify each gap hypothesis.

## Method

Chief Architect drafts from expert knowledge and the Principal's framing, treating both as inputs, not established facts (PROJECT_CORE, Non-Assumptions). Every claim carries its epistemic status; at this stage most content is hypothesis by construction. The draft proceeds DRAFT → UNDER_REVIEW → Principal ruling. Classification: the accepted problem statement is a Class 3 decision (it constrains all downstream architecture); audit necessity is assessed at review per GOVERNANCE.md §5.

## Exit Criteria

Q-0001 closes when PROBLEM_STATEMENT.md is ACCEPTED and its "evidence required" section is specific enough to serve as Sol's research brief for Q-0002 without further interpretation.
