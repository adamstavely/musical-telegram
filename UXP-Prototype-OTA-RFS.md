# REQUEST FOR SOLUTIONS (RFS)
## UI Components and Design Enablement Platform (UXP)
### Design System, Web Component Library, and Design Operations Services

**Solicitation Number:** [AGENCY]-OTA-[FY]-[NNN]
**Issuing Activity:** [Agency / Component], [Office Symbol]
**Agreements Officer (AO):** [Name], [Email]
**Issue Date:** [DD Month YYYY]
**White Papers Due:** [DD Month YYYY], 1600 [TZ]
**Authority:** 10 U.S.C. § 4022, Authority of the Department of Defense to Carry Out Certain Prototype Projects
**Vehicle:** [Direct-to-industry OT] / [Consortium: [Consortium Name], CMF [Name]]
**Classification of this Solicitation:** UNCLASSIFIED // [FOUO / CUI]

---

## DRAFTING ASSUMPTIONS

Change any of these and sections downstream will need rework. Surfaced here so the program office, OT counsel, and the AO can adjudicate before release.

1. **Prototype OT under 10 U.S.C. § 4022.** FAR and DFARS do not apply except where expressly incorporated. Competitive procedures preserve § 4022(f) follow-on eligibility.

2. **This is a capability platform OTA in the portfolio sense.** UXP is the design and UI enablement platform. It sits at the application layer of the platform strategy and its purpose is to make flagship and quick-reaction applications faster to build. Its consumers are application teams, not analysts. Every requirement is justified by application build velocity, not by any single app's needs.

3. **This effort is prototype-thin on novelty and heavy on operations.** Much of the scope is standing up, hardening, and operating existing open-source tools (Open Design, Penpot) and building a component library, rather than inventing a novel prototype technology. This has a direct OT-eligibility consequence addressed in Section 8: the nontraditional-contractor justification cannot rest on the tools, which are commodity open source. It must rest on the accredited-environment operation, the intelligence-specific component engineering, and the integration, which are not commodity. If the program cannot articulate that, a prototype OT may be the wrong instrument and a different vehicle should be considered. This is the single most important thing to resolve before release.

4. **Open Design and Penpot are named as reference implementations, and both are open source.** Open Design is Apache-2.0, local-first, Node-based, and turns coding-agent CLIs into a design engine. Penpot is MPL-2.0, self-hostable via Docker and Kubernetes, with W3C DTCG-native design tokens, an MCP server, and an SVG/JSON open file format. Naming them commits the Government to operating tools it does not control the roadmap of. Offerors may propose functional equivalents. The Government's interest is in the capability and the open standards, not in the specific projects, and the solicitation is written to avoid lock-in to either.

5. **The component library is the actual deliverable of lasting value.** The hosted design tools are enablers. The framework-agnostic, intelligence-specific web component library is the artifact that outlives any tool choice and that every application consumes. Scope is weighted accordingly. If forced to fund a subset, the component library and the design system are the core; the hosted tooling is the periphery.

6. **Framework-agnostic means Web Components (Custom Elements) as the delivery target,** so that React, Vue, Angular, Svelte, and plain-HTML applications can all consume the same components without a per-framework rebuild. Framework-specific wrappers may be provided as a convenience layer, but the source of truth is standards-based Custom Elements. If the Government intends to standardize on a single frontend framework instead, this assumption and Scope Area 3 change materially.

7. **Design tokens are the integration spine between design and code, and they conform to the W3C DTCG format,** so that tokens authored in Penpot flow to the component library and to consuming applications without a proprietary converter. Marking, classification banners, and confidence-display patterns are expressed as tokens and components, not reinvented per app.

8. **Accessibility (Section 508) is a legal requirement, not a feature, and it is testable.** It is written as a cross-cutting acceptance criterion and as a hosted service, because "we tested for accessibility" is a claim and an automated conformance report against a named standard is evidence.

9. **Crux is a Government-named internal user-feedback product** to be developed and maintained under this effort. It is treated as a bespoke build, not an open-source integration, and it is the one component of this scope with genuine prototype novelty in its instrumentation.

