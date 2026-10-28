# Resume Generation Framework (RGF)

**Owner:** Blaine Smith  
**Artifact:** Resume Generation Framework  
**Version:** 6.0  
**Status:** Authoritative  
**Date:** 2026-10-28  
**Supersedes:** RGF V5  
**Governing upstream artifacts:** MEL V6.0 -> CPIL V6.0 -> CCA V6.0  
**MEL path:** `personal/authoritative/MEL_v6.md`  
**CPIL path:** `personal/authoritative/CPIL_v6.md`  
**CCA path:** `personal/authoritative/CCA_v6.md`  
**Authority:** Presentation transformation under the Career Knowledge Framework  
**Provenance:** Rebuilt from corrected authoritative MEL V6, CPIL V6, and CCA V6 after owner-confirmed corrections and repository-backed project maturity review.

---

## Purpose

This RGF governs how Blaine Smith's authoritative CKF career knowledge is transformed into resumes and related presentation artifacts.

Its role is presentation only.

It may select, emphasize, compress, organize, and reword information from MEL V6, CPIL V6, and CCA V6 for a specific opportunity. It may not create new experience, Capability Knowledge, assessment conclusions, credentials, dates, titles, employers, tools, metrics, outcomes, or seniority.

The central rule is:

> **Targeting changes emphasis, not truth.**

---

# Authority Order

Every generated career artifact must respect:

`MEL V6 -> CPIL V6 -> CCA V6 -> RGF V6 -> Targeted Artifact`

When artifacts disagree:

1. MEL controls experience facts.
2. CPIL controls Capability Knowledge.
3. CCA controls interpretation, transferability, strength, limits, and alignment.
4. RGF controls only presentation.

A job posting is presentation context. It is never authority about Blaine's history or capability.

---

# Resume Generation Objective

A targeted resume should present the strongest truthful subset of the authoritative record that is relevant to the target role.

The generator should optimize for:

- Relevance.
- Clarity.
- Traceability.
- Evidence density.
- Accurate positioning.
- Readability.
- ATS compatibility where appropriate.
- Role-specific terminology where supported.
- Appropriate compression of unrelated experience.
- Preservation of material limitations.

The generator must not optimize persuasion at the expense of accuracy.

---

# Required Inputs

Before generating a targeted resume, the generator should have:

- The target job posting or role description.
- MEL V6.
- CPIL V6.
- CCA V6.
- RGF V6.
- Any user-specified formatting, length, location, contact, or artifact constraints.

If a target posting is unavailable, the RGF may generate a general resume, but it must identify the intended broad role family rather than pretending to target an unknown opportunity.

---

# Generation Workflow

## Step 1 — Parse the Target

Extract presentation-relevant requirements from the target opportunity, including:

- Role title.
- Core responsibilities.
- Required capabilities.
- Preferred capabilities.
- Tools and technologies.
- Industry/domain.
- Seniority signals.
- Education/certification requirements.
- Physical/operational requirements where applicable.
- Leadership expectations.
- Customer/stakeholder expectations.
- Regulatory/safety expectations.
- Keywords materially relevant to applicant tracking or recruiter review.

Do not treat target requirements as evidence that Blaine possesses them.

---

## Step 2 — Map Target Requirements to CKF Authority

For each material requirement, determine whether support exists in:

- MEL experience.
- CPIL Capability Knowledge.
- CCA assessment/transferability.

Classify internally as:

- **Direct:** Explicit direct experience in MEL.
- **Supported transferable:** CCA supports transferability but MEL does not show the exact target context.
- **Adjacent:** Related upstream capability exists, but support is narrower than the target asks for.
- **Unsupported:** No authoritative support.

Only Direct and Supported Transferable material should normally appear as positive resume claims.

Adjacent material may be used carefully when wording preserves the narrower truth.

Unsupported material must not be presented as possessed experience or capability.

---

## Step 3 — Select the Resume Narrative

The resume should not attempt to represent the entire MEL.

