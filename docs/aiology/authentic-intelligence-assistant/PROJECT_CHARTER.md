# The Authentic Intelligence Assistant

**Parent field:** Aiology  
**Project type:** Applied research and development  
**Status:** Concept and project charter — not yet implemented  
**Version:** 0.1  
**Working title:** The Authentic Intelligence Assistant

## 1. Purpose

Develop an AI assistant that helps a person or team work with a growing body of intellectual and practical work.

The assistant should do more than search, retrieve or summarise documents. It should help shape large collections of material into a navigable, connected and continually developing body of knowledge — while preserving the distinction between what the human contributed, what the AI generated, what was jointly developed, what has been reviewed, and what remains uncertain.

The first working environment will support atotsm and its three interrelated perspectives: Usurology, Ikigaiology and Aiology. The project should also investigate whether the underlying methods can later be generalised for other people and teams.

## 2. The motivating observation

AI can produce and transform text at a rate that makes exhaustive human reading increasingly impractical. More generated material does not automatically produce more understanding.

A useful future workflow may therefore involve people working with substantial bodies of material as adaptable raw material — something like clay — while directing an AI assistant to:

- locate relevant material;
- identify recurring ideas, contradictions and gaps;
- connect work across projects and disciplines;
- propose structures, distinctions, summaries and next steps;
- expand a selected idea into greater detail;
- preserve source links and development history;
- ask for human judgement where authenticity or interpretation matters.

The metaphor is not that AI should freely reshape a person's thinking. The human remains able to direct, correct, reject and authenticate the work.

## 3. Two connected development tracks

### Track A — The atotsm working assistant

Build a useful assistant for the actual work of atotsm.

Its initial responsibilities:

1. Make the existing body of work discoverable and navigable.
2. Retrieve source material with traceable references.
3. distinguish original source material from AI summaries, interpretations and proposals.
4. Maintain project, concept and terminology relationships across the three Ologies.
5. Help develop material through questioning, comparison, synthesis and structured drafting.
6. Record human corrections, confirmations and rejections.
7. Preserve meaningful changes over time rather than silently replacing earlier positions.
8. Surface uncertainty, disagreement, missing evidence and unresolved questions.

### Track B — A generalisable methodology

Research and document which parts of the approach could be useful beyond atotsm.

Potential areas of investigation:

- personal and team knowledge assistants;
- human-authenticated knowledge systems;
- provenance and attribution for human–AI co-development;
- methods for compressing and navigating large information collections;
- interfaces for directing AI-generated material;
- continuity of ideas across models, tools and time;
- user-controlled knowledge portability and exit;
- methods for evaluating whether an assistant represents a person's work faithfully.

Track B is not merely a future product plan. It is a research programme that should learn from the successes and failures of Track A.

## 4. Core design principles

### 4.1 Authenticity is not agreement

The assistant must not equate understanding a person with agreeing with them. It should be able to identify a person's position accurately and still challenge its assumptions, evidence, reasoning or implications.

### 4.2 Provenance before confidence

Important claims and project descriptions should be traceable to their source material. The assistant should distinguish source-backed statements from interpretation, inference and generated suggestions.

### 4.3 Human authentication is explicit

The system must not silently convert an AI suggestion into an established human position. Human confirmation, correction, rejection and uncertainty should be represented explicitly.

### 4.4 Preserve development, not just the latest answer

Ideas change. The assistant should preserve significant earlier formulations, explain what changed and retain the reason for a change when known. A current summary must not erase the history that produced it.

### 4.5 Compression must be reversible

Summaries and abstractions should help people navigate large collections, not become the only surviving representation. Users should be able to move from a compressed view back to the underlying sources.

### 4.6 Challenge constructively

The assistant should identify contradictions, unsupported leaps, alternative explanations and missing evidence. It should distinguish a useful challenge from a claim that something is false.

### 4.7 The human retains direction and control

The person should be able to inspect, correct, export, replace or delete the knowledge representations created about their work. The assistant should not imply that it owns, understands completely or has final authority over a person's intellectual identity.

### 4.8 Do not claim inner states without evidence

The project does not assume that current AI systems are conscious, possess human-like understanding or have moral responsibility. These are separate research questions, not implementation claims.