10. **Air-gapped operation is mandatory and is the hard part.** Open Design assumes a coding-agent runtime and, in its common configuration, model API access. Penpot assumes a browser and a server. Both must run in an enclave with no egress, no license phone-home, no external font or package fetch, and no external model endpoint unless one is provided inside the enclave. This is where most of the operational engineering cost lives and it is not a footnote.

11. **The productization standard applies.** Per the Common Services and Capability Platform Strategy, every UXP output consumable by more than one application, or by any quick-reaction application, is delivered as a product meeting that standard. The component library is the primary instance: it must be adoptable by an application team without a meeting.

12. Ceiling, period of performance, and named personnel counts are placeholders. [Placeholder platform name: **UXP**. Mythological alternative if a codename is preferred: **DAEDALUS**, the maker of tools and structures for others to use.]

---

## 1.0 INTRODUCTION AND AUTHORITY

### 1.1 Purpose
The [Agency] seeks a prototype design and user-interface enablement platform that measurably accelerates the delivery of mission applications. The platform comprises a governed design system, a framework-agnostic library of user-interface components engineered for intelligence workflows, hosted design and prototyping tooling operable in accredited and air-gapped environments, automated accessibility and design-conformance testing, usability tooling, and a user-feedback capability. The objective is that an application team, flagship or quick-reaction, assembles a compliant, accessible, mission-appropriate interface by consuming these products rather than rebuilding them.

### 1.2 Authority
Issued under 10 U.S.C. § 4022. Any resulting agreement is not a procurement contract, grant, or cooperative agreement. CICA does not apply. The Contract Disputes Act does not apply. GAO and Court of Federal Claims protest jurisdiction over OT awards is limited.

### 1.3 Not a Request for Proposals
This RFS does not obligate the Government to award any agreement or to reimburse submission costs. The Government may award one, several, or no agreements; may fund a subset of scope areas; may award without discussions; and may cancel at any time.

### 1.4 Anticipated Agreement Type
Firm-fixed-price, milestone-based prototype OT, payment on acceptance. Because a portion of this effort is ongoing operation of hosted services, the agreement will distinguish one-time build milestones from a recurring operations-and-sustainment structure, priced separately, so that steady-state hosting is not conflated with prototype development.

---

## 2.0 BACKGROUND AND PROBLEM STATEMENT

Every application team in [Agency] currently builds its own interface from close to nothing. The consequences repeat across programs.

**The plumbing is rebuilt every time.** Authentication wiring, classification banners, portion-marking display, confidence and provenance presentation, human-review queues, data tables, loading and empty and error states. Each team reimplements these, spends most of its early schedule on them, and produces a subtly different result. The most expensive part of a new application is the part that is identical to the last one.

**Compliance is rediscovered every time.** Section 508 accessibility is treated as a late-stage audit rather than a property of the components, so each application relearns the same lessons, fails the same checks, and remediates the same defects.

**Classification presentation is inconsistent and therefore dangerous.** Classification banners and portion markings are a security control rendered in a user interface. When every application draws them differently, the surface for a marking error multiplies, and a marking error is a spillage, not a cosmetic bug.

**Design and code drift.** Designers produce mockups in one tool, developers reinterpret them in code, and the two diverge. Nothing carries a design decision from the canvas to the shipped component as data rather than as a picture to be copied by eye.

**There is no shared feedback loop.** How analysts actually use these applications, where they struggle, and what they need is captured, when it is captured at all, per program and never aggregated into the components everyone shares.

UXP addresses these as a platform problem. The design system defines the decisions. The component library delivers them as consumable, accessible, standards-based products. The hosted tooling lets designers and developers work against the same source of truth. The testing and usability services make compliance and quality measurable. Crux closes the loop from user back to component.

---

## 3.0 PROTOTYPE PROJECT OBJECTIVES

Measured against a representative application build at Attachment 5.

