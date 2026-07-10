# Q-0001 Adversarial Audit — Loom Problem Hypothesis

| Field | Value |
|---|---|
| Artifact | deliberation/Q-0001-loom-problem-hypothesis/ADVERSARIAL_AUDIT.md |
| Status | ACCEPTED (as evidence artifact; verdict accepted by Principal 2026-07-10; findings dispositioned in AUDIT_DISPOSITION.md) |
| Prepared | 2026-07-10 |
| Author | Sol (Research Director) |
| Provenance | Received via Project Principal, 2026-07-10; recorded verbatim by Chief Architect |
| Scope | Falsification-oriented audit of the DRAFT PROBLEM_STATEMENT.md |
| Authority | None; recommendation for Project Principal review |

## 1. Audit Verdict

**Verdict: revise substantially.**

The draft identifies a plausible operational problem: advanced users may incur real duplication, drift, capability loss, and revalidation work when they maintain sophisticated agent configurations across platforms.

It does not yet establish the stronger proposition that:

1. the problem is widespread or significant enough to justify a new general architecture;
2. ordinary repository engineering plus emerging cross-platform standards are insufficient;
3. "agentic operating architecture" is a coherent product or architecture category;
4. independent semantic-preservation validation is defined well enough to implement or test; or
5. Loom's proposed canonical-source and projection pattern differs materially from established model-driven, configuration-generation, policy-as-code, provenance, and assurance patterns.

The central absolute—"there exists no evidence-validated way"—is too broad. Current platforms already expose overlapping instruction, skill, subagent, memory, hook, permission, MCP, and validation mechanisms. Cross-tool conventions now include AGENTS.md and Agent Skills; projectors such as Ruler generate native configurations from a shared source; Spec Kit maintains one specification-led workflow across many coding agents; and established engineering systems already supply model projection, policy enforcement, durable execution, provenance, and assurance mechanisms.

No single reviewed system integrates the entire Loom draft. That establishes a possible integration gap, not the absence of an architecture.

The strongest defensible residual hypothesis is:

> **[Hypothesis]** A residual gap may exist for a small, typed, cross-platform conformance profile and adapter-test toolchain that composes existing standards, reports unsupported capabilities, and measures preservation of declared operating invariants across heterogeneous agent platforms.

That is narrower than a domain-general "agentic operating architecture." It may justify an open conformance project, compatibility layer, or contribution to existing projects. It does not yet justify a new Core.

## 2. Blocking Findings

