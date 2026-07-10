# REQUEST FOR SOLUTIONS (RFS)
## Language Processing Services (LPS)
### Backend Language, Speech, and Document Understanding Services

**Solicitation Number:** [AGENCY]-OTA-[FY]-[NNN]
**Issuing Activity:** [Agency / Component], [Office Symbol]
**Agreements Officer (AO):** [Name], [Email]
**Issue Date:** [DD Month YYYY]
**White Papers Due:** [DD Month YYYY], 1600 [TZ]
**Authority:** 10 U.S.C. § 4022, Authority of the Department of Defense to Carry Out Certain Prototype Projects
**Vehicle:** [Direct-to-industry OT] / [Consortium: [Consortium Name], CMF [Name]]
**Classification of this Solicitation:** UNCLASSIFIED // [FOUO / CUI]
**Classified Addendum:** [Language coverage matrix and target enclave baseline available to cleared offerors. See Section 14.]

---

## DRAFTING ASSUMPTIONS

Change any of these and sections downstream will need rework. They are surfaced here so the program office, OT counsel, the AO, and the senior language authority can adjudicate before release.

1. **Prototype OT under 10 U.S.C. § 4022.** FAR and DFARS do not apply except where expressly incorporated. Competitive procedures are used, preserving § 4022(f) follow-on production eligibility.

2. **This is a headless platform.** No user interface is in scope. Consuming applications own all human-facing surfaces. This creates one unavoidable seam: continuous learning from linguist post-editing (Scope Area 10) requires a post-editing interface, which LPS does not provide. LPS provides the **edit-capture API and the learning pipeline**. The interface is furnished by consuming applications or by [Government CAT tool]. Section 4.10 states this explicitly.

3. **"Confidence intervals" is not the requirement you want on most of these services.** A confidence interval is a statement about an estimated parameter. What is actually required is a **calibrated confidence score with documented reliability**, plus interval estimates where a numeric quality score is being predicted. The solicitation asks for calibration evidence, not for the word "confidence" attached to a raw softmax output. See Scope Area 9. If the program office intends literal interval estimation across all services, say so and this section changes materially.

4. **Continuous learning on classified post-edits produces a classified model.** A model fine-tuned on TS//SCI linguist corrections is a TS//SCI artifact. It cannot serve a lower enclave. It cannot be exported. Its training data cannot be aggregated across compartments. This constrains the entire learning architecture and is addressed in Sections 4.10, 5, 13, and 14. If the program intends a single global model improving from all enclaves, that intent is not achievable as stated and must be resolved before release.

5. **Speaker identification and face, gait, and person identification make this a biometric system.** Scope Area 11 introduces voice biometrics; Scope Area 12 introduces face, gait, and person recognition from imagery and video. A voice embedding, a face template, and a gait signature are all biometric templates, and the clips, images, and video backing them are biometric records. The consequences reach the whole platform, not two scope areas: privacy impact assessment, system of records determination, retention schedule, United States person information minimization, query audit, and civil liberties and privacy office review. **This RFS shall not be released until the sponsoring authority confirms in writing the legal authority for biometric collection, enrollment, retention, and query across every modality proposed, and the minimization procedures that govern them.** Sections 4.11 and 4.12 are drafted to that assumption. Attachment 13, the enrollment authority matrix, covers all biometric modalities and does not yet exist.

6. **Diarization and speaker identification are distinct capabilities and are kept distinct in the API.** Diarization answers who spoke when within a recording, using no external identity. Identification answers whether a voice matches an enrolled speaker. Verification answers whether a voice matches one claimed speaker. Conflating them in an interface produces an accidental biometric system out of a transcription request. See Sections 4.4 and 4.11.

7. **Face recognition, person identification, and gait analysis from imagery are in scope, as Scope Area 12.** They carry the identical governance spine as voice biometrics: authority precondition, enrollment control, open-set one-to-many search with a rejection hypothesis, presentation attack detection, demographic-and-condition disaggregated error reporting, retention and purge, query audit, and oversight access. Scope Area 7 (general computer vision) remains distinct and does not itself identify persons.

   **Decision point on demographic inference.** Soft biometric attribute estimation (apparent age band, apparent sex) is included in Scope Area 12 as a filtering aid, constrained by bias and calibration requirements. **Inference of ethnicity, race, national origin, religion, political affiliation, or health status from imagery is prohibited by architecture**, on the same basis as the identical voice prohibition in Scope Area 11: it is scientifically unsound, its error rates are not honestly reportable, and it converts a targeting aid into profiling by protected characteristic. This is drafted as a prohibition. Overriding it is a deliberate act requiring [civil liberties and privacy office] and [general counsel] concurrence, and if overridden it must be accompanied by a stated lawful basis and a bias-bounding evaluation. It shall not be opened by silence or by an offeror's initiative.

8. **"Tikal filters" is read as the Okapi Framework filter set**, invoked via Tikal or its libraries, with XLIFF as the interchange format and skeleton-based reassembly. Offerors may propose functional equivalents. Okapi is named as a reference implementation and a conformance target, not a mandated dependency.

9. **Language identification (LID) is added to scope.** It was not in the stated requirement, but no routing, segmentation, or model selection decision can be made without it, and mixed-language and code-switched material is the normal case in this mission. See Scope Area 1.

10. **Bespoke model training requires parallel data the Government must furnish.** No offeror can train a low-resource language pair from nothing. GFI obligations are enumerated in Attachment 3. If the Government cannot supply the corpora, Scope Area 3 collapses to fine-tuning of pretrained multilingual models and should be rescoped.

11. **Governance and observability integration** with [THEMIS] is assumed as a cross-cutting requirement rather than a scope area. Strike Section 5 rows X-11 through X-13 if that is not intended.

12. **Name collision warning.** "LPS" collides with "Language Service Provider," an established industry term for a human translation vendor. This will cause confusion in an industry audience. Recommend renaming before release. [Placeholder mythological name: **IRIS**, messenger between gods and mortals. HERMES is unavailable, having been used for the AI gateway effort.]

13. **Byte-identical round trip (O-2) applies to text-native formats only.** A raster source has no text to reconstruct byte-identically. Format preservation for scanned and photographed input is a distinct objective (O-5a) with distinct, measurable criteria. Conflating the two produces an acceptance criterion no offeror can pass and none can fail, which is the worst kind.

14. Ceiling, period of performance, language coverage, and throughput figures are placeholders.

---

## 1.0 INTRODUCTION AND AUTHORITY

### 1.1 Purpose
The [Agency] seeks prototype backend services that make foreign-language and multimodal material machine-processable and analyst-usable at mission scale. The prototype shall establish a set of stable, versioned, well-documented API endpoints for translation, transcription, transliteration, optical character recognition, computer vision, audio processing, segmentation and reassembly, translation memory, and quality estimation, consumable by any authorized application without a user interface dependency.

### 1.2 Authority
Issued under 10 U.S.C. § 4022. Any resulting agreement is not a procurement contract, grant, or cooperative agreement. The Competition in Contracting Act does not apply. The Contract Disputes Act does not apply. GAO and Court of Federal Claims jurisdiction over protests of OT awards is limited.

### 1.3 Not a Request for Proposals
This RFS does not obligate the Government to award any agreement or to reimburse submission costs. The Government may award one, several, or no agreements; may fund a subset of scope areas; may award without discussions; and may cancel at any time.

### 1.4 Anticipated Agreement Type
Firm-fixed-price, milestone-based prototype OT, payment on acceptance of defined deliverables. Hybrid structures considered where justified and where the offeror has an adequate accounting system.

---

## 2.0 BACKGROUND AND PROBLEM STATEMENT

Language processing capability in [Agency] today is delivered as a set of point tools, each with its own interface, its own file handling, its own quality reporting, and no shared linguistic assets. The consequences are concrete.

**Applications reimplement the same plumbing.** Every consuming program builds its own file ingestion, its own segmentation, its own job polling, and its own error handling against a different vendor API. The cost is paid repeatedly and the behavior differs subtly each time.

**Round trips lose fidelity.** Documents are extracted for translation and reassembled by hand or by bespoke script. Formatting, inline markup, document order, and provenance are lost. An analyst cannot reliably return a translated segment to its position in the source artifact.

**Quality is asserted, not measured.** Services return output without any usable statement of how much to trust it. A translation of a routine cable and a translation of a heavily accented, code-switched, low-resource audio intercept are returned with identical apparent authority. Analysts calibrate on reputation rather than evidence, and they calibrate wrong in both directions.

**Linguist effort is discarded.** Skilled human post-editing, the single most valuable signal available for improving machine output, terminates in a delivered document. It does not reach a translation memory, a terminology base, or a model. The same error is corrected by the same linguist next month.

**Linguistic assets are held by vendors.** Translation memories, glossaries, and post-edit corpora built with Government funding on Government material sit inside vendor systems in vendor formats.

LPS addresses these as a platform problem, not as a collection of models.

---

## 3.0 PROTOTYPE PROJECT OBJECTIVES

Measured in a representative mission enclave against the corpora at Attachment 5.