| # | Objective | Success Threshold |
|---|---|---|
| O-1 | A governed design system with tokens conformant to W3C DTCG | Tokens author in the design tool and flow to the component library and a sample app with no manual conversion; a token change propagates to all consumers through a defined release |
| O-2 | A framework-agnostic component library covering the common intelligence UI patterns | Components consumed unchanged by a React, a Vue, and a plain-HTML reference app; [N] priority components delivered; each meets the accessibility and productization bars |
| O-3 | Classification and marking components that are correct by construction | Marking and banner components render CAPCO/ISM-conformant output; an invalid marking combination is rejected by the component, not merely displayed; verified against Attachment 6 |
| O-4 | Hosted design tooling operable in an accredited, air-gapped enclave | Open Design and Penpot equivalents run with no external egress, no license phone-home, and no external font, package, or model dependency; a designer completes a full design-to-token workflow offline |
| O-5 | Automated accessibility testing as a gate | Section 508 and WCAG [2.2 AA] conformance checked automatically; a failing component blocks its own release; report is machine-readable and human-legible |
| O-6 | Design-system conformance linting | A consuming application's use of the system is checked automatically for drift (off-token colors, non-library components, marking misuse); violations reported with location and fix |
| O-7 | Usability instrumentation and testing capability | Usability sessions can be run and measured against the reference app; task success, time-on-task, and error rate captured; results feed component improvement |
| O-8 | Crux user-feedback capability deployed and integrated | In-context feedback capture from a running application, routed, triaged, and traceable to a component or pattern; feedback volume and resolution measurable |
| O-9 | Measured application build acceleration | A reference application built consuming UXP products is delivered in materially less time than an equivalent built without them; the delta is measured, not asserted |

Objective O-9 is the point of the entire effort. An offeror who cannot propose how build acceleration will be measured has not understood the objective.

---

## 4.0 SCOPE AREAS

Offerors may propose to one or more scope areas. The Government intends coverage of all seven, potentially across agreement holders under a common integration construct. Scope Areas 1 and 2, the design system and the component library, are the core; an offeror proposing only hosted-tool operation without them is a hosting vendor, not a platform builder, and will be evaluated as such.

---

### 4.1 Scope Area 1: Design System

- **Token architecture.** A layered token system (primitive, semantic, component) conformant to the W3C DTCG Design Tokens Format Module, expressed as the single source of truth for color, typography, spacing, sizing, elevation, motion, and state.
- **Classification and marking as design.** Classification banners, portion markings, caveats, and dissemination controls expressed as tokens and patterns, so that every consuming application renders them identically and correctly. This is the security-relevant core of the design system, not a theme.
- **Theming and modes.** Light, dark, high-contrast, and any mission-required modes, plus the accessibility modes required for Section 508, expressed as token sets and switchable without a component rebuild.
- **Documentation.** A living design-system reference, consumable by designers, developers, and AI agents, generated from the tokens and components rather than maintained by hand and allowed to drift.
- **Governance.** A defined process for proposing, reviewing, and releasing changes to the system, with versioning, so that a change is a deliberate, reviewable, releasable event and not an accident.
- **Interoperability with the platform.** The classification token definitions align with the Foundation classification-propagation service, so that what an application displays and what the platform enforces are the same taxonomy, not two that resemble each other.

---

### 4.2 Scope Area 2: Framework-Agnostic Web Component Library

The deliverable of lasting value. This is where the productization standard bites hardest, because this library is consumed by every application.

- **Delivery as Web Components.** Standards-based Custom Elements consumable by React, Vue, Angular, Svelte, and plain HTML without a per-framework rebuild. Framework wrappers may be provided as convenience; the Custom Element is the source of truth.
- **Intelligence-specific components.** Beyond generic UI, the components the mission actually needs and that no commodity library provides: classification banners and portion-marking displays; confidence and uncertainty visualization; provenance and sourcing display; human-review and adjudication queues; entity and relationship display; geospatial and temporal primitives as required; redaction-aware text display; multi-language and right-to-left aware text components; citation and source-reference apparatus.
- **Generic components, done once, done accessibly.** Data tables with the behaviors mission apps need, forms, navigation, modals, notifications, loading and empty and error states, all meeting the accessibility bar so no application rebuilds them.
- **Accessibility built in, not bolted on.** Every component conforms to Section 508 and WCAG [2.2 AA] as a property of the component, verified by the Scope Area 5 service, not left to the consuming application to achieve.
- **Internationalization and directionality.** Components handle right-to-left, bidirectional, and multi-script content natively, consistent with the language mission served by the LPS platform.
- **Theming via tokens.** Components consume the Scope Area 1 tokens. An application re-themes by changing tokens, not by overriding component internals.
- **Productization.** The library meets the Common Services Productization Standard at Productized maturity: versioned contract, self-service adoption, reference usage in each supported framework, documented deprecation policy, and a named owner. An application team adopts a component without a meeting.
- **No external runtime dependency.** Components function in an air-gapped enclave with no CDN, no external font fetch, and no telemetry phone-home.