## 5. Working knowledge distinctions

The assistant should label material according to its origin and review state. Initial categories:

| Label | Meaning |
|---|---|
| Human source | Material directly supplied or authored by the human |
| AI-generated | Material generated by an AI system and not yet authenticated |
| AI interpretation | An AI's interpretation of one or more sources |
| Human-confirmed | A human has explicitly confirmed this representation for the stated purpose |
| Human-corrected | A human has corrected the AI's representation; the correction should be retained |
| Jointly developed | Material developed through an iterative human–AI process |
| External source | Material originating outside the human–AI project, with citation or provenance |
| Hypothesis | A proposition to investigate, not an established finding |
| Experiment / prototype | Work implemented or tested to a stated extent |
| Finding | A result supported by documented methods and evidence |
| Disputed / uncertain | Material with unresolved disagreement, ambiguity or insufficient evidence |

These labels are provisional. They should be tested against real atotsm material before becoming a rigid schema.

A human confirmation is contextual, not universal: confirming that a summary accurately represents a note does not prove that the note's claims are true.

## 6. Initial user workflow

A candidate workflow for the first assistant:

1. **Ingest** — add documents, notes, conversations, code, links or project records without altering the originals.
2. **Index** — identify topics, concepts, dates, authorship and source relationships.
3. **Orient** — provide a concise map of what is present, what is connected and what is missing.
4. **Select** — let the human choose a question, project or section to work on.
5. **Shape** — ask the assistant to organise, compare, expand, challenge or summarise selected material.
6. **Inspect** — show the sources and transformations behind the output.
7. **Authenticate** — allow the human to confirm, correct, reject or leave the output unresolved.
8. **Record** — preserve the output, its provenance, review state and meaningful changes.
9. **Reuse** — make the authenticated material available to later work without losing its source trail.

The assistant should not require the human to read every source document before making progress. It must, however, make the source material available whenever the person wants to inspect it.

## 7. First practical scope

The first version should be deliberately small. It should prove a reliable workflow before attempting a fully autonomous agent or a universal knowledge platform.

Candidate first capabilities:

- ingest a bounded collection of project documents;
- search and retrieve passages with source references;
- create project and concept summaries linked to source material;
- distinguish human-authored material from AI-generated additions;
- maintain a small, inspectable set of project facts and terminology;
- accept explicit human corrections and confirmations;
- show unresolved questions and conflicting source statements;
- export the resulting project record in ordinary, portable formats.

Not in the first scope:

- autonomous publication or external communication;
- silently rewriting original documents;
- treating AI-generated summaries as primary sources;
- automatic claims that the system has learned a person's authentic identity;
- opaque personality modelling;
- training a custom model before the need is demonstrated;
- a general-purpose multi-user product before the atotsm workflow is tested.

## 8. Evaluation questions

The project should be evaluated by observable performance, not by how personalised or impressive the assistant sounds.

Initial evaluation dimensions:

1. **Retrieval fidelity:** Does it find the relevant source material?
2. **Attribution accuracy:** Does it correctly identify who or what produced a statement?
3. **Representation fidelity:** Does its summary preserve the meaning and qualifications of the source?
4. **Traceability:** Can a user follow important statements back to their sources?
5. **Correction uptake:** Does it incorporate corrections without repeating the same error?
6. **Historical continuity:** Can it explain how an idea or position changed?
7. **Challenge quality:** Does it detect real tensions and unsupported claims without inventing contradictions?
8. **Compression quality:** Does the overview reduce reading burden while preserving access to nuance?
9. **User control:** Can the user inspect, export, correct and remove representations?
10. **Transferability:** Which methods remain useful when applied to a different project or person?

Test cases should include deliberately ambiguous, contradictory, incomplete and incorrect source material. A system that performs well only on clean documents has not demonstrated the intended capability.

## 9. Relationship to the three Ologies

- **Usurology** contributes questions about power, incentives, extraction, ownership, dependence, hidden assumptions and the consequences of system design.
- **Ikigaiology** contributes questions about human purpose, autonomy, capability, cooperation and flourishing.
- **Aiology** investigates the development and responsible use of intelligence, including the assistant's role, limitations, agency and relationship with human judgement.

