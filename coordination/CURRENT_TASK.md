# Current Governed Task

- Protocol: GACP
- Operation: `career-applications-backend-bootstrap-corrected-20260818`
- Status: authorized bootstrap pending Codex execution
- Target repository: `blainesmith33/career-knowledge-framework`
- Target working branch: `agent/applications-governance-bootstrap-20260818`
- Target framework baseline: `a8f0cfc0df5902364e53c73ead0240ae75e69001`
- GACP repository: `blainesmith33/governed_artifact_continuity_protocol`
- GACP handoff branch: `gacp/career-applications-backend-bootstrap-corrected-20260818`
- Authoritative handoff commit: `2c5d361a9f9cfad3d2cd053bd2a5d2a6c909b3ef`
- Handoff path: `handoffs/chatgpt/2026-08-18/Career_Applications_Backend_Bootstrap_Authorization_2026-08-18.json`
- Operation manifest: `operations/2026-08-18/career-applications-backend-bootstrap-corrected.json`

Codex must retrieve the exact handoff and corrected operation manifest from Git, verify their integrity, read all required GACP and CKF governance, and execute only the authorized bootstrap scope.

The previous manifest on `gacp/career-applications-backend-bootstrap-20260818` is invalid and superseded. It must not be executed.

No merge to CKF `main` or GACP `main` is authorized. Stop after publishing the scoped CKF working-branch changes and the required durable GACP result.