---

### 4.3 Scope Area 3: Hosted Design and Prototyping Tooling

Operation of design tooling in accredited environments. Reference implementations named; equivalents permitted.

- **Design and prototyping platform (Penpot reference).** Self-hosted deployment of a collaborative design and prototyping platform with native W3C DTCG design tokens, an open SVG/JSON file format, developer inspect, and, where the enclave permits, an MCP server for AI-agent design context. Deployed via Kubernetes consistent with the platform's container standards.
- **AI-assisted design generation (Open Design reference).** Self-hosted deployment of an agent-driven design-generation capability. The offeror shall address the model-runtime dependency directly: in an air-gapped enclave, the coding-agent and model runtime must be provided inside the enclave, and the offeror shall state how, or shall state plainly that AI-assisted generation is unavailable offline. A vendor who claims offline AI design generation without specifying the enclave-internal model runtime has not thought it through.
- **Token pipeline.** Tokens authored in the design platform flow to the Scope Area 2 component library and to consuming applications through an automated, auditable pipeline, with no proprietary conversion step. This pipeline is the integration seam that makes the whole platform cohere, and it is a first-class deliverable, not a script.
- **Air-gapped operation.** Both tools operate with no external egress, no license phone-home, and all fonts, packages, and dependencies resolved inside the enclave. Offerors shall enumerate every external dependency of the reference tools and state how each is satisfied offline. This enumeration is a deliverable at MS-1.
- **Upgrade and sustainment.** A defined process for bringing security patches and version upgrades of the open-source tools into the air-gapped enclave, because a self-hosted tool that is never updated becomes a vulnerability. This is an operations obligation, priced under the sustainment structure in Section 1.4.
- **Licensing hygiene.** The offeror confirms the license of every tool operated (Open Design Apache-2.0, Penpot MPL-2.0, and any equivalent proposed), confirms the Government's rights to self-host and modify, and confirms that no operated tool imposes an obligation inconsistent with Government use. MPL-2.0 file-level copyleft in particular is identified and its implications for any Government modifications are stated.

---

### 4.4 Scope Area 4: Design-System Linter

- **Conformance checking.** Automated detection, in a consuming application's source, of deviation from the design system: off-token color, spacing, and typography values; use of non-library components where a library component exists; and direct override of component internals.
- **Marking misuse detection.** Specific, high-priority checks for misuse of classification and marking components, because that class of error is security-relevant. Hard-coded classification strings, banner components used outside their contract, and marking combinations the system prohibits.
- **Developer-time and CI-time operation.** The linter runs in a developer's editor for fast feedback and in the CI pipeline as an enforceable gate, with the same rule set in both.
- **Actionable output.** Violations reported with file, location, the rule violated, and the fix, not a score. A linter that reports a number rather than a location does not get used.
- **Configurable enforcement.** Rules classify as error, warning, or advisory, so an application can adopt the system incrementally without being blocked on day one, while marking-related rules can be made non-waivable.
- **Versioned with the system.** The linter's rules version with the design system, so upgrading the system and upgrading its enforcement are the same coordinated event.

---

### 4.5 Scope Area 5: Automated Accessibility Testing

Section 508 is law. This scope area makes conformance measurable and enforceable rather than asserted.

