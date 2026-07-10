# Q-0001 Deliverable — Loom Problem Statement

| | |
|---|---|
| Artifact | deliberation/Q-0001-loom-problem-hypothesis/PROBLEM_STATEMENT.md |
| Status | DRAFT — audit verdict: revise substantially (see ADVERSARIAL_AUDIT.md, AUDIT_DISPOSITION.md); NOT accepted; rewrite follows Q-0002 |
| Owner | Chief Architect |
| Answers | Q-0001 |
| Epistemic status | Hypothesis throughout, except where marked otherwise. The strongest evidence currently available is the Project Principal's own multi-platform practice (direct observation, n=1) plus the Chief Architect's domain expertise (inference). Nothing below is established fact until Q-0002 evidence arrives. |

## The Problem, in One Falsifiable Statement

> For expert operators running long-horizon, multi-session, high-stakes agentic work across heterogeneous model platforms, there exists no evidence-validated way to define their agentic operating architecture — roles, authority, memory and state conventions, epistemic and decision governance, workflow discipline — once, and have its meaning preserved, deliberately projected, and independently validated across those platforms. The consequence is duplicated configuration effort, behavioral divergence between platforms, silent capability degradation, and operating discipline that cannot be enforced or transferred.

This statement is falsified or narrowed under the criteria in Section 6.

## 1. Intended Users or Systems

*(hypothesis)*

**Primary:** expert individual operators and small teams who conduct sustained, multi-session agentic work — research programs, engineering projects, long-form analysis and writing — across more than one agent platform or model vendor, and who have developed (or need) a deliberate operating discipline: defined roles, decision authority, memory conventions, evidence standards, and recovery practices.

**Secondary:** builders who wish to encode domain expertise (software engineering first, per D-0004) as reusable Domain Systems on a common Core rather than as per-platform configuration.

**Tertiary consumers:** the agent instances themselves, which must be able to load, obey, and hand off under the architecture; and evaluation tooling that must check conformance.

**Explicitly not the initial user:** large enterprises requiring managed platforms, compliance regimes, or fleet administration; casual conversational users with no operating discipline to preserve.

## 2. Current Pain or Limitation

*(hypothesis, grounded in direct observation n=1)*

Operating discipline is today encoded in platform-captive artifacts — instruction files, rules files, modes, skills, custom-agent definitions — whose formats, capabilities, and semantics differ per platform. The operator who works across platforms must re-derive and re-encode the same architecture repeatedly; nothing guarantees the encodings mean the same thing; no mechanism reports what a given platform cannot express; and hard-won process knowledge (what failed before, what governance prevents it) lives in chat histories and heads rather than in a portable, enforceable form. Platform and model churn converts every vendor improvement into a private migration project.

## 3. Observable Consequences

