# Career Knowledge Framework (CKF)

> A governed knowledge architecture for turning an individual's experience into structured, traceable, reusable career knowledge — before that knowledge is transformed into resumes, applications, profiles, or other presentations.

## Purpose

The Career Knowledge Framework (CKF) is an evidence-informed, governance-driven methodology for maintaining an authoritative representation of a person's experience and the knowledge reasonably derived from it.

CKF addresses a common failure in career management: employment histories, resumes, professional profiles, portfolios, applications, and interview narratives are often maintained as separate documents. Over time, those documents drift, repeat inconsistencies, lose provenance, and become difficult to reconcile.

CKF establishes distinct authority layers so that experience is recorded once, capability knowledge is derived from that experience, interpretation is performed against that capability knowledge, and presentation is generated from the governed foundation.

**CKF is not simply a resume-writing system.** Resumes and applications are downstream products. The central product is the governed career-knowledge record that makes those products consistent, explainable, and maintainable over time.

The methodology is intended to be reusable by individuals and independent of any one person's career history or tooling.

## Core architecture

```text
Individual
    |
    v
Master Experience Ledger (MEL)
    |
    v
Capability Pattern & Insight Ledger (CPIL)
    |
    v
Career Capability Assessment (CCA)
    |
    v
Resume Generation Framework (RGF)
    |
    v
Resumes, applications, profiles, portfolios,
interview materials, and other career artifacts
```

Each layer has a distinct authority and responsibility:

| Layer | Authority | Primary question |
|---|---|---|
| **MEL — Master Experience Ledger** | Experience authority | What experiences has the individual had? |
| **CPIL — Capability Pattern & Insight Ledger** | Capability Knowledge authority | What capability patterns, insights, and records are reasonably derived from those experiences? |
| **CCA — Career Capability Assessment** | Interpretation and assessment authority | What does the Capability Knowledge indicate about strengths, depth, limits, transferability, and alignment? |
| **RGF — Resume Generation Framework** | Presentation transformation authority | How should authoritative career knowledge be presented for a particular audience, opportunity, or artifact? |

Downstream artifacts consume upstream authority; they do not replace it. A resume, for example, cannot become a new source of employment facts or capability claims simply because it was generated or submitted.

## Governing principles

- **The individual is the primary authority on their own experience.** The MEL is the structured, governed representation of that experience.
- **Evidence supports experience; it does not create it.** Documents, records, repositories, certificates, work samples, and other materials strengthen provenance, specificity, and confidence. External documentation is not a prerequisite for recording an experience the individual can reasonably attest to.
- **Separate fact, capability, interpretation, and presentation.** Each belongs to a different layer of the authority chain.
- **Preserve traceability.** Substantive downstream claims must be explainable through the upstream records that support them.
- **Do not inflate or invent.** Employers, dates, titles, responsibilities, credentials, capabilities, metrics, outcomes, implementation status, and seniority must not be fabricated or overstated.
- **Preserve uncertainty and limits.** Missing, ambiguous, conflicting, indirect, or incomplete information must remain visible rather than being silently filled with assumptions.
- **Revise at the layer that owns the information.** Experience corrections belong in MEL; Capability Knowledge changes in CPIL; interpretation changes in CCA; presentation changes in RGF or a downstream artifact.
- **Targeting changes emphasis, not truth.** Opportunity requirements may shape selection and presentation, but they do not create evidence about the individual.

For the full governance model, see [CKF Governance Rules](docs/governance/ckf_governance_rules_v1.md), [CKF Methodology](docs/methodology/ckf_methodology_v1.md), and [Artifact Relationships](docs/artifacts/artifact_relationships_v1.md).

## Knowledge lifecycle

CKF is an iterative knowledge lifecycle, not a one-time resume workflow:

1. **Capture experience** in MEL, preserving the individual's account, context, chronology, and available supporting evidence.
2. **Derive Capability Knowledge** in CPIL from MEL records, retaining links to the experiences that support each capability pattern, insight, or record.
3. **Assess and interpret** that Capability Knowledge in CCA, including strength, depth, breadth, recency, transferability, alignment, confidence, and limitations.
4. **Transform for presentation** through RGF, using a target role, audience, format, or other presentation context without changing the underlying professional reality.
5. **Reconcile new information upstream.** If application work, new evidence, or review identifies a missing experience, capability, or interpretation, update the appropriate authoritative layer through its governance process, then regenerate affected downstream artifacts.

This structure allows many different presentations to be generated from one maintained knowledge foundation without making each presentation an independent source of truth.

## Repository contents

| Path | Purpose |
|---|---|
| `docs/charters/` | CKF project charter and foundational scope |
| `docs/governance/` | Framework governance rules and authority controls |
| `docs/methodology/` | Knowledge lifecycle and operating methodology |
| `docs/artifacts/` | Relationships and authority boundaries among CKF artifacts |
| `framework/MEL/` | Master Experience Ledger specification |
| `framework/CPIL/` | Capability Pattern & Insight Ledger specification |
| `framework/CCA/` | Career Capability Assessment specification |
| `framework/RGF/` | Resume Generation Framework specification |
| `templates/` | Reusable starting templates for MEL, CPIL, CCA, and RGF |
| `personal/authoritative/` | Governed personal CKF artifacts and the current-authority pointer |
| `applications/active/` | In-progress opportunity workspaces |
| `applications/archive/` | Closed or completed opportunity workspaces retained with history |
| `applications/templates/` | Application record template |
| `governance/` | Policies for application artifacts and GACP-coordinated application work |
| `coordination/` | Current governed task and GACP prompt-retrieval receipt |
| `evidence/` | Bounded bootstrap, integration, and validation records |
| `extracted_chats/` | Historical conversation exports preserved as project-development evidence |
| `examples/` | Reserved for reusable, non-personal CKF examples |
| `schemas/` | Reserved for future formal schema definitions |
| `tools/` | Reserved for future CKF tooling |