- **Automated conformance testing** against Section 508 and WCAG [2.2 AA], run against both the component library and consuming applications.
- **Gate integration.** A component or application that fails conformance blocks its own release. Accessibility is a release gate, not an audit performed after deployment.
- **Machine-readable and human-legible reporting.** Results in a format a pipeline can act on and a person can read, with the specific failure, its location, and its remediation.
- **Coverage honesty.** Automated testing catches a bounded fraction of accessibility defects. The offeror shall state that fraction plainly, shall not represent automated passing as full conformance, and shall define where manual and assistive-technology testing is required to close the gap. A vendor claiming automated tools alone achieve Section 508 conformance is wrong and will be scored accordingly.
- **Assistive-technology testing process.** A defined process for the manual and screen-reader testing that automation cannot replace, including the assistive technologies tested and the cadence.
- **Air-gapped operation.** The testing tools run inside the enclave with no external service dependency.

---

### 4.6 Scope Area 6: Usability Tooling and Research

- **Usability testing capability.** Tools and process to run moderated and unmoderated usability sessions against mission applications in the accredited environment, where commercial usability platforms cannot operate.
- **Instrumentation.** Task success rate, time-on-task, error rate, and path analysis captured in a privacy-respecting, classification-aware manner. Instrumentation of analyst behavior is subject to the same minimization discipline as any collection about persons; the offeror shall address what is captured, how it is protected, and how it is not repurposed.
- **Analysis and synthesis.** Capability to turn session data into findings that feed the design system and component library, closing the loop from observed use to shared improvement.
- **Feeds the components.** Usability findings drive component and pattern changes, so the whole platform learns from use rather than each application learning alone.

---

### 4.7 Scope Area 7: Crux User-Feedback Capability

Crux is a Government-named bespoke product for in-context user feedback, developed and maintained under this effort. This is the scope area with genuine prototype novelty.

- **In-context capture.** Feedback captured from within a running application, tied to the specific screen, component, or workflow the user is in, so a report carries its context rather than requiring the user to reconstruct it.
- **Classification-aware.** Feedback may itself be classified, or may reference classified content. Crux handles feedback at the classification of its context, propagates markings, and never moves feedback to a lower level. This is a hard requirement, consistent with the platform-wide classification-propagation service.
- **Routing and triage.** Feedback is routed to the responsible owner, whether an application team or the component-library owner, triaged, and tracked to resolution.
- **Traceable to the platform.** Feedback about a shared component reaches the component owner and informs the library, so that a pattern-level problem reported in one application improves the component for all. Crux is a consumer of the Foundation correction and feedback spine, not a parallel one.
- **Measurable.** Feedback volume, category, and resolution are measurable, so the platform can see where applications and components are failing users.
- **Productized.** Crux is consumable by any application through the productization standard, so adding feedback capture to a new app is a small, self-service integration, not a build.

---

## 5.0 CROSS-CUTTING TECHNICAL REQUIREMENTS

| ID | Requirement |
|---|---|
| X-1 | Kubernetes deployment on [Platform One / Government platform / offeror-proposed], hardened images, SBOM per component |
| X-2 | Operation in IL5, IL6, and a fully air-gapped enclave, with no external egress, license phone-home, CDN, external font or package fetch, telemetry, or external model dependency |
| X-3 | Framework-agnostic delivery: components as standards-based Custom Elements consumable across frameworks and plain HTML |
| X-4 | Design tokens conformant to the W3C DTCG Design Tokens Format Module; no proprietary token format as a sole representation |
| X-5 | Section 508 and WCAG [2.2 AA] conformance for every human-facing component and interface, verified automatically per Scope Area 5 |
| X-6 | Classification and marking taxonomy aligned to the Foundation classification-propagation service, not independently defined |
| X-7 | Productization: every consumable output meets the Common Services Productization Standard at Productized maturity for its tier; the component library is the primary instance |
| X-8 | Open standards throughout: SVG, CSS, HTML, JSON, DTCG tokens; no proprietary format as the sole representation of a design, a token, or a component |
| X-9 | Open-source license hygiene: every operated tool's license identified, Government self-host and modification rights confirmed, copyleft obligations flagged |
| X-10 | Air-gapped upgrade path for every operated open-source tool, so self-hosted tools receive security patches |
| X-11 | Section 889 compliance; SBOM and supply-chain provenance for all components and operated tools |
| X-12 | Observability: platform services emit telemetry consistent with the AIAS observability plane; no separate, non-interoperable monitoring |