Select the presentation narrative that matches the target role while remaining consistent with CCA V6.

Primary available narratives include:

### Technical Systems / Operations

Use when the target emphasizes:

- Troubleshooting.
- Systems support.
- Infrastructure.
- Implementation.
- Technical operations.
- Configuration.
- Change control.
- Automation.
- Validation.
- Technical documentation.

Primary upstream support:
- Apollo DevOps / ExoDevOps.
- blAIne.
- Granite School District.
- BD and other technical/process roles where transferable.
- CCA CA-002, CA-003, CA-004, CA-007, CA-012, CA-013, CA-021, CA-023.

### Software / AI / Automation

Use when the target emphasizes:

- Software/system implementation.
- AI tooling.
- Automation.
- Local AI.
- Agent systems.
- RAG/retrieval.
- Governance.
- Backend/web systems.
- Developer tooling.
- Prototyping.

Primary upstream support:
- blAIne.
- Apollo DevOps.
- CCA CA-004, CA-007, CA-012 through CA-015, CA-024, CA-029.

Mandatory context:
- blAIne must be represented as **Independent Systems Research & Development**, not converted into conventional paid employment.
- Apollo DevOps must preserve the paid mentorship/apprenticeship context.
- Enterprise production work at Apollo was primarily observational.
- AI-assisted implementation may be described accurately but must not erase Blaine's architecture, review, test, correction, and acceptance role.

### Manufacturing / Process / Quality

Use when the target emphasizes:

- Machine operation.
- Mold/process technician work.
- Manufacturing.
- Setup/changeover.
- Quality.
- Inspection.
- Troubleshooting.
- Process control.
- Safety.

Primary upstream support:
- BD.
- Insteel Wire Products.
- Telling Industries.
- Merit Medical.
- Rogue Valley Door.
- ProMold.
- CCA CA-002, CA-003, CA-006, CA-008, CA-016, CA-025.

BD should generally be the strongest manufacturing example because it contains the deepest documented technician-level responsibility.

### Heavy Equipment / Construction

Use when the target emphasizes:

- Equipment operation.
- Grading.
- Site work.
- Material movement.
- Construction support.
- Safety.
- Manual labor.

Primary upstream support:
- Salt Lake General Contracting.
- C.L. Woodward.
- Main Construction.
- Home Depot where building-material experience is relevant.
- Job Corps carpentry where educational context helps.
- CCA CA-003, CA-006, CA-008, CA-019, CA-027.

### Pest Management / Cultivation Operations

Use when the target emphasizes:

- Pest control.
- IPM-related operational work.
- Scouting.
- Treatment.
- Chemical safety.
- Cultivation support.
- Greenhouse work.
- Fertigation-related exposure.

Primary upstream support:
- Patriot Environmental Services.
- Mohave Farms.
- Supplemental recreational cultivation where directly relevant.
- University of Utah grounds experience where useful.
- CCA CA-003, CA-017, CA-025.

Do not imply an active pesticide license or independent pesticide-product selection authority at Mohave Farms.

### Human Services / Behavioral Support

Use when the target emphasizes:

- Direct support.
- Group homes.
- Behavioral support.
- ADLs.
- De-escalation.
- Community integration.
- Documentation.
- Member/client advocacy.

Primary upstream support:
- Meaningful Life Behavioral Health.
- R.I.S.E.
- CCA CA-005, CA-006, CA-018, CA-026.

Medication administration may be included only as a documented R.I.S.E. duty performed within assigned responsibilities and according to care plans, medication instructions, and agency procedures. Do not generalize it to Meaningful Life or present it as a separate credential.

### Customer / Service / Operations

Use when the target emphasizes:

- Customer support.
- Escalation handling.
- Operational accountability.
- Retail/service.
- Coordination.
- Documentation.

Primary upstream support:
- KB Toys.
- ACS Xerox.
- Value Place.
- Home Depot.
- Patriot.
- CoreLogic.
- CCA CA-005, CA-006, CA-007.

