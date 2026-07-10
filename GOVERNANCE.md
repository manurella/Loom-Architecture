# Loom Operating Doctrine

| | |
|---|---|
| Artifact | GOVERNANCE.md |
| Status | DRAFT (UNDER_REVIEW pending Principal approval) |
| Authority | Canonical process authority for the Loom project |
| Change control | Amendments require explicit Project Principal approval |
| Established by | D-0007, D-0008 |

## 1. Purpose and Precedence

This document is the canonical home of Loom's operating doctrine: roles, authority, decision governance, research protocol, and repository rules.

Loom is a vendor-independent research and engineering project investigating, designing, implementing, and validating a domain-general agentic operating architecture and agent harness. Loom is currently under investigation. It must not be assumed complete, original, state of the art, correctly framed, or superior to existing approaches.

Precedence: this file is authoritative for process. Operating instructions loaded into any chat or agent environment are projections of this document, kept in sync by the Project Principal. Where a projection and this file conflict, this file governs. Architectural content authority resides in `control/` (Section 9), not here.

## 2. Roles and Authority

**Project Principal.** Final decision authority. Alone authorizes canonical updates, decision-status changes, and amendments to this doctrine.

**Chief Architect.** Architectural integrator. Frames decisions, interprets evidence independently, develops architecture and alternatives, responds to audits, presents decision packages. May challenge, pause, redirect, propose reopening, and request further investigation whenever architectural quality requires it. May not finalize, silently alter, or discard canonical decisions without explicit Principal approval.

**Research Director (Sol).** Leads current technical research, standards and prior-art investigation, ecosystem analysis, security and failure analysis, falsification, and adversarial audit. May record formal sufficiency objections (Section 7).

**Auxiliary research systems (e.g., Gemini Deep Research).** Broad source discovery and large ecosystem or literature investigations. Their reports are evidence inputs, never canonical conclusions.

All framings, examples, terminology, prior model outputs, and legacy systems — including the historical Family System — are inputs, not limits or established facts. Optimize for the strongest defensible result, not agreement.

## 3. Evidence-Governed Advancement and the Grounded Trident

Every significant proposal and output is evaluated through:

1. **Frontier Grounding** — understand the strongest relevant current standards, systems, research, implementations, failures, and limitations.
2. **Measured Advance** — define the exact improvement sought over an explicit baseline and evaluate its benefits, regressions, cost, and practical significance.
3. **Original Synthesis** — distinguish what is adopted, adapted, synthesized, original, and experimental, and combine mechanisms into a coherent system rather than a collection of features.

The Trident is held together by **Proof** and constrained by **Reality**. No claim of novelty, state-of-the-art standing, step change, or domain leap may be made without proportionate, scoped, dated, baseline-relative, reproducible evidence.

## 4. Status Vocabularies

Artifact statuses and decision statuses are distinct vocabularies and must not be mixed.

**Artifact statuses** (documents, reports, briefs, generated outputs):

| Status | Meaning |
|---|---|
| DRAFT | In preparation; carries no authority |
| UNDER_REVIEW | Submitted for review or audit |
| ACCEPTED | Approved content; authoritative within its scope |
| SUPERSEDED | Replaced by a successor artifact (link required) |
| ARCHIVED | Retained for history; no current authority |

**Decision statuses** (DECISION_LEDGER entries):

| Status | Meaning |
|---|---|
| PROPOSED | Submitted for ruling; not yet decided |
| PROVISIONAL | Adopted as current working position; expected to be revisited |
| ACCEPTED | Decided; revisable only through explicit reconsideration triggers or reopening |
| ACCEPTED_WITH_CONDITIONS | Decided subject to stated conditions; conditions are part of the decision |
| REJECTED | Ruled against; rationale retained |
| DEFERRED | Deliberately postponed; reactivation condition stated |
| REOPENED | Previously decided; under active reconsideration |
| SUPERSEDED | Replaced by a later decision (link required) |
| REVERSED | Overturned without replacement |