---

## 6.0 PROTOTYPE DELIVERABLES AND MILESTONES

Payment on acceptance. The Government will not accept a milestone on the basis of a briefing or a design mockup. Build milestones and operations-and-sustainment are priced separately per Section 1.4.

| MS | Deliverable | Nominal Month | Acceptance Criterion |
|---|---|---|---|
| MS-1 | Execution plan; design-system architecture; air-gapped dependency enumeration for every operated tool; token-pipeline design; productization plan | 2 | Government acceptance; the offline dependency enumeration is complete and credible, or the effort's central risk is not yet retired |
| MS-2 | Design system v1 with DTCG tokens; classification and marking tokens and patterns | 4 | Tokens author and flow to a sample consumer; marking patterns verified against Attachment 6 |
| MS-3 | Hosted design tooling operating in the [dev/test] enclave, air-gapped; token pipeline live | 6 | **A designer completes a full design-to-token workflow offline, with no external egress observed. Pass/fail.** The AI-generation model-runtime question is answered concretely |
| MS-4 | Component library v1: priority intelligence-specific and generic components, framework-agnostic | 9 | Consumed unchanged by a React, a Vue, and a plain-HTML reference app; every component passes the accessibility gate. **Pass/fail on cross-framework consumption** |
| MS-5 | Accessibility testing service and design-system linter, both gating | 11 | A failing component blocks its own release; a drift violation and a marking-misuse violation are each caught and located |
| MS-6 | Usability tooling and Crux deployed and integrated | 13 | A usability session runs in-enclave and produces findings; in-context feedback is captured, routed, and traced to a component |
| MS-7 | Reference application built consuming UXP; build-acceleration measurement; transition and sustainment package | 15 | Objectives O-1 through O-9 evaluated. **O-9 build-acceleration delta measured against a defined baseline, not asserted** |

MS-3 is the milestone that retires the central risk of this effort. If the tools cannot be made to run air-gapped, the program should learn that in month six, not month fifteen.

---

## 7.0 PERIOD OF PERFORMANCE AND ESTIMATED VALUE

- **Base prototype period:** [15] months.
- **Operations and sustainment:** priced separately as a recurring structure, since hosted tools and the component library require ongoing operation, patching, and maintenance beyond the build.
- **Options:** [Two], each [12] months, for additional components, additional enclaves, or continued sustainment.
- **Estimated aggregate ceiling, all awards:** $[XX,XXX,XXX].

Prototype projects above statutory thresholds require senior procurement executive approval, and above the upper threshold, congressional notification prior to award. The AO confirms the applicable thresholds at time of award. Offerors shall not treat the ceiling as an indication approvals are complete.

---

## 8.0 OT ELIGIBILITY AND COST SHARE

At least one 10 U.S.C. § 4022(d) condition must be satisfied per award. **This effort requires particular care on eligibility, for the reason in Assumption 3.**

The prototype character of this work does not come from the open-source tools, which are commodity, or from generic UI components, which exist everywhere. It comes from three things that are not commodity: operation of these capabilities in an accredited, air-gapped intelligence enclave; engineering of intelligence-specific components, above all correct-by-construction classification and marking, that no commercial library provides; and the Crux feedback instrumentation. An offeror's nontraditional-contractor justification, and the Government's prototype determination, shall rest on these, not on the tools.

Eligibility conditions:

1. **Nontraditional defense contractor to a significant extent.** Likely basis for most awards. The offeror shall articulate what the nontraditional participant supplies (accredited-environment operation, intelligence-domain component engineering, air-gapped design tooling) that traditional participants could not. A commercial design-system or component-library firm is a strong nontraditional candidate here, and this scope should attract them.
2. **All significant participants are nontraditional or small businesses.**
3. **At least one-third of total project cost from non-Federal sources.** A commercial firm contributing an existing component library or design system as in-kind cost share is welcome, subject to the rights posture in Section 13.
4. **Senior procurement executive determination of exceptional circumstances.** Government-side action.

