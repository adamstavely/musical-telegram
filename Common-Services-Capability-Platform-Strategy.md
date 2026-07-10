# COMMON SERVICES AND CAPABILITY PLATFORM STRATEGY

**Purpose:** Define the standard a service must meet to count as reusable, map the capability platforms and the services under each, and state the acceptance requirement that makes every platform OTA deliver products rather than demos.

**Owning authority:** [SDO Technical Director]
**Status:** Draft for internal review
**Version:** 0.1
**Date:** [DD Month YYYY]

**Organizing principle:** OTAs are structured by capability platform. Each platform OTA stands up and sustains one coherent set of capabilities. Applications, both flagship and quick-reaction, are built by consuming services across all platforms. The measure of success is not how many services exist. It is how quickly a new application can be assembled from services that already exist, without the assembling team negotiating an integration for each one.

**The rule this document enforces:** If more than one application may need a capability, or if any quick-reaction application may need it, that capability shall be delivered as a product that a team can adopt without a meeting. Building the capability is not sufficient. Productizing it is the requirement.

---

# PART ONE: PRODUCTIZATION STANDARD

## 1.0 Why this standard exists

A service that functions is not the same as a service that is reusable. The gap between the two is measured in the time it takes a team that has never spoken to the owning team to make a successful call in production. When that time is short, application teams shop the catalog and build fast. When it is long, they quietly rebuild the capability themselves, and the platform investment is wasted twice: once to build the service nobody adopts, and again in every application that reimplements it.

This standard defines "productized." A capability that meets it is reusable by default. A capability that does not is a component the platform happens to own, not a product an application team can consume.

## 2.0 The adoption test

The single test that governs this standard:

**A team that has never contacted the owning team can adopt the service in production without a meeting.**

Every requirement below serves that test. Where a requirement does not serve it, the requirement is wrong. Where the test is met and a requirement is technically unmet, the owner may seek a waiver under Section 9. The test is the intent; the requirements are its mechanics.

## 3.0 Reuse tiers

Not every reusable capability is a running service. Productization has a cost, and applying the full cost to a capability with two consumers is its own way to move slowly. Three tiers fulfill the rule at three weights. The owner selects the tier by how much genuinely varies between consumers, not by preference.

| Tier | What it is | When to use it | What "productized" requires |
|---|---|---|---|
| **Productized service** | A running, network-accessible service with an owner and an SLO | The capability is broadly reused, is consumed by quick-reaction apps, or holds state that must be shared | The full standard, Sections 4 through 8 |
| **Shared library / SDK** | Versioned code teams import | The logic is common but needs no shared runtime or shared state | Sections 4 (contract as API surface and semver), 5 (published, installable, documented), 6 (reference usage), and 8 (ownership). SLO and status page do not apply |
| **Reference pattern** | Documented approach with a working example, copied per app | The capability is common in shape but genuinely differs per application, so central runtime would constrain more than it helps | Sections 5 (documentation and example) and 8 (ownership of the pattern). The team copies and owns their instance |

The tier is a deliberate decision recorded in the service registry. Downgrading a broadly-consumed capability to a reference pattern to avoid the productization cost is a failure of this standard, not an application of it. Upgrading a two-consumer library into a service with an SLO nobody needs is the same failure from the other side.

## 4.0 Contract

The interface is the product. The implementation is the owner's private concern and may change freely behind a stable contract.

- **Documented interface.** OpenAPI 3.x for REST, protobuf for gRPC, a published package interface for a library. No undocumented endpoints, fields, or behaviors. The documentation is generated from or verified against the running service, not maintained by hand and allowed to drift.
- **Semantic versioning.** MAJOR.MINOR.PATCH, applied honestly. A breaking change is a MAJOR change, always, regardless of how small it seems to the owner.
- **Explicit compatibility guarantee.** The contract states what the consumer may rely on and what is implementation detail subject to change. A consumer building against documented behavior is protected; a consumer depending on undocumented behavior is not.
- **Deprecation policy.** A documented minimum notice period before a MAJOR version is retired, and a documented minimum number of concurrent supported MAJOR versions. A consumer is never surprised by a removal. [Recommended: two supported MAJOR versions, [N] months notice.]
- **Stable error contract.** Errors are part of the interface. Error codes, their meanings, and their retry semantics are documented and versioned like everything else.
- **Idempotency and retry semantics** are documented for every mutating operation, so a consumer knows what a retry does before they rely on it.