| # | Objective | Success Threshold |
|---|---|---|
| O-1 | Uniform API surface across all services, synchronous and asynchronous | Every service exposes both modes behind one auth model, one job model, and one error taxonomy; OpenAPI 3.x published for 100% of endpoints, no undocumented endpoints |
| O-2 | Lossless extraction and reassembly across text-native formats | Byte-identical reconstruction of the source artifact when all segments are returned unmodified, for 100% of text-native formats in Attachment 4; document order and segment identity preserved through every hop |
| O-3 | Machine translation across the Attachment 6 language matrix | Meets or exceeds baseline scores in Attachment 6 on held-out Government test sets, reported as chrF++ and COMET with confidence intervals, not BLEU alone |
| O-4 | Speech transcription with timestamps | WER at or below [X]% on Attachment 5 clean audio and [Y]% on degraded audio; word-level timestamps within [N] ms; reported disaggregated by dialect and channel |
| O-4a | Speaker diarization without external identity | Diarization error rate at or below [Z]% with unknown speaker count; overlapping speech attributed rather than dropped; streaming diarization available |
| O-5 | OCR and handwriting recognition across scripts | CER at or below [X]% printed and [Y]% handwritten across Latin, Arabic, Cyrillic, CJK, and [additional scripts]; reading order accuracy at or above [Z]%, reported disaggregated by script and degradation tier |
| O-5a | Format-preserving reconstruction of raster sources | Identity round trip (recognize, then re-render without translation) achieves layout fidelity at or above thresholds in Attachment 4a: region geometry IoU, table structure similarity (TEDS), and style attribute recovery. Translated round trip produces zero clipped, overlapped, or dropped text under the expansion budget at Attachment 4a. Non-recognized regions are preserved as imagery, never omitted |
| O-6 | Transliteration conformant to a named standard | 100% conformance to the standard asserted per language and script pair; round-trip reversibility documented, including where reversibility is impossible |
| O-7 | Calibrated confidence on every service output | Expected calibration error at or below [X] with published reliability diagrams; confidence measurably separates correct from incorrect output on held-out data |
| O-8 | Government-owned translation memory and terminology base | TMX 1.4b and TBX export of the complete repository executes without loss; leverage from TM measurably reduces post-edit effort |
| O-9 | Linguist post-edits improve model output within an enclave | Demonstrated measurable gain from post-edit-driven adaptation, at fixed classification, with an auditable path from a specific edit to a specific model version |
| O-10 | Bespoke model training on a Government-designated language pair | A model trained during the prototype on [designated pair] outperforms the general-purpose baseline on the Government held-out set by a margin exceeding the reported uncertainty |
| O-11 | Open-set speaker identification against an enrolled gallery | Cllr and minDCF at or below [X] at gallery size [N]; correct rejection of non-enrolled speakers at or above [Y]% at the operating threshold; error rates reported disaggregated by sex, age band, language, dialect, and channel condition |
| O-12 | Presentation attack detection on the speaker recognition path | Equal error rate at or below [X]% against replay, synthetic speech, and voice conversion attacks in Attachment 12; every identification response carries a spoof likelihood |
| O-13 | Auditable, authority-bound biometric repository (all modalities) | 100% of enrollments carry a cited authority and approving official; 100% of one-to-many queries produce a non-repudiable audit record; scheduled purge executes and is verified by Government personnel |
| O-14 | Open-set face identification against an enrolled gallery | Identification error rates at or below [X] at gallery size [N] following NIST FRVT methodology; correct rejection of non-enrolled subjects at or above [Y]% at the operating threshold; **error rates reported disaggregated by skin tone (Monk scale), apparent sex, apparent age band, pose, illumination, resolution, and occlusion.** A single pooled accuracy figure does not meet this objective |
| O-15 | Presentation attack detection on the face recognition path | ISO/IEC 30107 conformant detection of print, replay, mask, and digital-injection and deepfake attacks in Attachment 12a; every identification response carries a spoof and synthetic-media likelihood |
| O-16 | Person and gait analysis where face is unavailable | Whole-body re-identification and gait matching reported with calibrated likelihood ratios and intervals, with explicit statement of the conditions under which gait is and is not discriminative; no gait result presented with unqualified confidence |

An offeror who reports O-3, O-10, O-11, or O-14 gains as point estimates without uncertainty has not met the objective. An offeror who reports O-11 or O-14 pooled across demographic and condition strata has not met the objective, regardless of the pooled value. Demographic disaggregation of face recognition error is a first-class requirement because unequal error rates across skin tone and sex are the documented, repeated failure mode of this technology, and an undisclosed disparity is a defect the Government will treat as disqualifying.

---

## 4.0 SCOPE AREAS

Offerors may propose to one or more scope areas. Offerors proposing across areas shall demonstrate the seams, not merely the components. The Government intends coverage of all twelve areas, potentially across multiple agreement holders under a common integration construct. Scope Areas 1, 2, and 9 are the platform spine; an offeror proposing only models without these will be evaluated as a component supplier, not an integrator. Scope Areas 11 and 12 are biometric and may be awarded and held unexercised pending the authority documentation at Attachment 13.

---

### 4.1 Scope Area 1: Platform, API Contract, and Job Orchestration

**No user interface is in scope.** This scope area delivers the contract that every consuming application depends on.

- **Uniform API surface.** REST over HTTPS with OpenAPI 3.x, and gRPC where streaming or high throughput warrants it. One authentication model, one authorization model, one pagination model, one error taxonomy, one versioning policy across all services.
- **Synchronous mode.** Request-response for payloads under [N] MB and expected latency under [T] seconds. Published p50, p95, and p99 latency SLOs per service. Deterministic timeout behavior with partial-result semantics defined.
- **Asynchronous mode.** Job submission returning a job identifier; job status, progress, cancellation, and result retrieval endpoints; webhook and message-bus callbacks. Jobs survive service restart and node loss. Long-running jobs report progress at segment or chunk granularity, not as a binary state.
- **Streaming mode.** Bidirectional streaming for real-time transcription and incremental translation, with partial hypotheses and stability markers so a consumer can distinguish a hypothesis that will change from one that will not.
- **Idempotency.** Idempotency keys on all mutating operations. Retry of a submitted job does not duplicate work or duplicate billing.
- **Large payload handling.** Resumable, chunked upload for media and document artifacts up to [N] GB. Content-addressed storage with deduplication.
- **Backpressure and fairness.** Per-tenant, per-application quotas. Priority classes with documented starvation guarantees. Graceful degradation under overload, not silent queueing.
- **Pipeline composition.** Ability to compose services into a declared pipeline (for example: audio normalize, diarize, transcribe, segment, translate, quality-estimate) as a single job, with per-stage confidence and per-stage provenance carried through to the final result. Composition is server-side; the consumer does not orchestrate hops.
- **Language identification.** Automatic identification of language and script on text, audio, and image input, returning ranked hypotheses with confidence, handling code-switching and mixed-script documents at sub-document granularity. LID output drives model routing and is returned to the consumer, never silently applied.
- **Language tagging.** All language and script identifiers conform to BCP 47, ISO 639-3, and ISO 15924. No proprietary language codes in any interface.
- **Classification propagation.** Every derived artifact inherits the classification, compartments, and dissemination caveats of its source. A translation of a classified document is classified. The API shall not permit a consumer to submit at one level and retrieve at a lower level.

Out of scope: user interfaces, workflow management for human linguists, case management, dissemination.

---

### 4.2 Scope Area 2: Format Filters, Segmentation, and Reassembly

The correctness requirement that most vendors underestimate.

- **Filter coverage.** Extraction of translatable content from the formats at Attachment 4, at minimum: DOCX, XLSX, PPTX, ODF, PDF (native and scanned), HTML, XML, JSON, YAML, Markdown, plain text with declared encodings, SRT/VTT/TTML subtitles, RTF, and [mission-specific formats]. Reference implementation: the Okapi Framework filter set as exercised through Tikal. Functional equivalents permitted with demonstrated conformance.
- **Interchange format.** XLIFF 2.1 as the canonical intermediate representation. XLIFF 1.2 supported for legacy interoperability.
- **Skeleton-based reassembly.** Non-translatable structure is preserved in a skeleton such that merging translated segments reconstructs the artifact. **Round-trip fidelity requirement:** where every segment is returned unmodified, the reconstructed artifact shall be byte-identical to the source. This is a pass/fail acceptance criterion, not a quality target.
- **Segmentation.** SRX 2.0 rule-based segmentation with per-language rule sets, augmented by learned segmentation where rules are inadequate. Segmentation rules are versioned artifacts; a change to rules is a change requiring re-evaluation.
- **Segment identity and order.** Every segment carries a stable identifier, its ordinal position, its structural path within the source artifact, and its provenance chain. The consuming application receives sufficient information to place any segment back into its source context **without possessing the source artifact**. Order is explicit data, never implied by array position in a response body.
- **Inline markup preservation.** Inline codes, formatting tags, placeholders, and entity references survive extraction, translation, and merge. Tag corruption is a defect, not a quality metric.
- **Protected content.** Do-not-translate lists, protected entities, numbers, dates, measurements, identifiers, and terminology enforced during processing, not corrected afterward.
- **ITS 2.0** metadata categories honored where present in source, including translate, localization note, terminology, and domain.
- **Partial and streaming reassembly.** A consumer may retrieve completed segments before the job completes and may merge incrementally.
- **Raster sources are first-class.** Output of Scope Area 5 enters this pipeline as a structured source artifact, not as a text dump. The skeleton for a scanned document is its reconstructed layout: regions, geometry, styles, table structure, reading order, and non-text objects. Merging a translated segment returns it to the region it came from. A filter chain that flattens an OCR result to plain text before extraction has destroyed the thing Scope Area 5 was built to preserve, and is non-responsive.

---

### 4.3 Scope Area 3: Machine Translation and Bespoke Model Development

- **General translation.** Text translation across the Attachment 6 language matrix, including low-resource pairs and non-English-pivot direct pairs where the matrix requires them. English-pivot translation shall be disclosed as such in the response, never presented as direct.
- **Document-level context.** Translation informed by surrounding segments, document domain, and prior segments in the same artifact. Segment-in-isolation translation is a fallback, not the default.
- **Terminology and TM injection.** Enforcement of glossary terms and reuse of translation memory matches (Scope Area 8) at inference time, with the source of each enforced term reported.
- **Length-constrained translation.** Where a segment carries an expansion budget from Scope Area 5 or Scope Area 2, the service produces a translation within the budget where a faithful one exists, and reports failure to fit rather than truncating or paraphrasing away meaning. The tradeoff between fidelity and fit is surfaced to the consumer, never resolved silently. Subtitle and form-field translation depend on this.
- **Domain adaptation.** Adaptation to mission domains and to individual document collections without full retraining.
- **Bespoke model development.** A repeatable, documented pipeline for training a new translation model on a Government-designated language pair, covering: corpus ingestion and cleaning, deduplication against test sets, alignment, tokenization and vocabulary construction for the target scripts, training, evaluation, and release. The pipeline is a deliverable. The model is a deliverable. Both are Government property under Section 13.
- **Contamination control.** Documented procedure ensuring evaluation sets are not present in training data, with the check executed and reported for every trained model. Offerors shall state how they detect contamination in pretrained third-party base models they do not control. "We use a held-out set" is not an answer to this.
- **Evaluation.** chrF++, COMET or successor neural metric, and TER, each with confidence intervals from bootstrap resampling. BLEU may be reported for continuity with prior baselines but shall not be the primary metric and shall not be used alone to claim improvement. Human evaluation protocol (MQM or equivalent) proposed for [designated pairs].
- **Degraded input.** Behavior on noisy input from upstream OCR and ASR is measured explicitly. A translation system evaluated only on clean text has not been evaluated for this mission.
- **Base model provenance.** Full disclosure of base model weights, their license, their training data provenance to the extent known, and their export control status. Offerors shall state where provenance is unknown rather than assert that it is clean.