Each offeror completes the OT Eligibility Questionnaire (Appendix A).

---

## 9.0 through 12.0

Sections 9.0 (Solicitation Process and Schedule), 10.0 (Submission Instructions), 11.0 (Evaluation Criteria), and 12.0 (Follow-On Production) follow the standard structure used across the [Agency] capability-platform OTA portfolio. Portfolio-standard language is incorporated by reference and summarized where this effort differs.

**Process (Section 9.0):** Staged white paper, then solutions presentation with a **live demonstration**, then full proposal. The live demonstration for this effort shall include a designer working in the hosted tool and a developer consuming a component in a framework of the Government's choosing, both in a representative environment. A slide deck of a design system is not a demonstration of a design system.

**Submission (Section 10.0):** Portfolio-standard volumes. Volume I technical approach, 6 pages per scope area, 20 maximum. An additional required table: for the component library, the offeror lists each proposed component, whether it is new-build, adapted from the offeror's existing library, or an open-source integration, and its accessibility-conformance basis.

**Evaluation (Section 11.0):** Integrated assessment. Factors, in order: (1) Technical merit and prototype feasibility, weighing heavily whether the offeror has retired the air-gapped-operation risk in its approach and whether it has grasped that classification-marking components are a security control; (2) Mission relevance and application-acceleration credibility, including genuine framework-agnosticism and the productization of the library; (3) Team capability, weighing demonstrated design-system and component-library delivery and accredited-environment operation; (4) OT eligibility and structure, weighing the Assumption 3 concern directly; (5) Accessibility and measurement rigor, weighing the honesty of the offeror's accessibility-coverage claims and its build-acceleration measurement method. An offeror claiming complete automated accessibility conformance, or asserting build acceleration without a measurement design, is scored unfavorably.

**Follow-on (Section 12.0):** Per 10 U.S.C. § 4022(f). Successful completion is defined by the MS-7 acceptance criteria and the Section 3 thresholds, and requires meeting the pass/fail gates at MS-3 (air-gapped operation), MS-4 (cross-framework consumption), and the O-9 build-acceleration measurement. Because this effort has a large sustainment component, the follow-on structure shall distinguish continued operation from new development.

---

## 13.0 INTELLECTUAL PROPERTY AND DATA RIGHTS

DFARS clauses do not apply of their own force. Rights are negotiated. This effort has an unusual IP profile because it mixes bespoke Government-funded artifacts, the offeror's potential background component library, and third-party open-source tools.

**Government minimum positions:**

- **Unlimited rights** in the design system, the design tokens, the classification and marking components, the linter rules, the Crux product, and all documentation developed under this agreement. These are the artifacts every application and every future contractor depends on, and the Government shall not be locked out of its own design language.
- **Government Purpose Rights, at minimum,** in the broader component library and platform software developed with Government funding.
- **Components and design system are portable.** Because delivery is standards-based (Custom Elements, DTCG tokens, SVG/JSON), the Government can operate, extend, and re-theme the library without the offeror. A component library the Government cannot maintain without the original vendor is not an acceptable deliverable.
- **Background IP** respected and asserted with specificity in the Phase 3 assertions table. Where the offeror contributes an existing component library as background, the offeror states precisely what the Government may do with Government-funded extensions to it, including whether the Government may continue to use and modify them in perpetuity in an air-gapped enclave after the agreement ends. If the answer is no, say so in the white paper.
- **Open-source tools** (Open Design, Penpot, equivalents) remain under their own licenses. The offeror does not assert rights in them and does not deliver Government-funded modifications to them under a more restrictive posture than the upstream license. MPL-2.0 file-level obligations are honored and stated.
- **No lock on Government data.** No agreement holder restricts the Government's access to its own design files, tokens, components, usability data, or feedback. Export in open formats, executable by Government personnel unassisted, at any time including after termination.

---

## 14.0 through 16.0

