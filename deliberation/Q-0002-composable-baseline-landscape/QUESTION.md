# Q-0002 — Composable Baseline and Residual-Gap Landscape

| | |
|---|---|
| Artifact | deliberation/Q-0002-composable-baseline-landscape/QUESTION.md |
| Status | ACCEPTED (Principal 2026-07-10) |
| Owner | Research Director (Sol) |
| Priority | 1 |
| Dependencies | D-0009; AUDIT_DISPOSITION.md §5 (governing hypothesis) |
| Downstream | Q-0001 rewrite; Q-0003 opening decision; D-0003 feasibility; D-0006 reconsideration |
| Provenance | Derived from Sol's proposed Q-0002 brief (2026-07-10), amended by Principal: research-only; thresholds deferred to Q-0005 |

## Primary Question

> Can a low-complexity composition of current standards, repository conventions, configuration projectors, native platform controls, policy tools, durable runtimes, and assurance mechanisms cover the operating-invariant needs stated in AUDIT_DISPOSITION.md §5 — and where it cannot, what exact residual survives, and is each surviving gap a missing primitive, missing standard, missing integration, missing usability layer, missing adoption mechanism, missing assurance layer, or a terminology problem?

This is not "which harness has every feature?" It is "what is the strongest sufficient baseline, including ordinary combinations?" — tested with equal hostility toward H0 and H1 (D-0009).

## Hard Constraints (Principal amendments)

1. **Research-only.** No platform installation experiments, no projection experiments, no conformance fixtures, no execution traces. Desk research and source-code/documentation inspection only. All experimental work belongs to Q-0004 and must be specified, not performed.
2. **No thresholds.** No user-significance or materiality thresholds are proposed or applied here; they are defined in Q-0005. Q-0002 reports gap sizes and burden estimates descriptively.
3. Also excluded: user interviews; economic threshold determination; final invariant design; domain-transfer investigation; any Loom architecture; novelty claims; canonical changes.

## Required Determinations (deliverable spine)

