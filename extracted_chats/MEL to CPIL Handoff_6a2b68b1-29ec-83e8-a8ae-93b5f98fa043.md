# MEL to CPIL Handoff

- Conversation ID: `6a2b68b1-29ec-83e8-a8ae-93b5f98fa043`
- Exported: 2026-08-25T20:00:59.755Z
- Scope: human-visible user/assistant messages on the active conversation branch

---

## User

The architecture we're designing is actually cleaner if each artifact gets its own dedicated build process.

Something like:

Chat 1 — Master Employment Library

Mission:

Reconstruct the complete factual professional history.

Rules:

No capability conclusions.
No professional identity conclusions.
No resume optimization.
No interpretation.

Output:

Authoritative MEL.

Chat 2 — Canonical Professional Identity Layer

Inputs:

Completed MEL.

Mission:

Determine the recurring patterns that explain the history.

Rules:

Interpret evidence.
Identify recurring themes.
Define professional identity.
No resume construction.

Output:

Authoritative CPIL.

Chat 3 — Canonical Capability Architecture

Inputs:

MEL
CPIL

Mission:

Determine which capabilities are repeatedly demonstrated by the evidence.

Rules:

Capability mapping.
Evidence tracing.
No resume optimization.

Output:

Authoritative CCA.

Chat 4 — Resume Generation Framework

Inputs:

MEL
CPIL
CCA

Mission:

Define how resumes are generated from authoritative sources.

Output:

Canonical Resume Generation Rules.

If I were prioritizing, I'd start with the MEL because everything else depends on it.

And I'd make the first hand-off extremely simple:

We are building the Master Employment Library only.

Purpose: establish the authoritative factual record of employment, independent work, education, and certifications.

Do not discuss capabilities.

Do not discuss professional identity.

Do not discuss resumes.

Do not optimize for hiring managers.

Each employment entry should describe the environment, responsibilities, constraints, and activities actually performed, while avoiding interpretation and capability claims.

That keeps the scope narrow enough that you can work through one job at a time without the conversation constantly drifting into resume strategy.


we were supposed to be doing these one at a time. we got the MEL done, but then when it came time to do a hand-off, you turned into a pumpkin so we need to pick up with the next one

## Assistant

Yes. Based on the architecture you outlined, if the MEL is considered complete enough to serve as the factual source record, then the next artifact is:

# Canonical Professional Identity Layer (CPIL)

The important distinction is that CPIL is the first artifact where interpretation is allowed.

MEL answers:

> What happened?

CPIL answers:

> What recurring patterns explain what happened?

Not:

> What jobs did Blaine have?

But:

> Why does the same person keep ending up in these roles?
>
> What themes persist regardless of industry?
>
> What kinds of problems repeatedly attract his attention?
>
> What forms of work repeatedly appear even when job titles change?

---

# Proposed CPIL Scope

## Inputs

Authoritative MEL only.

No resumes.

No LinkedIn.

No self-branding.

No job descriptions from future applications.

No capability assumptions that cannot be traced back to MEL evidence.

---

## Mission

Determine recurring professional patterns present throughout the employment record.

Identify:

- Repeated motivations
- Repeated forms of work
- Repeated environmental preferences
- Repeated problem types
- Repeated interaction patterns
- Repeated decision patterns
- Repeated learning patterns

---

## Rules

Interpretation is allowed.

Evidence tracing is required.

Every identity conclusion must be traceable to MEL entries.

No capability cataloging.

No resume optimization.

No hiring-manager language.

No "best self" narrative.

No aspirational identity.

Only evidence-supported identity.

---

## Expected Outputs

### Section 1 — Recurring Professional Themes

Examples:

- Systems orientation
- Operational continuity focus
- Pattern recognition
- Diagnostic investigation
- Process understanding
- Service orientation
- Environmental observation

Only if supported by evidence.

---

### Section 2 — Recurring Work Attraction Patterns

Questions:

What kinds of work repeatedly appear?

Examples:

- Maintaining systems
- Troubleshooting systems
- Supporting people
- Operating equipment
- Learning unfamiliar environments
- Translating information

Again, evidence required.

---

### Section 3 — Recurring Environmental Patterns

Questions:

Where does performance appear strongest?

Examples:

- Structured environments
- Independent work
- Mixed autonomy
- Human-facing operations
- Technical operations
- Regulated environments

Evidence required.

---