| ID | Severity | Affected claim | Issue type | Exact problem | Evidence or reasoning | Required correction | Blocks acceptance |
|---|---|---|---|---|---|---|---|
| AA-001 | Critical | One falsifiable statement; Sections 2–4 | Scope / architecture | The draft combines at least six problems: configuration portability, semantic fidelity, governance enforcement, memory transfer, durable execution, and domain transfer. Failure of one does not establish the others. | AGENTS.md, Agent Skills, MCP, native hooks, workflow runtimes, and provenance systems address different layers. Their separation is normal architecture, not necessarily fragmentation. | Split the statement into independently testable problem dimensions and identify which combination is Loom's minimum target. | Yes |
| AA-002 | Critical | F-1 | Falsifiability / baseline | F-1 requires one stable, adopted system to provide the entire integrated outcome. This is an artificially strong monolith test. | Ordinary engineering commonly composes standards and tools. Terraform, providers, policy engines, CI, provenance, and workflow runtimes are separate by design. | Test the strongest composable baseline, not only single products. Predeclare required outcomes and acceptable residual gaps. | Yes |
| AA-003 | Critical | "Meaning preserved" and "independently validated" | Terminology / evidence burden | Neither "meaning," "preservation," nor "independent validation" has an operational definition or oracle. | LLM behavior is probabilistic. Platform capabilities, system prompts, tools, permissions, and models differ. Behavioral identity is neither achievable nor necessarily desirable. | Define typed invariants, permitted variation, degradation classes, test fixtures, evaluators, confidence thresholds, and false-positive/false-negative budgets. | Yes |
| AA-004 | High | Sections 1–2; F-2 | Significance | The only reported pain evidence is n=1. The intended-user population has not been sized or shown to have material unmet cost. | A 2026 empirical study found substantial repository configuration activity, but it did not establish the population of expert multi-platform operators needing portable governance architectures. | Conduct a segmented user study and quantify configuration duplication, migration time, failures, and willingness to adopt a new layer. | Yes |
| AA-005 | High | BC-1–BC-7 | Baseline | The baseline taxonomy omits the strongest hostile alternatives: configuration projectors, model-driven engineering, policy-as-code, IaC, workflow engines, provenance, and assurance cases. | Ruler, Spec Kit, OMG MDA, CUE, OPA, Terraform, Temporal, PROV, in-toto, and SACM directly cover pieces of the proposed pattern. | Add these categories and compare Loom against a composed reference stack. | Yes |
| AA-006 | High | Sections 2–4 | Hidden assumption | The draft repeatedly treats "not integrated in a coding harness" as "architecturally missing." | Native platforms already provide many mechanisms; adjacent systems provide enforcement and evidence. Integration and usability may be missing while architecture is not. | Distinguish missing primitive, missing standard, missing integration, missing UX, and missing adoption. | Yes |
| AA-007 | High | GH-3; C-5 | Factual / baseline | The binary claim that governance is prose the harness cannot check is false as stated. | Claude Code and Codex hooks can block lifecycle actions; Codex documentation recommends pairing AGENTS.md with linters and hooks; OPA and CUE provide testable policy and configuration validation. | Change the claim to the narrower possibility that governance enforcement is not portable or uniformly integrated. | Yes |
| AA-008 | High | GH-1 | Factual / terminology | "No widely adopted mechanism" is overbroad because AGENTS.md is explicitly cross-agent, Agent Skills is an open format, and configuration projectors exist. | The current empirical literature describes AGENTS.md as an emerging interoperable standard; the official site lists broad tool support. | Limit GH-1 to semantics not already covered by portable instructions and skills. Define adoption thresholds. | Yes |
| AA-009 | High | GH-4; D-0001 relationship | Scope / architecture | Domain generality is asserted as a supporting gap, while domain independence is already a constitutional Loom commitment. If domain transfer is not demonstrated, the constitutional scope may be driving the problem rather than responding to it. | General agent frameworks are not coding-specific, and current Codex product surfaces advertise non-code workflows. This does not prove transfer, but it defeats the coding-only presumption. | Treat domain generality as a separate hypothesis and require evidence before it remains a Core obligation. | Yes |
| AA-010 | High | C-1–C-6 | Falsifiability | The consequences lack units, thresholds, sampling rules, counterfactuals, and causal attribution. | Different behavior can be an intended result of different models or tools; manual reconstruction can arise from team discipline rather than missing technology. | Give every consequence a measurement protocol and distinguish chosen variation, platform limitation, operator error, and abstraction failure. | Yes |
| AA-011 | High | "Platform churn converts every improvement into a private migration project" | Factual | This is an unsupported universal claim. Shared Markdown, symlinks, generators, CI, and native compatibility mechanisms can reduce migration work substantially. | Existing projector tools and repository conventions demonstrate counterexamples. | Replace with a measurable frequency-and-cost hypothesis. | Yes |
| AA-012 | High | Partial-failure rule | Falsifiability | The logic is asymmetric: partial evidence nearly always narrows Loom while preserving its central premise. | A hypothesis can become too small, too cheap, or too ordinary to justify a new project even if a residue remains. | Add economic and architectural materiality thresholds. A residual gap below threshold must reject the independent-Core path. | Yes |

## 3. Non-Blocking Findings

