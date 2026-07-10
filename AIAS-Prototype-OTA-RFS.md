# REQUEST FOR SOLUTIONS (RFS)
## AI Interoperability and Assurance Services (AIAS)

**Solicitation Number:** [AGENCY]-OTA-[FY]-[NNN]
**Issuing Activity:** [Agency / Component], [Office Symbol]
**Agreements Officer (AO):** [Name], [Email]
**Issue Date:** [DD Month YYYY]
**White Papers Due:** [DD Month YYYY], 1600 [TZ]
**Authority:** 10 U.S.C. § 4022, Authority of the Department of Defense to Carry Out Certain Prototype Projects
**Vehicle:** [Direct-to-industry OT] / [Consortium: [Consortium Name], Consortium Management Firm [CMF]]
**Classification of this Solicitation:** UNCLASSIFIED // [FOUO / CUI]
**Classified Addendum:** [Available to cleared offerors via [method]. See Section 14.]

---

## DRAFTING ASSUMPTIONS

The following assumptions shape this document. Change them and sections will need rework. They are called out here so the AO, OT counsel, and the program office can adjudicate before the package goes to industry.

1. This is a **prototype OT under 10 U.S.C. § 4022**, not a research OT under § 4021 and not a FAR-based acquisition. FAR and DFARS do not apply except where clauses are expressly incorporated by reference.
2. Award will be made using **competitive procedures**, preserving eligibility for a **follow-on production contract or transaction without further competition** under § 4022(f).
3. The § 4022(d) eligibility condition is expected to be satisfied by **significant nontraditional defense contractor participation**. Alternative paths (all-small/all-nontraditional, one-third non-Federal cost share, or a senior procurement executive exceptional-circumstances determination) are addressed in Section 8.
4. THEMIS and ATHENA exist as Government baselines. This solicitation seeks **integration, extension, and assurance services against those baselines**, not a greenfield replacement. Interop, the internal registry effort, is treated as Government Furnished Information and a candidate baseline for Scope Area 1.
5. Target operating environments include **Impact Level 5 and Impact Level 6 enclaves and at least one air-gapped or intermittently connected environment**. Any tool named in this RFS must be deployable without egress to commercial SaaS.
6. Estimated ceiling and period of performance in Section 7 are placeholders.
7. Named tools (Langfuse, MCP) are **descriptive of a capability class**, not brand-name requirements. Alternates are permitted where the offeror demonstrates functional equivalence and protocol conformance.

Effort names used below (HERMES, ARGUS) are placeholders consistent with existing naming conventions and may be struck without affecting the substance.

---

## 1.0 INTRODUCTION AND AUTHORITY

### 1.1 Purpose
The [Agency] seeks prototype solutions and associated services to establish a governed, observable, and assured foundation for agentic artificial intelligence in mission environments. The prototype will demonstrate end-to-end control of AI tool use: what tools exist, who may invoke them, how invocations are mediated, how they are traced and evaluated, and how the resulting system is assured and authorized for operational use.

### 1.2 Authority
This RFS is issued under the authority of 10 U.S.C. § 4022. Any resulting Other Transaction Agreement is not a procurement contract, grant, or cooperative agreement. The Competition in Contracting Act does not apply. The Contract Disputes Act does not apply. The Government Accountability Office and the Court of Federal Claims have limited jurisdiction over protests of OT awards.

### 1.3 Not a Request for Proposals
This RFS does not obligate the Government to award any agreement or to pay any cost incurred in the preparation of a submission. The Government reserves the right to award one agreement, multiple agreements, or no agreement; to award without discussions; to fund a subset of scope areas; and to cancel this RFS at any time.

### 1.4 Anticipated Agreement Type
Firm-fixed-price, milestone-based prototype OT with payment tied to acceptance of defined deliverables. Cost-reimbursable or hybrid structures will be considered where the offeror justifies the structure and possesses an adequate accounting system.

---

## 2.0 BACKGROUND AND PROBLEM STATEMENT

Agentic AI systems derive most of their operational value, and nearly all of their operational risk, from the tools they invoke. A model that only produces text is bounded. A model that can query a data holding, call an analytic service, write to a system of record, or task a collection asset is not.

The current state across [Agency] mission systems presents four gaps:

**Discovery gap.** Tools, Model Context Protocol (MCP) servers, agent definitions, skills, and APIs proliferate across program offices with no authoritative catalog, no provenance, and no signing. Duplicate capabilities are built. Deprecated capabilities remain reachable.

**Mediation gap.** Tool invocation occurs directly between model runtime and tool endpoint. There is no consistent policy enforcement point at which identity, authorization, data-handling caveats, classification markings, egress restrictions, and injection defenses can be applied.

**Evidence gap.** Model and agent behavior is not traced at sufficient granularity to support after-action review, incident reconstruction, cost attribution, or evaluation. Where tracing exists, it is per-program and non-interoperable.

**Assurance gap.** Test and evaluation practice is oriented toward model accuracy rather than toward system behavior under adversarial and degraded conditions. Authorization decisions are made once, at a point in time, against a system whose behavior changes with every model, prompt, tool, and data update.

THEMIS is the Government's horizontal AI governance layer addressing policy, risk tiering, use-case registration, and continuous authorization. ATHENA provides embedded analytic agent capability within the IntelWorkbench application. This prototype extends that architecture into the interoperability and assurance planes.

---

## 3.0 PROTOTYPE PROJECT OBJECTIVES

The prototype shall demonstrate, in a representative mission enclave, the following measurable outcomes:

| # | Objective | Success Threshold |
|---|---|---|
| O-1 | Authoritative registry of MCP servers, tools, skills, agents, and APIs with cryptographic provenance | 100% of registered artifacts carry a valid signature and SBOM; discovery API p95 latency under 200 ms |
| O-2 | All agent-to-tool traffic in the demonstration enclave transits a policy enforcement gateway | Zero direct model-to-tool paths observable in network telemetry during the demonstration |
| O-3 | Orchestration of a multi-step, multi-agent mission workflow with human checkpoints | Workflow completes with auditable human approval at each designated control point |
| O-4 | Full-fidelity trace of every model call, tool call, and retrieval, exportable in OpenTelemetry format | 100% trace capture with no loss under 3x nominal load; trace retention consistent with [records schedule] |
| O-5 | Automated evaluation harness gating promotion of any model, prompt, tool, or agent change | No artifact promotes to the production namespace without a passing eval run and recorded decision authority |
| O-6 | Assurance artifacts sufficient to support a continuous authorization decision | THEMIS-conformant control evidence produced automatically for [N] controls; ATO or cATO recommendation letter from the AO for the demonstration system |


---

## 4.0 SCOPE AREAS

Offerors may propose to **one or more** scope areas. Offerors proposing across multiple areas must demonstrate the integration seams, not merely the components. The Government intends to award such that all six areas are covered, potentially across multiple agreement holders under a common integration construct.

---

### 4.1 Scope Area 1: MCP and Capability Registry

**Baseline:** Government Furnished Information includes the current Interop registry design (data model, brand system, discovery API contract). Offerors may extend, replace with justification, or federate against it.

Required capabilities:

- **Artifact types.** Registration and lifecycle management of MCP servers, MCP tools, agent definitions, skills, prompt templates, evaluation datasets, model endpoints, and conventional REST/gRPC APIs.
- **Provenance and integrity.** Sigstore-compatible or equivalent signing, in-toto attestations, SPDX or CycloneDX SBOM per artifact, and verification at both publish time and invocation time.
- **Metadata schema.** Ownership, classification, data-handling caveats, authorized user populations, dependency graph, deprecation state, risk tier, and THEMIS use-case linkage.
- **Discovery.** Programmatic discovery API consumable by orchestration runtimes and by the gateway (Scope Area 2), plus a human-facing catalog with search and dependency visualization.
- **Federation.** Ability to operate as a node in a multi-enclave registry topology with one-way replication from lower to higher classification, and with no reverse flow.
- **Governance hooks.** Publication of an artifact triggers a THEMIS registration event. Risk tier changes propagate to the gateway policy plane within [T] seconds.

Explicitly out of scope: a general-purpose software artifact repository. This is a capability registry, not Nexus or Artifactory.

---

### 4.2 Scope Area 2: MCP Gateway and Policy Enforcement (HERMES)

The gateway is the single mediation point between agent runtimes and tools. Required capabilities:

- **Identity and authorization.** Workload identity (SPIFFE/SPIRE or equivalent), mutual TLS, on-behalf-of user identity propagation, and attribute-based access control decisions evaluated per tool call, not per session.
- **Policy as code.** Policy expressed in a reviewable, version-controlled, testable language (OPA/Rego, Cedar, or equivalent). Policy bundles signed and distributed. Deny-by-default posture.
- **Tool-call mediation.** Schema validation of tool inputs and outputs, parameter allow-lists, argument-level redaction, and response filtering against classification and caveat rules.
- **Adversarial input handling.** Detection and mitigation of prompt injection delivered through tool results, retrieved documents, and file contents. The offeror shall describe the detection approach, its false-positive characteristics, and its failure modes. Claims of complete prevention will be treated as a disqualifying indicator of unseriousness.
- **Confused-deputy protections.** Prevention of privilege escalation where an agent invokes a tool with authority exceeding that of the initiating human user.
- **Egress control.** Enforcement of allowed destinations for any tool capable of network egress, with default-deny and per-tool allow-listing.
- **Rate, cost, and blast-radius limiting.** Per-agent, per-user, and per-tool budgets for invocation count, token spend, and wall-clock time. Circuit breaking on anomalous invocation patterns.
- **Tenancy.** Hard isolation between mission tenants sharing gateway infrastructure.
- **Audit.** Every decision, allow or deny, emitted as a signed, tamper-evident record correlated to the trace context defined in Scope Area 4.
- **Human-in-the-loop interrupts.** Configurable classes of tool call that require synchronous human approval before execution, with approval identity captured in the audit record.

---

### 4.3 Scope Area 3: Agent Orchestration

Required capabilities:

- **Workflow definition.** Declarative definition of multi-agent, multi-step workflows including branching, parallelism, retries, compensation, and long-running human checkpoints. Definitions are registry artifacts (Scope Area 1) and are subject to evaluation gates (Scope Area 5).
- **Durable execution.** Workflow state survives runtime restart, node loss, and enclave maintenance windows. Resumption does not re-execute side-effecting tool calls.
- **Model routing.** Policy-driven routing across model endpoints by classification, cost, latency, and task class, including fallback to smaller or on-premises models under degraded conditions.
- **Context management.** Deterministic construction of model context including retrieved content, tool schemas, and system instruction. Context contents are traceable and reconstructible for any completed step.
- **Human-machine teaming.** First-class representation of the human role: approval, correction, override, and abstention. The system shall record when a human accepted an agent recommendation without inspection, as distinct from accepting it after inspection.
- **Interoperability.** Native MCP client conformance. Agents shall discover tools through the registry and invoke them only through the gateway. No direct tool binding.

---

### 4.4 Scope Area 4: Observability and Evaluation Infrastructure (ARGUS)

**Reference implementation:** Langfuse. Alternates permitted. Any proposed solution must be deployable on-premises, in an air-gapped enclave, without license phone-home, and must not require egress to a vendor-hosted control plane.

Required capabilities:

- **Tracing.** OpenTelemetry-native spans covering model calls, tool calls, retrievals, guardrail decisions, and human interactions. Semantic conventions aligned to the OTel GenAI specification. Trace context propagated through the gateway and orchestrator without loss.
- **Attribution.** Cost, token, and latency attribution by user, agent, tool, mission workflow, and organization.
- **Prompt and artifact management.** Versioned prompts, model configurations, and tool schemas with linkage to the registry and to eval results.
- **Dataset management.** Curation of evaluation datasets from production traces, with classification-aware handling and provenance to the originating trace.
- **Offline evaluation.** Programmatic eval runs against datasets, supporting deterministic assertions, model-graded rubrics, and human annotation queues. Statistical treatment shall report uncertainty, not point estimates alone.
- **Online evaluation.** Sampling of production traffic for continuous scoring, drift detection, and regression alerting.
- **Export.** Bulk export of traces and evaluations in open formats. No proprietary lock on the Government's own telemetry.

---

### 4.5 Scope Area 5: AI Assurance, Test and Evaluation

Required capabilities and services:

- **Evaluation harness as a gate.** Integration of the eval infrastructure (Scope Area 4) into the deployment pipeline such that no model, prompt, tool, agent, or policy change reaches a production namespace without a passing eval run recorded against a named approval authority.
- **Adversarial assessment.** Structured red teaming of the deployed system, covering prompt injection through tool and retrieval channels, tool poisoning, registry supply-chain compromise, policy bypass, data exfiltration through tool egress, and agent goal misgeneralization. Deliverable includes reproducible attack artifacts, not narrative findings alone.
- **Robustness and degradation testing.** System behavior under model unavailability, tool timeout, partial retrieval, stale registry, and gateway policy-plane partition.
- **Framework alignment.** Mapping of assurance evidence to NIST AI RMF functions and to the AI Ethics Framework for the Intelligence Community. Where a framework control cannot be evidenced by automated means, the offeror shall say so plainly rather than assert manual attestation as equivalent.
- **Documentation artifacts.** Model cards, system cards, data cards, and tool cards generated from registry and trace data rather than hand-authored, with human review of the generated output.
- **Independent verification.** Offerors proposing to Scope Area 5 shall address organizational conflict of interest where the same entity also proposes to Areas 1 through 3. The Government may require organizational separation, a mitigation plan, or an award structure that places assurance with a distinct agreement holder.

---

### 4.6 Scope Area 6: THEMIS Integration and Governance Services

THEMIS is the Government's horizontal AI governance layer. Required services:

- **Control evidence automation.** Emission of control evidence from the registry, gateway, orchestrator, and observability planes into THEMIS in a machine-readable format (OSCAL preferred), sufficient to sustain a continuous authorization posture.
- **Use-case registration binding.** Every deployed agent traces to a registered THEMIS use case with an assigned risk tier. Deployment of an unregistered agent fails closed at the gateway.
- **Risk-tier enforcement.** Risk tier determines applicable policy bundle, evaluation gate stringency, human-in-the-loop requirements, and retention obligations. Tier changes take effect without redeployment.
- **Continuous authorization workflow.** Automated production of the artifact set an Authorizing Official requires to sustain or revoke authorization, including deltas since last review and an explicit statement of what has changed in system behavior, not merely in configuration.
- **Accountability record.** For any AI-influenced decision within scope, reconstruction of the full causal chain: inputs, retrieved context, model version, tool calls, policy decisions, human interventions, and outputs. Reconstruction shall be possible [N] years after the fact per [records schedule].
- **Mission engineering traceability.** Maintenance of the traceability thread from mission need to capability to service to control, in a form consumable by the existing Government traceability artifact.

---

## 5.0 CROSS-CUTTING TECHNICAL REQUIREMENTS

Applicable to all scope areas.

| ID | Requirement |
|---|---|
| X-1 | Deployment on Kubernetes in [Platform One / Government platform / offeror-proposed], with hardened container images and a documented supply chain |
| X-2 | Operation at IL5 and IL6, and in a fully air-gapped enclave with no license, telemetry, or update dependency on external networks |
| X-3 | Zero Trust alignment consistent with the DoD Zero Trust Reference Architecture; workload identity is mandatory |
| X-4 | All interfaces documented as OpenAPI 3.x, AsyncAPI, or MCP schema; no undocumented interfaces in the delivered system |
| X-5 | Infrastructure as code; the demonstration environment shall be reconstructible from source in under [T] hours |
| X-6 | No component whose function requires egress to a commercial control plane |
| X-7 | Accessibility conformance per Section 508 for all human-facing interfaces |
| X-8 | Compliance with Section 889 prohibitions on covered telecommunications equipment and services |
| X-9 | Cryptography: FIPS 140-3 validated modules; NSA CSfC where applicable to the target enclave |
| X-10 | Delivered software is open-architecture: no proprietary format is the sole representation of Government data, policy, telemetry, or configuration |

---

## 6.0 PROTOTYPE DELIVERABLES AND MILESTONES

Payment is tied to acceptance. The Government will not accept a milestone on the basis of a briefing.

| MS | Deliverable | Nominal Month | Acceptance Criterion |
|---|---|---|---|
| MS-1 | Prototype execution plan, architecture baseline, integration seam definitions, and eval plan | 1 | Government acceptance of the plan and the seams; no open critical seam ambiguity |
| MS-2 | Registry and gateway deployed to the [dev/test] enclave; signing and policy planes operational | 4 | Live demonstration of deny-by-default and signature verification failure paths |
| MS-3 | Orchestration and observability integrated; full trace of a representative mission workflow | 7 | Trace completeness measured under load; no direct model-to-tool path |
| MS-4 | Evaluation harness gating deployment; online and offline eval runs operational | 9 | A failing eval demonstrably blocks a promotion attempt |
| MS-5 | Adversarial assessment report with reproducible artifacts; robustness results | 11 | Reproduction of at least [N] findings by Government personnel from the delivered artifacts |
| MS-6 | THEMIS control evidence automation; cATO recommendation package | 13 | AO review of the package; machine-readable evidence ingests without manual transformation |
| MS-7 | Prototype demonstration in [operational/representative] enclave; transition package | 15 | Objectives O-1 through O-6 evaluated against thresholds in Section 3 |