### Section 4 — Recurring Cognitive Patterns

Not capabilities.

Patterns.

Examples:

- Understand system first.
- Identify deviation.
- Trace cause.
- Build mental model.
- Improve understanding.

These are identity-level observations.

---

### Section 5 — Professional Identity Statement

A concise explanation of:

> Who is this professional when viewed across the entire employment history?

This becomes the authoritative identity layer.

---

# Hand-Off Template for the CPIL Chat

:::writing{variant="document" id="58142"}
CANONICAL PROFESSIONAL IDENTITY LAYER (CPIL)

INPUT

Authoritative Master Employment Library (MEL)

MISSION

Determine the recurring professional patterns that explain the employment history.

The objective is not to document jobs.

The objective is to identify the persistent themes, motivations, work patterns, environmental preferences, and cognitive approaches that repeatedly appear across the employment record.

RULES

Interpretation is allowed.

Evidence tracing is required.

Every conclusion must be supported by evidence found within the MEL.

Do not optimize for hiring managers.

Do not discuss resumes.

Do not generate capability inventories.

Do not generate skill lists.

Do not create aspirational narratives.

Do not infer traits that are not supported by evidence.

OUTPUT

1. Recurring Professional Themes

2. Recurring Work Attraction Patterns

3. Recurring Environmental Patterns

4. Recurring Cognitive Patterns

5. Canonical Professional Identity Statement

The CPIL is an interpretive artifact derived from the MEL and serves as the authoritative professional identity layer for all future professional artifacts.
:::

One observation: this architecture is cleaner than trying to build resumes directly. MEL → CPIL → CCA → Resume Framework creates a chain where each artifact has a single responsibility, and later artifacts can be regenerated without revisiting the earlier evidence.

## User

now what you WOULDN"T do in the last chat is use THIS template please

## Assistant

Understood. The issue was not defining CPIL. The issue was that the hand-off should have been produced using your governing template instead of an ad hoc format.

Using the uploaded Universal Operating Contract as the governing structure fileciteturn0file0, the CPIL hand-off would look more like this:

:::writing{variant="document" id="73184"}
CANONICAL PROFESSIONAL IDENTITY LAYER (CPIL)
CONTINUATION HAND-OFF

PROJECT NAME:
Professional Artifact Architecture

SUBSYSTEM NAME:
Canonical Professional Identity Layer (CPIL)

CHAT TYPE:
FIRST CHAT IN SUBSYSTEM

PHASE:
DESIGN

PROJECT CHARTER:
Establish a layered professional artifact architecture in which each artifact has a single responsibility and serves as an authoritative input for subsequent artifacts.

MISSION STATEMENT:
Determine the recurring professional patterns that explain the employment history contained within the Master Employment Library (MEL).

GOVERNANCE STATUS:
IN PROGRESS

IMMUTABLE DECISIONS:

- MEL is the authoritative factual employment record.
- CPIL is derived from MEL.
- CPIL may interpret evidence.
- CPIL may not generate resumes.
- CPIL may not optimize for hiring outcomes.
- CPIL may not create capability inventories.
- CPIL may not replace MEL.
- Later artifacts must derive from MEL and CPIL rather than bypassing them.

EXPLICITLY FORBIDDEN CHANGES:

- Modifying MEL facts without evidence.
- Resume construction.
- Hiring-manager optimization.
- Capability catalog generation.
- Skill inventory generation.
- Aspirational professional narratives.
- Unsupported personality claims.
- Unsupported identity claims.

AUTHORITY BOUNDARIES — MAY:

- Interpret MEL evidence.
- Identify recurring themes.
- Identify recurring work patterns.
- Identify recurring environmental patterns.
- Identify recurring cognitive patterns.
- Produce evidence-supported professional identity conclusions.

AUTHORITY BOUNDARIES — MAY NOT:

- Alter MEL.
- Derive capabilities as a formal artifact.
- Produce resumes.
- Produce job applications.
- Produce hiring narratives.
- Introduce unsupported conclusions.

CURRENT AUTHORITATIVE STATE:

The Master Employment Library (MEL) has been completed sufficiently to serve as the authoritative factual employment record.

The next artifact to be constructed is the Canonical Professional Identity Layer (CPIL).

CURRENT DESCRIPTIVE CONTEXT:

The architecture has been intentionally separated into distinct artifact layers:

1. Master Employment Library (MEL)
2. Canonical Professional Identity Layer (CPIL)
3. Canonical Capability Architecture (CCA)
4. Resume Generation Framework (RGF)

The purpose of this separation is to prevent resume optimization, capability inference, and identity interpretation from contaminating the factual employment record.

OPEN AMBIGUITIES:

- Final MEL completeness status.
- Whether independent work will be included in the first CPIL pass.
- Whether education and certifications participate equally in identity analysis or remain secondary evidence.

DRIFT RISKS:

- Drifting into resume language.
- Drifting into capability mapping.
- Drifting into hiring optimization.
- Treating identity conclusions as factual employment history.
- Creating aspirational narratives instead of evidence-supported conclusions.

NEXT VALID ACTION:

Review the completed MEL and identify recurring professional patterns supported by multiple employment entries.

Required outputs:

1. Recurring Professional Themes
2. Recurring Work Attraction Patterns
3. Recurring Environmental Patterns
4. Recurring Cognitive Patterns
5. Canonical Professional Identity Statement

REPOSITORY PATH, IF APPLICABLE:
NOT APPLICABLE

REPOSITORY SNAPSHOT, IF APPLICABLE:
NOT APPLICABLE

FULL-FILE POLICY:
NOT APPLICABLE

HAND-OFF TYPE:
CONTINUATION

ADDITIONAL CPIL RULES

INPUT:

Authoritative Master Employment Library (MEL)

PRIMARY QUESTION:

What recurring patterns explain the employment history?

NOT:

What jobs existed?

NOT:

What skills were used?

NOT:

What should appear on a resume?

EVIDENCE RULE:

Every identity conclusion must be traceable to evidence contained within the MEL.

If evidence is insufficient:

Record UNKNOWN.

Do not infer.

Do not speculate.

Do not optimize.

CONTINUATION HAND-OFF COMPLETE — AWAITING NEXT CHAT
:::

This is much closer to the architecture you were building: the hand-off itself becomes a governed artifact with explicit authority boundaries, drift controls, and a defined next action, rather than just a narrative summary.

## User

now what is the next document we need to create

## Assistant

Based on the architecture you've defined so far, the sequence is:

1. Master Employment Library (MEL) ✅
2. Canonical Professional Identity Layer (CPIL) ← next
3. Canonical Capability Architecture (CCA)
4. Resume Generation Framework (RGF)

So if the MEL is complete and CPIL has not yet been built, then the next document is **CPIL**, not CCA.

The dependency chain is:

**MEL → CPIL → CCA → RGF**

Because:

- CCA needs the factual evidence from MEL.
- CCA also needs the interpretive framework from CPIL.
- Otherwise capability identification becomes disconnected from the identity patterns that explain why those capabilities repeatedly appear.

The responsibilities remain clean:

| Artifact | Answers |
|-----------|-----------|
| MEL | What happened? |
| CPIL | What recurring patterns explain what happened? |
| CCA | What capabilities are repeatedly demonstrated by the evidence? |
| RGF | How are resumes generated from authoritative sources? |

Therefore the next build chat should be:

**Canonical Professional Identity Layer (CPIL)**

Mission:

> Determine the recurring professional patterns that explain the employment history contained within the Master Employment Library.

Expected outputs:

1. Recurring Professional Themes
2. Recurring Work Attraction Patterns
3. Recurring Environmental Patterns
4. Recurring Cognitive Patterns
5. Canonical Professional Identity Statement

Only after CPIL is completed and frozen would you start:

**Canonical Capability Architecture (CCA)**

which asks:

> Given the factual history (MEL) and the identity patterns (CPIL), what capabilities are repeatedly demonstrated by the evidence?

That sequencing keeps interpretation, capability mapping, and resume generation separated into distinct authoritative artifacts.

## User

I have the chat made for CPIL

## Assistant

If you already have the CPIL chat created and you're ready to move on, then yes—the next document in the architecture is:

# Canonical Capability Architecture (CCA)

Its role is fundamentally different from CPIL.

### MEL
Answers:

> What happened?

### CPIL
Answers:

> What recurring patterns explain what happened?

### CCA
Answers:

> What capabilities are repeatedly demonstrated by the evidence?

---

The critical governance boundary is:

**CCA is not a skill list.**

A skill list says:

- Microsoft Office
- Customer Service
- Forklift
- Inventory Management

CCA should instead identify capabilities that are repeatedly evidenced across multiple MEL entries and are consistent with the identity patterns established in CPIL.