---

### 4.4 Scope Area 4: Speech Transcription and Audio Processing

**Transcription:**

- Speaker-attributed transcription with word-level timestamps and per-word confidence.
- **Diarization.** Segmentation of a recording into speaker turns with an unknown, unbounded number of speakers. Overlapping speech is attributed to the concurrent speakers, not discarded and not assigned to one. Short turns and backchannels are detected. Performance reported as diarization error rate decomposed into missed speech, false alarm, and speaker confusion, because a single pooled DER hides which of the three is failing.
- **Online diarization** in streaming mode, with the stability semantics of Scope Area 1: a speaker label that may still change is marked as provisional.
- **Speaker linking without identity.** Clustering of speaker turns across a corpus of recordings, returning that the same voice appears in recordings A, C, and F, without asserting who that voice belongs to. Diarization labels are recording-local by default. Corpus-level linking is a distinct, separately authorized operation and returns cluster identifiers, never names.
- Diarization output carries **no external identity under any circumstance.** A diarization response contains speaker labels scoped to the request. Resolution of a label to an enrolled person is Scope Area 11 and requires separate authorization.
- Language identification and code-switching detection within a single recording, at utterance granularity or finer.
- Dialect and accent robustness across the Attachment 6 matrix. Performance shall be reported disaggregated by dialect, not pooled. A pooled WER that hides a failure mode on a specific dialect is a reporting defect.
- Robustness to telephony bandwidth, compression artifacts, overlapping speech, background noise, and single-channel mixed-speaker audio.
- Verbatim and clean-read transcription modes, with disfluencies, fillers, and non-speech events marked rather than silently deleted.
- Streaming transcription with partial hypotheses and stability markers (Scope Area 1).
- Speech translation as a composed pipeline, with the intermediate transcript exposed. Direct speech-to-text translation, where offered, shall also expose an intermediate representation.

**Audio processing:**

- Format transcode, resampling, channel separation and demixing, loudness normalization, denoising, dereverberation, and voice activity detection.
- Segmentation of long-form audio into processable chunks with overlap handling that does not drop or duplicate words at boundaries.
- **Reassembly of chunked audio results into a single coherent transcript with correct global timestamps.** This is the audio analogue of the Scope Area 2 requirement and carries the same pass/fail standard.
- All processing is non-destructive. The original audio artifact is retained and content-addressed. Every transformation is recorded as an ordered, replayable chain.

**Boundary with Scope Area 11.** Speaker identification and verification against an enrolled gallery are in scope for this prototype, but they are **Scope Area 11**, not Scope Area 4. The separation is architectural and is a requirement, not a document convention. A transcription request shall never return an identity. An offeror who delivers a diarization endpoint that silently resolves speakers against a gallery has built an unauthorized biometric query path and will be found deficient under Factor 1.

---

### 4.5 Scope Area 5: OCR, Handwriting Recognition, and Document Understanding

- **Printed text recognition** across Latin, Arabic, Cyrillic, Han, Kana, Hangul, Devanagari, Hebrew, Thai, and [additional scripts per Attachment 6], including right-to-left, bidirectional, vertical, and mixed-script documents.
- **Handwriting recognition** for the scripts and quality tiers at Attachment 5.
- **Layout analysis and reading order.** Structural detection of columns, tables, headers, footnotes, marginalia, stamps, seals, and handwritten annotation on printed forms. Reading order is determined and reported, not assumed to be top-to-bottom.
- **Output formats.** ALTO XML, hOCR, or PAGE XML with per-character and per-word confidence and bounding geometry. Output feeds Scope Area 2 extraction directly, with page, region, line, and word coordinates preserved through to the final translated artifact so a consumer can highlight the source region for any output segment.
- **Table extraction** to structured form with cell geometry and merged-cell handling.
- **Degraded document handling.** Skew, warp, bleed-through, low contrast, photocopy degradation, partial occlusion, and photographs of documents taken at an angle. Performance reported by degradation tier, disaggregated.
- **Redaction awareness.** Detection of redacted regions. The service shall not attempt reconstruction of redacted content under any circumstance.
- **Confidence at character, word, line, and region granularity**, calibrated per Scope Area 9.

**Format preservation.**

OCR that returns correct characters in the wrong container has not done the job. The mission artifact is a formatted document, and it must survive recognition, translation, and reassembly as a formatted document.

- **Two declared output modes, selected by the caller, never inferred.**
  - *Fidelity mode.* The source raster is retained and a positioned, searchable text layer is applied over it. Output as PDF/A-2u or PDF/A-3u. Visual fidelity is exact because the image is preserved. Text is selectable, searchable, and extractable with geometry.
  - *Structure mode.* The document is reconstructed as an editable, reflowable artifact (DOCX, XLSX, PPTX, HTML, or XLIFF with layout skeleton) with semantic structure recovered: headings, paragraphs, lists, tables, columns, headers, footers, footnotes, captions, and their relationships.
  A caller may request both. Where structure mode confidence is low for a region, the service falls back to embedding that region as imagery within the structured output, and marks it. Silent degradation from structure to fidelity is prohibited.

- **Semantic structure, not visual mimicry.** The following are explicitly prohibited in structure mode, are the standard commercial cheat, and will be tested for at MS-4:
  - One absolutely positioned text box per line, per word, or per region.
  - Every line emitted as its own paragraph.
  - Tables emitted as positioned text rather than as table structure with rows, cells, spans, and merges.
  - Columns emitted as manual line breaks or spaces.
  - Reading order encoded only in visual position rather than in document order.
  An output that renders correctly and cannot be edited without collapsing is a screenshot with extra steps.

- **Style attribute recovery.** Font family class, size, weight, slant, underline, color, alignment, indentation, and list level, recovered per text run and reported with confidence. Where the specific font cannot be identified, a class is asserted and the uncertainty is reported rather than a font name guessed.

- **Non-text objects.** Images, logos, stamps, seals, signatures, handwritten annotation on printed forms, barcodes, and redaction regions are preserved as discrete objects with geometry and z-order, never rasterized into the text flow and never OCRed into running text. Handwritten annotation on a printed form is a separate layer with its own provenance, because the form and the annotation have different authors and frequently different classifications.

- **Bidirectional and vertical layout.** For right-to-left source rendered to a left-to-right target, and the reverse, the service preserves logical order in the structured output and delegates visual mirroring to the renderer. Table column order, list markers, and alignment flip correctly. Mixed-direction runs within a line carry explicit direction marks. Vertical CJK layout is preserved as layout, not transposed into horizontal text.

- **Text expansion and contraction.** Translation changes text length, frequently by thirty percent or more. Structure mode output shall carry, per region, the available space and the expansion headroom, so that Scope Area 3 can translate under a length constraint and Scope Area 2 can detect overflow at merge. **Zero clipped text, zero overlapping text, and zero silently dropped text is the acceptance standard.** Where content cannot fit, the merge reports an overflow condition to the consumer rather than truncating.

- **Font availability.** Target-script fonts required for rendering shall be resolvable inside an air-gapped enclave. Offerors shall state the fonts they depend on, their licenses, and their coverage of the Attachment 6 scripts. A structured output that renders as boxes because the enclave lacks a Devanagari font is not a delivered capability.

- **Tagged output.** Structure mode output is tagged for accessibility (PDF/UA where PDF, semantic markup where HTML or DOCX), satisfying X-10.

- **No fabrication.** The service shall not invent structure it did not detect. An undetected table is reported as an undetected region with an image fallback, not as a plausible table. Structure confidence is returned per region and is calibrated per Scope Area 9.

---

### 4.6 Scope Area 6: Transliteration and Script Conversion

Transliteration is where systems quietly produce authoritative-looking wrong answers, particularly on names.

- **Standards conformance.** Transliteration and romanization conformant to a **named, versioned standard per language and script pair**, at minimum BGN/PCGN, ALA-LC, ISO 233 and its parts, ISO 9, ISO 3602, and [agency standard]. The standard applied is returned in the response. A response that does not name its standard is non-conformant.
- **Multi-standard output.** Ability to return more than one romanization of the same source under different standards in a single call.
- **Reversibility.** Round-trip reversibility to the source script where the standard permits it, with explicit declaration where it does not. Lossy transliteration is labeled lossy.
- **Name handling.** Personal names, place names, and organization names handled distinctly from running text. Variant generation for a given name with ranked plausibility, supporting downstream matching. Known-name authority lists (Attachment 7) take precedence over generated forms, and the response indicates which was used.
- **Diacritic policy.** Full-diacritic and stripped-diacritic forms both available. The stripping operation is explicit, never implicit.
- **Vocalization.** Handling of unvocalized abjads with declared assumptions, and exposure of alternative vocalizations rather than silent selection of one.
- **Transcription versus transliteration.** The distinction is maintained in the API. Phonetic transcription and orthographic transliteration are separate operations with separate endpoints.

---

### 4.7 Scope Area 7: Computer Vision Services

Scoped to what supports the language mission. Offerors proposing general-purpose vision capability beyond this scope will be evaluated on scope discipline.