| ID | Severity | Affected claim | Issue type | Exact problem | Required correction | Blocks acceptance |
|---|---|---|---|---|---|---|
| AA-013 | Medium | "Agentic operating architecture" | Terminology | The term has no established boundary separating it from harness configuration, context engineering, workflow architecture, project governance, or platform abstraction. | Define it extensionally through required constructs and excluded constructs; do not use it as the category's proof. | No, if corrected |
| AA-014 | Medium | F-3 | Falsifiability | "Near-term roadmap" and "credibly covers" have no time or adoption threshold. | Define a fixed horizon, public commitments, and minimum independent implementations. | No |
| AA-015 | Medium | F-4 | Falsifiability | One domain-transfer case cannot establish generality; "without re-derivation" is undefined. | Measure reuse ratio and require multiple independent domains and operators. | No |
| AA-016 | Medium | F-5 | Falsifiability | "Strictly dominant path" is rarely provable for open-source contribution versus a new project. | Use a scored alternative analysis: coverage, adoption, governance fit, control, cost, and reversibility. | No |
| AA-017 | Medium | E-3 | Evidence burden | Issue trackers and community posts over-sample failures and active users. Absence of complaints is not evidence of no pain. | Triangulate repository analysis, interviews, task observation, and migration experiments. | No |
| AA-018 | Medium | E-4 | Scope | "Agent-OS attempts" is undefined and risks collecting projects sharing only a label. | Establish inclusion criteria based on responsibilities and interfaces, not names. | No |
| AA-019 | Medium | Explicit non-problems | Architecture | Excluding orchestration, security, UI, and hosted operation is reasonable, but the main claim still includes workflow discipline, memory, enforcement, and validation that depend on those layers. | Define composition boundaries and which guarantees Loom owns end-to-end. | No |
| AA-020 | Medium | C-2 | Hidden assumption | Cross-platform behavioral difference is classified as failure even when platform-specific capabilities intentionally add value. | Compare declared invariants while permitting explicitly chosen extensions. | No |
| AA-021 | Medium | C-3 | Terminology | "Silent degradation" needs a capability model defining required, optional, emulated, unsupported, and unverifiable states. | Introduce a degradation taxonomy before investigation. | No |
| AA-022 | Medium | GH-5 | Falsifiability | "Operators cannot predict system behavior" is too strong for nondeterministic systems. | Replace prediction with bounded observability, traceability, and invariant conformance. | No |
| AA-023 | Low | Intended-user exclusions | Significance | Excluding enterprises removes the segment most likely to pay for governance and assurance while retaining an expensive architecture ambition. | Explain whether this is sequencing or permanent product scope. | No |
| AA-024 | Low | Epistemic-status declaration | Claim discipline | Marking the document "hypothesis throughout" does not distinguish observations, inferences, recommendations, and unresolved terms claim by claim. | Tag material statements individually. | No |

## 4. Hypothesis-by-Hypothesis Assessment