For example:

Not:

> Customer Service

But potentially:

> Information Mediation

if the evidence repeatedly shows translating information between people, systems, procedures, customers, coworkers, or stakeholders across multiple roles.

The capability must be traceable.

---

The likely CCA outputs would be:

### 1. Capability Identification Method

Rules for what qualifies as a capability.

### 2. Evidence Traceability Rules

How capabilities are linked back to MEL entries and CPIL patterns.

### 3. Canonical Capability Definitions

The actual capability architecture.

### 4. Evidence Mapping

For each capability:

- Supporting MEL entries
- Supporting CPIL themes
- Confidence level
- Known boundaries

### 5. Capability Relationship Model

How capabilities relate to one another.

---

Then after CCA is frozen:

# Resume Generation Framework (RGF)

becomes possible because resumes can be generated from:

**MEL + CPIL + CCA**

instead of inventing narratives every time.

So the next hand-off artifact to create would be:

**Canonical Capability Architecture (CCA) — First Chat in Subsystem**

with governance rules similar to CPIL, but focused on evidence-backed capability derivation rather than identity derivation.

## User

please use this for CCA

## Assistant

If you're asking for the **CCA hand-off to be created using the same populated template structure** as the CPIL hand-off, then this would be the logical equivalent under the governance model defined by your operating contract. fileciteturn1file0

:::writing{variant="document" id="84271"}
CANONICAL CAPABILITY ARCHITECTURE (CCA)
CONTINUATION HAND-OFF

PROJECT NAME:
Professional Artifact Architecture

SUBSYSTEM NAME:
Canonical Capability Architecture (CCA)

CHAT TYPE:
FIRST CHAT IN SUBSYSTEM

PHASE:
DESIGN

PROJECT CHARTER:
Establish a layered professional artifact architecture in which each artifact has a single responsibility and serves as an authoritative input for subsequent artifacts.

MISSION STATEMENT:
Determine which capabilities are repeatedly demonstrated by the evidence contained within the Master Employment Library (MEL) and interpreted through the Canonical Professional Identity Layer (CPIL).

GOVERNANCE STATUS:
IN PROGRESS

IMMUTABLE DECISIONS:

- MEL is the authoritative factual employment record.
- CPIL is the authoritative professional identity interpretation.
- CCA is derived from MEL and CPIL.
- CCA must be evidence-based.
- CCA must be traceable to authoritative sources.
- CCA may identify capabilities.
- CCA may not modify MEL.
- CCA may not modify CPIL.
- CCA may not generate resumes.
- Later artifacts must derive from MEL, CPIL, and CCA rather than bypassing them.

EXPLICITLY FORBIDDEN CHANGES:

- Modifying MEL facts.
- Modifying CPIL conclusions without amendment.
- Resume construction.
- Hiring-manager optimization.
- Aspirational capability claims.
- Unsupported capability claims.
- Skill keyword stuffing.
- Capability conclusions without evidence traceability.

AUTHORITY BOUNDARIES — MAY:

- Analyze MEL evidence.
- Analyze CPIL conclusions.
- Identify recurring demonstrated capabilities.
- Create capability definitions.
- Create evidence mappings.
- Define capability relationships.
- Record confidence and evidence boundaries.

AUTHORITY BOUNDARIES — MAY NOT:

- Alter MEL.
- Alter CPIL.
- Create resumes.
- Optimize for applications.
- Invent evidence.
- Treat assumptions as capabilities.
- Convert capabilities into identity statements.

CURRENT AUTHORITATIVE STATE:

The Master Employment Library (MEL) exists as the authoritative factual record.

The Canonical Professional Identity Layer (CPIL) exists as the authoritative interpretation of recurring professional patterns.

The next artifact to be constructed is the Canonical Capability Architecture (CCA).

CURRENT DESCRIPTIVE CONTEXT:

The architecture intentionally separates:

1. Facts (MEL)
2. Identity Interpretation (CPIL)
3. Capability Derivation (CCA)
4. Resume Generation (RGF)

This separation prevents capability identification from contaminating factual records and prevents resume objectives from influencing capability conclusions.

OPEN AMBIGUITIES:

- Final capability qualification criteria.
- Required evidence threshold for capability inclusion.
- Confidence methodology.
- Capability hierarchy structure.

DRIFT RISKS:

- Confusing skills with capabilities.
- Confusing identity patterns with capabilities.
- Resume-oriented thinking.
- Hiring optimization.
- Capability inflation.
- Unsupported generalization.
- Capability conclusions based on single-job evidence.

NEXT VALID ACTION:

Review MEL and CPIL together.

Identify capabilities that are repeatedly demonstrated across multiple evidence sources.

Create evidence-backed capability definitions and traceability mappings.

Required outputs:

1. Capability Identification Rules
2. Capability Inclusion Criteria
3. Canonical Capability Definitions
4. Capability Evidence Mapping
5. Capability Relationship Model
6. Capability Boundary Conditions

REPOSITORY PATH, IF APPLICABLE:
NOT APPLICABLE

REPOSITORY SNAPSHOT, IF APPLICABLE:
NOT APPLICABLE

FULL-FILE POLICY:
NOT APPLICABLE

HAND-OFF TYPE:
CONTINUATION

ADDITIONAL CCA RULES

INPUTS:

- Authoritative Master Employment Library (MEL)
- Authoritative Canonical Professional Identity Layer (CPIL)

PRIMARY QUESTION:

What capabilities are repeatedly demonstrated by the evidence?

NOT:

What skills were listed?

NOT:

What should appear on a resume?

NOT:

What capabilities would be desirable?

EVIDENCE RULE:

Every capability must be traceable to evidence contained within MEL and consistent with CPIL conclusions.

TRACEABILITY RULE:

Each capability must identify:

- Supporting MEL evidence
- Supporting CPIL patterns
- Known boundaries
- Known limitations

If evidence is insufficient:

Record UNKNOWN.

Do not infer.

Do not speculate.

Do not optimize.

CONTINUATION HAND-OFF COMPLETE — AWAITING NEXT CHAT
:::

This preserves the same artifact architecture:

**MEL → CPIL → CCA → Resume Generation Framework (RGF)**

with CCA serving as the authoritative capability layer between identity interpretation and resume generation.

## User

now please use the template for RGF

## Assistant

Using the same governance structure and artifact separation model, the **Resume Generation Framework (RGF)** hand-off would look like this. The structure is derived from the operating contract template you provided. fileciteturn2file0

:::writing{variant="document" id="51843"}
RESUME GENERATION FRAMEWORK (RGF)
CONTINUATION HAND-OFF

PROJECT NAME:
Professional Artifact Architecture

SUBSYSTEM NAME:
Resume Generation Framework (RGF)

CHAT TYPE:
FIRST CHAT IN SUBSYSTEM

PHASE:
DESIGN

PROJECT CHARTER:
Establish a layered professional artifact architecture in which each artifact has a single responsibility and serves as an authoritative input for subsequent artifacts.

MISSION STATEMENT:
Define how resumes are generated from authoritative professional artifacts while preserving evidence traceability, identity consistency, and capability integrity.

GOVERNANCE STATUS:
IN PROGRESS

IMMUTABLE DECISIONS:

- MEL is the authoritative factual employment record.
- CPIL is the authoritative professional identity interpretation.
- CCA is the authoritative capability architecture.
- RGF is derived from MEL, CPIL, and CCA.
- RGF does not replace MEL.
- RGF does not replace CPIL.
- RGF does not replace CCA.
- Resume generation must remain traceable to authoritative artifacts.
- Multiple resumes may be generated from the same authoritative sources.
- Resume variants must not modify authoritative source artifacts.

EXPLICITLY FORBIDDEN CHANGES:

- Modifying MEL facts during resume generation.
- Modifying CPIL conclusions during resume generation.
- Modifying CCA capabilities during resume generation.
- Inventing employment history.
- Inventing capabilities.
- Inventing achievements.
- Creating unsupported claims.
- Altering evidence to improve hiring outcomes.
- Treating resume content as authoritative source material.

AUTHORITY BOUNDARIES — MAY:

- Define resume generation rules.
- Define resume assembly methodology.
- Define traceability requirements.
- Define tailoring mechanisms.
- Define artifact-to-resume mapping rules.
- Define resume validation criteria.
- Produce resume templates and structures.

AUTHORITY BOUNDARIES — MAY NOT:

- Alter MEL.
- Alter CPIL.
- Alter CCA.
- Invent evidence.
- Invent qualifications.
- Treat generated resumes as authoritative artifacts.
- Override source governance.

CURRENT AUTHORITATIVE STATE:

The Master Employment Library (MEL) exists as the authoritative factual record.