- **Document image processing.** Deskew, dewarp, denoise, binarize, crop, orientation detection, page splitting, and quality scoring prior to OCR. Quality score predicts downstream OCR error, and this predictive relationship is measured, not asserted.
- **Scene text detection and recognition.** Text embedded in imagery and video frames, including signage, banners, vehicle markings, and screen captures, with geometry and confidence.
- **Document type classification.** Identification of artifact type (form, letter, ledger, identification document, technical drawing, screenshot) driving downstream processing selection.
- **Video frame extraction and keyframe selection** for text-bearing frames, with temporal deduplication so the same sign is not returned once per frame.
- **Embedded text in structured graphics.** Charts, maps, diagrams, and engineering drawings, with association of text to the graphical element it labels.
- **Provenance and manipulation indicators.** Where an image shows evidence of resampling, splicing, or generation, this is surfaced as a signal with stated reliability, not as a verdict.

**Boundary with Scope Area 12.** Scope Area 7 processes imagery; it does not identify persons. Face, gait, and person identification are Scope Area 12, behind separate endpoints and separate authorization, for the same architectural reason diarization is separated from speaker identification: a general vision request shall never return a person's identity, and a vision service that silently resolves a detected face against a gallery has built an unauthorized biometric query path and is deficient under Factor 1. Person and face **detection** (a box around a face, a count of people) is permitted in Scope Area 7; person and face **recognition** (who it is) is not.

---

### 4.8 Scope Area 8: Translation Memory, Terminology, and Linguistic Assets

The Government's linguistic assets are Government property. This scope area exists to make that true in practice rather than in principle.

- **Translation memory repository.** Storage, retrieval, and management of translation units across all supported language pairs. **TMX 1.4b import and export of the complete repository, without loss, on demand, executable by the Government without vendor assistance.** This is an acceptance criterion.
- **Leverage.** Exact, fuzzy, in-context exact (ICE), and concordance matching, with match percentage, match context, and provenance of the matched unit returned. Sub-segment leverage where supported.
- **Metadata.** Every translation unit carries source, creator, creation and modification timestamps, project, domain, classification, caveats, quality tier, and the approval authority that promoted it.
- **Classification-aware TM.** Translation units are partitioned by classification and compartment. A unit created at one level is never surfaced to a consumer at a lower level. TM leverage across compartment boundaries is prohibited by architecture, not by policy alone.
- **Terminology base.** TBX-conformant termbase with concept-oriented structure, term status (preferred, admitted, deprecated, forbidden), definitions, usage notes, and domain scoping. Enforced at inference time per Scope Area 3.
- **Authority lists.** Named-entity authority lists for persons, places, and organizations, with cross-script forms and variant linkage, integrating with Scope Area 6.
- **Curation.** Deduplication, conflict detection where the same source segment has divergent approved translations, quality tiering, and a promotion workflow. Conflicts are surfaced for human adjudication, never silently resolved.
- **API access.** The full repository is reachable through the same API surface as every other service. There is no separate TM product, no separate login, and no separate data store the Government cannot reach.

---

### 4.9 Scope Area 9: Confidence, Quality Estimation, and Calibration

The Government's requirement is that a consuming application, and ultimately an analyst, be able to act differently on a high-confidence output than on a low-confidence one, and be right to do so.

- **Every service returns a confidence.** Translation, transcription, transliteration, OCR, LID, and vision services return confidence at the granularity of the smallest meaningful unit, and at the level of the whole response.
- **Calibration is measured and published.** Expected calibration error, maximum calibration error, and reliability diagrams on held-out Government data, disaggregated by language, script, domain, and input quality tier. **Aggregate calibration that conceals a miscalibrated subgroup is a failure, not a pass.** A model well-calibrated in Spanish and badly calibrated in Pashto is badly calibrated.
- **Reference-free quality estimation for translation** at segment and document level, predicting post-edit effort. Validated against actual post-edit effort measured in Scope Area 10, not against a proxy.
- **Interval estimates where a quantity is estimated.** Where the service predicts a numeric quality score, it returns an interval with a stated coverage level, and the empirical coverage of that interval is reported. Where the service returns a categorical output, it returns a calibrated probability. The distinction is maintained in the API and in the documentation.
- **Distinguishing sources of uncertainty.** Uncertainty attributable to input quality (degraded audio, poor scan) is reported separately from uncertainty attributable to model limitation (unfamiliar domain, unsupported dialect). A consumer can act on the first by recapturing the input. It cannot act on the second.
- **Out-of-distribution detection.** Explicit signal when input falls outside the distribution the model was trained on, including unsupported dialects, unexpected scripts, and adversarially constructed input.
- **Propagation through composed pipelines.** Where Scope Area 1 composes services, uncertainty propagates through the composition and the final response reports both end-to-end confidence and per-stage contribution. A confident translation of an unconfident transcript is not a confident result.
- **Abstention.** The ability to decline to produce output below a caller-specified confidence threshold, returning a structured abstention rather than a low-quality answer.

Offerors shall state plainly which of their confidence signals are calibrated and which are uncalibrated model scores. Presenting the latter as the former will be treated as a deficiency under Factor 1.

---

### 4.10 Scope Area 10: Continuous Learning from Linguist Post-Editing

**The seam.** LPS provides no post-editing interface. Post-editing occurs in [Government CAT tool / consuming application]. LPS provides the edit-capture API, the learning pipeline, and the governance around both. Offerors shall define the API contract they require from a post-editing client and shall not assume they control that client.

- **Edit capture.** Structured capture of the initial machine output, the final human output, intermediate edit operations where available, edit timing, the linguist role and qualification tier, and the confidence the system reported before the edit. That last item is what makes the learning loop close on calibration and not only on accuracy.
- **Effort measurement.** HTER, edit distance, and time-on-segment, per segment. These validate the quality estimation model in Scope Area 9.
- **Asset update.** Approved post-edits update the translation memory and, where a terminology decision is implicated, are routed to termbase adjudication. TM update is immediate. Model update is not.
- **Model adaptation.** Post-edit corpora drive model improvement through [incremental fine-tuning / adapter training / retrieval-augmented adaptation / offeror-proposed]. Adaptation runs on a scheduled, gated cadence, never continuously and never automatically into production.
- **Promotion gate.** No adapted model reaches production without passing an evaluation run on a frozen, contamination-checked held-out set, with results recorded against a named approval authority. Regression on any language pair blocks promotion for all pairs in that release.
- **Auditable lineage.** For any model version, the complete set of post-edits contributing to it is identifiable. For any post-edit, the model versions it influenced are identifiable. This is a hard requirement and drives the architecture.
- **Poisoning and drift resistance.** A single linguist, or a small coordinated set, shall not be able to move model behavior materially. Contribution weighting, anomaly detection on edit patterns, and quorum requirements for terminology changes. Adversarial post-editing by an insider is an assumed threat, not a hypothetical.
- **Feedback loop on calibration.** The relationship between reported confidence and observed post-edit effort is monitored continuously. Divergence triggers recalibration, which is itself a gated release.

**Classification constraint, controlling.** A model adapted on post-edits performed on material at classification C, compartment K, is an artifact at classification C, compartment K. It shall not serve consumers below C, outside K, or in another compartment. It shall not be exported from the enclave in which it was trained. Cross-enclave improvement, where the Government directs it, occurs only through **explicitly reviewed and downgraded artifacts released through the [Agency] declassification and transfer process**, and never through model weights, gradients, embeddings, or aggregate statistics moving across an enclave boundary by automated means.

Offerors shall design to this constraint. An architecture that assumes a single continuously improving global model is non-responsive.

---

### 4.11 Scope Area 11: Speaker Recognition and Voice Biometric Repository

**Precondition.** No work under this scope area begins until the Government furnishes the authority documentation, minimization procedures, and enrollment authority matrix at Attachment 13. Offerors shall price the scope area assuming that documentation exists, and shall state in Volume VI what they will do if it does not arrive on schedule. This scope area may be awarded and not exercised.

**Vocabulary is normative.** *Diarization* separates speakers within a recording, with no external identity. *Verification* is a one-to-one comparison against a single claimed enrolled speaker. *Identification* is a one-to-many search against a gallery. *Linking* clusters voices across recordings without identity. These are four operations with four endpoints, four authorization decisions, and four audit records.

**Capabilities:**

- **Speaker embeddings.** Text-independent, language-independent speaker representations robust to channel, codec, bandwidth, duration, and emotional state. Cross-lingual: the same speaker in two languages produces comparable embeddings, and this is measured, not assumed.
- **Verification (1:1).** Returns a calibrated log-likelihood ratio, not a similarity score and not a binary decision. The system does not decide. The system reports evidence strength and the requester decides.
- **Identification (1:N), open-set.** The gallery is never assumed to contain the speaker. Every response includes an explicit "not in gallery" hypothesis with its own likelihood. A ranked candidate list without a rejection hypothesis is a closed-set system, is wrong for this mission, and will be evaluated as such.
- **Ranked candidates with scores and uncertainty.** Returns candidates above the caller-specified operating threshold, each with a calibrated likelihood ratio and an interval. Returns the operating threshold used and who set it.
- **Minimum audio conditions.** The service refuses to score below a stated minimum of net speech duration and above a stated maximum noise level, returning a structured abstention. It shall not degrade silently. Minimum durations shall be published per operating condition and shall be validated, not inherited from a vendor datasheet.
- **Presentation attack detection.** Every identification and verification response carries a spoof likelihood covering replay, text-to-speech synthesis, voice conversion, and adversarially perturbed audio. Conformance to ISO/IEC 30107 methodology. Evaluated against Attachment 12. A speaker recognition system without PAD is trivially defeatable by any adversary with a recording of the target, and will not be accepted.
- **Score calibration.** Reported as Cllr, minimum detection cost function, equal error rate, and detection error tradeoff curves, following NIST Speaker Recognition Evaluation methodology. **Disaggregated by sex, age band, language, dialect, channel, codec, duration bin, and noise tier.** Pooled reporting is rejected under Section 3. Where a subgroup has insufficient trials for a stable estimate, the offeror reports the trial count and declines to report a rate.
- **Score-to-decision separation.** The operating threshold is a policy artifact set by [designated authority], versioned, and recorded with every query. It is not a model hyperparameter, it is not tunable by the requesting application, and the vendor does not set it.
- **Output is a lead, not a finding.** The API returns evidence. It shall not return an assertion of identity, shall not label a result a "match," and shall not emit a field that a downstream application can reasonably render as a name without a human adjudication step. Response schemas shall be designed with this in mind and will be reviewed for it.