Security and personnel (14.0), terms and conditions (15.0), and administrative (16.0) follow portfolio-standard language. Notable points specific to this effort:

- **Clearances:** Design and development staff performing in [enclave] hold [clearance]. The offeror addresses staffing a design-and-frontend effort with cleared personnel, a talent pool that is thin, without assuming Government-sponsored clearance processing.
- **Open-source supply chain:** The offeror describes provenance verification for every open-source tool and every npm or other package dependency pulled into the air-gapped enclave. The frontend dependency supply chain is a known attack surface and the offeror shall treat it as one.
- **Operations model:** Because this effort includes ongoing hosted-service operation, the agreement specifies the operations responsibilities, the support model, and the boundary between offeror operation and Government operation of the hosted tools.

---

## ATTACHMENTS

| # | Title |
|---|---|
| 1 | Model Other Transaction Agreement (portfolio standard) |
| 2 | Statement of Objectives (expanded) |
| 3 | Government Furnished Information, Equipment, and Services |
| 4 | Common Services Productization Standard [reference] |
| 5 | Reference Application and Build-Acceleration Baseline |
| 6 | Classification and Marking Rendering Specification (CAPCO/ISM) |
| 7 | Priority Component List |
| 8 | Air-Gapped Enclave Technical Baseline |
| 9 | Draft DD Form 254 |

---

## APPENDIX A: OT ELIGIBILITY QUESTIONNAIRE

Portfolio-standard questionnaire. Note the Section 8 emphasis: an offeror asserting nontraditional status shall, in its 500-word narrative, address specifically what non-commodity capability it supplies, given that the tools operated are open source and generic UI components are widely available. An answer resting on the tools rather than on accredited-environment operation, intelligence-specific engineering, or Crux instrumentation is not sufficient.

1. Legal name, UEI, CAGE, place of performance.
2. CAS-covered contract performance in the preceding year? Yes / No.
3. Certified cost or pricing data submission in the preceding year? Yes / No.
4. Nontraditional defense contractor status asserted? Yes / No.
5. Nontraditional narrative (500 words), addressing the non-commodity basis above.
6. Small business status under [NAICS]? Yes / No.
7. One-third non-Federal cost share? Yes / No. Itemize, including any in-kind contribution of an existing component library or design system and the rights conveyed per Section 13.
8. Certification and agreement to notify the AO of status change within 10 business days.

---

## APPENDIX B: WHITE PAPER TEMPLATE OUTLINE

**Volume I, per scope area:**
1. The problem in the offeror's own words.
2. Proposed approach.
3. What is new-build versus adapted from the offeror's existing assets versus open-source integration. Be specific.
4. Seams: how this scope area consumes from and provides to the others, especially the token pipeline and the Foundation classification service.
5. Known limitations and failure modes.
6. What the offeror needs the Government to provide or decide.

**Volume II:**
1. Air-gapped operation: the dependency enumeration and how each dependency is satisfied offline. This is the make-or-break volume for this effort.
2. Build-acceleration measurement: the baseline, the instrument, and what would count as a negative result.
3. Accessibility coverage: what automation catches, what it does not, and how the gap is closed.

---

## APPENDIX C: ACRONYMS

CAPCO Controlled Access Program Coordination Office. CAS Cost Accounting Standards. CDN Content Delivery Network. CICA Competition in Contracting Act. CMF Consortium Management Firm. DTCG Design Tokens Community Group. FCL Facility Clearance. GFI Government Furnished Information. IL Impact Level. ISM Information Security Marking. MPL Mozilla Public License. OT Other Transaction. RFS Request for Solutions. SBOM Software Bill of Materials. UEI Unique Entity Identifier. UXP UI Components and Design Enablement Platform. WCAG Web Content Accessibility Guidelines. W3C World Wide Web Consortium.

---

*This is a draft prototype solicitation. It has not been reviewed by OT counsel or an Agreements Officer. The OT-eligibility question in Assumption 3 and Section 8 shall be resolved before release: if the prototype character of this effort cannot be articulated independent of the commodity open-source tools, a prototype OT may be the wrong instrument.*