## 5.0 Self-service onboarding

This is the single highest-leverage requirement in the standard, and the one most often skipped. If onboarding requires a human, the capability is not productized regardless of how well it functions.

- **Credentials without a ticket to a person.** A consuming team obtains access through a self-service flow, subject to the platform's authorization model. Approval may be required; a conversation with the owning team may not.
- **First successful call in under [target] minutes** from landing on the documentation, in the intended deployment environment, including air-gapped enclaves where the service operates there.
- **A quickstart** that takes the consumer from nothing to a working call, copyable and runnable, not a prose description of the concepts.
- **Discoverable.** The service is listed in the service registry (the Interop effort is the candidate) with its tier, maturity, owner, contract, and status. A capability nobody can find is a capability nobody reuses.
- **A sandbox or safe test path** where a consumer can exercise the service without production data and without production consequences.

## 6.0 Reference implementation

A quick-reaction team lives or dies on being able to copy something that works.

- **Working example client** in [the platform's primary languages], maintained against the current contract version and tested in CI so it cannot silently rot.
- **Common patterns shown, not just described.** Authentication, pagination, async job submission and polling, streaming, error handling, and retry, each demonstrated in runnable code.
- **The example is treated as a released artifact,** versioned with the service, not a snippet in a wiki that was accurate once.

## 7.0 Operational contract

An application builder must know what they can promise their own users, which means knowing what the platform promises them.

- **Published SLOs.** Availability, and latency at p50, p95, and p99 per operation. A consumer designs against these; without them, the consumer cannot make a commitment to their own users and will either over-engineer defensively or be surprised in production.
- **Degraded-mode behavior is documented.** What the service does under overload, partial failure, and dependency loss. Silent queueing and silent failure are prohibited; the behavior is specified so the consumer can handle it.
- **A status signal.** A health endpoint and a status surface a consumer can check and can subscribe to, so an application can react to a dependency's state rather than discover it through timeouts.
- **Capacity and rate limits are documented,** with the path to request more. A consumer knows the ceiling before they hit it.
- **Change communication.** A channel on which breaking changes, deprecations, and incidents are announced, that a consuming team can subscribe to without knowing the owning team personally.

## 8.0 Ownership and support

An orphaned service is not adopted; it is worked around. Ownership is a productization requirement, not an operational afterthought.

- **A named owning team,** discoverable in the registry, accountable for the contract and the SLO.
- **A support channel and a documented response expectation.** A consuming team knows where to ask and what to expect.
- **An escalation path** for incidents affecting consumers.
- **A stated lifecycle commitment.** Whether the service is experimental, supported, or being sunset, stated plainly so a consumer knows what they are building on before they build.

## 9.0 Maturity levels

Not every service is productized on day one, and pretending otherwise produces dishonest catalogs. A service declares its maturity, honestly, in the registry. Maturity is orthogonal to tier: a service can be a productized-tier capability that has not yet reached productized maturity.

| Level | Meaning | What a consumer should expect |
|---|---|---|
| **Experimental** | Functions, contract not yet stable | Adopt only with the owner's direct involvement; expect breaking changes without the full notice period. Not for quick-reaction apps |
| **Beta** | Contract stabilizing, onboarding partial | Adopt with awareness that some of the standard is unmet; the gaps are listed explicitly |
| **Productized** | Meets the full standard for its tier | Adopt without a meeting. This is the bar the rule requires for shared capabilities |
| **Sunset** | Being retired | Do not adopt; migrate off by the stated date |

A consuming application team reads the maturity level and decides with open eyes. The dishonest failure mode this prevents is a service that claims to be reusable, is adopted on that basis, and then breaks its consumers because it was never actually productized. A service that is honestly Beta is more useful than a service that is dishonestly Productized.

## 10.0 Waivers

The adoption test in Section 2 governs. Where a service meets the test but cannot meet a specific requirement (an air-gapped enclave that cannot host a public status page, a classified service whose sandbox cannot hold representative data), the owner records a waiver in the registry stating the requirement, the reason, and the compensating measure. A waiver is public to consumers, so a team adopting the service sees the gap before they build. Waivers are for genuine constraints, not for skipping the work.

---

# PART TWO: CAPABILITY PLATFORM PORTFOLIO

## 11.0 The platforms

Four capability platforms. Three are OTAs. One is an internal build. Applications consume across all four.

| Platform | What it provides | Vehicle |
|---|---|---|
| **Foundation** | The substrate every application and every other platform stands on: identity, classification propagation, retention and legal hold, storage, search, ingestion, export boundary, human task routing, correction capture, cost attribution, and the shared document and entity models | OTA [to be structured] |
| **AIAS** | Governance and interoperability: capability registry, MCP gateway, agent orchestration, observability and evaluation, THEMIS integration, AI assurance | OTA [drafted] |
| **LPS** | Language and media processing: translation, transcription, transliteration, OCR, computer vision, audio, biometrics, segmentation, translation memory, entity resolution, tagging, render and format | OTA [drafted] |
| **Application** | Flagship and quick-reaction applications, and the shared UI component library and app shell they are built from | Internal build [not an OTA] |

The reason Foundation is its own platform and its own OTA: under an organize-by-capability-platform principle, a substrate consumed by both AIAS and LPS cannot be owned by either without making the other a second-class tenant of shared infrastructure. Several Foundation capabilities already exist as services. They are not yet incorporated as a coherent, productized platform with one contract surface, which is the work.

## 12.0 Service catalog

Every capability surfaced to date, assigned to a platform, with reuse tier and current maturity. This is simultaneously the acquisition structure (what each OTA delivers) and the application builder's menu (what can be consumed and how ready it is).

Maturity reflects current understanding and is the field most likely to be wrong; it is the owner's to correct in the registry. Where a capability is marked assumed-unbuilt, it is a gap this strategy makes visible, not a claim that nothing exists.

### 12.1 Foundation platform

| Service | Reuse tier | Maturity | Notes |
|---|---|---|---|
| Identity and workload identity | Productized service | [Productized] | Confirmed to exist. Verify it is one model consumed across all platforms, not three that resemble each other |
| Classification and caveat propagation | Productized service | [Productized] | Confirmed. The shared marking-inheritance service that prevents each platform reimplementing it |
| Retention, lifecycle, and legal hold | Productized service | [Productized] | Confirmed. Verify coverage extends to every artifact class, not only those with an existing purge requirement |
| Storage / content store | Productized service | [Productized] | Confirmed. Verify it is platform-wide, not LPS-local, or cross-platform discovery is still a gap |
| Search and retrieval | Productized service | [Productized] | Confirmed. Same verification: indexes across platforms or only within one |
| Ingestion and connectors | Productized service | Assumed-unbuilt | The inbound trust boundary: connectors, format sniffing, dedup, virus and active-content scanning, chain-of-custody. Anchors the start of the THEMIS accountability chain |
| Export and dissemination boundary | Productized service | Assumed-unbuilt | The outbound trust boundary. Assembly point for marking, redaction, format, and dissemination controls. Closes the accountability chain. Shares mechanism with ingestion; treat as a matched pair |
| Human task routing | Productized service | Assumed-unbuilt | Assign, queue, prioritize, track, and load-balance human work. Serves every human-in-the-loop checkpoint across all platforms. Fits no existing OTA, which is why Foundation must exist |
| Correction capture spine | Productized service | Assumed-unbuilt | One schema, one sink for every human correction across every service, tagged with original output, the change, and the pre-correction confidence. LPS post-edit capture is the pattern; generalize it |
| Cost attribution | Productized service | Assumed-unbuilt | Per-consumer, per-service cost accounting. AIAS traces cost; ownership of attribution and chargeback is unstated. At scale this is a political survival requirement, not a convenience |
| Shared document model | Shared library / SDK | Assumed-unbuilt | The canonical schema LPS reassembly, OCR structure mode, and publication all depend on. Deliberately minimal, with a namespaced extension envelope apps carry and the platform does not interpret |
| Shared entity model | Shared library / SDK | Assumed-unbuilt | The canonical entity representation the resolution service and every consumer share. Same minimalism discipline |

### 12.2 AIAS platform

| Service | Reuse tier | Maturity | Notes |
|---|---|---|---|
| Capability registry | Productized service | [Beta] | Interop is the candidate implementation and the natural home for the service registry this whole strategy depends on |
| MCP gateway and policy enforcement | Productized service | [Beta] | The single mediation point. Its own availability and latency SLO is load-bearing for all agentic work |
| Agent orchestration | Productized service | [Beta] | |
| Observability and evaluation | Productized service | [Beta] | Consumes traces from every platform including LPS. Verify LPS is wired as a consumer, not building its own |
| THEMIS integration and governance | Productized service | [Beta] | Marking, provenance, and the accountability record surface here. Export-side marking belongs to this platform |
| AI assurance and T&E | Service + reference patterns | [Beta] | Evaluation harness is a service; red-team and robustness practice is partly a pattern |

### 12.3 LPS platform

| Service | Reuse tier | Maturity | Notes |
|---|---|---|---|
| Platform API and job orchestration | Productized service | [Beta] | The uniform sync/async/streaming surface every LPS service sits behind |
| Format filters, segmentation, reassembly | Productized service | [Beta] | Owns the shared document model in practice; coordinate with Foundation |
| Machine translation and bespoke models | Productized service | [Beta] | |
| Speech transcription and audio | Productized service | [Beta] | |
| OCR and document understanding | Productized service | [Beta] | Format-preserving; produces the structured document artifact |
| Transliteration and script conversion | Productized service | [Beta] | |
| Computer vision | Productized service | [Beta] | Detection only; recognition is the biometric platform boundary |
| Translation memory and linguistic assets | Productized service | [Beta] | Owns the termbase that the tagging service applies |
| Confidence, quality estimation, calibration | Shared library / SDK + service | [Beta] | The calibration discipline is reusable across platforms, not only within LPS |
| Continuous learning from post-editing | Productized service | [Beta] | Correction consumer; wire to the Foundation correction spine when it exists |
| Voice biometrics | Productized service | [Beta] | Authority-gated |
| Face, gait, person recognition | Productized service | [Beta] | Authority-gated |
| Entity extraction, resolution, repository | Productized service | Assumed-unbuilt | The real capability behind "knowledge management." Match-confidence, reversible merge, cross-modal authority inheritance. Depends on authority lists, transliteration variants, and biometric galleries already in LPS |
| Controlled-vocabulary tagging | Productized service | Assumed-unbuilt | Applies the existing termbase to content: classify, suggest, enforce. Small, well-bounded, belongs beside the termbase |
| Render and publication assembly | Productized service | Assumed-unbuilt | Structured document to PDF/DOCX/HTML. Render and redaction here; marking and provenance to AIAS/THEMIS |

### 12.4 Application layer

| Capability | Reuse tier | Maturity | Notes |
|---|---|---|---|
| Shared UI component library | Shared library | Assumed-unbuilt | Possibly the highest-leverage single item for application speed. Classification banners, confidence display, provenance, human-review queues, standard shells. Turns months of UI plumbing into weeks |
| App shell with auth and classification wired | Reference pattern + library | Assumed-unbuilt | A new app starts from a working, governed skeleton, not an empty repository |
| Comments and coordination threads | Reference pattern | App-specific | Data model common, workflow per-program. Copy the pattern |
| Foldering and organization | Reference pattern | App-specific | Hierarchy is an access-control concern; defer to Foundation identity and classification |
| Free tagging / folksonomy | Reference pattern | App-specific | Distinct from controlled-vocabulary tagging. Keep app-side or it becomes an ungoverned vocabulary |
| Product templates | App-specific | App-specific | Per mission product line. Centralizing makes the platform a bottleneck |
| Graph exploration and analysis | App-specific | App-specific | Consumes the entity repository; the exploration UI is app-layer |

## 13.0 What this map says to do

The catalog sorts the work into three honest buckets.

**Productize what exists.** The Foundation services marked confirmed-but-verify (identity, classification, retention, storage, search) function today. The open question is whether they are one coherent, productized platform or five separately-owned services that happen to work. Incorporating them under one contract surface, one registry presence, and one productization standard is the first Foundation work, and it is mostly integration and contract discipline, not new capability.

**Build the assumed-unbuilt Foundation services.** Ingestion, export, human task routing, correction spine, cost attribution, and the shared models. Task routing and the shared models are the load-bearing ones: task routing because nothing else can own it, the models because every platform silently forks them otherwise.

**Add the two LPS gaps we identified.** Entity resolution and controlled-vocabulary tagging, both assumed-unbuilt, both dependent on assets LPS already holds.

The single most consequential item for the stated goal of fast application assembly is not on the OTA side at all. It is the shared UI component library in the application layer. Backend services being productized is necessary; it is the frontend plumbing that consumes the most application-build time, and a governed component library is what converts a three-month app into a three-week app.

---

# PART THREE: OTA ACCEPTANCE REQUIREMENT

## 14.0 Drop-in cross-cutting requirement

The following incorporates the productization standard into every capability platform OTA as an acceptance requirement. Without it, an OTA can deliver a functioning service that no application team can adopt without a month of integration, which fails the entire reuse strategy while passing every technical test. This language is written to drop into the cross-cutting requirements table (the X-series) of AIAS, LPS, and the Foundation OTA.

> **X-[NN] Productization.** Every service delivered under this agreement that is consumable by more than one application, or by any quick-reaction application, shall meet the Common Services Productization Standard [reference this document] at the maturity level of Productized for its declared reuse tier, as a condition of the milestone at which it is delivered. At minimum this requires: a versioned, documented contract with a stated deprecation policy; self-service onboarding permitting a new consuming team to make a first successful call without contacting the delivering team; a maintained reference client demonstrating authentication, the async and streaming patterns where applicable, and error handling; published availability and latency SLOs with documented degraded-mode behavior; a health and status signal; and a named owner, support channel, and lifecycle commitment recorded in the [service registry]. A service that functions but does not meet this standard shall be accepted, if at all, only at a declared maturity of Beta with the unmet requirements enumerated, and shall not be represented as reusable.

## 15.0 What this changes in the existing OTAs

AIAS and LPS already require documented interfaces (the OpenAPI and protobuf requirements) and open architecture. They do not require the rest of the product wrapper: self-service onboarding, reference clients, SLOs, status signals, deprecation policy, and named ownership. Adding X-[NN] closes that gap. The practical effect is that a vendor cannot satisfy the agreement by delivering a service that works in a demonstration; the service must be adoptable by a team the vendor has never met. That is the difference between a platform that accelerates application-building and a platform that is a collection of components each requiring its own integration project.

---

## APPENDIX: OPEN DECISIONS

These are policy and ownership calls this strategy surfaces but cannot make. Each should be decided by name before the dependent work proceeds.

1. **Are the confirmed Foundation services (identity, classification, retention, storage, search) one coherent platform or five separate services?** Determines whether Foundation work is incorporation or construction.

2. **Are storage and search platform-wide or LPS-local?** If local, cross-platform discovery remains a gap under a covered name.

3. **Where does human task routing live, and who owns it?** It has no home in any existing OTA. This is the clearest single driver for standing up the Foundation OTA.

4. **One shared entity repository or per-mission repositories?** Power versus aggregation risk. A policy call with an oversight dimension, not an engineering preference.

5. **One shared document model or coordinated per-platform models?** Determines whether LPS and publication share representation or fork it.

6. **Who builds and owns the shared UI component library?** It is the highest-leverage application-speed item and it is currently unowned.

7. **What are the numeric targets** behind the productization standard: onboarding time, deprecation notice period, number of concurrently supported major versions, first-call time. Placeholders throughout; set them once, centrally.

---

*This is a draft internal strategy document. The productization standard, the platform assignments, and the acceptance requirement are proposals for review, not settled policy. Maturity levels in the catalog reflect current external understanding and are the owning teams' to correct.*
