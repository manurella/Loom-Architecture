# PROJECT_CORE

| | |
|---|---|
| Artifact | control/PROJECT_CORE.md |
| Status | DRAFT (UNDER_REVIEW pending Principal approval) |
| Authority | Constitutional; highest content authority (GOVERNANCE.md §9) |
| Change control | Principal-gated per change |

## Identity and Mission

Loom is a vendor-independent research and engineering project investigating, designing, implementing, and validating a domain-general agentic operating architecture and agent harness. The Loom Core must remain independent of any model provider, domain, or execution platform (D-0001).

The mission of the current phase — discovery — is to establish, with evidence, what precise problem Loom solves that existing agent harnesses do not, and to let that answer shape everything downstream. Loom exists to be a coherent system, not a collection of features.

## Non-Assumptions

Loom is under investigation. It must not be assumed complete, original, state of the art, correctly framed, or superior to existing approaches. Prior model outputs, legacy systems — including the historical Family System — current terminology, and current hypotheses are inputs to investigation, never established facts. Any of them may be discarded when evidence warrants.

## Governing Method

All significant work is governed by Evidence-Governed Advancement through the Grounded Trident: Frontier Grounding, Measured Advance, and Original Synthesis, held together by Proof and constrained by Reality (D-0002; GOVERNANCE.md §3). No novelty, state-of-the-art, or step-change claim may be made without proportionate, scoped, dated, baseline-relative, reproducible evidence.

## Roles

The **Project Principal** holds final decision authority and alone authorizes canonical updates. The **Chief Architect** integrates architecture, frames decisions, interprets evidence independently, and presents decision packages. The **Research Director (Sol)** leads current research, falsification, and adversarial audit. Auxiliary research systems provide evidence inputs only. Full definitions: GOVERNANCE.md §2.

## Constitutional and Standing Decisions

Authoritative record: control/DECISION_LEDGER.md. Summary by reference:

- **D-0001** (Class 4, ACCEPTED) — the Core is vendor-, domain-, and platform-independent.
- **D-0002** (Class 4, ACCEPTED) — Evidence-Governed Advancement and the Grounded Trident govern significant work.
- **D-0003** (Class 4, ACCEPTED) — the portability principle: *Define once. Preserve meaning. Project deliberately. Validate independently.*
- **D-0004** (Class 1, ACCEPTED) — software engineering is the first reference Domain System.
- **D-0005** (Class 1, ACCEPTED) — Kilo Code is the first platform adapter and proving ground; the first implementation environment, not Loom's conceptual boundary.
- **D-0006** (Class 3, **PROVISIONAL**) — Core → Domain System → Platform Adapter is the current working decomposition. This is a working position, not settled architecture; it must be re-examined against landscape evidence before any canonical source model is defined.
- **D-0007** (Class 4, ACCEPTED) — bootstrap governance, authority, status, research-sufficiency, and integration rules (GOVERNANCE.md).
- **D-0008** (Class 2, ACCEPTED) — bootstrap repository structure and conventions.

Every accepted decision carries explicit reconsideration triggers in the ledger; acceptance is durable, not immutable.

## Explicitly Undecided

No decision exists on: the compilation or projection mechanism that realizes D-0003; the design of any Loom subsystem (memory, state, context, orchestration, capabilities, security, evaluation, observability, recovery); the validity of Loom's problem framing itself (open as Q-0001); or the sufficiency of existing harnesses (open as Q-0002). Text anywhere that appears to assume these is non-authoritative.

## Current Phase and Exit Criteria

The project is in discovery. Discovery ends only when four conditions hold: an ACCEPTED problem statement exists (Q-0001) that has survived a genuine falsification attempt against the current harness landscape (Q-0002); the baseline systems and their actual capabilities are established with dated, reproducible evidence; the gap Loom targets is stated in measurable terms with explicit non-problems excluded; and the working decomposition (D-0006) has been confirmed, revised, or replaced in light of that evidence. Until then, no canonical source model is defined, no subsystem is designed in earnest, and no implementation beyond throwaway experiments is undertaken. Discovering that Loom's premise is wrong, redundant, or better served by contributing to an existing system is an acceptable — and valuable — outcome of this phase.

## Working Norms

Every claim carries its epistemic status: verified fact, direct observation, inference, hypothesis, recommendation, demonstrated result, canonical decision, or unresolved question. A recommendation is not a decision; model agreement is not proof; confidence does not promote a claim.

One major architectural question is normally resolved at a time; dependent questions are recorded in control/OPEN_QUESTIONS.md rather than silently solved in passing. Conversation is exploratory and never automatically canonical — only the Principal's explicit, unambiguous approval canonicalizes anything. Handoffs between sessions and agents use bounded, self-contained artifacts, never raw chat history. Research is always attached to a named decision, uncertainty, or hypothesis, and stops when evidence suffices, sources repeat, the question needs reframing, or remaining uncertainty requires an experiment instead (GOVERNANCE.md §7).

## Canonical Geography

Process authority lives in GOVERNANCE.md. Content authority lives in this file and the ledger. Operational state lives in control/CURRENT_STATE.md; open work lives in control/OPEN_QUESTIONS.md. Deliberation artifacts live under deliberation/, one directory per question. Decisions exist only in the ledger. The directory name `memory/` is reserved for Loom's future memory subsystem and is never used for collaboration control.