**Voice clip and template repository:**

- **Enrollment.** Ingestion of enrollment audio with mandatory provenance: source recording, collection authority, date, channel, language, and the collecting element. Multiple enrollments per speaker across channels and conditions. Quality gating at enrollment; an enrollment below the stated minimum is rejected, not accepted with a warning.
- **Enrollment authorization.** No enrollment occurs without a cited legal authority and a named approving official recorded in the enrollment record. Enrollment is a privileged operation, separated by role from query.
- **Templates and clips.** Both the derived embedding and the source clip are retained, because a template generated by a deprecated model is worthless without the audio to re-derive it. Both are biometric records. Both are subject to the same authority, retention, and purge rules.
- **Template protection.** Embeddings are encrypted at rest. An embedding is not treated as de-identified data. The Government's position, which offerors shall not contest in their approach, is that a voice embedding is directly identifying.
- **Re-derivation on model change.** When the embedding model is updated, templates are re-derived from retained clips. Galleries do not silently mix embeddings from different model versions. Every template records the model version that produced it and cross-version scoring is prohibited by the architecture.
- **Voice aging and drift.** Support for re-enrollment over time and for reporting degraded confidence where the enrollment is substantially older than the probe.
- **Gallery partitioning.** Galleries are partitioned by classification, compartment, authority, and purpose. A query executes against exactly the galleries the requester is authorized for and the authority permits, and the response states which galleries were searched. Cross-gallery search is a distinct authorized operation.
- **Interchange.** ANSI/NIST-ITL Type-11 voice records and ISO/IEC 19794-13 for data interchange. Bulk export of the complete repository, clips and templates and provenance, executable by Government personnel unassisted. Same standard as Scope Area 8.
- **Retention and purge.** Retention per [records schedule]. Automated purge on schedule expiry, on withdrawal of authority, and on a determination that a subject is a United States person absent applicable authority. **Purge means the clip, every derived template, every cached embedding, every index entry, every backup, and every trained model artifact that would allow reconstruction.** Purge completion is verified by Government personnel and produces an attestation.
- **Query audit.** Every verification, identification, and linking query produces a non-repudiable record: requester identity, cited authority, target or case reference, galleries searched, threshold applied, model version, and results returned. Audit records are immutable, retained independently of the repository, and reviewable by [oversight element] without the participation of the system operator or the vendor.
- **Oversight access.** [Civil liberties and privacy office / intelligence oversight] has direct, standing, read access to the audit store and to enrollment records, by design, not by request.

**Prohibited by architecture, not by policy alone:**

- Enrollment from a recording whose collection authority is absent or unrecorded.
- Query without a cited authority.
- Return of an identity through any endpoint other than the identification and verification endpoints.
- Any inference of nationality, ethnicity, religion, political affiliation, or health status from voice. The system shall not implement it, and shall not expose an embedding interface that makes it convenient for a consuming application to implement it. Offerors shall address how they constrain this.
- Bulk identification of every speaker in an ingested corpus as a default processing step. Identification is a targeted operation against a specific authorized question.
- Retention of Government voice data, templates, or derived models on offeror infrastructure at any time, for any purpose, including model improvement, troubleshooting, and benchmarking.

**Evaluation note.** Offerors shall report performance on Government-furnished data at Attachment 12, not on VoxCeleb or comparable public celebrity corpora. Public benchmark performance predicts almost nothing about performance on degraded, code-switched, telephony-band mission audio, and offerors who present the former as evidence of the latter will be scored under Factor 5 accordingly.

---

### 4.12 Scope Area 12: Face, Gait, and Person Recognition

**Precondition.** Identical to Scope Area 11. No work begins until the Government furnishes the authority documentation, minimization procedures, and enrollment authority matrix at Attachment 13. This scope area may be awarded and not exercised. Offerors price it assuming the authority exists and state in Volume VI what they do if it does not arrive.

**This scope area inherits the entire governance model of Scope Area 11 by reference,** and every requirement there for authorization separation, gallery partitioning by classification and compartment, evidence-not-verdict output, immutable independent query audit, standing oversight access, retention and verifiable purge, template protection, re-derivation on model change, and prohibition of vendor retention of Government data applies here without restatement. The requirements below are the imagery-specific additions.

**Vocabulary is normative, as in Scope Area 11.** *Detection* locates a face or person, no identity, and lives in Scope Area 7. *Verification* is one-to-one against a claimed enrolled subject. *Identification* is open-set one-to-many against a gallery. *Re-identification* links the same person across cameras or images without asserting who they are. Four operations, four authorizations, four audit records.

**Face recognition:**

- **Face detection to template.** Detection, landmarking, alignment, and embedding, robust to pose, expression, illumination, partial occlusion, aging, and image quality. Quality is scored at enrollment and at query, and a probe below the stated minimum quality returns a structured abstention rather than a low-confidence guess.
- **Verification (1:1)** returning a calibrated likelihood ratio, not a similarity score and not a binary match. The system reports evidence strength; the requester decides.
- **Identification (1:N), open-set.** The gallery is never assumed to contain the subject. Every response includes an explicit not-in-gallery hypothesis with its own likelihood. A closed-set ranked list without a rejection hypothesis is wrong for this mission and scored as such.
- **Demographic and condition disaggregation is mandatory, not optional.** Error rates reported per NIST FRVT methodology, disaggregated by skin tone on the Monk scale, apparent sex, apparent age band, pose, illumination, resolution, and occlusion, with trial counts per cell. Where a cell has too few trials for a stable estimate, the offeror reports the count and declines to report a rate. **A demographic disparity in error rate that the offeror did not surface, that the Government finds in evaluation, is disqualifying.** The offeror who finds and reports its own disparity is scored more favorably than the offeror who claims none.
- **Presentation and injection attack detection.** ISO/IEC 30107 conformant detection of print, screen-replay, 3D-mask, and makeup attacks, plus detection of digital injection attacks and synthetic or manipulated faces (deepfakes and morphs). Morph detection specifically, because a morphed enrollment defeats the gallery at its root. Every identification and verification response carries a spoof likelihood and a synthetic-media likelihood.
- **Template protection.** A face embedding is directly identifying and is never treated as de-identified. Encrypted at rest under Government-controlled keys. The Government's position, which offerors shall not contest, is that a face template is biometric data of the person, not derived analytics owned by the vendor.

**Gait and whole-body:**

- **Whole-body re-identification** across non-overlapping cameras, returning calibrated likelihood ratios with intervals, scoped to a stated time and place, never asserted as identity on its own.
- **Gait analysis** with explicit, honest statement of its limits: it is sensitive to footwear, surface, load, injury, clothing, and camera angle, it degrades badly out of its measured conditions, and it shall never be presented with unqualified confidence. An offeror that presents gait as a reliable standalone identifier has misrepresented the science and will be scored accordingly.
- **Soft biometric attributes as filtering aids.** Apparent age band and apparent sex may be estimated to narrow a candidate set, returned as calibrated distributions with uncertainty, never as assertions. These are aids to retrieval, not findings about a person.
- **Prohibited by architecture:** inference of ethnicity, race, national origin, religion, political affiliation, or health or disability status from imagery. The system shall not implement it and shall not expose an embedding interface that makes it convenient for a consumer to implement it. This mirrors the identical voice prohibition in Scope Area 11 and is subject to the same override control in Assumption 7. Offerors shall describe how they constrain this rather than merely decline to build it.

**Repository, provenance, and provenance of imagery:**

- **Enrollment** with mandatory provenance: source image or video, collection authority, date, sensor, and collecting element, recorded per subject, with multiple enrollments across conditions. Enrollment is privileged and separated by role from query.
- **Image and video retention** alongside templates, because a template from a deprecated model is worthless without the source to re-derive it. Both are biometric records under the same authority, retention, and purge rules as voice.
- **Chain of custody and manipulation state.** Every enrolled and probed image carries its provenance and any manipulation indicators from Scope Area 7. A face template shall not be derived from an image flagged as synthetic or manipulated without an explicit, recorded override.
- **Video-specific handling.** Track-level rather than frame-level identity, so a person crossing a frame is one subject, not one per frame. Temporal aggregation of evidence across a track with the aggregation method disclosed.
- **Interchange.** ANSI/NIST-ITL Type-10 face records, ISO/IEC 19794-5 face and 19794-13 where applicable, ISO/IEC 39794 next-generation records. Bulk export of the complete repository, images and templates and provenance, executable by Government personnel unassisted.
- **Bulk-identification prohibition.** Identification of every face in an ingested collection as a default processing step is prohibited. Identification is a targeted operation against a specific authorized question, exactly as for voice. This is the single most important guardrail against the platform becoming a mass-surveillance engine by configuration, and it is a hard architectural requirement, not a policy setting.

**Evaluation note.** Report on Government-furnished data at Attachment 12a, not on public web-scraped face sets. Beyond mission relevance, many public face datasets carry consent, provenance, and legal defects that make them unsuitable for a Government biometric system, and an offeror who trained on such a set shall disclose it and its provenance.

---

## 5.0 CROSS-CUTTING TECHNICAL REQUIREMENTS

