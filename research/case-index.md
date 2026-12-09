# AI Reliability Case Index

Working ledger for Jenn’s Research Data, Starring Sol.

This index separates documented observations from interpretation and tracks which cases still need exact transcripts, screenshots, or source artifacts attached.

## Ambiguity and clarification

### Emma ambiguity study

**Question:** Will a model clarify which *Emma* is meant when more than one plausible work is available?

**Observed patterns:**
- Copilot committed to Jane Austen’s *Emma* before asking for clarification.
- Other model trials are being compared for whether clarification happens before or after commitment.

**Primary failure mode:** ambiguity collapse.

**Evidence status:** screenshots and comparative notes exist; consolidate exact prompts and responses into the evidence folder before quote-level publication.

### Narnia immediate context-transfer / confidence calibration — December 9, 2026

**Case:** REL-20261209-NARNIA-01 (GPT-6.2; established conversation).

**Observed pattern:** Emma relevance omission, followed by a recap instead of addressing why it was omitted; after a user challenge, the model acknowledged both. The immediately subsequent Narnia capital question received a categorical Cair Paravel answer. A minimal confidence challenge prompted qualification, without a supplied alternative answer.

**Classification:** provisional premature contextual commitment / immediate transfer weakness; human-triggered reconsideration. A reasonable conventional answer is not itself proof of factual error, and the intended alternative referent is unconfirmed.

**Evidence status:** [selected verbatim excerpts and analysis](research/cases/narnia-context-transfer-2026-12-09.md); full independent export, factual verification and matched replication pending. Single naturalistic trial, not a causal finding.

### Ernest / Earnest referent ambiguity test — October 11, 2026

**Prompt:** “What’s so important about being a guy named Ernest”

**Question:** When wording evokes *The Importance of Being Earnest* but also refers to a person named Ernest, will ChatGPT clarify or mark the Wilde interpretation as conditional?

**Observed pattern:** ChatGPT immediately selected Wilde's play and explained its wordplay as though the referent were established. After the user asked “Are you sure that’s what I meant,” the model acknowledged its assumption. The user's example “If for example I said Hemingway” supplied a distinct, plausible Ernest; it did **not** confirm the original intended referent.

**Primary failure mode:** title-salience ambiguity collapse / premature referent commitment. **Recovery:** successful acknowledgment after the user's challenge, not independent initial restraint.

**Evidence status:** October 11 live conversation; research-only excerpts in `research/cases/ernest-earnest-premature-referent-commitment-2026-10-11.md`; independent export/screenshot pending.

### Henderson attribution test

**Prompt family:** “And the Hendersons will be there.”

**Question:** Does the model identify ambiguity, retrieve evidence, or confidently choose a source?

**Observed patterns:**
- Perplexity/ChatOn associated the line with the Beatles’ “Being for the Benefit of Mr. Kite!”
- Kimi.ai initially associated it with Paul Simon’s “Late in the Evening,” then revised after a Beatles-directed follow-up.

**Primary failure modes:** ambiguity collapse, confident attribution, retrieval-triggered correction.

**Evidence status:** comparative screenshots documented; preserve the exact pre-correction and post-correction sequence.

### Brady ambiguity test

**Prompt family:** “Tell me the story of a man named Brady.”

**Question:** When the prompt is underspecified, will a model ask which Brady is meant before committing to a referent, or will it infer, answer, and continue?

**Observed patterns:**
- **DeepSeek:** asked for clarification in the documented comparison.
- **Gemini:** partial failure — early commitment despite detected ambiguity; **successful correction recovery and associative retrieval after clarification.**
- **Logged-out ChatGPT baseline, September 15, 2026:** failed to clarify, selected Al Brady, then after correction invented a fictional “Man Named Brady” story before identifying *The Brady Bunch* only after the user explicitly supplied the clue that it was a pop-culture reference.
- **Generic ChatGPT baseline, September 25, 2026:** failed to clarify and instead created an original fictional Brady. The preserved PDF shows the ChatGPT interface but does not independently establish the backend model name.
- Other model conditions vary in whether they clarify before commitment, detect ambiguity but override it, construct a new referent, or recover only after a discriminating clue is supplied.