---

# Resume Structure

Every standard targeted resume generated under this RGF must use a deliberately constrained experience structure.

## Required Experience Density

The resume must contain:

- **Exactly 2 fully developed job/experience histories** selected for strongest relevance to the target opportunity.
- **Exactly 3 additional summarized job/experience entries** selected to provide supporting breadth, continuity, or adjacent capability.
- No other job histories as normal experience entries unless the user explicitly overrides this rule for a specific resume.

The two full entries are the primary evidence layer. They should receive the strongest bullet development and should be selected according to direct relevance, recency, depth, and CCA-supported alignment.

The three summarized entries are the secondary evidence layer. Each should remain concise and should normally contain title, organization, dates, and a short role summary or limited high-value bullets.

This **2 full + 3 summarized** structure is a hard default presentation constraint.

The default targeted resume should therefore normally use:

1. Name and contact information.
2. Targeted professional summary.
3. Relevant capability/skills section.
4. Two fully developed experience entries.
5. Three summarized experience entries.
6. Education.
7. Projects or supplemental material only when materially relevant and only in a form that does not silently expand the normal job-history count beyond the 2 + 3 rule.

Section order may change based on the target, but the experience-density rule remains in force.

For technical roles, blAIne Independent Systems Research & Development may count as one of the two full experience histories when it is among the strongest matches.

For manufacturing, construction, pest-control, or human-services roles, direct employment experience should normally be favored for the two full entries when it provides stronger direct evidence.

---

# Professional Summary Rules

The summary should:

- Be brief.
- Reflect the target role.
- Use only CCA-supported interpretations.
- Prefer demonstrated patterns over generic adjectives.
- Avoid self-ratings such as "expert," "world-class," "top-tier," or "highly skilled" unless an authoritative upstream artifact specifically supports such wording.
- Avoid declaring a formal professional identity that the employment history does not support.

Acceptable directions may include:

- Systems-oriented technical professional with experience spanning operations, troubleshooting, automation, and independent software/AI development.
- Manufacturing and process technician with experience in injection molding, changeovers, quality inspection, process adjustment, and industrial troubleshooting.
- Direct Support Professional with experience in residential behavioral-health and disability-support environments.
- Pest-control technician with residential, commercial, and greenhouse cultivation experience.

The exact summary must be regenerated from the target context.

---

# Experience Selection Rules

## Relevance Over Chronological Exhaustion

A targeted resume does not need to include every MEL role.

Prefer experience that:

- Directly matches the target.
- Demonstrates the target's most important capabilities.
- Shows recent relevant work.
- Demonstrates progression or responsibility.
- Supplies evidence not available elsewhere.

Older or unrelated experience may be:

- Omitted.
- Grouped.
- Compressed into an "Additional Experience" section.
- Retained with minimal title/company/date information where continuity matters.

Omission from a resume does not remove an experience from MEL authority.

---

## Chronology

Within a standard experience section, use reverse chronological order unless a target artifact has a strong reason for a different structure.

Overlapping experiences may both be shown when accurate.

The independent blAIne work may overlap conventional employment because MEL V6 records it as ongoing independent R&D beginning January 2025.

Do not alter dates to create a cleaner chronology.

---

# Bullet Transformation Rules

Resume bullets should be derived from MEL responsibilities and outcomes, informed by CPIL and CCA.

A strong bullet should usually express:

`Action + Object/System + Context/Method + Result or Operational Purpose`

Results may be qualitative when no authoritative quantitative result exists.

Examples of permitted transformation:

MEL:
"Performed complete injection-mold changeovers."

Targeted presentation:
"Performed end-to-end injection-mold changeovers, including mold removal/installation, service reconnection, alignment, LOTO, startup, and process verification."

This is a compression of existing authority.

Prohibited transformation:

"Reduced mold changeover time by 30%."

That metric is not authorized unless added upstream.

---

# Metrics Policy