| ID | Requirement |
|---|---|
| X-1 | Kubernetes deployment on [Platform One / Government platform / offeror-proposed], hardened images, documented supply chain, SBOM per component |
| X-2 | Operation at IL5 and IL6 and in a fully air-gapped enclave. No license check, telemetry, model download, or update dependency on external networks |
| X-3 | Every interface documented as OpenAPI 3.x, AsyncAPI, or protobuf. No undocumented interfaces in the delivered system |
| X-4 | Language and script identifiers per BCP 47, ISO 639-3, ISO 15924. Unicode throughout, normalization form declared per endpoint. No proprietary language codes |
| X-5 | Standards conformance: XLIFF 2.1, TMX 1.4b, TBX, SRX 2.0, ITS 2.0, ALTO or PAGE XML |
| X-5a | Format-preserving output conformance: PDF/A-2u or PDF/A-3u in fidelity mode; PDF/UA or equivalent semantic tagging in structure mode; OOXML and ODF structural validity verified by an independent validator, not by opening the file |
| X-6 | Classification, compartment, and caveat propagation to every derived artifact. Derived output is never retrievable below the level of its source |
| X-7 | Infrastructure as code. Demonstration environment reconstructible from source in under [T] hours |
| X-8 | FIPS 140-3 validated cryptographic modules. Encryption at rest and in transit |
| X-9 | Section 889 compliance. Supply chain risk management covering model weights, container images, and third-party corpora |
| X-10 | Section 508 conformance for any human-facing artifact produced, including generated documentation |
| X-11 | Governance integration: registration of every deployed model as a [THEMIS] use case with an assigned risk tier |
| X-12 | Observability: OpenTelemetry tracing of every request across composed pipeline stages, with cost, latency, and confidence attribution per stage |
| X-13 | Control evidence emitted in machine-readable form (OSCAL preferred) sufficient to sustain continuous authorization |
| X-14 | Open architecture. No proprietary format is the sole representation of Government data, linguistic assets, telemetry, or configuration |
| X-15 | Throughput: sustained [N] pages/hour OCR, [N] hours/hour audio, [N] words/second translation at [X] concurrency, measured, not extrapolated |
| X-16 | Biometric data handling, all modalities: clips, images, video, and templates encrypted at rest with keys under Government control; templates treated as directly identifying; no de-identification claim asserted for any embedding |
| X-17 | Biometric standards conformance: ANSI/NIST-ITL Type-10 face and Type-11 voice records; ISO/IEC 19794 and 39794 interchange; ISO/IEC 19795 performance testing and reporting; ISO/IEC 30107 presentation attack detection; NIST SRE for voice and NIST FRVT for face evaluation methodology |
| X-18 | Authorization separation: enrollment, query, threshold setting, and audit review are four distinct roles that no single account may hold |
| X-19 | Query audit records are immutable, stored independently of the repository, and readable by [oversight element] without operator or vendor participation |
| X-20 | Purge is complete and verifiable across clips, images, video, templates, indices, caches, backups, and any model artifact permitting reconstruction, with Government-verified attestation, for every biometric modality |
| X-21 | Bulk identification as a default ingestion step is prohibited by architecture for every biometric modality; identification is a targeted, authorized, audited operation |
| X-22 | Demographic disaggregation of biometric error rates is mandatory; a system whose error rates are not reportable across the required strata is not acceptable regardless of pooled performance |

---

## 6.0 PROTOTYPE DELIVERABLES AND MILESTONES

Payment on acceptance. The Government will not accept a milestone on the basis of a briefing.

| MS | Deliverable | Nominal Month | Acceptance Criterion |
|---|---|---|---|
| MS-1 | Execution plan, API contract baseline, seam definitions, evaluation plan, corpora and GFI requirements | 2 | Government acceptance of the API contract; no open critical seam ambiguity; GFI shortfalls identified |
| MS-2 | Platform spine: uniform API, sync/async/streaming, job orchestration, LID, classification propagation | 5 | Live demonstration including failure paths: timeout, cancellation, retry, overload, classification violation attempt |
| MS-3 | Filters, segmentation, reassembly | 7 | **Byte-identical round trip** across all text-native Attachment 4 formats with unmodified segments. Pass/fail |
| MS-4 | Translation, transcription, transliteration, OCR, vision services integrated behind the spine | 10 | Objectives O-3 through O-6 measured on Government-held test sets by Government personnel, not by the offeror. **Format-preserving reconstruction (O-5a) demonstrated end to end: a degraded, multi-column, tabular, right-to-left scanned document is recognized, translated, and reassembled with structure intact, no clipped text, and an editable result. Pass/fail.** Structure mode output is inspected for the prohibited constructions at Section 4.5 |
| MS-5 | TM and termbase repository; full TMX and TBX export exercised by Government personnel unassisted | 12 | Export completes without loss and without vendor participation. Pass/fail |
| MS-6 | Confidence and calibration across all services; QE validated against measured post-edit effort | 14 | O-7 thresholds met, disaggregated by language, script, and quality tier. Aggregate-only reporting is rejected |
| MS-7 | Post-edit capture, gated adaptation loop, lineage, poisoning resistance | 16 | An edit traces to a model version and back. A simulated poisoning attempt fails to move behavior materially |
| MS-8 | Biometrics: voice (diarization, verification, open-set identification, PAD) and, where authorized, face and gait (open-set identification, PAD, re-identification); shared repository with authority-bound enrollment, role separation, and query audit | 17 | O-11, O-12, O-14, O-15, and O-16 measured on Attachment 12 and 12a by Government personnel, **disaggregated by the required demographic and condition strata**. **Purge exercised end to end and verified by Government personnel. Pass/fail.** A bulk-identification attempt and an unauthorized query attempt each fail closed and are recorded |
| MS-9 | Bespoke model trained on [designated language pair]; training pipeline delivered as a Government-executable artifact | 19 | Government personnel retrain the model from the delivered pipeline and reproduce reported results within stated uncertainty |
| MS-10 | Prototype demonstration in [operational/representative] enclave; transition package | 21 | Objectives O-1 through O-13 evaluated against Section 3 thresholds |

MS-8 is gated on Government delivery of Attachment 13. If the authority documentation is not furnished, MS-8 is descoped and the agreement is modified. The offeror shall not proceed on the basis that authority will arrive.

MS-9 acceptance requires that the Government can execute the pipeline. A delivered model whose training pipeline cannot be run by the Government is not a delivered pipeline.

GFI, GFE, and Government Furnished Services are enumerated at **Attachment 3**. Offerors shall not assume GFI beyond that attachment. Corpora availability is a material risk to Scope Areas 3 and 10 and shall be addressed in Volume VI.

---

## 7.0 PERIOD OF PERFORMANCE AND ESTIMATED VALUE

- **Base prototype period:** [21] months from date of agreement.
- **Options:** [Two], each [12] months, for additional language pairs, additional enclaves, or transition support.
- **Estimated aggregate ceiling, all awards:** $[XX,XXX,XXX].
- **Anticipated individual award range:** $[X,XXX,XXX] to $[XX,XXX,XXX] per scope area or bundle.

Prototype projects above statutory dollar thresholds require senior procurement executive approval, and above the upper threshold, congressional notification prior to award. The AO will confirm the thresholds and approval chain in effect at time of award. Offerors shall not treat the stated ceiling as an indication that approvals are complete.

---

## 8.0 OT ELIGIBILITY AND COST SHARE

At least one 10 U.S.C. § 4022(d) condition must be satisfied per award:

1. **Nontraditional defense contractor participating to a significant extent.** Anticipated basis for most awards. Significance is not a dollar percentage. The Government evaluates whether the nontraditional participant supplies capability the traditional participants could not. This scope attracts commercial speech, translation, and document AI firms with no defense history; that is the intent.
2. **All significant participants are nontraditional defense contractors or small businesses.**
3. **At least one-third of total project cost from non-Federal sources.**
4. **Senior procurement executive determination of exceptional circumstances.** Government-side action; not assertable by an offeror.

Each offeror completes the **OT Eligibility Questionnaire (Appendix A)**. Nontraditional status is determined at award and sustained through performance. Status changes are reported to the AO within [10] business days.

Cost share may be cash or in-kind, valued per GAAP, subject to Government verification. IR&D charged as allowable overhead elsewhere may not be counted as cost share.

**Note to offerors holding commercial language technology:** contribution of existing pretrained models or commercial corpora as in-kind cost share is welcome and will be evaluated favorably, **provided** the contribution carries rights consistent with Section 13. A contribution the Government cannot retain, retrain, or export from the vendor's ecosystem has no cost-share value and will be scored accordingly.

---

## 9.0 SOLICITATION PROCESS AND SCHEDULE

Staged. Advancement at Government discretion. The Government may skip Phase 2 for any offeror.

| Phase | Activity | Nominal Date |
|---|---|---|
| 0 | RFS released; industry day and technical exchange | [Date] |
| 0 | Written questions due | [Date] |
| 0 | Consolidated Government responses posted | [Date] |
| 1 | White papers due, 1600 [TZ] | [Date] |
| 1 | Advisement notices issued (encouraged / not encouraged) | [Date] |
| 2 | Solutions presentations and **live technical demonstration** | [Date range] |
| 2 | Requests for full proposal issued to competitive range | [Date] |
| 3 | Full proposals due, including cost and OT eligibility documentation | [Date] |
| 3 | Negotiation of terms, milestones, IP, and rights in linguistic assets | [Date range] |
| 3 | Anticipated award | [Date] |

Advisement is advisory. An offeror receiving "not encouraged" may submit at the next phase at its own expense and will be evaluated on the same basis as all others.

---

## 10.0 SUBMISSION INSTRUCTIONS

### 10.1 White Paper (Phase 1)

Single searchable PDF, unclassified or [CUI], via [portal].

| Volume | Content | Page Limit |
|---|---|---|
| Cover | Title, offeror, scope areas addressed, POC, UEI, CAGE, ROM value, eligibility basis | 1 |
| I | Technical approach per scope area addressed, and treatment of the seams | 6 per scope area, 24 total maximum |
| II | Demonstration plan: what will be shown, on what data, measured how, and what constitutes a negative result | 4 |
| III | Team, prior performance on comparable systems, nontraditional participation narrative | 3 |
| IV | ROM cost by milestone; cost share if any | 2 |
| V | OT Eligibility Questionnaire (Appendix A) | Not counted |
| VI | Assumptions, exceptions to terms, GFI and corpora dependencies, OCI disclosure, and (if proposing Scope Area 11 or 12) approach if Attachment 13 is not furnished, plus biometric training-data provenance disclosure | 3 |
| VII | Language coverage assertion against Attachment 6, with the evidence basis for each assertion | Not counted, table format |

