# CKF agent governance

## Authority

This repository is the substantive source of truth for the Career Knowledge Framework (CKF), personal career-knowledge instances, and governed application artifacts. GACP is the continuity and authorization backend for cross-agent work; it does not replace CKF artifact authority.

The CKF authority chain is:

`MEL -> CPIL -> CCA -> RGF -> downstream career artifacts`

The MEL governs experience, the CPIL governs Capability Knowledge, the CCA governs interpretation and assessment, and the RGF governs presentation transformation. Application artifacts are downstream and must not silently revise upstream authority.

## Mandatory bootstrap

Before substantive work, an agent must:

1. Read `README.md`, `GETTING_STARTED.md`, the CKF charter, governance rules, methodology, artifact relationships, and the applicable framework specifications.
2. Read `coordination/CURRENT_TASK.md` and `coordination/PROMPT_RECEIPT.json` when present.
3. Retrieve and verify any GACP handoff named by the current task before relying on it.
4. Verify repository identity, branch, upstream, worktree, index, and allowed paths.
5. Stop on missing authority, ambiguous scope, unexpected changes, failed integrity checks, or required changes outside the authorized paths.

## Applications boundary

- `personal/authoritative/` holds governed personal MEL, CPIL, CCA, RGF, evidence indexes, and approved successors.
- `applications/active/` holds in-progress opportunity workspaces.
- `applications/archive/` holds closed, withdrawn, rejected, accepted, or otherwise completed workspaces without erasing history.
- Job descriptions and employer material are source context, not CKF authority.
- Fit analysis and presentation artifacts must cite the governing upstream artifact versions and preserve material limits.
- New experience belongs in the MEL, new Capability Knowledge in the CPIL, new interpretation in the CCA, and presentation changes in the RGF or downstream artifact.
- No agent may invent facts, capabilities, credentials, metrics, dates, outcomes, or application status.

## GACP continuity

Substantive cross-agent instructions and results must be represented by governed Git artifacts. Keep `coordination/CURRENT_TASK.md`, prompt receipts, evidence, and application records concise and reconstructable. Never publish credentials, private keys, raw transcripts, environment secrets, or hidden tool state.

## Change discipline

Preserve unrelated work. Modify only authorized paths, validate JSON and Markdown, run `git diff --check`, inspect the complete diff, and stop at every declared owner gate. Do not merge, force-push, rewrite history, delete branches, submit applications, send messages, or contact third parties without explicit authority.