The Canonical Professional Identity Layer (CPIL) exists as the authoritative professional identity interpretation.

The Canonical Capability Architecture (CCA) exists as the authoritative capability framework.

The next artifact to be constructed is the Resume Generation Framework (RGF).

CURRENT DESCRIPTIVE CONTEXT:

The architecture intentionally separates:

1. Facts (MEL)
2. Identity Interpretation (CPIL)
3. Capability Architecture (CCA)
4. Resume Generation (RGF)

This separation prevents resume optimization from contaminating factual records, identity interpretation, or capability derivation.

OPEN AMBIGUITIES:

- Resume tailoring methodology.
- Resume variant taxonomy.
- Capability prioritization methodology.
- Evidence presentation rules.
- Validation requirements for generated resumes.

DRIFT RISKS:

- Resume content becoming authoritative.
- Hiring optimization overriding evidence.
- Capability inflation.
- Identity distortion.
- Unsupported claims.
- Resume-specific language influencing source artifacts.
- Conflating resume outputs with governance artifacts.

NEXT VALID ACTION:

Define the framework used to generate resumes from MEL, CPIL, and CCA.

Required outputs:

1. Resume Generation Principles
2. Source Artifact Mapping Rules
3. Resume Assembly Methodology
4. Tailoring and Adaptation Rules
5. Evidence Preservation Requirements
6. Resume Validation Rules
7. Resume Variant Framework

REPOSITORY PATH, IF APPLICABLE:
NOT APPLICABLE

REPOSITORY SNAPSHOT, IF APPLICABLE:
NOT APPLICABLE

FULL-FILE POLICY:
NOT APPLICABLE

HAND-OFF TYPE:
CONTINUATION

ADDITIONAL RGF RULES

INPUTS:

- Authoritative Master Employment Library (MEL)
- Authoritative Canonical Professional Identity Layer (CPIL)
- Authoritative Canonical Capability Architecture (CCA)

PRIMARY QUESTION:

How should resumes be generated from authoritative professional artifacts?

NOT:

What facts should be changed?

NOT:

What capabilities should be invented?

NOT:

What narrative would sound most impressive?

TRACEABILITY RULE:

Every resume statement must be traceable to one or more authoritative artifacts.

PRESERVATION RULE:

Resume generation may reorganize information.

Resume generation may summarize information.

Resume generation may prioritize information.

Resume generation may not alter authoritative information.

SOURCE HIERARCHY:

1. MEL (Facts)
2. CPIL (Identity)
3. CCA (Capabilities)
4. Generated Resume

Generated resumes are derivative artifacts and never become authoritative sources.

If evidence is insufficient:

Record UNKNOWN.

Do not infer.

Do not speculate.

Do not optimize beyond available evidence.

CONTINUATION HAND-OFF COMPLETE — AWAITING NEXT CHAT
:::

This completes the initial four-artifact chain:

**MEL → CPIL → CCA → RGF**

At that point, resumes become generated outputs, while MEL, CPIL, and CCA remain the authoritative sources from which they are derived.

## User

I'm trying to make sure I understand the process. so once this is done, I should be able to open a new chat, hand it MEL, CPIL, and CCA and it can make a tailored resume to the posting?

## Assistant

Yes. In fact, that's the entire reason this architecture is valuable.

Right now, most people do:

**Work History → Resume**

which forces every new resume to re-answer all the same questions:

- Who am I professionally?
- What am I good at?
- What experiences matter?
- What should be emphasized?
- What should be omitted?

Every resume becomes a fresh interpretation exercise.

Your architecture separates those questions into authoritative layers:

```
MEL
↓
CPIL
↓
CCA
↓
Resume
```

Where:

### MEL

Answers:

> What happened?

Authoritative facts.

### CPIL

Answers:

> What recurring professional patterns explain the history?

Authoritative identity interpretation.

### CCA

Answers:

> What capabilities are repeatedly demonstrated?

Authoritative capability architecture.

### Resume

Answers:

> Which facts, identity elements, and capabilities are most relevant to this specific opportunity?

Derivative artifact.

---

So once MEL, CPIL, and CCA are complete, a future resume chat becomes much simpler.

You could start a new chat with:

```
Inputs:

MEL
CPIL
CCA

Target Posting:
[paste posting]

Mission:

Generate a tailored resume.

Rules:

Do not modify MEL.
Do not modify CPIL.
Do not modify CCA.

Resume must be traceable to source artifacts.
Resume may prioritize and reorganize information.
Resume may not invent facts, capabilities, or experience.
```