Government Furnished Information, Equipment, and Services are enumerated in **Attachment 3**. Offerors shall not assume GFI beyond that attachment.

---

## 7.0 PERIOD OF PERFORMANCE AND ESTIMATED VALUE

- **Base prototype period:** [15] months from date of agreement.
- **Option periods:** [Two], each [12] months, exercisable at Government discretion for extension of scope, additional enclaves, or transition support.
- **Estimated aggregate ceiling, all awards:** $[XX,XXX,XXX].
- **Anticipated individual award range:** $[X,XXX,XXX] to $[XX,XXX,XXX] per scope area or scope-area bundle.

Prototype projects exceeding statutory dollar thresholds require higher-level approval and, above the top threshold, congressional notification prior to award. The AO will confirm the applicable thresholds and approval chain in effect at time of award. Offerors should not treat the ceiling above as an indication that approvals are complete.

---

## 8.0 OT ELIGIBILITY AND COST SHARE

At least one of the following conditions must be satisfied for each award under 10 U.S.C. § 4022(d):

1. **Nontraditional defense contractor participation to a significant extent.** The anticipated basis for most awards under this RFS. "Significant extent" is not defined by dollar percentage alone; the Government evaluates whether the nontraditional participant supplies new technology, new processes, or capability the traditional participants could not supply. Offerors shall articulate this substantively.
2. **All significant participants are nontraditional defense contractors or small businesses.**
3. **At least one-third of total project cost is paid from non-Federal sources.**
4. **Senior procurement executive determination of exceptional circumstances** justifying use of a prototype OT. This path requires Government-side action and cannot be asserted by an offeror.

Each offeror shall complete the **OT Eligibility Questionnaire (Appendix A)** and certify the basis asserted. Nontraditional status is determined at the time of award and must be sustained through performance. A change in status shall be reported to the AO within [10] business days.

Cost share, where offered, may be cash or in-kind. In-kind contributions shall be valued in accordance with generally accepted accounting principles and are subject to Government verification. Independent research and development costs charged as allowable overhead elsewhere may not be counted as cost share.

---

## 9.0 SOLICITATION PROCESS AND SCHEDULE

A staged process. Advancement is at Government discretion. The Government may skip Phase 2 for any offeror.

| Phase | Activity | Nominal Date |
|---|---|---|
| 0 | RFS released; industry day and [Agency] technical exchange | [Date] |
| 0 | Written questions due | [Date] |
| 0 | Consolidated Government responses posted | [Date] |
| 1 | White papers due, 1600 [TZ] | [Date] |
| 1 | Advisement notices issued (encouraged / not encouraged) | [Date] |
| 2 | Solutions presentations and technical interchange with advanced offerors | [Date range] |
| 2 | Requests for full proposal issued to a competitive range | [Date] |
| 3 | Full proposals due, including cost/price and OT eligibility documentation | [Date] |
| 3 | Negotiation of agreement terms, milestones, IP, and data rights | [Date range] |
| 3 | Anticipated award | [Date] |

**Advisement is advisory.** An offeror receiving a "not encouraged" notice may nonetheless submit at the next phase, at its own expense, and will be evaluated on the same basis as all others.

---

## 10.0 SUBMISSION INSTRUCTIONS

### 10.1 White Paper (Phase 1)

Submit as a single searchable PDF, unclassified or [CUI], via [portal / consortium system] no later than the date in Section 9.