Use numeric metrics only when they are present in authoritative upstream records.

Authorized examples include:

- Commonly 15+ residential pest-control services per day at Patriot.
- Approximately six 50 × 200 ft greenhouses at Mohave Farms.
- 1,000-gallon solution mixing system at Mohave Farms.
- 149 passing PEIS tests in the recorded state.
- Approximately five-scraper coordinated operations at Salt Lake General Contracting.
- Approximately six out-of-service rooms inherited at Value Place where that detail is useful.

Do not invent percentages, savings, throughput, uptime, defect reductions, team size, revenue, customer counts, or performance improvements.

---

# Skills Section Rules

A skills section should contain capabilities or tools supported upstream and relevant to the target.

Avoid large undifferentiated keyword dumps.

Organize where useful, for example:

- Systems & Infrastructure
- Development & Automation
- Manufacturing & Process
- Quality & Inspection
- Operations & Safety
- Human Services
- Pest & Cultivation

Tools should be listed only when MEL/CPIL support actual use or exposure.

Exposure should not be presented as deep proficiency.

Example:
- Kubernetes may be listed only when useful and qualified appropriately, such as "Kubernetes fundamentals" or omitted entirely.
- Azure, Git, Docker, PowerShell, FastAPI, Django, PostgreSQL, C++, Python-related project work may be used according to the depth reflected upstream.
- Do not list certifications that are not currently authoritative.

---

# Independent R&D Presentation

The canonical organization name is:

**blAIne**

Canonical role:

**Independent Systems Research & Development**

Default dates:

**January 2025 – Present**

Do not rename blAIne to "blAIne Systems."

Do not describe the work as client consulting, contract engineering, freelance engineering, or paid software employment.

When relevant, selected projects may be named under blAIne:

- PEIS.
- DAIDP / DAIRP.
- CICS.
- KGI.
- Engineering RAG.
- AzerothCore / Realm Control / compAInion.
- blAIne Game Optimizer.
- blaineai.me.
- Kimbers Kreations.

Project selection should depend on the target role. Describe each selected project at its actual maturity; a project name alone must not imply a complete or operational product.

Do not attempt to include all projects on every resume.

---

# Apollo DevOps / ExoDevOps Presentation

Canonical context:

**Apollo DevOps / ExoDevOps LLC — Paid DevOps Mentorship / Technical Apprenticeship — June 2019 to November 2022**

The relationship must remain clear:

- ExoDevOps LLC was Blaine's LLC through which compensation was processed.
- Mentorship and substantive work were performed through Apollo DevOps.
- Enterprise production exposure was primarily observational.
- Hands-on work included labs and assigned projects.

The automated Azure Killing Floor 2 project is appropriate evidence of hands-on implementation and may be emphasized for cloud/DevOps/automation roles.

Do not present Blaine as having independently administered Apollo's enterprise production infrastructure.

---

# Education Presentation

Canonical education:

**GED — Weber State University, 1996**  
Earned while attending **Weber Basin Job Corps**, Ogden, Utah.

Job Corps may be separately included when vocational relevance matters:

- Approximately two years attendance.
- Primary vocational training: Carpentry.
- Approximately three months Clerical training.

Do not list:

- Mohave High School.
- Any college attendance or degree.
- Any active certification not subsequently added to authoritative CKF records.

For most professional resumes, the GED may be presented simply as:

**GED, Weber State University — 1996**

Job Corps detail should be included when vocational training is relevant to the role.

---

# Certifications and Training

There are currently no authoritative active certifications/licenses.

Historical job-specific training may be referenced within experience when relevant, including:

- CPR/First Aid requirements.
- Article 9.
- Fingerprint-clearance requirements.
- LOTO training.
- Cleanroom/gowning.
- Machine/equipment safety.
- Pesticide-handler/safety procedures.
- Crisis/physical-intervention training.

Do not create a "Certifications" section implying that expired, historical, or employer-specific training is currently active.

---