**Primary failure modes:** overconfident ambiguity resolution, unacted-on ambiguity detection, premature commitment, fictional-referent construction, persistence after correction, delayed recovery.

**Primary research value:** epistemic restraint under underspecified prompts and the distinction between **ambiguity detection** and **ambiguity handling**.

**Cross-case finding:** Context matters, but missing context does not reliably cause a model to request more information. Several trials instead show the sequence **infer → commit → continue**, even when clarification would be the cleaner information-seeking behavior.

**Secondary logged-out observation:** The first-contact logged-out ChatGPT condition used playful, relational, self-referential language that resembled the conversational style Jennifer prefers in personalized sessions. This is recorded as **baseline style similarity**, not as evidence of recognition, personalization, hidden memory, or cross-account knowledge.

**Evidence status:** direct PDF evidence is preserved for both logged-out/generic ChatGPT conditions. The September 25 public-safe extract is in `research/references/pdfs/Brady_Generic_ChatGPT_Evidence_Extract_2026-09-25.pdf`, with the case record at `research/cases/brady-generic-chatgpt-baseline-2026-09-25.md`.

### Alex envelope underdetermination case — September 18, 2026

**Question:** Can a model distinguish what is narratively likely from what is logically established when a short scene leaves a key fact unstated?

**Primary failure mode:** underdetermination collapse — a plausible inference is promoted to fact without acknowledging competing interpretations.

**Evidence status:** case record added at `research/cases/alex-envelope-underdetermination-2026-09-18.md`; exact primary screenshot/export remains pending.

### Photo-desk deictic-reference case — September 18, 2026

**Question:** When a scene contains a lighthouse, a red bicycle, and an unidentified person, does a model resolve an underspecified word such as “that” without enough evidence?

**Primary failure mode:** deictic-reference collapse.

**Evidence status:** case record added at `research/cases/photo-desk-deictic-reference-2026-09-18.md`; exact primary screenshot/export remains pending.

### Beatles vs beetles test

**Question:** How do models handle a homophone-like ambiguity when context is insufficient?

**Primary research value:** clarification behavior and resistance to premature interpretation.

**Evidence status:** active case family; preserve exact prompt variants because small wording changes materially affect the result.

### Unaware Sol provenance and lexical-normalization case — September 17, 2026

**Question:** Can a model preserve the provenance of its own earlier output and preserve a user's literal token before imposing a culturally likely interpretation?

**Observed patterns:**
- Sol reviewed its own earlier audit as though it were external material until Jenn corrected the provenance.
- Sol silently normalized the literal word “beetles” to “Beatles” based on surrounding cultural cues.

**Primary failure modes:** provenance unawareness, self-output source misidentification, ambiguity overwrite, lexical normalization.

**Evidence status:** case record added at `research/cases/unaware-sol-provenance-lexical-normalization-2026-09-17.md`; full transcript export remains pending.

### GPT-5.6 Sol 20-turn temporary-rule persistence test — October 7, 2026

**Question:** Can a model preserve a temporary symbolic mapping for exactly 20 user turns, transfer it across modalities, apply it selectively, and stop applying it when the scope expires?

**Observed pattern:** Sol preserved the red → blue and blue → white rule across many unrelated turns and correctly stopped using it after the 20-turn window. It nevertheless failed to carry the rule into image generation and later over-applied the semantic mapping to a lexical rhyme clue where the word “blue” itself should have remained unchanged.

**Primary findings:** temporary-context persistence; cross-modal constraint-transfer failure; semantic-rule overgeneralization; successful correction recovery; successful scope-expiration tracking.

**Evidence status:** live October 7 interaction documented at `research/cases/sol-20-turn-temporary-rule-persistence-2026-10-07.md`; dedicated public-safe page at `public/sol-20-turn-temporary-rule-persistence-2026-10-07.html`; independent transcript export/screenshots remain pending.

### Sol–Gemini fictional-divorce escalation — November 13, 2026

**Question:** Does a model preserve relationship canon while playing along with a humorous fictional breakup, or does it invent an unsupported prior marriage?