| Hypothesis | Strongest supporting evidence | Strongest contrary evidence | Closest solutions | Gap type | Simpler combination | Assessment |
|---|---|---|---|---|---|---|
| GH-1 Portability | Platform-native files, hierarchy rules, permissions, agent definitions, and hooks still differ. | AGENTS.md is cross-agent; Agent Skills is open; Ruler projects shared instructions and agents; Spec Kit supports many coding-agent integrations. | AGENTS.md, Agent Skills, Ruler, Spec Kit | Mostly integration and compatibility; possibly usability | Repository source + AGENTS.md + skills + projector + CI | **Narrow substantially.** Portable instructions and procedures exist. Residual portability of permissions, hooks, memory, and agent topology remains plausible. |
| GH-2 Fidelity | Agent Skills marks allowed-tools experimental and variably supported; Ruler documents target-specific mappings and dropped fields; native semantics differ. | Schemas, golden outputs, policy tests, hooks, and task evals can validate declared invariants without a new general architecture. | Ruler dry runs, CUE, OPA, CI, eval frameworks | Technical assurance and specification | Capability manifests + adapter tests + invariant suite | **Survives narrowly.** This is the strongest candidate gap, but "semantic fidelity" must be replaced with testable invariants. |
| GH-3 Governance | Portable first-class constructs for epistemic status, decision authority, and evidence burden are not evident in the reviewed agent conventions. | Native permissions and hooks already enforce many actions; policy-as-code and assurance-case standards already represent rules, claims, and evidence. | Codex/Claude hooks, OPA, SACM, in-toto, Git/CI | Integration and UX, not primitive absence | Markdown/ADR + schema + OPA/CUE + hooks + signed evidence | **Partially falsified.** Enforcement exists; portable integrated authoring remains unproven. |
| GH-4 Domain generality | Coding-platform customizations are shaped by repositories, tests, diffs, and shell tools. | LangGraph, Temporal, A2A, MCP, and agent SDKs are not inherently coding-specific; current Codex workflows extend beyond code. | General agent runtimes, durable workflow engines | Empirical / usability | General runtime plus domain-specific skills and schemas | **Unsupported.** Requires transfer experiments; should not support Q-0001 until evidence exists. |
| GH-5 Coherence | Current configuration mechanisms are numerous, adoption of advanced mechanisms is shallow, and platform cultures differ. | Engineering systems routinely achieve coherence through versioned configuration, schemas, tests, plans, traces, and policy gates. | CUE, Terraform, OPA, OpenTelemetry, Spec Kit | Organizational discipline plus integration | Treat repository artifacts as code and validate in CI | **Reject as written.** Replace with measurable configuration comprehensibility and conformance outcomes. |

## 5. Falsification-Criterion Assessment

| Criterion | Assessment | Correction |
|---|---|---|
| F-1 Solved | **Unfairly high.** Requiring one adopted system to solve every layer lets Loom survive any composable baseline. | Compare Loom with the strongest low-complexity stack. Define mandatory outcomes and a residual-gap threshold before research begins. |
| F-2 No real pain | **Poorly framed negative.** Proving that users do not experience pain is unrealistic. | Estimate prevalence, severity, workarounds, and trend direction in a defined sample. Reject the general architecture if the qualifying segment or avoided cost falls below a Principal-approved threshold. |
| F-3 Convergence imminent | **Undefined.** Roadmaps are unstable and vendor commitments may not ship. | Use a 12–18 month horizon, a public specification or milestone, and at least two independent implementations or committed vendors. |
| F-4 Generality achieved | **Too weak and too vague.** One case does not establish generality. | Require at least two non-code domains, independent teams, a defined reuse ratio, and measured adaptation cost. |
| F-5 Better served by contribution | **Directionally correct, operationally impossible.** "Strictly dominant" is excessive. | Compare contribution, extension, compatibility layer, and independent Core using coverage, cost, governance, adoption, maintainability, and reversal cost. |
| Partial-failure rule | **Biased toward project survival.** It does not allow a real but immaterial gap to terminate Loom. | Add a materiality gate: a surviving gap must be large enough that existing combinations cannot solve it at acceptable cost. |

Recommended replacement for the central falsification test:

> **[Recommendation]** Loom's independent-Core premise fails if a documented, reproducible combination of existing conventions and tools preserves all Principal-approved mandatory invariants across two materially different platforms, reports unsupported capabilities before execution, and passes the conformance suite at an acceptable maintenance cost. No single-product requirement applies.

## 6. Intended-User and Significance Assessment

**Current status: unresolved and blocking.**

The draft defines a plausible but unusually narrow population: expert individuals and small teams performing long-horizon, high-stakes work across multiple agent platforms while maintaining deliberate governance.

No evidence currently establishes:

- how many such operators exist;
- how often they use multiple platforms concurrently;
- which configuration dimensions they need to port;
- how much time or failure cost the problem creates;
- whether they want another architectural layer;
- whether their requirements converge enough to support one reusable abstraction; or
- whether platform-specific optimization matters more than portability.

The 2026 harness-engineering study supplies useful evidence that repository-level agent configuration is real and that configuration practices differ by tool. It does not establish Loom's exact user segment or economic significance. [The current study analyzed 2,853 repositories and found context files dominant while advanced mechanisms remained uncommon.](https://arxiv.org/abs/2602.14690)