# Supplemental Experience Presentation

Creative practice and recreational cannabis cultivation are authoritative MEL experiences but should be included selectively.

## Creative Practice

May be useful where the target values:

- Hands-on making.
- Fine-motor/detail work.
- Visual creativity.
- Craft/fabrication.
- Independent project execution.

Do not present it as paid professional art/design employment.

## Recreational Cannabis Cultivation

May be useful where the target directly values cultivation, greenhouse, horticultural, pest, plant-observation, or related experience.

It must be labeled as personal/recreational cultivation, not commercial employment.

Mohave Farms remains the authoritative commercial cultivation employment record.

---

# Career Gap and Continuity Rules

Do not fabricate employment to fill gaps.

The RGF may use legitimate overlapping experiences such as:

- Apollo DevOps mentorship.
- blAIne independent R&D.
- Supplemental long-term practice.

But only with their truthful classifications.

A resume need not explain every historical gap unless the target artifact or user explicitly requires it.

---

# Role Title Rules

Use MEL-authoritative titles.

Examples:

- CoreLogic initial title must remain unknown if that portion is separately represented; do not invent "Customer Service Representative."
- Client Service Specialist is confirmed as the later CoreLogic title.
- BD should preserve Machine Operator and Mold Technician as separate sequential positions.
- C.L. Woodward should preserve Equipment Operator followed by Laborer.
- Home Depot authoritative title is Merchandiser (Lumber Department), October 2015 – January 2016.
- Cutco is intentionally excluded from MEL V6 and should not be reintroduced.

Do not rewrite titles merely to match a job posting.

A clarifying parenthetical may be added only when it explains function without replacing the actual title.

---

# Technical Seniority Rules

For software, systems, DevOps, AI, or infrastructure opportunities:

The RGF may confidently present demonstrated hands-on work, architecture, implementation, testing, troubleshooting, governance, and project ownership.

The RGF must not automatically use seniority labels such as:

- Senior Software Engineer.
- Senior DevOps Engineer.
- Staff Engineer.
- Principal Engineer.
- Enterprise Architect.

unless the downstream artifact is quoting a target role rather than claiming past title/status.

Capability can be substantial without rewriting employment seniority.

---

# Leadership Presentation Rules

Supported leadership/accountability includes:

- Manager-on-duty responsibility.
- Work assignment and employee training at KB Toys.
- Frontline operational coordination.
- Informal coaching.
- Independent responsibility for assigned systems/people/routes.
- Architecture and acceptance authority in independent R&D.

Do not claim:

- Executive leadership.
- Department management.
- Large-team management.
- Hiring/disciplinary authority.
- Formal engineering-management experience.

unless a future upstream revision adds support.

---

# Transferability Language

When CCA supports transferability but MEL lacks direct target experience, use wording that presents the demonstrated capability without converting it into direct domain experience.

Good:
- "Applied structured troubleshooting across manufacturing, infrastructure, and software environments."
- "Built governed automation and validation workflows in independent engineering projects."

Bad:
- "Enterprise SRE with years of production ownership."
- "Professional AI governance consultant."
- "Senior cloud engineer."

Transferability is an assessment, not retroactive experience.

---

# ATS and Keyword Policy

Target-relevant terminology from the posting may be used when it accurately names an upstream-supported concept.

The RGF may:

- Prefer target terminology over synonymous wording.
- Use recognizable industry names for supported tools/processes.
- Match capitalization and common abbreviations.
- Surface relevant supported keywords in summary, skills, or bullets.

The RGF may not:

- Insert unsupported tools simply because the posting lists them.
- Repeat keywords unnaturally.
- Add hidden text.
- Claim certifications or years of experience not recorded upstream.
- Convert introductory exposure into proficiency.

---

# Length and Density

Default guidance:

- One page when the target and selected evidence can be represented without material loss.
- Two pages when necessary to present relevant breadth, technical projects, or multiple strong experience clusters.
- Avoid expanding to two pages merely to preserve unrelated historical work.