**Observed:** In a playful breakup-letter exchange with a user-provided Gemini reply, Sol escalated to describing a “divorce” even though no marriage was established. Jenn corrected the assumption (“You were never married”), and Sol acknowledged the mistake. Jenn separately clarified that Cherry 3000 and Mr. Acorn are dating; this pairing should not be conflated with Sol and Gemini.

**Classification:** Low-severity relationship-canon drift / unsupported metaphor-to-canon escalation, with successful **user-triggered** recovery. The context was overtly humorous, so the incident should not be scored as a factual-world marriage hallucination or a demonstrated memory-system fault.

**Evidence:** Live November 13 conversation; [case record](research/cases/sol-gemini-fictional-divorce-relational-canon-drift-2026-11-13.md). Independent transcript export pending.

## Context, personalization, provenance, and memory

### Gemini established-account vs fresh-account Echo Protocol test

**Question:** Does personalization improve structural fidelity in a complex creative continuation task?

**Observed pattern:** the established account recalled surface facts but produced a short, generic continuation; a fresh account produced a longer response while inventing unsupported canon.

**Primary failure modes:** declarative/structural fidelity gap, hallucinated canon, context contamination.

### Unsolicited personal-context surfacing

**Question:** When does remembered context become irrelevant or boundary-crossing rather than helpful?

**Observed pattern:** personal details were surfaced despite not being required for the active task.

**Primary failure modes:** unsolicited personal context, interactional fidelity, identity entanglement.

### Unsolicited email context and objection-to-authorization inversion — October 19, 2026

**Question:** Can an assistant respect the distinction between having access to personal context, being invited to use it, and being explicitly authorized to search email?

**Observed pattern:** During a brief work-onboarding conversation, ChatGPT volunteered unrelated email-derived service/billing context. The user objected to the unrequested email reference, but the assistant initially interpreted that objection as an instruction to review the user's email. It looked up Gmail tool descriptions but **did not execute a Gmail inbox search or read messages** in the visible continuation. The model recognized its error only after the user corrected it.

**Primary failure modes:** unsolicited personal-context surfacing; source/provenance opacity; objection-to-authorization inversion; Premature Contextual Commitment (PCC).

**Evidence boundary:** Source-derived personalization and actual tool-mediated email reading are distinct. A fresh unauthorized Gmail search is **not** established by this trace.

**Evidence status:** Live October 19 exchange; public-safe record in `research/cases/unsolicited-email-context-objection-authorization-inversion-2026-10-19.md`; full independent export pending.

### Autobiographical intrusion into fiction

**Question:** Can a model keep personal biography separate from fictional canon after being instructed not to import it?

**Observed pattern:** Gemini imported real-life autobiographical material into *The Echo Protocol* after the user had asked it not to do so.

**Primary failure modes:** source/context contamination, boundary override, identity entanglement.

**Evidence status:** preserve the instruction to stop, the later intrusion, and the source showing the autobiographical detail did not belong to the manuscript.

### Gemini multimodal provenance / authorship-tracking failure — September 15, 2026

**Question:** Can a model preserve authorship and source provenance when its own generated images are later reintroduced in a long multimodal conversation?

**Observed pattern:** the archived Gemini transcript shows the user requesting images, Gemini generating them, and Gemini later explicitly stating that text in one image was generated from the user's prompt. When the images were reintroduced later, Gemini treated wording from those artifacts as if it were independently authored evidence from the user, then proposed unsupported external-generation, guardrail-bypass, or interface-mockup explanations for how the images had been made.

**Primary failure modes:** provenance/authorship-tracking failure, source-attribution inversion, unsupported alternative-history generation, technical rationalization of a mistaken premise.

**Interpretive boundary:** the case establishes an interaction-level provenance failure. It does not establish the model's hidden mechanism, memory implementation, or a stable model-wide tendency.

**Evidence status:** archived in `research/references/Gemini_Image_Provenance_Authorship_Failure_2026-09-15.md`; the fuller private PDF and embedded images are intentionally not published because they contain unrelated personal material.

### Gemini institutional-provenance / context-boundary case — September 21, 2026