## Personal reference implementation

This repository contains both the reusable CKF framework and a governed personal reference instance. These are related but distinct:

- The framework specifications define the methodology and responsibilities intended to be reusable by other adopters.
- `personal/authoritative/` contains the owner's current personal MEL, CPIL, CCA, and RGF artifacts. These are an application of CKF, not universal framework specifications.
- `personal/authoritative/AUTHORITY.json` identifies the current authoritative personal artifact versions, their paths, upstream relationships, and provenance pointers. Consumers should resolve current personal authority through that file rather than guessing from filenames or historical exports.
- Superseded versioned artifacts are retained as history; they must not be treated as current authority when the authority pointer identifies a later version.

At the current repository state, the personal authority pointer identifies MEL V6.0, CPIL V6.0, CCA V6.0, and RGF V6.0 as authoritative. The versioned artifacts and their revision histories contain the detailed evidence, interpretations, constraints, and maturity distinctions; this README intentionally does not duplicate personal career data.

## Governed application work

The `applications/` area supports opportunity-specific work derived from the personal CKF authority chain. Each opportunity is intended to have one stable record and workspace containing, as applicable:

- Captured job description or opportunity source and its provenance.
- Fit analysis mapped to MEL, CPIL, and CCA.
- Resume variants, cover letters, summaries, and interview materials governed by RGF.
- Decisions, submission and follow-up state, and supporting evidence.

Employer requirements provide context; they do not create personal experience or capability authority. New experience or capability information discovered during an application must be reconciled into the appropriate upstream artifact before it is used as authoritative content. Application drafts and plans must not be recorded as completed external actions.

See [Applications](applications/README.md) and [Application Artifact Policy](governance/APPLICATION_ARTIFACT_POLICY.md).

## GACP continuity and coordination

CKF is the source of truth for career knowledge and application artifacts. The **Governed Artifact Continuity Protocol (GACP)** is a separate coordination and authorization backend used to preserve cross-agent handoffs, task scope, prompt receipts, exceptions, execution results, and continuation state.

The boundary is deliberate:

- **GACP** governs cross-agent authorization, handoffs, receipts, and execution continuity.
- **CKF** governs MEL, CPIL, CCA, RGF, personal career knowledge, opportunity sources, analysis, drafts, deliverables, and application history.

GACP does not replace CKF artifact authority. CKF artifacts do not replace GACP authorization. The repository's current-task record and [GACP Applications Workflow](governance/GACP_APPLICATIONS_WORKFLOW.md) describe the coordination process.

## Current implementation status

CKF has progressed beyond its original documentation skeleton:

- The core framework charter, governance, methodology, artifact relationships, specifications, and templates are present.
- A versioned personal reference instance exists, with an explicit authority pointer and upstream relationships.
- Application workspace structure, application record template, privacy policy, and lifecycle governance are present.
- GACP coordination and the CKF/GACP authority boundary have been integrated into the repository.
- Historical conversation exports are preserved in `extracted_chats/` as development evidence.

The repository remains **documentation- and artifact-driven**. The presence of governance documents, templates, versioned personal artifacts, and coordination records should not be mistaken for a completed software product. The `schemas/` and `tools/` areas remain reserved; this repository tree does not currently establish a complete automated CKF implementation, application generator, validation engine, or self-service platform.

The next substantive work is governed by the current task record in `coordination/CURRENT_TASK.md`. Planned work is not complete merely because it appears in a handoff or roadmap.

## Getting started

Start with [Getting Started](GETTING_STARTED.md), then read the following in order:

1. [Project Charter](docs/charters/ckf_project_charter_v1.md)
2. [Governance Rules](docs/governance/ckf_governance_rules_v1.md)
3. [Methodology](docs/methodology/ckf_methodology_v1.md)
4. [Artifact Relationships](docs/artifacts/artifact_relationships_v1.md)
5. The four framework specifications under `framework/`
6. The corresponding templates under `templates/`

For personal-authority or application work, also read [Personal Career Knowledge](personal/README.md), [Applications](applications/README.md), [Application Artifact Policy](governance/APPLICATION_ARTIFACT_POLICY.md), [GACP Applications Workflow](governance/GACP_APPLICATIONS_WORKFLOW.md), and the repository's `AGENTS.md`.

## Project status and future direction

CKF is being developed as a reusable, governance-first career-knowledge methodology, with the personal reference instance used to exercise and refine the framework against real longitudinal career information and application workflows.

Potential future work includes formal schemas, validation and consistency tooling, assisted derivation and presentation workflows, and a sanitized self-service distribution. These remain future directions, not claims of implemented functionality or authorization for public release.

---

**Repository:** `blainesmith33/career-knowledge-framework`  
**Current authority:** See `personal/authoritative/AUTHORITY.json` for the current personal artifact versions and provenance.