1. The strongest realistic composable baseline: a concrete on-paper reference stack with named components, versions, and responsibilities.
2. The responsibilities each component covers, in the shared degradation vocabulary.
3. The integration and operational burden of that baseline: setup expertise, moving parts, failure modes, maintenance surface against vendor churn — evidence-based estimates, not advocacy.
4. Which claimed gaps survive (per the residual hypothesis's four capabilities: declared invariants in one source; projection preserving native extensions; pre-execution capability/degradation reporting; re-verification after change) — plus the epistemic-governance residual from AA-007.
5. The kind of each surviving gap: primitive / standard / integration / usability / adoption / assurance / terminology.
6. Which open questions require experiments rather than further research — written as concrete, executable experiment specifications for Q-0004.

## Hypotheses Under Test (symmetric)

- **H0 Existing-stack sufficiency:** the composed baseline satisfies the declared needs without new architecture. If supported → path narrows to stop or thin documentation.
- **H1 Residual conformance gap:** reuse exists but no adoption-ready invariant declaration, mapping, degradation reporting, and re-verification layer. If supported → Q-0003 opens.
- **H2 Irreducible-platform:** important differences are intentionally irreducible; common abstraction is trivial or destructive. If supported → thin portable core + native overlays, or reject portability beyond instructions/skills.
- **H3 Governance-integration:** governance is representable/enforceable with existing mechanisms but integration is too costly or unusable. If supported → gap is productization/UX, not architecture.
- **H4 Significance (documentary only):** documented evidence for/against a qualifying multi-platform operator population — repository analysis and published studies only; interviews are Q-0005.
- **H5 Validation feasibility (specification-attempt only):** can operating invariants even be stated in typed, testable form using existing schema/policy formalisms? One focused specification attempt on paper; if it fails, D-0003's trigger information.
- **H6 Contribution:** an existing project/standard has the architectural fit and governance openness to host the residual. If supported → contribution path recommended.

Domain transfer (former H7) is excluded (Q-0006, deferred).

## Baseline Categories (B-1..B-10)

B-1 coding-agent platforms (Claude Code; Codex surfaces; Kilo Code; Cursor; GitHub Copilot; one architecturally contrasting open-source harness). B-2 portable repository conventions (AGENTS.md; Agent Skills; shared-Markdown/symlink patterns; hierarchical instruction discovery). B-3 configuration projectors and compatibility tools (Ruler; Spec Kit; ≥2 additional maintained projectors found in research; home-grown generator baselines). B-4 protocols (MCP; A2A; capability-discovery/authorization extensions; OpenTelemetry GenAI). B-5 agent and workflow runtimes (LangGraph-class; AutoGen-class; agent SDKs; Temporal-class; one lightweight runtime) — surveyed for responsibility coverage only. B-6 persistent project systems (Git/CI; ADRs and ledgers; task systems; memory systems; event logs). B-7 configuration and policy systems (JSON Schema; CUE; OPA; Terraform-pattern planning/adapters). B-8 provenance and assurance (PROV; in-toto/SLSA; SACM-class or lighter). B-9 model-driven and compiler prior art (PIM/PSM, IRs, generation, feature models, adapter architectures, conformance testing). B-10 user workarounds (copies, symlinks, shared repos, scripts, containers, deliberate lock-in). These are real baselines, not strawmen.

## Analytical Reference Scenarios (desk lenses, not experiments)

Assess documented capability of each baseline against: role/allowed-action restriction; mandatory evidence or source recording; human approval before a defined action; durable decision/task-state handoff; required validation before completion; explicit unsupported-capability reporting; one platform-native extension that must remain available.

## Evidence Standards

Per GOVERNANCE.md §7 plus: source hierarchy (normative specs → official docs → source repos/release notes → reproducible code inspection → peer-reviewed/preprint with methods → technical reports → issue trackers → community reports as leads only); every claim dated and versioned or marked rolling; disconfirming evidence sought first; every finding tagged to the hypothesis/determination it bears on; per-system evidence records (version, configuration surfaces, semantic scope, hierarchy/override rules, enforcement boundaries, state behavior, projection support, degradation behavior, testability, security model, adoption signal, maintenance status, contradictions, evidence limitations); no inference of absence from missing search results; marketing labels ("agent OS") are not architectural evidence. The audit's SR-02..SR-26 must be re-verified before being relied upon (only SR-01 is independently verified).

## Capability and Degradation Vocabulary (mandatory)

Every assessed construct is classified: **Native / Mapped / Emulated / Unsupported / Unverifiable / Extension.** No construct may disappear silently from the comparison.

## Path Logic

Q-0002 can **eliminate** paths, not confirm the Core path. Outputs map to: (a) evidence H0 holds on paper → recommend stop/contribute pending Q-0004 confirmation; (b) residual survives → specify Q-0003/Q-0004; (c) contribution fit found → scored contribution assessment (coverage, adoption, governance fit, control, cost, reversibility — per AA-016). The independent-Core path can only be *permitted for further investigation* by later questions, never selected here.

## Stop Conditions

Stop and synthesize when: two successive evidence passes produce no material new baseline or contradiction; the composed baseline clearly covers the declared needs on paper; remaining uncertainty requires an experiment (hand off to Q-0004 spec); H5's specification attempt fails after one focused effort; a contribution path clearly dominates; the problem decomposes into unrelated responsibilities; sources become repetitive; or the Principal accepts remaining uncertainty. Do not continue merely to accumulate sources.

## Deliverables

1. Landscape report (dated, versioned, source-linked, by category).
2. Capability matrix (system × scenario, degradation vocabulary).
3. Composable-baseline reference architecture (on paper) with burden assessment.
4. Gap-survival and gap-typing table.
5. Experiment specifications for Q-0004.
6. H5 specification-attempt result.
7. Contribution assessment (scored).
8. D-0006 assessment: confirm / revise / replace / defer.
9. D-0003 feasibility signal.
10. Q-0001 rewrite instructions: claims to reject, narrow, retain, add.
11. Decision package: paths eliminated, paths remaining, with evidence.

## Exit Criteria

Q-0002 closes when the six Required Determinations are answered with sourced evidence, the deliverables are UNDER_REVIEW, and the Chief Architect declares sufficiency (Sol may record a formal objection; contested items escalate per GOVERNANCE.md §7).