Then the model's job is no longer:

> Figure out who Blaine is.

That work is already done.

Its job becomes:

> Given authoritative facts, identity, and capabilities, create the best representation for this opportunity.

---

The really important consequence is this:

If you discover a mistake later, you fix it **once**.

Example:

```
MEL corrected
↓
CPIL updated if necessary
↓
CCA updated if necessary
↓
Every future resume improves automatically
```

Instead of fixing the same issue in twenty different resumes.

---

There is also a second-order benefit.

Right now, when you ask a model for a resume, it tends to drift toward:

- marketing language
- hiring optimization
- keyword stuffing
- capability inflation
- invented narratives

Because it has no authoritative source structure.

With MEL + CPIL + CCA already established, the resume generation step becomes constrained.

The model isn't deciding who you are.

It's selecting from already-governed artifacts.

That is a much smaller and safer problem.

So yes—the intended end state is:

**New Chat + MEL + CPIL + CCA + Job Posting = Tailored Resume**

without having to reconstruct your professional history, professional identity, or capability architecture every single time.

## User

I'm ready for the RGF hand-off

## Assistant

:::writing{variant="document" id="62418"}
RESUME GENERATION FRAMEWORK (RGF)
CONTINUATION HAND-OFF

PROJECT NAME:
Professional Artifact Architecture

SUBSYSTEM NAME:
Resume Generation Framework (RGF)

CHAT TYPE:
FIRST CHAT IN SUBSYSTEM

PHASE:
DESIGN

PROJECT CHARTER:
Establish a layered professional artifact architecture in which each artifact has a single responsibility and serves as an authoritative input for subsequent artifacts.

MISSION STATEMENT:
Define how resumes are generated from authoritative professional artifacts while preserving evidence traceability, identity consistency, and capability integrity.

GOVERNANCE STATUS:
IN PROGRESS

IMMUTABLE DECISIONS:

- MEL is the authoritative factual employment record.
- CPIL is the authoritative professional identity interpretation.
- CCA is the authoritative capability architecture.
- RGF is derived from MEL, CPIL, and CCA.
- RGF does not replace MEL.
- RGF does not replace CPIL.
- RGF does not replace CCA.
- Resume generation must remain traceable to authoritative artifacts.
- Multiple resumes may be generated from the same authoritative sources.
- Resume variants must not modify authoritative source artifacts.
- Generated resumes are derivative artifacts.
- Generated resumes never become authoritative sources.

EXPLICITLY FORBIDDEN CHANGES:

- Modifying MEL facts during resume generation.
- Modifying CPIL conclusions during resume generation.
- Modifying CCA capabilities during resume generation.
- Inventing employment history.
- Inventing capabilities.
- Inventing achievements.
- Inventing responsibilities.
- Inventing education.
- Inventing certifications.
- Creating unsupported claims.
- Altering evidence to improve hiring outcomes.
- Treating generated resumes as authoritative artifacts.

AUTHORITY BOUNDARIES — MAY:

- Define resume generation methodology.
- Define source-to-resume mapping rules.
- Define tailoring methodology.
- Define resume validation requirements.
- Define resume variant structures.
- Define prioritization rules.
- Define presentation rules.
- Generate resumes from authoritative artifacts.

AUTHORITY BOUNDARIES — MAY NOT:

- Alter MEL.
- Alter CPIL.
- Alter CCA.
- Invent evidence.
- Invent qualifications.
- Invent accomplishments.
- Override authoritative artifacts.
- Convert generated resumes into authoritative artifacts.

CURRENT AUTHORITATIVE STATE:

The Master Employment Library (MEL) is the authoritative factual employment record.

The Canonical Professional Identity Layer (CPIL) is the authoritative professional identity interpretation.

The Canonical Capability Architecture (CCA) is the authoritative capability architecture.

The Resume Generation Framework (RGF) has not yet been designed.

CURRENT DESCRIPTIVE CONTEXT:

The professional artifact architecture intentionally separates:

1. Facts (MEL)
2. Identity (CPIL)
3. Capabilities (CCA)
4. Resume Generation (RGF)

This separation prevents hiring optimization from contaminating factual records, identity interpretation, and capability architecture.

The purpose of RGF is not to determine who the professional is.

