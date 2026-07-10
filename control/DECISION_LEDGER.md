# Decision Ledger

| | |
|---|---|
| Artifact | control/DECISION_LEDGER.md |
| Authority | Sole record of Loom decisions (GOVERNANCE.md §9) |
| Change control | Status changes require Project Principal approval |

Entry fields: ID, title, class (GOVERNANCE.md §5), status (§4), date recorded, deciding authority, rationale, reconsideration triggers, typed relationships. Decisions exist only here; decision-like text elsewhere is non-authoritative.

---

## D-0001 — Loom's Core is vendor-, domain-, and platform-independent

- Class: 4 (Constitutional) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: Independence from any model provider, domain, or execution platform is Loom's defining identity commitment; without it, Loom collapses into a platform-specific harness.
- Reconsideration triggers: evidence that independence imposes costs that defeat Loom's purpose (e.g., no projection can preserve meaning across at least two platforms without unacceptable degradation); failure of the Q-0001 problem statement under falsification.
- Relationships: constrains D-0004, D-0005, D-0006.
- Watch (2026-07-10, per AA-009/D-0009): the domain-independence commitment currently precedes any domain-transfer evidence and may be shaping problem framing rather than responding to it. No reopening; tension recorded. Domain generality is a separately tested proposition, deferred past the first Domain System.

## D-0002 — Evidence-Governed Advancement and the Grounded Trident govern significant Loom work and outputs

- Class: 4 (Constitutional) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: Frontier Grounding, Measured Advance, and Original Synthesis — held together by Proof, constrained by Reality — prevent unexamined novelty claims and ungrounded architecture (GOVERNANCE.md §3).
- Reconsideration triggers: demonstrated pattern of the method preventing progress (rigor becoming bureaucracy) or producing decisions later shown wrong for reasons traceable to the method itself.
- Relationships: constrains all Class 3–5 decisions.

## D-0003 — Define once, preserve meaning, project deliberately, validate independently

- Class: 4 (Constitutional) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: The portability principle governing the relationship between canonical definitions and platform projections. The specific compilation/projection mechanism remains an unresolved design question and is deliberately NOT decided here.
- Reconsideration triggers: independent validation proves impractical across two real adapters; meaning preservation proves untestable in practice.
- Relationships: depends-on D-0001; constrains D-0006.
- Watch (2026-07-10, per AA-003/D-0009): "preserve meaning" and "validate independently" lack operational definitions and oracles. Practical feasibility is under investigation (Q-0002 H5, then Q-0003/Q-0004). Status unchanged pending evidence.

## D-0004 — Software engineering is the first reference Domain System

- Class: 1 (Operational) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: Sequencing choice: SE offers the richest current agent ecosystem, the best evaluation surface, and the Principal's working context. It orders work; it does not bound Loom's domain generality (D-0001).
- Reconsideration triggers: evidence from Q-0001/Q-0002 that the SE domain is distorting Core design; identification of a domain that would better exercise domain generality before Domain System work begins.
- Relationships: constrained-by D-0001.

## D-0005 — Kilo Code is the first platform adapter and proving ground

- Class: 1 (Operational) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: Kilo is the first implementation environment, not Loom's conceptual boundary. A concrete proving ground is needed for validation of projections.
- Reconsideration triggers: Kilo capability limits begin distorting Core design; Kilo ceases to be viable or maintained; a materially superior proving ground appears before adapter work begins.
- Relationships: constrained-by D-0001, D-0003.

## D-0006 — Core → Domain System → Platform Adapter is the current working decomposition

- Class: 3 (Architectural) · Status: PROVISIONAL · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: A working three-layer decomposition adopted to make discovery-phase work expressible. It has not been validated against the current harness landscape and may be wrong in layer count, boundaries, or kind.
- Reconsideration triggers: Q-0002 landscape findings; the first projection experiment; any evidence that a different decomposition better satisfies D-0001 and D-0003. Must be re-examined before any canonical source model is defined.
- Watch (2026-07-10, per D-0009): the Q-0002 reconsideration trigger is LIVE. Q-0002 must deliver a confirm/revise/replace/defer assessment.
- Relationships: depends-on D-0001, D-0003.

## D-0007 — Bootstrap governance, authority, status, research-sufficiency, and integration rules

- Class: 4 (Constitutional) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: Establishes GOVERNANCE.md as canonical doctrine: roles, status vocabularies, Class 0–5 taxonomy and audit policy, decision lifecycle, sufficiency protocol, and discovery-phase integration authority.
- Reconsideration triggers: process friction exceeding value at discovery scale; first multi-agent integration conflict the rules cannot resolve; Principal-directed amendment.
- Relationships: constrains all project conduct; establishes GOVERNANCE.md.

## D-0008 — Bootstrap repository structure and repository conventions

- Class: 2 (Component) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: Minimal structure (README, GOVERNANCE.md, control/, progressive deliberation/) with LF/UTF-8 text conventions and Conventional Commits; deferred areas created only when their responsibilities are accepted.
- Reconsideration triggers: first executable code entering the repository (re-examine main-only branch policy); first generated outputs or evaluations requiring homes; evidence the structure impedes work.
- Relationships: depends-on D-0007.

## D-0009 — Q-0001 audit disposition, revised residual hypothesis, and research resequencing

- Class: 3 (Architectural) · Status: ACCEPTED · Recorded: 2026-07-10 · Authority: Project Principal
- Rationale: Sol's adversarial audit (verdict: revise substantially) is accepted; the Chief Architect's disposition of AA-001..AA-024 is ratified, including AA-007 PARTIALLY_ACCEPT and the H0/H1 symmetry ruling. The Q-0001 problem is narrowed to a conformance-and-assurance hypothesis (AUDIT_DISPOSITION.md §5). Research resequenced: Q-0002 composable-baseline landscape (research-only) → Q-0003 invariants/conformance semantics (only if residual survives) → Q-0004 projection/conformance experiment → Q-0005 significance/materiality (defines thresholds) → domain transfer deferred past first Domain System. Conditions: Q-0002 contains no experiments; no significance/materiality thresholds are set before Q-0005; a residual below threshold rejects the independent-Core path.
- Reconsideration triggers: Q-0002 findings materially contradicting any disposition ruling; Q-0002 unable to produce decidable gap-typing; discovery that the audit's factual basis (SR-02..SR-26, unverified) is materially wrong.
- Relationships: depends-on D-0002, D-0007; constrains Q-0001..Q-0006; establishes watches on D-0001, D-0003, D-0006.