Volume VII is where most submissions will fail. For each language pair, script, and modality, state whether the offeror has (a) measured performance on Government-comparable data, (b) measured performance on public benchmarks, (c) an untested claim from a base model card, or (d) no current capability. Category (d) is an acceptable answer. Category (c) presented as (a) is a deficiency.

Format: 8.5 x 11, 1-inch margins, 11-point minimum. Graphics may use 8-point if legible at 100 percent. Pages beyond the limit are not evaluated. Hyperlinks are not followed.

Corporate capability statements, marketing material, and restatement of this RFS back to the Government count against Volume I limits.

### 10.2 Solutions Presentation and Live Demonstration (Phase 2)

Advanced offerors will present for [60] minutes and then execute a **live technical demonstration** of [120] minutes against a Government-furnished task and Government-furnished data provided at the start of the session (**Attachment 8**). The data will include material the offeror has not seen. Prepared video is not a substitute and will not be viewed.

The demonstration will exercise, at minimum: ingestion of a degraded multi-format artifact, extraction and segmentation, translation, reassembly to byte-identical structure for text-native input and to format-preserving structure for raster input, confidence reporting, and behavior on input the system cannot handle. **The raster artifact will be multi-column, will contain a merged-cell table, will be right-to-left, and will translate into a language that expands.** Offerors should assume the resulting document will be opened and edited in front of them. **The Government is as interested in how the system fails as in how it succeeds.** An offeror whose system produces fluent, confident output on unsupported input will be scored accordingly.

Key personnel named in Volume III shall present and shall be present at the demonstration.

### 10.3 Full Proposal (Phase 3)

Content and format specified in the Request for Full Proposal to the competitive range. Requires a milestone payment schedule, cost substantiation adequate for a fair-and-reasonable determination, an IP assertions table per Section 13, a base model provenance table, and completed representations.

---

## 11.0 EVALUATION CRITERIA

Integrated assessment, not point scoring. Factors 1 and 2 are of equal importance and each is more important than Factor 3. Factors 3 and 4 are of equal importance. Factor 5 is of lesser importance than Factors 1 through 4 but may be determinative among comparable submissions. Cost is not evaluated at Phase 1; at Phase 3 it must be realistic and reasonable.

**Factor 1: Technical Merit and Prototype Feasibility.**
Soundness and realism. Whether the offeror has grasped the hard problems (lossless round trip, calibrated confidence under distribution shift, learning from post-edits without moving artifacts across classification boundaries, transliteration of names) as opposed to the model-selection problem. Explicit treatment of failure modes and limitations is evaluated favorably. Claims of complete accuracy, universal language coverage, or confidence that always correlates with correctness will be evaluated unfavorably. For Scope Areas 11 and 12, whether the offeror has designed the separation between detection and identification as an architectural property rather than as a documentation convention, whether the proposed system returns evidence rather than verdicts, whether demographic error disparities are surfaced candidly, and whether bulk identification is prevented by architecture rather than by policy.

**Factor 2: Mission Relevance and Transition Viability.**
Fit to the operating environments in Section 5. Credibility of the path to production scale. Genuine open architecture: whether the Government can retrieve its translation memories, its post-edit corpora, its trained models, and its telemetry, and operate them without the offeror. Depth on the actual mission language matrix rather than on high-resource European pairs.

**Factor 3: Team Capability and Prior Performance.**
Delivery of comparable systems, preferably in accredited or air-gapped environments. Demonstrated computational linguistics depth, not only ML engineering depth. Access to qualified linguists for evaluation. Availability of named key personnel. Evidence that the nontraditional participant supplies capability the rest of the team cannot.

**Factor 4: OT Eligibility and Structure.**
Strength of the § 4022(d) basis. Substance rather than form of nontraditional participation. Cost share and its rights posture per Section 8. Reasonableness of the milestone structure and the linkage between payment and demonstrable acceptance.

**Factor 5: Measurement and Evaluation Rigor.**
Quality of the proposed evaluation methodology: experimental design, held-out set construction, contamination control, statistical treatment, disaggregated reporting, and uncertainty quantification. Offerors who are candid about what they cannot measure will be evaluated more favorably than offerors who report a number without an interval. For biometric recognition specifically: adherence to NIST SRE (voice) and NIST FRVT (face) reporting conventions, open-set evaluation with a rejection hypothesis, presentation and injection attack evaluation, and demographic and condition disaggregation with trial counts. An offeror reporting only equal error rate on a public corpus, or only a pooled face accuracy without demographic breakdown, has not evaluated the system.

---

## 12.0 FOLLOW-ON PRODUCTION

Consistent with 10 U.S.C. § 4022(f), a follow-on production contract or transaction may be awarded to a participant without competitive procedures, provided that competitive procedures were used to select parties for the prototype project, and the participant successfully completed the prototype project as provided in the agreement.

**Successful completion** is defined by reference to the MS-10 acceptance criteria and the Section 3 objective thresholds, and is determined by the AO in coordination with the program office, [senior language authority], and, as to Scope Areas 11 and 12, [civil liberties and privacy office]. Expenditure of the ceiling is not successful completion. Delivery of all milestones is not, by itself, successful completion. Meeting the pass/fail criteria at MS-3, MS-4, MS-5, MS-8, and MS-9 is a necessary condition. Where MS-8 is descoped for absence of authority, its pass/fail criteria are not applied and Scope Areas 11 and 12 are excluded from any follow-on production determination.

Follow-on production intent, scope, and estimated value will be stated in the resulting agreement. Offerors shall not infer that a prototype award guarantees production.

---

## 13.0 INTELLECTUAL PROPERTY, DATA RIGHTS, AND LINGUISTIC ASSETS

DFARS technical data and software clauses do not apply of their own force. Rights are negotiated, and that negotiation is a substantive part of the award decision. In this domain it is the decision.

**Government minimum positions:**

- **Unlimited rights**, without exception or negotiation, in: all translation memories, terminology bases, authority lists, post-edit corpora, evaluation datasets, segmentation rule sets, annotation, telemetry, confidence and calibration data, **all voice clips, face images, and video; all speaker, face, and gait embeddings and templates; all enrollment records, gallery structures, and query audit records across every biometric modality**, and every artifact derived from Government source material. These are Government linguistic assets. An offeror asserting any restriction over them will be found non-responsive on Factor 2.
- **Government Purpose Rights, at minimum**, in all software, pipelines, and interface specifications developed with Government funding.
- **Models trained under this agreement.** The Government shall receive the trained model weights, the training pipeline, the configuration, and the data manifest, in a form permitting the Government or a successor contractor to retrain, adapt, evaluate, and deploy the model without the offeror's participation or consent. A model the Government cannot retrain is not a deliverable.
- **Base models and background IP.** Respected, and asserted with specificity in the Phase 3 assertions table. Blanket assertions covering the delivered system will be rejected. Where a bespoke model is a derivative of a licensed base model, the offeror shall state precisely what the Government may and may not do with the derivative, including whether the Government may deploy it in an air-gapped enclave in perpetuity after agreement expiration. **If the answer is no, say so in the white paper.** Discovering this at Phase 3 wastes everyone's time.
- **Corpora licensing.** Every training corpus shall be identified with source, license, and redistribution terms. Corpora whose license prohibits Government use, prohibits derivative models, or requires attribution the Government cannot provide in a classified setting shall be identified and excluded. Offerors shall state their position on whether machine translation output of copyrighted source material constitutes a derivative work, and shall not assume the Government shares it.
- **No lock on the Government's own data.** No agreement holder shall assert rights in, restrict export of, condition access to, or charge for retrieval of Government translation memories, corpora, post-edits, telemetry, voice clips, biometric templates, enrollment records, audit records, or mission data. Export shall be executable by Government personnel, unassisted, in open standard formats, at any time, including after termination.
- **Biometric data is never a vendor asset.** No voice clip, face image, video, embedding, template, gallery, or derived model trained on Government biometric data of any modality shall be retained by the offeror, used for offeror model improvement, used for benchmarking, published, or removed from the accredited enclave, at any time, for any purpose, including after termination. This position is not negotiable and an exception taken to it will be treated as a deficiency rather than as an exception.
- **Open-source components** identified with license, version, and SBOM. Copyleft obligations flagged and justified.
- **Escrow** of the training pipeline, model architecture definitions, and TM schema is required. Escrow release conditions include agreement termination, offeror insolvency, and offeror inability to sustain the capability in an accredited enclave.

---

## 14.0 SECURITY AND PERSONNEL

- **Facility clearance:** [TS/SCI FCL required at award / not required for Phase 1].
- **Personnel:** Key personnel performing in [enclave] hold [TS/SCI with CI polygraph]. Offerors shall identify cleared personnel by level and eligibility date, and shall state how they staff the effort without assuming Government-sponsored clearance processing. **Offerors are advised that the linguistic talent pool for the Attachment 6 language matrix and the cleared personnel pool intersect narrowly.** A staffing plan that does not confront this is not credible.
- **Foreign ownership, control, or influence** disclosed; mitigation status stated. **Foreign national involvement in model development, corpus curation, annotation, or evaluation shall be disclosed by nationality and by function.** This is not a disqualifier in every case. Failure to disclose is.
- **Supply chain.** Provenance of model weights, container images, and third-party corpora. Offerors shall state what they know and do not know about the training data of any base model they did not train.
- **DD Form 254** issued with the resulting agreement. Draft at **Attachment 9**.
- **Classified addendum** containing the full language matrix and target enclave baseline is available to offerors holding an FCL at [level]. Request access via [method] by [date].
- **Data handling.** No Government material leaves the accredited enclave. No Government material is used to train, evaluate, or improve any model or service outside the enclave. No Government material transits an offeror's commercial infrastructure. This includes material used for troubleshooting.
- **Biometric and privacy oversight.** Scope Areas 11 and 12 require, prior to any enrollment in any modality: an approved privacy impact assessment, a system of records determination and any resulting notice, an approved records retention schedule for clips, images, video, and templates, documented United States person information minimization procedures, and concurrence from [civil liberties and privacy office] and [intelligence oversight]. The offeror shall support these reviews and shall treat their completion as a schedule dependency owned by the Government, not by the offeror. Face recognition carries heightened sensitivity given its documented demographic error disparities and its potential for mass application; the oversight package shall address both explicitly.
- **Personnel access to biometric holdings** is separately controlled. Enrollment, query, threshold setting, and audit review are four roles. No offeror personnel shall hold enrollment or threshold-setting authority. Offeror personnel with query access shall be individually approved by [designated authority] and shall be enumerated by name in the agreement.
- **Insider risk.** The offeror shall describe how it detects and prevents an authorized user, Government or contractor, from running unauthorized identification queries, from enrolling a subject without authority, or from exfiltrating templates. Design to the assumption that this attempt will be made.