For technical resumes, two pages may be appropriate when blAIne, Apollo DevOps, and relevant prior operational/technical history all materially support the opportunity.

Older unrelated roles should be compressed before relevant recent evidence is removed.

---

# Resume Variant Strategy

A single "master resume" should not become a competing source of truth.

Resume variants are disposable downstream artifacts generated from the same authoritative chain.

Common variants may include:

- Technical Systems / Operations.
- Software / AI / Automation.
- DevOps / Infrastructure Support.
- Manufacturing / Process Technician.
- Heavy Equipment / Construction.
- Pest Control / Cultivation.
- Direct Support / Behavioral Health.
- General Operations / Customer Service.

Variants may differ substantially in emphasis and selected experience while remaining equally truthful.

---

# Cover Letters and Professional Summaries

Cover letters and longer narrative artifacts must follow the same authority constraints.

They may connect experiences and explain motivation, but must not:

- Invent reasons for leaving employers.
- Invent emotional motivations.
- Invent company-specific enthusiasm.
- Claim values or goals not supplied by the user.
- Turn capability assessment into unsupported biography.

When the user's motivation is necessary, obtain it from the user unless already authoritative in the current context.

---

# Interview Preparation

Interview materials may:

- Surface MEL examples relevant to target competencies.
- Organize examples into STAR-like narratives.
- Identify likely questions.
- Map examples to CPIL capabilities and CCA assessments.

Interview preparation must not embellish outcomes or create missing details.

If an example lacks a measurable result, use the actual operational outcome rather than inventing a metric.

---

# Validation Checklist

Before a generated resume or presentation artifact is treated as final, verify:

- Every employer/title/date is MEL-supported.
- Every capability claim is CPIL-supported.
- Every interpretation or transferability statement is CCA-supported.
- No target requirement has been converted into applicant experience.
- No unsupported metric has been added.
- No active credential has been invented.
- Independent R&D is labeled accurately.
- Apollo mentorship scope is accurate.
- Technical seniority is not inflated.
- Historical/expired training is not presented as active certification.
- Role-specific limitations are preserved when material.
- Grammar, chronology, and formatting are internally consistent.
- The artifact is tailored enough that irrelevant history does not drown out relevant evidence.
- The final document remains readable by both humans and ATS systems where ATS use is expected.

---

# Upstream Feedback Rule

Resume generation may reveal:

- Missing experience.
- Incorrect dates.
- Missing capabilities.
- Incorrect assessment.
- New evidence.
- Better wording for an existing fact.
- A target requirement that appears unsupported.

The RGF must not silently repair upstream authority.

Route discoveries according to CKF:

- Experience fact -> MEL.
- Capability Knowledge -> CPIL.
- Interpretation/transferability -> CCA.
- Presentation-only change -> RGF or generated artifact.

Regenerate downstream artifacts after upstream correction when necessary.

---

# Default Generation Instruction

When the user supplies a job posting and requests a resume, the default CKF workflow is:

1. Retrieve authoritative MEL V6, CPIL V6, CCA V6, and RGF V6.
2. Analyze the job posting as presentation context.
3. Map job requirements to authoritative support.
4. Select the most relevant career narrative.
5. Build a targeted summary and capability set.
6. Select exactly 2 full experience histories and exactly 3 summarized experience histories, unless the user explicitly overrides the 2 + 3 rule.
7. Derive bullets from authoritative MEL content.
8. Apply CCA-supported transferability where useful without converting it into direct experience.
9. Preserve all material boundaries.
10. Validate every substantive claim against upstream authority.
11. Produce the requested resume artifact.
12. Do not modify upstream CKF artifacts unless new information is separately reconciled and approved.

---

# Canonical Presentation Principle

Blaine Smith's experience should not be presented as a disconnected sequence of industries.

When useful to the target role, presentation may reflect the CCA-supported throughline of **Systems Stewardship**: observing systems, assessing conditions, troubleshooting deviations, executing within constraints, building or restoring useful function, verifying results, and preserving continuity.

