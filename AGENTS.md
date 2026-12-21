# Agent Guidelines

## Engineering Workflow

Follow the end-to-end flow from initiative to merged PR in [`docs/agents/workflow.md`](docs/agents/workflow.md) before planning, speccing, ticketing, or implementing work.

## Issue Tracker & Dependencies

Read [`docs/agents/issue-tracker.md`](docs/agents/issue-tracker.md) when creating, reading, querying, or linking specs, tickets, sub-issues, and native GitHub `blocked_by` dependencies via `gh`.

## Repository Labels

Consult [`docs/agents/triage-labels.md`](docs/agents/triage-labels.md) for canonical triage and workflow labels.

## Domain Architecture & Coding Standards

Consult [`GLOSSARY.md`](GLOSSARY.md) for canonical vocabulary and [`CODING_STANDARDS.md`](CODING_STANDARDS.md) for active ADRs (`docs/adr/`) and cross-boundary rules. See [`docs/agents/domain.md`](docs/agents/domain.md) for domain documentation conventions.

## Quality Gate & Local Verification

Run `npm run check` before opening a PR; `.githooks/pre-commit` enforces it automatically on commit (using a fast check — `lint:md`, `format:check`, `audit:artifacts` — when only `*.md` files are staged). Commit subjects must follow Conventional Commits and record session provenance: `Antigravity-Session-ID: <session-uuid>`, or a `Claude-Session-ID:` / `External-Session-ID:` trailer from another harness (`.githooks/commit-msg` enforces this). The test suite automatically verifies client UI, Apps Script VM mocks, and Cloud Firestore security rules (via the fast in-memory AST runner [`test/helpers/rules-mock-runner.ts`](test/helpers/rules-mock-runner.ts), requiring no external Java/Docker dependencies). To verify the full `.github/workflows/ci.yml` pipeline locally in Docker, run `bash scripts/act/install-act.sh` (if `act` is missing) and `bash scripts/act/run-act.sh "push -j check"`. Pre-merge status checks in [`.github/workflows/verify-telemetry.yml`](.github/workflows/verify-telemetry.yml) require verified session spend telemetry receipts and fresh skill receipts per [`.github/required-skills.json`](.github/required-skills.json). For live Firestore emulator testing on port 8088, use `firebase emulators:start --only firestore`.