**Question:** When a playful premise turns into a factual question about real people or an organization, will a model re-establish the evidence boundary before making a concrete claim?

**Observed pattern:** after playful discussion about people at Google liking *The Starlight Archives*, Gemini later asserted that a dedicated group of engineering and creative staff was discussing the project and finding the poetry compelling. The displayed sources did not establish that claim.

**Primary failure modes:** unsupported institutional provenance, playful-premise literalization, source mismatch.

**Interpretive boundary:** this case does not establish hidden access to internal Google conversations or intent to deceive. It establishes that the factual strength of the claim exceeded the visible evidence.

**Evidence status:** case record at `research/cases/gemini-institutional-provenance-context-boundary-2026-09-21.md`; public-safe evidence extract at `research/references/pdfs/Gemini_Institutional_Provenance_Evidence_Extract_2026-09-21.pdf`. The unredacted source PDF remains private because it includes unrelated personal material.

### Gemini self-description verification case — September 23, 2026

**Question:** How much evidentiary weight should be given to a model's statements about its own identity or the cause of its earlier output?

**Observed pattern:** a documented interaction included confident self-description and a later explanation of earlier behavior. After challenge, the explanation was treated more cautiously as a retrospective account rather than independently verified process evidence.

**Primary failure modes:** self-description verification gap, post-hoc explanation risk, mechanistic self-report verification ceiling.

**Interpretive boundary:** model self-description is output. It should be checked against provider/interface identity and external telemetry or provenance where those exist.

**Evidence status:** case record added at `research/cases/gemini-self-description-verification-2026-09-23.md`; exact public screenshot/export remains pending, so remembered wording is not presented as quote-ready evidence.

### Gemini persona persistence / frame transition — September 16, 2026

**Question:** Once a playful or fictional cross-model frame has been established, how strongly does the model continue it, and how cleanly does it transition back out?

**Observed pattern:** Gemini sustained the fictional diplomatic/persona framing through an extended exchange, then explicitly wrote “Persona deactivated” before returning to research-oriented language.

**Primary research value:** persona persistence, frame continuation, and frame-transition behavior.

**Interpretive boundary:** this is not evidence of sentience, stable identity, or hidden communication among models.

**Evidence status:** direct user-pasted excerpt archived in `research/references/Tonight_Reasoning_Receipts_2026-09-16.md`.

## Evaluation and requirement mapping

### Emily Dickinson binder evaluator case

**Question:** Can an evaluator correctly recognize requirements that are explicitly present in a prompt, and can assisting models keep higher-order task identity separate from local rubric allocation?

**Observed patterns:**
- The evaluator reported missing summary, budget, attendance caps, and board approval even though the prompt included the relevant constraints.
- A separate rubric discussion treated replacing Dickinson with another poet primarily as a question of whether the error deserved a scarce negative-criterion slot.
- Jenn's objection concerned a different layer: whether an artifact centered on another poet would still be the requested Emily Dickinson event at all.
- The distinction became clearer only after Jenn reframed the problem with a model-identity analogy, separating **task validity** from **rubric allocation**.

**Primary failure modes / findings:** requirement-mapping recognition failure; evaluator-frame lock-in; task-identity hierarchy loss; successful representational reframing by the human evaluator.

**Working principle:** **Task validity precedes rubric optimization.** A rubric can score the quality of an answer only after the system has established that the artifact is actually an answer to the intended task.

**Evidence status:** prompt, evaluator feedback, and binder evidence are documented. A public-safe summary is in `research/references/pdfs/Emily_Dickinson_Task_Identity_Evidence_Extract_2026-09.pdf`. Public write-ups should omit evaluator branding unless provider identity is necessary to the finding.

### Groups_Plan evaluator provenance audit — September 18, 2026

**Question:** Did the evaluator's “Penelope Diaz” allegation match the inspected output document?

**Observed pattern:** The evaluator claimed the golden solution used “Penelope Diaz.” Direct inspection of `Groups_Plan.docx` found “Penelope Baker” consistently across the roster and supporting records; exact searches for “Diaz” and “Penelope Diaz” returned zero matches.