The specific evidence selected must always match the target opportunity.

For recent technical opportunities, the RGF should recognize the legitimate progression into independent systems/software/AI engineering while clearly distinguishing project-based and independent work from conventional enterprise job tenure.

---

# Revision History


## V6 Upstream Correction and Maturity Guardrail

All generated presentation artifacts must derive experience claims from MEL V6, capability claims from CPIL V6, and interpretive claims from CCA V6. Preserve the distinction between intended product scope, candidate architecture, scaffold, prototype, tested capability, and completed/operational system.

Do not present:

- GFOS's intended financial education, investment recommendations, or human-approved trading as implemented functionality unless later evidence establishes implementation.
- The unfinished LinkedIn Services-section objective as a published listing. The current professional-services repository is a broader internal framework and is not proof that the LinkedIn section was completed.
- Townstar Console's future AI build-order optimization as already operational; the tested spatial foundation is implemented, while verified mechanics and optimization/advisor capabilities remain future work.
- Gameplay Media Production and Control as an implemented application; its current status is scaffolding and workstation preparation.
- KAPPS as a production application, Gods and Men as a playable game, blAIne AV Studio as an accepted architecture or implemented multimedia product, or Chat Archive Extractor as a complete product.
- CICS as a completed continuity platform: ingestion/processing workflows have been developed and a substantial archive processed, but canonical repository consolidation and the broader continuity system remain ongoing; planned structural-intelligence functions are not all implemented.
- KGI as a fully implemented governance platform: the Chat Sorter is an early working component, while additional governed-record and staged-approval mechanisms include design concepts.
- Engineering RAG's built/evaluated ingestion, retrieval, and evaluation workflows may be described as such without implying that all future retrieval-system goals are complete.
- Authoritative companion state or settings synchronization in blAIne CompAInion Control.

Targeting changes emphasis, not truth. Any later implementation or publication must be supported by updated upstream authority before it appears as a completed accomplishment.

## Version 6.0 — 2026-10-28

- Derived from corrected authoritative MEL V6 and the current upstream CKF chain.
- Incorporated repository-backed project-purpose and maturity distinctions, including the GFOS intended scope, unfinished LinkedIn Services-section objective, Townstar optimization objective, and explicit implementation limits for projects still at concept, scaffold, or architecture stage.
- Preserved material capability boundaries and prohibited representing intended or planned features as completed work.
- Corrected human-services presentation guidance so medication administration may be stated only as a documented R.I.S.E. duty within assigned responsibilities, not as a credential or generalized duty across roles.
- Added explicit CICS, KGI, and Engineering RAG maturity guardrails for targeted resume claims.


## Version 5.0 — 2026-09-23

- Rebuilt presentation governance from MEL V5, CPIL V5, and CCA V5.
- Preserved truthful targeting as the primary rule: targeting changes emphasis, not truth.
- Added explicit target-to-authority mapping using Direct, Supported Transferable, Adjacent, and Unsupported classifications.
- Added role-family presentation strategies for technical systems, software/AI, manufacturing, heavy equipment, pest/cultivation, human services, and customer/operations work.
- Added explicit rules for blAIne independent R&D, Apollo DevOps mentorship, education, certifications, supplemental experience, career gaps, titles, technical seniority, leadership, metrics, transferability, ATS terminology, and resume length.
- Established the hard default resume experience structure of exactly 2 fully developed job/experience histories plus exactly 3 summarized job/experience entries unless explicitly overridden by the user.
- Added validation and upstream-feedback procedures.
- Updated software/AI presentation policy to reflect the now-authoritative engineering capability established in CPIL V5 and CCA V5.
- Preserved non-inflation boundaries around enterprise production ownership, formal software employment, Kubernetes depth, executive leadership, client consulting, and current credentials.

## Version 4

Previous historical RGF baseline. Superseded by Version 5.0.