| Volume | Content | Page Limit |
|---|---|---|
| Cover | Title, offeror, scope areas addressed, POC, DUNS/UEI, CAGE, ROM value, eligibility basis asserted | 1 |
| I | Technical approach: how the proposed solution meets the objectives of each scope area addressed, and how the integration seams are handled | 8 per scope area, not to exceed 20 total |
| II | Prototype demonstration plan: what will be shown, in what environment, measured how | 3 |
| III | Team, relevant prior prototype performance, nontraditional participation narrative | 3 |
| IV | Rough order of magnitude cost by milestone, cost share if any | 2 |
| V | OT Eligibility Questionnaire (Appendix A) | Not counted |
| VI | Assumptions, exceptions to terms, and OCI disclosure | 2 |

Format: 8.5 x 11, 1-inch margins, 11-point minimum, Times New Roman or Arial. Graphics may use 8-point text if legible at 100 percent. Pages beyond the limit will not be evaluated. Hyperlinks to external content will not be followed.

Marketing material, boilerplate corporate capability statements, and restatement of this RFS's requirements back to the Government are actively unhelpful and will count against Volume I page limits.

### 10.2 Solutions Presentation (Phase 2)

[90] minutes: [40] minutes offeror presentation, [50] minutes Government questioning. Key personnel named in Volume III shall present. Slides submitted [3] business days prior; slides are not separately evaluated.

The Government may require a **live technical demonstration** in lieu of or in addition to presentation. Where a live demonstration is required, the Government will provide the environment and the mission-representative task [Attachment 5]. Prepared video is not a substitute.

### 10.3 Full Proposal (Phase 3)

Content, format, and page limits will be specified in the Request for Full Proposal issued to the competitive range. Full proposals will require a detailed milestone payment schedule, cost or price substantiation adequate for a fair-and-reasonable determination, an IP assertions table (Section 13), and completed representations.

---

## 11.0 EVALUATION CRITERIA

Evaluation is not a point-score competition. The Government will make an integrated assessment. Factors 1 and 2 are of equal importance and each is more important than Factor 3. Factors 3 and 4 are of equal importance. Factor 5 is of lesser importance than Factors 1 through 4 but may become determinative among otherwise comparable submissions. Cost is not an evaluation factor at Phase 1 but must be realistic and reasonable at Phase 3.

**Factor 1: Technical Merit and Prototype Feasibility.**
Soundness of the approach. Realism of the demonstration plan. Whether the offeror has grasped the actual hard problems (mediation of untrusted tool output, evidence at authorization-grade fidelity, evaluation that gates rather than reports) as opposed to the packaging problems. Explicit treatment of failure modes and limitations is evaluated favorably. Claims of complete mitigation of prompt injection, of hallucination, or of adversarial manipulation will be evaluated unfavorably.

**Factor 2: Mission Relevance and Transition Viability.**
Fit to the THEMIS architecture and to the operating environments in Section 5. Credibility of the path from prototype to production at scale. Open architecture and the absence of vendor lock in Government data, policy, and telemetry.

**Factor 3: Team Capability and Prior Prototype Performance.**
Demonstrated delivery of comparable systems, preferably in accredited or air-gapped environments. Depth and availability of named key personnel. Evidence that the nontraditional participant supplies capability the rest of the team cannot.

**Factor 4: OT Eligibility and Structure.**
Strength of the § 4022(d) basis. Substance rather than form of nontraditional participation. Cost share, if offered. Reasonableness of the proposed milestone structure and the linkage between payment and demonstrable acceptance.

**Factor 5: Assurance and Measurement Rigor.**
Quality of the proposed evaluation methodology, including experimental design, statistical treatment, and uncertainty reporting. Offerors who propose a rigorous instrumentation approach and are candid about what cannot be measured will be evaluated more favorably than offerors who propose a metric without an instrument.

---

## 12.0 FOLLOW-ON PRODUCTION

Consistent with 10 U.S.C. § 4022(f), a follow-on production contract or transaction may be awarded to a participant in this prototype project **without the use of competitive procedures**, provided that:

1. Competitive procedures were used for the selection of parties for participation in the prototype project; and
2. The participant in the prototype project successfully completed the prototype project as provided in the agreement.

**Definition of successful completion.** The agreement will define successful completion by reference to the acceptance criteria at MS-7 and to the Section 3 objective thresholds. Successful completion is a determination made by the AO in coordination with the program office. Neither expenditure of the ceiling amount nor delivery of all milestones is, by itself, successful completion.

Offerors are advised that the Government intends to state the follow-on production intent in the agreement itself, and that the scope and estimated value of a potential follow-on will be described in the resulting agreement's terms. Offerors should not infer that award of a prototype OT guarantees follow-on production.