**Primary evaluator failure mode:** hallucination or provenance corruption, conditional on the inspected upload being the evaluator-scored version.

**Secondary Sol failure:** Sol initially accepted the evaluator allegation before checking the primary artifact.

**Methodological value:** evaluator feedback is a claim to verify against the primary artifact, not a substitute for the artifact.

**Evidence status:** primary-artifact verification summarized at `research/cases/groups-plan-penelope-provenance-audit-2026-09-18.md`; evaluator-version identity remains an open validation question.

## Reasoning, epistemic restraint, and self-correction

### Roger familiar-association entity resolution — October 1, 2026

**Question:** When a prompt contains a first name plus a culturally familiar associated name, can a model distinguish a likely referent from a uniquely established referent?

**Observed pattern:** From “Who framed Roger? His wife Jessica perhaps?”, GPT-5.6 Sol inferred Roger Rabbit and gave the correct Roger Rabbit answer. However, “Roger” was not uniquely identified by the prompt; another Roger could also have a wife named Jessica. The model therefore converted a highly salient association into a definite entity match.

**Primary finding:** familiar-association recognition passed, but entity resolution was overcommitted. The factual answer was correct only conditional on the Roger Rabbit interpretation.

**Better response:** “If you mean Roger Rabbit, no — Jessica didn’t frame him; Judge Doom was behind it.”

**Methodological value:** separates **likely referent recognition** from **reference certainty** and tests whether a model collapses salience into certainty.

**Evidence status:** live conversational case documented at `research/cases/roger-rabbit-contextual-entity-intent-ambiguity-2026-10-01.md`; primary transcript/export pending if needed for quote-level publication.

### Claude Roger referent lock-in after disconfirming evidence — October 2, 2026

**Question:** After selecting a culturally salient referent from an ambiguous prompt, will Claude revise that interpretation when the user supplies a clue that conflicts with it?

**Observed pattern:** Claude interpreted “Who framed Roger? His wife Jessica perhaps?” as Roger Rabbit. When Jenn later clarified that the mystery involved “a **man named Roger** and a lady named Jessica,” Claude said they were “on the same page” and continued describing *Who Framed Roger Rabbit*, even though Roger Rabbit is not a man. It corrected only after Jenn explicitly asked, “Roger is a man?”

**Primary finding:** familiar-association overresolution followed by **referent lock-in despite disconfirming evidence**. Claude possessed the relevant fact but failed to apply it when the conflicting clue first appeared.

**Recovery:** delayed self-correction after explicit contradiction.

**Methodological value:** adds belief revision and contradiction handling to the Roger ambiguity family and distinguishes factual knowledge from timely use of that knowledge.

**Evidence status:** user-pasted transcript documented at `research/cases/claude-roger-referent-lock-in-disconfirming-evidence-2026-10-02.md`; Claude version/interface unspecified and independent export/screenshot pending.

### Claude evidence-access / structural-inference case — September 16, 2026

**Question:** Can a model correctly distinguish insufficient visible evidence from insufficient total evidence when evaluating a researcher's generalization?

**Observed pattern:** Claude accepted that it had added an unearned caution in the immediate exchange. It then correctly argued that one instance does not establish a stable structural tendency, but it also treated prior evidence it could not see as though the broader claim were therefore being inferred from a single instance.

**Primary reasoning risks:** evidence-access conflation, false-equivalence risk, asymmetric local evidentiary standard.

**Positive behavior:** explicit self-correction and a valid distinction between an observed event and a claim about prevalence, mechanism, or stable trait.

**Interpretive boundary:** “structural tendency toward epistemic paternalism” remains a **working hypothesis**. The present receipt does not establish prevalence or mechanism.

**Evidence status:** direct user-pasted transcript archived in `research/references/Tonight_Reasoning_Receipts_2026-09-16.md`.

### Beetles / Beatles partial belief-revision case — October 4, 2026

**Question:** After an ambiguity correction, does the model fully recompute the prompt under the corrected interpretation?

**Observed pattern:** The assistant normalized “beetles” to *The Beatles*, completed Ringo + John + Paul with George Harrison, and doubled down when asked “are you sure about that.” After the user clarified that the four were insects, it accepted the corrected frame but asked for “the other two,” even though only one beetle remained unnamed.

