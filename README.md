# skills-framework-infra

Platform infrastructure for the skills delivery pipeline.

This repository contains the governance gate scripts used by delivery repositories.
Gate scripts are downloaded, checksum-validated, and executed in CI — delivery agents
have no write access here, ensuring the governance gate cannot be weakened through a
normal delivery PR.

## Contents

- `scripts/run-assurance-gate.js` — Assurance gate runner (story p1.3)

## Security model

- Delivery CI identity: read-only access (no push, no create-branch, no delete)
- Gate version is pinned by full commit SHA in the delivery repo's CI workflow
- SHA-256 checksum of the gate script is committed in the delivery repo and
  validated before gate execution (story p3.3)
