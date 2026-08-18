# GACP Applications Workflow

## Purpose

This workflow connects GACP authorization and continuity to CKF-governed application work. GACP identifies who authorized the work, its scope, branch, paths, validation, and next gate. CKF remains authoritative for career knowledge and application artifacts.

## Authority boundary

- GACP owns cross-agent authorization, handoffs, prompt receipts, exceptions, results, and continuation state.
- CKF owns the MEL, CPIL, CCA, RGF, personal instances, application sources, analyses, drafts, deliverables, and history.
- Application work consumes the CKF chain; it never becomes upstream authority merely because it contains persuasive or job-specific language.

## Governed workflow

1. Retrieve the exact GACP handoff and manifest named by `coordination/CURRENT_TASK.md`.
2. Verify the GACP branch, commit, paths, byte counts, hashes, authorization, destination branch, and allowed paths.
3. Record retrieval in `coordination/PROMPT_RECEIPT.json` without copying the full handoff.
4. Verify the CKF repository, branch, upstream, worktree, index, and governing documents.
5. Assign a stable application ID and create one workspace under `applications/active/`.
6. Preserve the source opportunity material and its capture provenance.
7. Record the exact MEL, CPIL, CCA, and RGF versions governing the work.
8. Perform fit analysis using only traceable upstream authority. Route gaps or corrections upstream; do not patch them into application prose.
9. Create presentation artifacts and record their paths, status, decisions, and provenance in the application record.
10. Validate the scoped change, publish only when authorized, and record the durable result through GACP.
11. Move the complete workspace to `applications/archive/` when the opportunity is closed, preserving its history and final state.

## State transitions

Suggested application states are `captured`, `analyzing`, `drafting`, `ready-for-owner-review`, `approved-for-submission`, `submitted`, `follow-up`, and `closed`. A state is recorded only after the corresponding event occurs. Repository work alone never authorizes submission or external contact.

## Stop conditions

Stop when authorization, provenance, upstream artifact versions, repository state, or material facts cannot be verified; when scope would expand; when an unexpected path must change; when validation fails; or when the next step requires submission, communication, merge, destructive action, or another owner gate.