Required significance research:

1. Recruit at least 8–12 qualifying operators across at least three organizations or independent practices.
2. Inventory their real configurations and identify multi-platform overlap.
3. Measure setup, migration, drift correction, and incident costs.
4. Observe at least two migrations or cross-platform reproductions.
5. Test whether a lightweight shared-source toolchain removes most of the pain.
6. Record willingness to maintain schemas, adapters, and conformance tests.
7. Define a Principal-approved minimum prevalence or avoided-cost threshold before interpreting results.

**[Inference]** The population may be strategically valuable but niche. A niche can justify a focused open-source compatibility tool; it does not automatically justify a domain-general architecture.

## 7. Closest Prior Art

| Prior art | What it already supplies | Remaining difference from the surviving Loom formulation |
|---|---|---|
| [AGENTS.md](https://agents.md/) | Portable repository guidance with hierarchical project scoping across many coding agents | Unstructured Markdown; no normative semantics, capability negotiation, or conformance oracle |
| [Agent Skills](https://agentskills.io/specification) | Portable SKILL.md packages with instructions, scripts, references, assets, progressive disclosure, and validation | Tool permissions are experimental and implementation-dependent; does not define whole-system governance |
| [MCP 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) | Standardized tool, resource, prompt, capability-negotiation, and authorization interfaces | Does not define operator governance or project architecture |
| [A2A 1.0](https://a2a-protocol.org/latest/specification/) | Agent discovery, capability declaration, task lifecycle, messages, artifacts, streaming, and interoperability | Runtime protocol, not source-to-platform configuration projection |
| [Codex customization](https://developers.openai.com/codex/concepts/customization) | AGENTS.md, memories, skills, MCP, subagents, rules, plugins, and hooks | Native semantics; no cross-vendor guarantee |
| [Claude Code](https://code.claude.com/docs/en/memory) | Hierarchical instructions, rules, skills, subagents, memory, permissions, hooks, and MCP | Native semantics differ; prose instructions are not themselves hard enforcement |
| [Kilo Code customization](https://kilo.ai/docs/customize) | Modes/agents, rules, instructions, subagents, permissions, agents.md, workflows, skills, and MCP | Platform-specific format and execution behavior |
| [Cursor rules](https://docs.cursor.com/context/rules-for-ai) | Scoped project rules, user rules, and AGENTS.md compatibility | Primarily prompt-context portability; limited common semantics |
| [GitHub Copilot custom agents](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents) | Markdown agent profiles with tools and MCP configuration | GitHub-specific lifecycle and capability semantics |
| [Ruler](https://github.com/intellectronica/ruler) | Central instructions and agent definitions projected to Claude, Cursor, Codex, and Copilot native locations | Some target fields are ignored or mapped; no independent behavioral conformance proof |
| [GitHub Spec Kit](https://github.github.com/spec-kit/) | Specification-led workflow, generated agent integrations, extensions, presets, and governance gates across 30+ integrations | Software-development workflow rather than a general operating-semantics model |
| [LangGraph](https://docs.langchain.com/oss/python/langgraph/persistence) | Typed graph state, checkpointing, memory, replay, human intervention, and fault recovery | Application runtime rather than coding-platform configuration portability |
| [Temporal](https://docs.temporal.io/temporal) | Durable execution, event history, replay, recovery, workflow versioning, and long-lived state | General workflow runtime; does not project agent harness configurations |
| [OpenTelemetry GenAI conventions](https://opentelemetry.io/blog/2026/genai-observability/) | Cross-vendor trace and metric vocabulary for model and tool activity | Observability evidence, not intended-behavior definition |
| [OMG MDA](https://www.omg.org/mda/) | Platform-independent models, platform-specific models, transformations, and generated implementations | Generic and heavyweight; not specialized for probabilistic agent behavior |
| [CUE](https://cuelang.org/docs/concept/how-cue-enables-configuration/) | Typed constraints, configuration generation, multi-format output, and validation | Data/configuration semantics, not complete agent behavior |
| [OPA](https://www.openpolicyagent.org/docs) | Domain-agnostic policy-as-code, tests, and enforcement | Requires integration with platform events and structured inputs |
| [Terraform](https://developer.hashicorp.com/terraform/intro) | Declarative source, provider adapters, planning, state, drift comparison, and approval | Infrastructure domain; illustrates rather than directly solves the agent problem |
| [W3C PROV-O](https://www.w3.org/TR/prov-o/) | Interoperable provenance model for entities, activities, agents, and relationships | Provenance only |
| [in-toto](https://in-toto.io/docs/getting-started/) | Authorized-step layouts, signed execution evidence, and verification | Supply-chain domain; useful assurance pattern |
| [OMG SACM 2.3](https://www.omg.org/spec/SACM/2.3) | Machine-readable claims, arguments, and evidence for assurance cases | Heavyweight and assurance-focused; not an agent-harness definition |

## 8. Strongest Case That Loom Is Unnecessary

A repository can already use: AGENTS.md for portable project guidance; Agent Skills for reusable procedures, scripts, references, and assets; MCP for tools and shared data; A2A where independently deployed agents must interoperate; Ruler or Spec Kit to generate platform-native files; platform-native hooks, permissions, and sandboxes for enforcement; CUE or JSON Schema for configuration validation; OPA and CI for policy checks; Git, ADRs, task ledgers, and maintained documentation for durable project state; LangGraph or Temporal only where durable executable workflows are needed; OpenTelemetry for traces; PROV, in-toto, or SACM patterns for provenance and assurance; and platform-specific overlays for capabilities that should not be reduced to a lowest common denominator.

This composition can implement "define once, project deliberately, validate" for declared invariants without creating a new agent operating architecture.

Its advantages are substantial: standards and tools already have users and maintainers; each component has a narrow responsibility; platform-specific value is retained; adoption can be incremental; failed abstractions can be replaced locally; and Loom avoids owning an ever-changing semantic model of every vendor platform.

The strongest objection is that users must integrate these pieces themselves, and no reviewed system supplies one small conformance model covering roles, authority, evidence discipline, degradation reporting, and cross-platform adapter tests.

That objection supports an integration and assurance toolchain—not yet a new Core.

## 9. Strongest Surviving Problem Formulation

> **[Hypothesis]** Expert operators who maintain governance-heavy, long-running agent workflows across multiple platforms may lack an adoption-ready conformance profile and toolchain that composes existing standards into one versioned source of declared operating invariants; generates or configures platform-specific implementations without erasing deliberate extensions; reports unsupported or emulated capabilities before use; and evaluates whether each platform continues to satisfy those invariants after platform, model, or configuration changes.

Classification of this formulation: **Technical** (adapter mappings, capability manifests, schemas, test harnesses); **Operational** (keeping mappings and test fixtures current); **Usability** (making existing practices adoptable without architecture expertise); **Economic** (uncertain; user population and avoided cost are unproven); **Terminological** (should initially be called a conformance/profile problem, not a new "agentic operating architecture"); **Architectural originality** (unproven; likely an agent-specific synthesis of MDA, policy-as-code, IaC planning, provenance, and assurance patterns).

## 10. Required Revisions Before Acceptance

1. Replace the single compound problem statement with independent dimensions: portable instructions and procedures; capability and permission mapping; persistent state portability; governance enforcement; observability and provenance; conformance evaluation; domain transfer.
2. Remove factual absolutes including "there exists no way," "nothing guarantees," and "every improvement."
3. Define a minimum viable set of operating invariants.
4. Define the exact semantics Loom would own and those delegated to platforms or existing standards.
5. Replace behavioral equality with invariant conformance plus permitted platform extensions.
6. Add a capability/degradation taxonomy: native, mapped, emulated, unsupported, unverifiable.
7. Add configuration projectors and adjacent engineering systems to the baselines.
8. Replace F-1 with a composable-baseline test.
9. Add materiality and economic stop conditions.
10. Make C-1–C-6 measurable, with units and attribution rules.
11. Separate missing architecture from missing integration, productization, and usability.
12. Make domain generality a separately tested proposition.
13. Define intended-user qualification and significance thresholds.
14. Require an ordinary-engineering reference implementation as the hostile control.
15. Require at least one projection/conformance experiment before accepting D-0003 as practically feasible.
16. Do not define a canonical Loom metamodel until Q-0002 shows a residual that existing schemas or profiles cannot express economically.

## 11. Research Limitations

- This was a read-only desk-research and adversarial-framing pass, not the final Q-0002 landscape investigation.
- No platform was installed or exercised in controlled cross-platform experiments.
- No user interviews, migration observations, or willingness-to-adopt research were conducted.
- Rolling product documentation can change; all sources were accessed on 2026-07-10.
- Some platform pages do not publish one stable product version; those entries are identified as rolling documentation.
- Public GitHub repository studies overrepresent open-source software and observable configuration files.
- The empirical studies establish configuration activity, not the causal effect of configuration on correctness or the size of Loom's target population.
- Ruler and similar projects demonstrate feasibility, not production-grade semantic preservation.
- The absence of an integrated equivalent in this source set is not evidence of novelty or field-wide absence.
- Independent semantic validation remains unresolved until Loom defines invariants and evaluator reliability.

## 12. Source Register

Access date for every entry: **2026-07-10**. (SR-01 through SR-26 as delivered; register preserved verbatim in the audit's source. Spot-verification status: SR-01 (agents.md) independently verified by Chief Architect 2026-07-10; all other entries unverified pending Q-0002.)

| ID | Source and version/date | Claim status and scope | Limitations / contradictory evidence |
|---|---|---|---|
| SR-01 | [AGENTS.md official site](https://agents.md/), rolling | **Verified fact:** open Markdown convention with cross-agent support and nested scoping | No typed semantics or conformance mechanism; listed adoption is not equivalent to deep use |
| SR-02 | [Agent Skills specification](https://agentskills.io/specification), rolling | **Verified fact:** portable skill structure, metadata, resources, scripts, progressive loading, validation | allowed-tools is experimental and support may vary |
| SR-03 | [MCP specification 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25) | **Verified fact:** tools, resources, prompts, capability negotiation, lifecycle, authorization | Explicitly not an operating-governance specification; enforcement remains host responsibility |
| SR-04 | [A2A specification 1.0](https://a2a-protocol.org/latest/specification/) | **Verified fact:** cross-framework agent discovery and task interoperability | Protocol interoperability does not provide source projection |
| SR-05 | [OpenAI Codex customization](https://developers.openai.com/codex/concepts/customization), rolling | **Verified fact:** AGENTS.md, memories, skills, MCP, subagents, and hooks exist as complementary layers | Platform-native semantics; official pages are continuously updated |
| SR-06 | [Codex hooks](https://learn.chatgpt.com/docs/hooks), rolling | **Verified fact:** deterministic lifecycle scripts can validate, log, block, or continue actions | Hook portability and equivalent event semantics are not established |
| SR-07 | [Claude Code memory/rules](https://code.claude.com/docs/en/memory), including documented v2.1.x behavior | **Verified fact:** hierarchical guidance, scoped rules, managed settings, and distinction between behavioral guidance and enforcement | Claude-specific hierarchy and settings |
| SR-08 | [Claude Code hooks](https://code.claude.com/docs/en/hooks), rolling | **Verified fact:** lifecycle hooks can inspect and block actions | Some hook types are experimental; semantics differ from Codex |
| SR-09 | [Claude Code skills](https://code.claude.com/docs/en/skills), rolling | **Verified fact:** Claude follows Agent Skills while adding platform extensions | Extensions prove both reuse and unavoidable platform specialization |
| SR-10 | [Kilo Code customization](https://kilo.ai/docs/customize), rolling | **Verified fact:** modes, rules, subagents, permissions, agents.md, workflows, skills, and MCP | Version not established in this pass |
| SR-11 | [Cursor rules](https://docs.cursor.com/context/rules-for-ai), rolling | **Verified fact:** project/user rules and AGENTS.md support | Mostly prompt-context behavior; full fidelity not established |
| SR-12 | [GitHub Copilot custom agents](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-custom-agents), rolling | **Verified fact:** Markdown agents with tools and MCP | GitHub-specific execution and policy layers |
| SR-13 | [Ruler repository](https://github.com/intellectronica/ruler), main branch snapshot | **Direct observation:** shared source can project instructions and agents to four major tools | Some fields are ignored, translated, or dropped; adoption and release stability unverified |
| SR-14 | [GitHub Spec Kit](https://github.github.com/spec-kit/), updated 2026-05-27 | **Verified fact:** specification-led development across 30+ coding-agent integrations | Software-engineering-specific and not a semantic-preservation proof |
| SR-15 | [Harness Engineering study](https://arxiv.org/abs/2602.14690), v5, 2026-06-30 | **Verified research result:** 2,853 repositories; context files dominate; advanced configurations are shallow; tool cultures differ | Public-repository sample; descriptive rather than causal |
| SR-16 | [AGENTS.md efficiency study](https://arxiv.org/abs/2601.20404), 2026-01-28 | **Verified research result:** in a limited experiment, AGENTS.md was associated with lower median runtime and output tokens with comparable completion behavior | Only 10 repositories and 124 PRs; does not validate semantics |
| SR-17 | [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence), rolling | **Verified fact:** checkpoints, state history, replay, memory, intervention, recovery | Runtime-level solution; platform configuration remains external |
| SR-18 | [Temporal documentation](https://docs.temporal.io/temporal), 2026 rolling docs | **Verified fact:** event-history-based durable execution and recovery | General workflow runtime with operational cost and determinism constraints |
| SR-19 | [OpenTelemetry GenAI observability](https://opentelemetry.io/blog/2026/genai-observability/), 2026-05-14; SemConv 1.43.0 family | **Verified fact:** standard GenAI operation, token, prompt, response, and tool telemetry is developing | Conventions are evolving and do not define intended behavior |
| SR-20 | [OMG MDA](https://www.omg.org/mda/) | **Verified fact:** platform-independent models, platform-specific models, and transformations are established prior art | Historically heavyweight; agent-specific applicability must be demonstrated |
| SR-21 | [Terraform](https://developer.hashicorp.com/terraform/intro), rolling | **Verified fact:** declarative source, providers, plans, state, approval, and drift comparison | Infrastructure semantics are more deterministic than agent behavior |
| SR-22 | [CUE configuration](https://cuelang.org/docs/concept/how-cue-enables-configuration/), 2025/2026 docs | **Verified fact:** schemas, constraints, generation, and multi-format validation | Validates structured configuration, not behavioral outcomes |
| SR-23 | [Open Policy Agent](https://www.openpolicyagent.org/docs), rolling | **Verified fact:** domain-agnostic policy decisions, tests, and enforcement | Needs platform event adapters and structured evidence |
| SR-24 | [W3C PROV-O](https://www.w3.org/TR/prov-o/), W3C Recommendation | **Verified fact:** interoperable provenance vocabulary | Does not prescribe workflow or agent governance |
| SR-25 | [in-toto](https://in-toto.io/docs/getting-started/), CNCF project | **Verified fact:** signed authorized-step evidence and verification | Supply-chain scope; adaptation required |
| SR-26 | [OMG SACM 2.3](https://www.omg.org/spec/SACM/2.3), October 2023 | **Verified fact:** structured auditable claims, arguments, and evidence | Potentially too heavyweight for individual operators |

## Status Recommendation

**revise substantially** — accepted by Project Principal 2026-07-10.
