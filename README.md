# Career Knowledge Framework (CKF)

> A governed framework for transforming human experience into structured, authoritative career knowledge.

## Overview

The Career Knowledge Framework (CKF) is an open methodology for organizing professional experience into reusable, traceable, governed artifacts.

Rather than treating resumes, cover letters, LinkedIn profiles, and career assessments as independent documents, CKF establishes distributed authority across governed artifacts from which downstream career artifacts can be generated.

The framework emphasizes:

- Evidence-supported documentation
- Traceability
- Capability mapping
- Governance
- Version control
- Reusable career artifacts

---

# The Problem

Most career information exists as disconnected documents.

- Resumes
- Cover letters
- LinkedIn profiles
- Job applications
- Portfolios
- Personal websites

Each document is maintained independently, causing information to become inconsistent over time.

CKF approaches the problem differently.

Instead of maintaining multiple versions of the same information, it maintains one authoritative knowledge base from which all other career artifacts are derived.

---

# Framework Architecture

```text
Experience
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
Targeted Career Artifacts
```

Every artifact has a specific purpose.

Each artifact is derived from governed upstream authority rather than maintained independently.

---

# Core Artifacts

## Master Experience Ledger (MEL)

The authoritative record of professional experience, education, structured development, independent research, and supplemental capability development.

The MEL answers:

> *Where did these capabilities originate?*

---

## Capability Pattern & Insight Ledger (CPIL)

Transforms experiences into Capability Knowledge: capability patterns, capability insights, and capability records.

The CPIL answers:

> *What capabilities have been demonstrated?*

---

## Career Capability Assessment (CCA)

Interprets and assesses Capability Knowledge for transferability, strengths, limits, and career alignment.

The CCA answers:

> *What does this body of experience demonstrate?*

---

## Resume Generation Framework (RGF)

Transforms governed upstream knowledge into presentation-specific career artifacts.

The RGF answers:

> *How should this experience be presented for a specific opportunity?*

---

# Guiding Principles

- Distributed authority across governed artifacts
- Evidence over memory whenever possible
- Version-controlled artifacts
- Traceable capability development
- Separation of evidence from interpretation
- Reusable downstream outputs
- Continuous refinement as better evidence becomes available

---

# Repository Goals

- Document the CKF methodology
- Develop reusable templates
- Establish governance standards
- Build tooling to support artifact generation
- Demonstrate the framework through a complete reference implementation

---

# Governed Personal and Application Work

This repository also provides private, governed locations for applying CKF without changing the framework specifications:

- `personal/authoritative/` — governed personal MEL, CPIL, CCA, RGF, evidence indexes, and approved successors.
- `applications/active/` — in-progress opportunity records, source job descriptions, analysis, presentation variants, and submission or follow-up state.
- `applications/archive/` — completed opportunity workspaces retained with their history.
- `coordination/` — current governed task and exact GACP retrieval receipts.
- `governance/` — application-specific workflow and artifact policy.
- `evidence/` — bounded execution and validation evidence.

Personal instances and application outputs are downstream uses of CKF. They do not redefine the framework or silently update the MEL, CPIL, CCA, or RGF authority chain.

See `applications/README.md` before starting opportunity work and `personal/README.md` before adding authoritative personal artifacts.

---

# Current Status

The framework is actively under development.

Documentation, governance, artifact templates, and tooling will continue to evolve as the methodology matures.

---

# License

License to be determined.
