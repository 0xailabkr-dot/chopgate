# Changelog

Notable changes to this repository. Dates are in Korea Standard Time.

## Unreleased

### Documentation

- README reordered for first-time readers: status, the problem, what the gate does, where to start, and a short list of known limits now come first. No claim was added; the measured limits moved under "Limitations" unchanged.
- The hackathon track checklist moved from the README to HACKATHON.md.
- Added CHANGELOG.md, ROADMAP.md, SECURITY.md and CONTRIBUTING.md.

## 0.1.0 - 2026-11-15

First public snapshot, submitted to the NEAR hackathon (Security and Agents tracks).

- Gate contract (`src/`): owner-signed mandates, on-chain refusals that pay 0 with a reason code, holds above a review amount, owner approval bound to the request hash, and a mandate freeze after repeated refusals.
- Factory (`factory/`): creates a gate with 0 access keys.
- Agent module and MCP server (`agent/`): the agent holds one function-call key for one method.
- Hosted demo (`site/`): Proof, Try, Console, Tour and Agent pages.
- Testnet evidence: runs A to G (`docs/RUNS.md`, `docs/DETAILS.md`).
- Local check: `./check.sh` ends with `CHECK: ALL OK`.