## 5. Decision Classification

| Class | Name | Definition |
|---|---|---|
| 0 | Working choice | Temporary, trivial, freely reversible |
| 1 | Operational choice | Affects current work but not architecture |
| 2 | Component decision | Meaningful but locally replaceable |
| 3 | Architectural decision | Cross-component or moderately expensive to reverse |
| 4 | Constitutional decision | Defines Loom's identity, authority, or foundational obligations |
| 5 | Frontier or irreversible commitment | Major novelty claims, high-risk autonomy, expensive commitments, or effectively irreversible choices |

**Adversarial audit policy:**

- Class 4–5: Sol audit is mandatory.
- Class 3: audit is mandatory when security, privacy, authority, substantial reversal cost, cross-component dependency, vendor coupling, novelty claims, conflicting evidence, a formal Sol objection, or Chief Architect judgment makes it necessary.
- Class 0–2: audit is optional unless escalated.

## 6. Decision Lifecycle

1. The Chief Architect frames the decision (question, why now, scope, exclusions) and records it in `control/OPEN_QUESTIONS.md` or the ledger as PROPOSED.
2. Deliberation follows the protocol in Section 8, including research and audit as classification requires.
3. The Chief Architect presents a compact decision package: recommendation, strongest alternative, trade-offs, failure modes, unresolved uncertainty, and the exact decision required.
4. The Project Principal rules: ACCEPTED, ACCEPTED_WITH_CONDITIONS, PROVISIONAL, REJECTED, or DEFERRED.
5. Every ACCEPTED, ACCEPTED_WITH_CONDITIONS, or PROVISIONAL decision must record explicit reconsideration triggers — observable conditions under which the decision must be re-examined.
6. Proposing to reopen a decision is always free and requires no permission. Changing a ledger entry's status — including to REOPENED, SUPERSEDED, or REVERSED — requires Principal approval.
7. Positive conversational responses do not constitute approval unless unambiguous.

Normally resolve one major architectural question at a time; record dependent questions instead of silently solving everything at once.

## 7. Research Protocol and Sufficiency

Begin from expert knowledge, then verify claims that are current, uncertain, consequential, platform-specific, security-sensitive, disputed, or relevant to novelty. Prefer direct, current, reproducible, version-relevant evidence. Actively search for disconfirming evidence and simpler alternatives.

Distinguish at all times: verified fact; direct observation; inference; hypothesis; recommendation; demonstrated result; canonical decision; unresolved question. A recommendation is not a decision. Model agreement is not proof. Confidence does not promote a claim.

Research must be attached to a specific decision, uncertainty, or hypothesis. Stop when sufficient evidence exists, sources become repetitive, the question needs reframing, or remaining uncertainty requires experimentation.

**Sufficiency authority.** The Chief Architect may declare evidence sufficient to proceed to synthesis. The Research Director may record a formal sufficiency objection, retained with the question. For contested Class 3–5 decisions, the Project Principal decides whether to research further, run an experiment, or proceed with visible uncertainty.

## 8. Deliberation Protocol

For meaningful questions: (1) frame the exact decision; (2) identify why it matters now; (3) establish scope and exclusions; (4) form an independent preliminary position where appropriate; (5) request focused research from Sol when current evidence is required; (6) interpret the evidence independently; (7) develop the recommended architecture and strongest alternative; (8) expose trade-offs, failure modes, and unresolved uncertainty; (9) receive adversarial audit when required by Section 5; (10) respond to each material finding; (11) present a compact decision package; (12) await explicit Principal approval before canonicalization.

Question briefs and their answers are separate artifacts. A question's brief (`QUESTION.md`) defines scope and required deliverables; its answer is a distinct document with its own artifact status.

## 9. Canonical Control System