*(hypotheses; each is stated so a third party could observe or measure it — these double as the pain's existence test in Q-0002, E-3)*

- **C-1 Duplication:** the same operator maintains N materially overlapping but divergent configuration sets for N platforms.
- **C-2 Behavioral divergence:** the same task under the same intended discipline produces materially different agent behavior across platforms, in ways the operator did not choose.
- **C-3 Silent degradation:** a platform lacking a needed capability (e.g., a memory or subagent construct) drops it without any report; the operator discovers the loss through failure.
- **C-4 Migration cost:** switching or adding a platform requires re-deriving the operating architecture; measurable as setup time and as regressions during the transition.
- **C-5 Unenforceable discipline:** governance rules (authority, evidence standards, decision records) exist as prose conventions the harness cannot check, so they decay under context pressure; the same failure classes recur.
- **C-6 Non-transferable memory:** state and memory conventions built on one platform cannot be carried to another without manual reconstruction.

## 4. Candidate Gap Hypotheses

*(hypotheses; each names the gap Loom conjectures existing approaches leave open)*

- **GH-1 Portability gap:** no widely adopted mechanism defines agentic operating semantics once and projects them to heterogeneous platforms.
- **GH-2 Fidelity gap:** where cross-platform reuse exists, it is file-copy-level, not semantic; meaning preservation is neither specified nor validated, and degradation is silent (violating what D-0003 demands).
- **GH-3 Governance gap:** current harnesses ship mechanisms (tools, memory, subagents, hooks) but not a first-class, portable operating architecture — roles, authority, epistemic discipline, decision governance — as checkable constructs rather than prose.
- **GH-4 Domain-generality gap:** the strongest current harnesses are coding-centric; their operating patterns do not transfer to non-code domains without full re-derivation.
- **GH-5 Coherence gap:** platform features accumulate faster than any architecture composes them; operators cannot predict system behavior from configuration, and no independent validation layer exists.

GH-1 and GH-2 jointly constitute Loom's central bet. GH-3–GH-5 are supporting conjectures that may be narrowed or dropped without invalidating the project.

## 5. Candidate Baseline Categories

*(the classes of existing systems against which every gap hypothesis must be tested; named systems in parentheses are unverified illustrations only, not established baselines — establishing them is Q-0002's work)*

- **BC-1** Coding-agent harnesses: terminal and IDE agents (e.g., Claude Code, Cursor, Kilo Code, Codex-style tools — unverified examples).
- **BC-2** Agent orchestration frameworks and SDKs: code-level graph/workflow/multi-agent libraries (e.g., LangGraph, CrewAI, AutoGen — unverified examples).
- **BC-3** Platform-native customization layers: instruction/rules files, skills, modes, custom agents, and any emerging cross-tool configuration conventions (e.g., agents.md-style conventions — unverified example).
- **BC-4** Interoperability and protocol standards: tool/context and agent-to-agent protocols (e.g., MCP, A2A-style protocols — unverified examples).
- **BC-5** Agent-OS and agent-runtime attempts: academic and open-source systems that claim an "operating system for agents."
- **BC-6** Enterprise agent platforms: managed builders and fleet-management products.
- **BC-7** Spec- and config-portability approaches: prompt/config management systems, agent-definition DSLs, spec-driven development tooling.

## 6. Falsification Criteria

*(observable conditions under which the problem statement must be rejected or narrowed)*

- **F-1 Solved:** a current, stable, adopted system or standard demonstrably lets an operator define operating semantics once and project them to at least two major platforms with documented meaning preservation and independent validation. → Rejects GH-1/GH-2; Loom's central bet fails.
- **F-2 No real pain:** systematic evidence that multi-platform operators do not exhibit C-1–C-6 at meaningful cost, or that platform consolidation makes portability moot for the intended users. → Rejects the problem statement outright.
- **F-3 Convergence imminent:** multi-vendor convergence on a cross-platform agent-configuration standard whose scope credibly covers operating semantics (not merely file format) on a near-term roadmap. → Narrows Loom to contribution or extension, not independent architecture.
- **F-4 Generality achieved:** a documented case of an existing harness's operating architecture transferring to a non-coding domain without re-derivation. → Rejects GH-4.
- **F-5 Better served by contribution:** the gap is real but an existing system's architecture and community make contributing the strictly dominant path. → Redirects Loom rather than justifying a new Core.

Partial failures narrow rather than kill: e.g., F-1 met for file syntax but not semantics preserves GH-2; F-4 met with heavy re-derivation preserves GH-4 in weakened form. The revised statement must then be re-approved.

## 7. Explicit Non-Problems

*(deliberate exclusions; Loom does not attempt these regardless of temptation)*

Loom is not: a new or improved model; a code-level orchestration framework competing with BC-2 (unless Q-0002 evidence redirects); a new interoperability wire protocol (existing protocols are adopted, not reinvented); a hosted product, marketplace, or UI layer; an autonomy maximizer — human decision authority is a design commitment, not a limitation; a model-level safety research program; or a benchmark-chasing exercise. Loom also does not attempt to solve platform-internal security (sandboxing, permissioning); it must compose with what platforms provide.

## 8. Evidence Required from Q-0002

*(this section is the research brief for the Research Director; each item is answerable without further interpretation)*

For every baseline category BC-1–BC-7, and for each named system Sol judges to be a leading representative (Sol names them; this document deliberately does not):

- **E-1 Capability snapshot:** current stable version, dated; which operating semantics are configurable (roles, authority, memory/state conventions, governance, workflow discipline); what portability mechanisms exist; whether any validation of projected/derived configurations exists. → tests GH-1, GH-2, GH-3.
- **E-2 Cross-platform conventions:** does any multi-vendor agent-configuration convention exist? Its scope (file format vs. semantics), governance, adoption breadth, and roadmap. → tests GH-1, F-3.
- **E-3 Pain evidence:** documented operator evidence for or against C-1–C-6 — issue trackers, surveys, migration guides, community posts — including deliberate search for evidence that the pain is absent or trivially mitigated. → tests F-2.
- **E-4 Agent-OS post-mortems:** prior BC-5 attempts — claims, architectures, adoption outcomes, and specifically why they failed or stalled where they did. → tests GH-5 and warns against repeating known failures.
- **E-5 Domain-transfer cases:** documented attempts to apply a coding-harness operating discipline to a non-code domain; what transferred, what required re-derivation. → tests GH-4, F-4.
- **E-6 Convergence signals:** vendor roadmaps, standards activity, and consolidation trends bearing on F-3, dated.
- **E-7 Contribution assessment:** for the strongest system found, an explicit judgment with evidence: could Loom's aims be met by contributing to it? → tests F-5.

**Evidence standards (per GOVERNANCE.md §7):** dated, versioned, source-linked, reproducible; disconfirming evidence sought first; each finding tagged to the GH/C/F item it bears on. Sol may add findings outside this brief but must not silently drop any item.

## Acceptance and Consequences

Acceptance of this statement is a Class 3 decision (it constrains all downstream architecture). On acceptance: Q-0001 closes, Q-0002 opens with Section 8 as its brief, and D-0006's reconsideration trigger (landscape findings) becomes live. If Q-0002 falsifies the statement, the honest outcomes are revision, redirection to contribution, or termination of the premise — all acceptable per PROJECT_CORE.