---

## 13.0 INTELLECTUAL PROPERTY AND DATA RIGHTS

The DFARS technical data and computer software clauses do not apply of their own force to this OT. Rights will be negotiated. That negotiation is a substantive part of the award decision, not an administrative afterthought.

**Government minimum positions:**

- **Government Purpose Rights, at minimum,** in all software, technical data, and interface specifications developed with Government funding under the resulting agreement.
- **Unlimited rights** in: interface control documents, API and MCP schemas, policy definitions, data schemas, evaluation datasets derived from Government data, trace and telemetry data, control evidence, and all documentation delivered under Section 6.
- **Government data is Government data.** No agreement holder shall assert rights in, restrict export of, or condition access to the Government's own telemetry, evaluations, policies, audit records, or mission data.
- **Escrow or open-source release** of the registry data model and the gateway policy schema is preferred and will be evaluated favorably under Factor 2.
- **Background IP** is respected. Offerors shall assert background IP in the Phase 3 assertions table with specificity. A blanket assertion covering the entire delivered system will be rejected.
- **Open-source components** shall be identified with license, version, and SBOM. Copyleft licenses that would obligate the Government to release Government-developed derivative work shall be flagged and justified.

---

## 14.0 SECURITY AND PERSONNEL

- **Facility clearance:** [TS/SCI facility clearance required at time of award / not required for Phase 1].
- **Personnel clearances:** Key personnel performing in [enclave] shall hold [TS/SCI with CI polygraph]. Offerors shall identify cleared personnel by clearance level and eligibility date, and shall state their approach to staffing the effort without assuming Government-sponsored clearance processing.
- **DD Form 254** will be issued with the resulting agreement. See **Attachment 4** for the draft.
- **Classified addendum** to this RFS containing target environment specifics is available to offerors with an existing FCL at [level]. Request access via [method] no later than [date].
- **Foreign ownership, control, or influence** shall be disclosed. FOCI mitigation status shall be stated.
- **Supply chain risk management:** Offerors shall describe SCRM practice for model weights, container images, and third-party MCP servers. Provenance of any model weight used in the demonstration shall be documented.

Unclassified white papers shall contain no classified information. Inadvertent disclosure is the offeror's responsibility and will be handled as a security incident.

---

## 15.0 TERMS AND CONDITIONS

A **model agreement** is provided at **Attachment 1**. Offerors shall review it before submitting. Exceptions are taken in Volume VI of the white paper and are evaluated. Silence is treated as acceptance.

Highlights of the model agreement:

- **Payments** are milestone-based, tied to Government acceptance under Section 6. Advance payments are not contemplated.
- **Termination** for convenience of the Government at any milestone boundary, with payment for accepted milestones only.
- **Disputes** are resolved through the escalation and alternative dispute resolution procedures stated in the agreement. The Contract Disputes Act does not apply.
- **Audit.** The Comptroller General has access to records under the conditions stated in 10 U.S.C. § 4022(d)(3), subject to the exceptions and time limitations therein. Offerors asserting a nontraditional basis should read that provision.
- **Key personnel** may not be substituted without AO consent.
- **Flowdown.** The agreement holder flows down security, IP, and audit terms to subawardees.

---

## 16.0 ADMINISTRATIVE

**Questions.** Submit in writing to [email] by the date in Section 9. Questions and consolidated answers will be posted without attribution. No oral answer binds the Government. Individual responses will not be provided.

**Communications blackout.** After the question deadline, offerors shall not communicate with Government personnel regarding this RFS except through the AO.

**Organizational conflicts of interest.** Offerors shall disclose any relationship with THEMIS, ATHENA, Interop, or [Agency] AI governance development, and any circumstance in which the offeror would be evaluating its own work. See Section 4.5.

**Ombudsman.** [Name, contact]. The ombudsman does not participate in evaluation and does not resolve technical disagreements.

**Protests.** The Government's position is that OT awards are not subject to GAO bid protest jurisdiction except as to whether the agency's use of OT authority was proper. Nothing in this RFS constitutes a waiver of that position.

**Proprietary information.** Mark submissions appropriately. The Government may use non-Government evaluators and support contractors, who are bound by nondisclosure agreements. A list of such organizations is at **Attachment 6**. An offeror objecting to a specific support contractor shall state the objection in Volume VI.