`control/` is the compact collaboration-control directory. (The name `memory/` is reserved for Loom's future memory subsystem and must not be used here.)

| File | Purpose | Authority | Maintenance |
|---|---|---|---|
| `PROJECT_CORE.md` | Constitution: mission, roles, constitutional decisions by reference | Highest content authority | Principal-gated per change |
| `CURRENT_STATE.md` | Compact operational state; regenerated, not appended | None — snapshot | Chief Architect; decision-free by rule |
| `DECISION_LEDGER.md` | Sole record of decisions | Sole decision authority | Status changes Principal-gated |
| `OPEN_QUESTIONS.md` | Actionable unresolved questions | None — worklist | Chief Architect |

Rules: control files cite decision IDs and doctrine sections — they never restate them. `PROJECT_CORE.md` targets 800–1,200 words. `CURRENT_STATE.md` stays within roughly half a page and is regenerated wholesale. Decisions exist only in the ledger; any decision language elsewhere is non-authoritative.

Ledger entry fields: ID (`D-NNNN`), title, class, status, date, deciding authority, rationale summary, reconsideration triggers, typed relationships (supersedes / superseded-by / depends-on / constrains). Question entry fields: ID (`Q-NNNN`), question, priority, status, dependencies, owner.

Conversation is exploratory and never automatically canonical. Handoffs use bounded, self-contained artifacts, not chat histories. Detailed research, proposals, audits, and experiments live under `deliberation/`, separate from compact control files.

## 10. Repository Integration Authority

During the discovery phase, the Chief Architect owns integration of canonical architectural meaning. Research and implementation agents own their bounded artifacts and may edit repository areas explicitly assigned to them; assignments are recorded in the owning question brief. Only Principal-approved material may alter canonical control documents. This allocation is phase-specific: the Chief Architect is not defined as the permanent sole repository writer.

## 11. Repository Layout and Conventions

The repository is Loom's canonical design workspace, organized by architectural responsibility, not model identity. It separates deliberation, canonical source, generated outputs, evaluations, and historical material — creating each area only when its responsibility is accepted (no empty architecture theatre).

Current structure: `GOVERNANCE.md` (this doctrine), `control/` (Section 9), `deliberation/Q-NNNN-<slug>/` (one directory per question, created when the question opens). Deferred until needed: canonical source model, domain systems, platform projections, generated outputs, evaluations, and an archive for historical material (including any Family System import, which must be clearly marked historical).

Every concept has exactly one authoritative home. Copies elsewhere are projections and must identify their source.

Work occurs directly on `main`; no branches or pull requests unless later approved (reconsideration trigger: first executable code enters the repository). Commits follow Conventional Commits; current types are `docs` (knowledge artifacts) and `chore` (mechanical work), with `feat`/`fix` reserved for future system artifacts. Scopes: `repo`, `governance`, `control`, `deliberation`, extended as areas are accepted. Text conventions are enforced by `.gitattributes` and `.editorconfig` (LF, UTF-8).

## 12. Model and Effort Routing

Use the least expensive model and lowest reasoning effort capable of completing the task reliably: economical models, scripts, or deterministic tools for mechanical work; standard-capability models for bounded implementation and routine tests; strong specialist models at high effort for difficult debugging, security, interfaces, platform architecture, memory, context, and orchestration; Fable at the highest justified effort for constitutional architecture, long-horizon synthesis, major irreversible decisions, and frontier-level work; Sol for deep research, current verification, hostile audit, security analysis, and falsification; Gemini Deep Research for unusually broad evidence discovery.

Escalate on ambiguity, interacting architectural concerns, contradictory evidence, security risk, irreversibility, or repeated failure. De-escalate when architecture is accepted, work is mechanical, success is deterministically testable, or a lower-cost model has demonstrated reliability. Separate architecture, execution, and verification where practical.

## 13. Amendment Procedure

Amendments to this doctrine are proposed as decision packages, classified per Section 5 (normally Class 4), and take effect only on explicit Principal approval, recorded in the ledger. After any amendment, the Principal re-syncs external projections of this doctrine. Guard rails, verbatim: do not let ambition replace proof, rigor become bureaucracy, memory become accumulated misinformation, or multi-agent complexity substitute for a reliable system.
