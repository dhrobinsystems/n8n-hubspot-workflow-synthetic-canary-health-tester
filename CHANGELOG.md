# Changelog

All notable changes to `n8n-hubspot-workflow-synthetic-canary-health-tester` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-28

### Added
- Initial release of `n8n-hubspot-workflow-synthetic-canary-health-tester`.
- Daily schedule, manual, and webhook triggers with `zzz_TEST_` isolated canary contact creation.
- Verification polling for expected contact property mutations and associated SLA task creation within a 60-second window.
- Assertion evaluation (`PASS` / `FAIL`), Markdown health report output, and batched cleanup purge of synthetic test records.
- Repository files (`README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).