---

## ATTACHMENTS

| # | Title |
|---|---|
| 1 | Model Other Transaction Agreement |
| 2 | Statement of Objectives (expanded) |
| 3 | Government Furnished Information, Equipment, and Services |
| 4 | Draft DD Form 254 |
| 5 | Mission-Representative Demonstration Task |
| 6 | Support Contractor Nondisclosure List |
| 7 | THEMIS Architecture Overview (GFI, [distribution statement]) |
| 8 | Interop Registry Data Model and API Contract (GFI) |
| 9 | Target Enclave Technical Baseline [Classified Addendum] |

---

## APPENDIX A: OT ELIGIBILITY QUESTIONNAIRE

To be completed by the prime and by each participant asserted as significant.

1. Legal name, UEI, CAGE, and place of performance.
2. Has the entity, for at least the one-year period preceding this submission, performed on any contract or subcontract subject to full coverage under the Cost Accounting Standards (41 U.S.C. ch. 15)? **Yes / No.** If yes, identify.
3. Does the entity currently perform, or has it within the preceding one-year period performed, any other Federal contract or subcontract requiring submission of certified cost or pricing data? **Yes / No.**
4. Based on 2 and 3, does the entity assert **nontraditional defense contractor** status? **Yes / No.**
5. If asserting nontraditional participation as the § 4022(d) basis: describe, in not more than 500 words, what the nontraditional participant supplies that the traditional participants on the team do not and could not.
6. Does the entity assert **small business** status under [NAICS code]? **Yes / No.**
7. Is one-third or more of total project cost paid from non-Federal sources? **Yes / No.** If yes, itemize by source, cash versus in-kind, and basis of valuation.
8. Certification: The undersigned certifies that the responses above are accurate as of the date of signature and agrees to notify the AO within 10 business days of any change in status.

Signature. Name. Title. Date.

---

## APPENDIX B: WHITE PAPER TEMPLATE OUTLINE

**Volume I, per scope area addressed:**
1. Statement of the problem as the offeror understands it, in the offeror's own words.
2. Proposed approach.
3. What is new, and what is assembled from existing components. Be specific about which.
4. Integration seams: how this scope area consumes from and provides to the others.
5. Known limitations and failure modes.
6. What the offeror is asking the Government to provide or decide.

**Volume II:**
1. Demonstration environment.
2. Mission-representative task.
3. Measurement approach per objective O-1 through O-6, including instrument, threshold, and how uncertainty is reported.
4. What would constitute a negative result, and what the offeror would do about it.

Item 4 of Volume II is not rhetorical. A prototype that cannot fail has not been designed as a prototype.

---

## APPENDIX C: EVALUATION WORKSHEET (GOVERNMENT USE)

| Factor | Strengths | Weaknesses | Significant Weaknesses | Deficiencies | Assessment |
|---|---|---|---|---|---|
| 1. Technical Merit and Feasibility | | | | | |
| 2. Mission Relevance and Transition | | | | | |
| 3. Team and Prior Performance | | | | | |
| 4. OT Eligibility and Structure | | | | | |
| 5. Assurance and Measurement Rigor | | | | | |

Integrated assessment and advisement recommendation:

Evaluator. Date. Conflict of interest attestation on file: Yes / No.

---

## APPENDIX D: ACRONYMS

AO Agreements Officer. ATO Authorization to Operate. cATO Continuous Authorization to Operate. CMF Consortium Management Firm. CSO Commercial Solutions Opening. CUI Controlled Unclassified Information. FCL Facility Clearance. FOCI Foreign Ownership, Control, or Influence. GFI Government Furnished Information. IL Impact Level. MCP Model Context Protocol. NIST AI RMF National Institute of Standards and Technology Artificial Intelligence Risk Management Framework. OCI Organizational Conflict of Interest. OSCAL Open Security Controls Assessment Language. OT Other Transaction. OTA Other Transaction Authority. OTel OpenTelemetry. RFS Request for Solutions. SBOM Software Bill of Materials. SCRM Supply Chain Risk Management. SPE Senior Procurement Executive.

---

*This document is a prototype solicitation draft. It has not been reviewed by OT counsel or by an Agreements Officer. Statutory thresholds, approval chains, and protest posture shall be confirmed against current law and agency policy before release.*