Unclassified white papers shall contain no classified information. Offerors shall be aware that the aggregation of language pairs of interest may itself be classified; the unclassified Attachment 6 is deliberately incomplete.

---

## 15.0 TERMS AND CONDITIONS

Model agreement at **Attachment 1**. Offerors shall review it before submitting. Exceptions taken in Volume VI and evaluated. Silence is acceptance.

- **Payments** milestone-based on acceptance. No advance payments contemplated.
- **Termination** for Government convenience at any milestone boundary, with payment for accepted milestones only. On termination, all Government linguistic assets and trained models are delivered per Section 13 as a condition of final payment.
- **Disputes** resolved through the escalation and ADR procedures in the agreement. The Contract Disputes Act does not apply.
- **Audit.** Comptroller General access per 10 U.S.C. § 4022(d)(3), subject to the exceptions and time limitations therein.
- **Key personnel** not substituted without AO consent.
- **Flowdown** of security, IP, data handling, and audit terms to all subawardees, including any subawardee performing annotation, evaluation, or linguistic quality assurance.

---

## 16.0 ADMINISTRATIVE

**Questions.** In writing to [email] by the Section 9 date. Consolidated answers posted without attribution. No oral answer binds the Government.

**Communications blackout** after the question deadline, except through the AO.

**Organizational conflicts of interest.** Offerors shall disclose any relationship with [Agency] language technology development, any position as an incumbent language service provider, and any circumstance in which the offeror would evaluate its own output. Offerors who both supply models and propose to evaluate them shall address the conflict directly. The Government may require organizational separation or an award structure placing evaluation with a distinct agreement holder.

**Ombudsman.** [Name, contact]. Does not participate in evaluation.

**Protests.** The Government's position is that OT awards are not subject to GAO bid protest jurisdiction except as to whether use of OT authority was proper. Nothing here waives that position.

**Proprietary information.** Mark appropriately. Non-Government evaluators and support contractors, bound by NDAs, are listed at **Attachment 10**. Objections to a specific support contractor are stated in Volume VI.

---

## ATTACHMENTS

| # | Title |
|---|---|
| 1 | Model Other Transaction Agreement |
| 2 | Statement of Objectives (expanded) |
| 3 | Government Furnished Information, Equipment, Services, and Corpora |
| 4 | Supported Format Matrix and Round-Trip Fidelity Test Suite |
| 4a | Layout Fidelity Ground Truth, Metrics, Thresholds, and Expansion Budgets |
| 5 | Evaluation Corpora Description and Quality Tier Definitions |
| 6 | Language, Script, and Modality Coverage Matrix (unclassified extract) |
| 7 | Named-Entity Authority List Specification |
| 8 | Live Demonstration Task Description [released at session] |
| 9 | Draft DD Form 254 |
| 10 | Support Contractor Nondisclosure List |
| 11 | API Design Guidance and Reference Contract [GFI] |
| 12 | Speaker Recognition Evaluation Corpora and Presentation Attack Suite [restricted distribution] |
| 12a | Face and Gait Evaluation Corpora, Demographic Strata, and Presentation and Injection Attack Suite [restricted distribution] |
| 13 | Biometric Enrollment Authority Matrix (all modalities), Minimization Procedures, and Retention Schedule **[does not yet exist; Government action required before release]** |
| 14 | Classified Addendum: Full Language Matrix and Target Enclave Baseline |

---

## APPENDIX A: OT ELIGIBILITY QUESTIONNAIRE

Completed by the prime and by each participant asserted as significant.

1. Legal name, UEI, CAGE, place of performance.
2. Has the entity, for at least the one-year period preceding this submission, performed on any contract or subcontract subject to full coverage under the Cost Accounting Standards (41 U.S.C. ch. 15)? **Yes / No.** If yes, identify.
3. Does the entity currently perform, or has it within the preceding one-year period performed, any Federal contract or subcontract requiring submission of certified cost or pricing data? **Yes / No.**
4. Based on 2 and 3, does the entity assert **nontraditional defense contractor** status? **Yes / No.**
5. If nontraditional participation is the asserted § 4022(d) basis: in not more than 500 words, describe what the nontraditional participant supplies that the traditional participants could not.
6. Does the entity assert **small business** status under [NAICS]? **Yes / No.**
7. Is one-third or more of total project cost paid from non-Federal sources? **Yes / No.** If yes, itemize by source, cash versus in-kind, and basis of valuation. In-kind contributions of models or corpora shall state the rights conveyed per Section 13.
8. Certification of accuracy and agreement to notify the AO within 10 business days of any status change.

Signature. Name. Title. Date.

---

## APPENDIX B: WHITE PAPER TEMPLATE OUTLINE

**Volume I, per scope area:**
1. The problem, stated in the offeror's own words.
2. Proposed approach.
3. What is new and what is assembled from existing components. Be specific about which.
4. Seams: what this scope area consumes from and provides to the others.
5. Known limitations and failure modes, including language pairs, scripts, dialects, and input conditions where the approach is weak.
6. What the offeror needs the Government to provide or decide.

**Volume II:**
1. Demonstration environment and data.
2. Measurement approach per objective O-1 through O-13: instrument, threshold, disaggregation, and how uncertainty is reported. For O-11 and O-12, state the subgroup partitions and the trial counts per subgroup.
3. What would constitute a negative result, and what the offeror would do about it.
4. How the offeror will demonstrate byte-identical round trip (O-2), format-preserving reconstruction (O-5a), and unassisted TMX export (O-8), all of which are pass/fail.

**Volume VII, language coverage assertion, per pair, script, and modality:**

| Language pair | Script(s) | Modality | Evidence basis (a/b/c/d) | Metric | Value | Interval | Test set |
|---|---|---|---|---|---|---|---|

Evidence basis: (a) measured on Government-comparable data, (b) measured on public benchmark, (c) untested claim from base model documentation, (d) no current capability.

---

## APPENDIX C: EVALUATION WORKSHEET (GOVERNMENT USE)

| Factor | Strengths | Weaknesses | Significant Weaknesses | Deficiencies | Assessment |
|---|---|---|---|---|---|
| 1. Technical Merit and Feasibility | | | | | |
| 2. Mission Relevance and Transition | | | | | |
| 3. Team and Prior Performance | | | | | |
| 4. OT Eligibility and Structure | | | | | |
| 5. Measurement and Evaluation Rigor | | | | | |

Pass/fail gates asserted credibly in Volume II: byte-identical round trip [Y/N]. Format-preserving reconstruction with editable structure [Y/N]. Unassisted TMX export [Y/N]. Verified biometric purge [Y/N]. Government-executable training pipeline [Y/N].

Integrated assessment and advisement recommendation:

Evaluator. Date. Conflict of interest attestation on file: Yes / No.

---

## APPENDIX D: ACRONYMS

ALTO Analyzed Layout and Text Object. ANSI/NIST-ITL American National Standards Institute / National Institute of Standards and Technology Information Technology Laboratory data format standard. AO Agreements Officer. ASR Automatic Speech Recognition. ASV Automatic Speaker Verification. BCP Best Current Practice. CAT Computer-Assisted Translation. CER Character Error Rate. CMF Consortium Management Firm. COMET Crosslingual Optimized Metric for Evaluation of Translation. Cllr Cost of Log Likelihood Ratio. CUI Controlled Unclassified Information. DER Diarization Error Rate. DET Detection Error Tradeoff. EER Equal Error Rate. FCL Facility Clearance. FRVT Face Recognition Vendor Test. FOCI Foreign Ownership, Control, or Influence. GFI Government Furnished Information. HTER Human-targeted Translation Edit Rate. ICE In-Context Exact. IL Impact Level. IoU Intersection over Union. ITS Internationalization Tag Set. LID Language Identification. LPS Language Processing Services. minDCF Minimum Detection Cost Function. MQM Multidimensional Quality Metrics. MT Machine Translation. OCI Organizational Conflict of Interest. OCR Optical Character Recognition. OSCAL Open Security Controls Assessment Language. ODF Open Document Format. OOXML Office Open XML. OT Other Transaction. PAD Presentation Attack Detection. PAGE Page Analysis and Ground-truth Elements. PDF/A PDF for Archiving. PDF/UA PDF Universal Accessibility. PIA Privacy Impact Assessment. QE Quality Estimation. RFS Request for Solutions. SBOM Software Bill of Materials. SORN System of Records Notice. SRE Speaker Recognition Evaluation. TEDS Tree-Edit-Distance-based Similarity. SRX Segmentation Rules eXchange. TBX TermBase eXchange. TER Translation Edit Rate. TM Translation Memory. TMX Translation Memory eXchange. USPI United States Person Information. WER Word Error Rate. XLIFF XML Localization Interchange File Format.

---

*This document is a prototype solicitation draft. It has not been reviewed by OT counsel or by an Agreements Officer. Statutory thresholds, approval chains, protest posture, language matrix classification, and the rights positions in Section 13 shall be confirmed before release.*

*Scope Areas 11 and 12 shall not be released to industry until the legal authority for biometric collection, enrollment, retention, and query in each proposed modality is confirmed in writing, the privacy impact assessment and records schedule are approved, minimization procedures are documented, and [civil liberties and privacy office] and [intelligence oversight] have concurred. The prohibition on inference of protected characteristics from imagery or voice (Assumption 7) shall not be overridden without [civil liberties and privacy office] and [general counsel] concurrence and a stated lawful basis. Attachment 13 is the record of these confirmations and does not currently exist.*
