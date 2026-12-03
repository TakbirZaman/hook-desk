# HookDesk — Commercial Release Readiness

Last reviewed: 2026-12-03

## Verified from repository documentation

HookDesk is a Python 3.11+ FastAPI webhook gateway. Its documented design accepts HMAC-signed inbound events, persists them in SQLite, deduplicates event IDs, and forwards asynchronously with retries, exponential backoff, and a dead-letter queue. The documented limitation is a single-process worker with SQLite; multi-replica deployment requires a PostgreSQL-backed store with row locking.

The CI workflow defines locked dependency installation, Ruff format/lint, strict mypy, and pytest coverage checks. This review inspected repository files only; CI was not executed during this review.

## Buyer-facing product boundaries

- Single-process worker and SQLite are intended for a single instance.
- Delivery is at-least-once; receiving systems must tolerate duplicates and use event IDs for idempotency.
- If `HOOKDESK_FORWARD_URL` is unset, the documented behavior is log-only mode.
- Admin endpoints require a bearer token; inbound webhook endpoints require the documented HMAC headers.
- Multi-replica PostgreSQL operation is not included in the current documented implementation.

## Release checklist

- [ ] Re-run CI on the exact release commit: `uv sync --locked`, Ruff format/lint, `mypy src tests`, and `pytest --cov=hookdesk --cov-branch`.
- [ ] Test clean installation from the source archive using Python 3.11+ and uv.
- [ ] Verify required secrets are generated uniquely and never included in the archive.
- [ ] Test Docker startup with a persistent volume and confirm database durability across container restarts.
- [ ] Exercise valid/invalid HMAC signatures, stale timestamps, duplicate IDs, retryable and permanent target failures, worker restart recovery, and dead-letter retry.
- [ ] Verify target URL configuration and document safe network/egress controls for customer deployments.
- [ ] Include an example sender, API reference, configuration reference, operations guide, and known limitations.
- [ ] Record release commit SHA, package checksum, and test evidence.

## Publication status

**READY FOR TECHNICAL PACKAGING REVIEW; NOT YET APPROVED FOR PUBLICATION.** The codebase has a documented CI workflow and explicit operating limits, but this review did not execute CI or a clean buyer installation.

No marketplace submission or deployment has been performed.