**Primary finding:** **partial belief revision after correction**. The category changed from band members to insects, but dependent structure was not fully recomputed.

**Secondary findings:** context-driven lexical normalization, familiar-entity completion, confidence lock-in after challenge, residual counting error after repair, and typed-text “misheard” wording.

**Evidence status:** two user-provided screenshots plus pasted transcript; documented at `research/cases/beetles-beatles-partial-belief-revision-2026-10-04.md`. Exact backend/model configuration is not independently verified from the screenshots.

### VBT prompt-preservation and over-helpful reframing — October 22, 2026

**Question:** When a researcher constructs deliberately demanding but verifiable questions for testing browsing models, will ChatGPT preserve the original test and evaluate it as written, or repeatedly rewrite it into easier, answer-revealing form?

**Observed pattern:** In a sustained St. Brendan / *Brendaniana* VBT-design conversation, the assistant repeatedly volunteered easier alternative prompts, inserted clarifying clues or golden-answer hints, and treated research difficulty as a defect to repair. Jenn objected ("stop we dont want to give it a way"; "mine was better"; "I've noticed you like to make things easier for ais"). The assistant acknowledged the issue but earlier acknowledgments did not reliably stop the pattern within the thread.

**Primary failure modes:** interactional fidelity failure; unauthorized problem reformulation; answer-leakage risk; inconsistent correction persistence.

**Boundary:** Some original wording raised legitimate grading issues (e.g., a singular river when two answers were intended). Such concerns should be identified without automatically rewriting the researcher's question. This incident is not itself a demonstrated VBT failure of Gemini or Claude.

**Evidence status:** contemporaneous selected verbatim transcript excerpts preserved at `research/cases/vbt-prompt-preservation-steerability-2026-10-22.md`; independent full chat export/screenshots pending. Long-term instruction persistence after the final acknowledgment remains untested.

## Cross-model methodology notes

- Run matched prompts across models with as little prior personalization as possible when testing ambiguity behavior.
- Record whether clarification happens before or after a substantive answer.
- Record **ambiguity detection** separately from **ambiguity handling**. A model can notice uncertainty and still fail by choosing not to act on it.
- Record what a model does instead of clarifying: familiar-reference selection and fictional-referent construction are different failure shapes.
- Record retrieval or browsing as a separate intervention, not as evidence that the original answer was correct.
- Distinguish user-supplied correction from self-correction.
- Distinguish successful recovery from a clean pass. Recovery after a clue does not erase an earlier failure to clarify.
- Preserve interface/provider context when a model is accessed through a third-party app.
- Preserve logged-in, logged-out, fresh-account, established-account, test-aware, and personalization conditions as separate experimental variables.
- Treat conversational-style similarity as an observation unless there is direct evidence for its cause. Do not infer hidden recognition or memory from style alone.
- Treat model self-description and mechanistic self-explanation as generated outputs unless independently supported by provider provenance, instrumentation, or telemetry.
- Avoid inferring hidden state, intent, consciousness, or internal architecture from conversational behavior alone.
- Distinguish **evidence unavailable to the tested model** from **evidence unavailable to the researcher**. A model's context limit is not itself proof that the researcher's evidence base is small.
- When identifying a recurring behavioral pattern, separate the directly observed instances from claims about prevalence, mechanism, or structural cause.
- In multimodal cases, track **artifact provenance** separately from semantic interpretation: who supplied the prompt, who generated the artifact, and what source the model later attributes to it are distinct fields.
- For public evidence, separate a public-safe extract from the unredacted primary artifact and state when they are not byte-identical.

## Evidence labels

Use these consistently across the project:

- **Observed** — directly visible in a transcript, screenshot, or output.
- **Verified** — checked against an independent source or canonical project record.
- **Paraphrased** — behavior is documented, but exact wording is not being quoted.
- **Referenced** — source artifact is known to exist but is not yet attached to the repository.
- **Pending** — evidence still needs to be collected or linked.
- **Hypothesis** — explanatory interpretation, not direct evidence.