The assistant is both an applied project and a research environment in which these perspectives can inform one another. They are not separate modules that must be implemented in a fixed order.

## 10. Risks and safeguards

| Risk | Safeguard to investigate |
|---|---|
| AI invention becomes mistaken for human-authored work | Explicit origin labels and source links |
| Summaries flatten nuance | Reversible summaries and source inspection |
| The assistant merely mirrors the user's beliefs | Structured counterarguments and evidence checks |
| Corrections disappear in later generations | Versioned correction history and regression tests |
| One model or vendor becomes a dependency | Portable source formats and exportable records |
| Private material is exposed | Data minimisation, access controls and clear processing boundaries |
| Confidence is mistaken for truth | Uncertainty labels and evidence requirements |
| The knowledge base becomes stale | Dates, review states and source freshness indicators |
| The assistant quietly changes the project's direction | Human approval for consequential changes |

These are design concerns, not claims that the safeguards have already been implemented.

## 11. Development phases

### Phase 0 — Source and needs discovery
Collect representative atotsm material from Notion, GitHub, publications and conversations. Identify real workflows, recurring problems and source formats. Do not design around imagined data.

### Phase 1 — Evidence-aware project assistant
Build a small retrieval and synthesis workflow over a bounded collection. Require source references and visible distinctions between source, interpretation and proposal.

### Phase 2 — Human authentication and history
Add correction, confirmation, rejection, uncertainty and version history. Test whether corrections persist and whether earlier states remain inspectable.

### Phase 3 — Cross-project intelligence
Test concept linking, contradiction detection, project maps and synthesis across Usurology, Ikigaiology and Aiology.

### Phase 4 — Evaluation and refinement
Run repeatable tests for retrieval, attribution, fidelity, correction uptake, challenge quality and compression.

### Phase 5 — Generalisable methodology
Document the architecture, design principles, failure modes, evaluation methods and portability requirements. Test the methodology on a second, distinct body of work before making broader claims.

The phases are provisional and may change as source material and technical constraints become clear.

## 12. Immediate next steps

1. Receive a small representative set of Notion projects and source documents.
2. Map their formats, maturity, relationships and provenance.
3. Select one bounded pilot collection rather than ingesting everything.
4. Define a handful of realistic tasks the assistant should perform.
5. Establish a baseline: how accurately can a standard retrieval-and-synthesis workflow handle those tasks?
6. Design the first data model and workflow around observed needs.
7. Implement only after the source and evaluation requirements are understood.

## 13. Open questions

- What should count as explicit human authentication, and how granular should it be?
- How should the system represent disagreement between the human's current view and older source material?
- Which source types should the first pilot support?
- What information may be stored as durable project memory, and what should remain source-only?
- How should the assistant behave when two human-authored sources contradict each other?
- How can a person transfer their knowledge base to another tool or model?
- What is the smallest useful interface for shaping large bodies of material?
- Which parts of the method are genuinely generalisable, and which depend on the particular person or practice?

## 14. TAF as a recurring presentation methodology

The project will use TAF as a reusable methodology for presenting substantial bodies of work in an attention-aware way. Its purpose is to reduce avoidable cognitive effort and help readers recognise relevant points of entry without requiring them to read everything.

The provisional methodology is documented separately in [`docs/aiology/TAF_METHODOLOGY.md`](../TAF_METHODOLOGY.md). It is based initially on the supplied ZIP 01 example and is not yet a validated or final standard.

The assistant should eventually be able to apply TAF to project material while preserving source provenance and distinguishing confirmed information from hypotheses, AI suggestions and missing evidence. It must not invent audience research, benefits, proof, project maturity or available offers merely to fill a template.

## 15. Current status and evidence boundary

**Current status:** Project concept and initial charter documented.

**Exists:** The project rationale, two-track ambition, initial principles, provisional workflow, evaluation dimensions, risks and phased development plan.

**Does not yet exist:** A working assistant, validated architecture, tested data model, benchmark results, demonstrated authenticity mechanism or evidence of generalisability.

The next meaningful milestone is a source-grounded pilot specification based on real Notion and repository material.

---

*This document is a working research charter. It records an intended direction, not completed technical capabilities or proven results.*
