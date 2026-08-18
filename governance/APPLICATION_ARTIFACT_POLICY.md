# Application Artifact Policy

## Scope

This policy governs opportunity-specific material under `applications/`. It preserves traceability from source opportunity information through CKF-based analysis and presentation without creating a competing career-knowledge authority.

## Workspace identity

Each opportunity uses a stable application ID and one workspace. A recommended directory name is `YYYYMMDD-employer-role-slug`; the stable ID recorded inside the application record controls if a directory is renamed.

Every workspace must contain an application record based on `applications/templates/application_record.template.md`. The record identifies the employer, role, source, capture date, source job-description path, governing CKF versions, analysis and output paths, submission and follow-up state, decisions, evidence, and provenance.

## Artifact roles

- Source material records what the employer or opportunity source stated and when it was captured.
- Fit analysis compares source requirements with governed MEL, CPIL, and CCA authority and must preserve gaps, limits, and uncertainty.
- Resume variants, cover letters, summaries, and interview materials are downstream presentation artifacts governed by RGF rules.
- Submission and follow-up records describe events that actually occurred; drafts and plans must not be recorded as completed actions.

## Authority and corrections

Job-specific artifacts may select, organize, and phrase upstream-authorized information for an opportunity. They may not silently revise experience, Capability Knowledge, assessment, or presentation policy.

- New or corrected experience routes to the MEL.
- New Capability Knowledge routes to the CPIL after MEL support exists.
- New interpretation or transferability assessment routes to the CCA.
- Presentation changes remain in the RGF or opportunity artifact.

Until an upstream update is governed and versioned, dependent application claims must be omitted, qualified, or marked unresolved.

## Provenance and truthfulness

Do not invent employers, titles, dates, credentials, responsibilities, achievements, metrics, tools, capabilities, outcomes, application events, or contacts. Every substantive claim must be traceable to governing upstream records. Preserve source capture metadata and distinguish quoted source language from analysis.

## Repository privacy and safety

The repository is private and authorized to contain personal, career, and application content. That authorization does not permit credentials, tokens, private keys, environment secrets, raw transcripts, hidden tool state, or unrelated third-party disclosure. Store only material needed for governed career and application work.

## Lifecycle and retention

Active work remains under `applications/active/`. Closed, withdrawn, rejected, accepted, or otherwise completed work moves to `applications/archive/` without erasing the record. Preserve final status, decision dates, submission evidence when applicable, and any unresolved provenance limitations.