The purpose of RGF is to determine how authoritative artifacts are transformed into resume artifacts.

OPEN AMBIGUITIES:

- Resume variant taxonomy.
- Resume tailoring methodology.
- Capability prioritization methodology.
- Resume validation methodology.
- Resume assembly workflow.
- Target-posting integration methodology.

DRIFT RISKS:

- Resume outputs becoming de facto source artifacts.
- Hiring optimization overriding evidence.
- Capability inflation.
- Identity distortion.
- Unsupported claims.
- Tailoring becoming fabrication.
- Resume-specific language influencing authoritative artifacts.

NEXT VALID ACTION:

Define the Resume Generation Framework.

Required outputs:

1. Resume Generation Principles
2. Artifact Input Requirements
3. Source-to-Resume Mapping Rules
4. Resume Assembly Methodology
5. Resume Tailoring Methodology
6. Resume Validation Requirements
7. Resume Variant Framework
8. Resume Governance Rules

REPOSITORY PATH, IF APPLICABLE:
NOT APPLICABLE

REPOSITORY SNAPSHOT, IF APPLICABLE:
NOT APPLICABLE

FULL-FILE POLICY:
NOT APPLICABLE

HAND-OFF TYPE:
CONTINUATION

ADDITIONAL RGF RULES

AUTHORITATIVE INPUTS:

- Master Employment Library (MEL)
- Canonical Professional Identity Layer (CPIL)
- Canonical Capability Architecture (CCA)

PRIMARY QUESTION:

How should resumes be generated from authoritative professional artifacts?

NOT:

What facts should be changed?

NOT:

What capabilities should be added?

NOT:

What narrative sounds most impressive?

NOT:

What would maximize hiring outcomes regardless of evidence?

TRACEABILITY RULE:

Every resume statement must be traceable to one or more authoritative artifacts.

SOURCE HIERARCHY:

1. MEL
2. CPIL
3. CCA
4. Generated Resume

Resume artifacts may derive from authoritative artifacts.

Authoritative artifacts may never derive from resume artifacts.

PRESERVATION RULE:

Resume generation may:

- Reorganize information.
- Prioritize information.
- Summarize information.
- Omit non-relevant information.

Resume generation may not:

- Alter information.
- Invent information.
- Contradict authoritative artifacts.

EVIDENCE RULE:

If evidence does not exist:

Record UNKNOWN.

Do not infer.

Do not speculate.

Do not fabricate.

CONTINUATION HAND-OFF COMPLETE — AWAITING NEXT CHAT
:::

This hand-off is ready to be pasted into the new RGF chat as the starting governance artifact.

## User

what is the best way to do this, give the hand-off first, then provide the other 3?

## Assistant

Yes. For the architecture you've built, I would do it in this order:

### 1. Paste the RGF Hand-Off First

The hand-off establishes:

- Mission
- Scope
- Authority boundaries
- Inputs
- Forbidden actions
- Current state
- Next valid action

This tells the new chat **what it is allowed to do** before it sees any source material.

Think of it as loading the governance layer first.

---

### 2. Paste MEL Second

This establishes:

> What happened?

The factual record.

The RGF chat should know the facts before it sees identity or capabilities.

---

### 3. Paste CPIL Third

This establishes:

> What recurring patterns explain the history?

Now the chat understands the professional identity interpretation that was derived from MEL.

---

### 4. Paste CCA Fourth

This establishes:

> What capabilities are repeatedly demonstrated?

Now the chat understands the capability architecture.

---

### 5. Give the First Design Instruction

Something simple like:

```text
The attached artifacts are authoritative.

Do not modify MEL.
Do not modify CPIL.
Do not modify CCA.

Your task is to design the Resume Generation Framework (RGF).

Follow the governance rules contained within the hand-off.

Start with the first required output only.

Do not advance beyond one design step at a time.
```

---

The reason I would not reverse the order is that if you paste MEL/CPIL/CCA first, the model starts forming opinions before it knows the governance boundaries.

Your architecture is specifically designed to prevent that.

So the ideal load order is:

```text
1. RGF Hand-Off
2. MEL
3. CPIL
4. CCA
5. Instruction
```

That mirrors the authority hierarchy you've been building:

```text
Governance
    ↓
Facts
    ↓
Identity
    ↓
Capabilities
    ↓
Resume Framework
```

That is the cleanest way to initialize the RGF chat and minimize drift.
