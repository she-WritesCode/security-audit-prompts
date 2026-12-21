# Pre-Launch Backend Audit Prompt

Run this prompt against the backend before a launch or a major release. It is the backend-only counterpart to [app-audit.md](app-audit.md), with the UI and accessibility sections replaced by API, data, queue and operations checks.

---

Perform a comprehensive audit of the backend, covering security, data integrity, concurrency, reliability, and operational readiness. The security review must cover every category of the **OWASP Top 10:2025** (see the mapping table at the end), and each security finding must be tagged with its OWASP category.

Review the codebase, architecture, request lifecycle, controllers, services, guards, interceptors, DTOs and validation, database models and migrations, transactions, background jobs and queues, scheduled tasks, webhooks, third-party integrations, configuration, and logging. Trace important flows end-to-end, from the entry point (HTTP, webhook, queue, cron, or any other channel such as USSD or SMS) through to the database and every external side effect, rather than reviewing files in isolation.

## How to run this prompt

- **Do not run it as one giant pass.** The prompt is long, and a single pass produces a shallow, skimmed list. Run it one section at a time (or give each section to a separate agent), then merge the results, remove duplicates, and rank them.
- **Run real tools and attach their output as evidence.** Reading code alone is weak evidence. Examples: a dependency audit (`npm audit` or the equivalent), a secret scanner such as gitleaks or trufflehog (include git history), a static analyser such as semgrep, a script or load tool (k6, parallel `curl`) to replay the same request concurrently, `EXPLAIN` on slow or hot queries, and a TLS and header check on the deployed API. Only test systems you own or are authorised to test.
- **Say what needs a running app.** Concurrency and double-spend behaviour, idempotency, rate limits, lock contention, query performance, and webhook handling cannot be proven by reading code. They need the service running against a test database and test provider keys. If you could not run the app, mark those findings **Needs Verification** and list them under "Not reviewed".
- **State your assumptions.** If you lack access to something (production configuration, provider dashboards, real data), say so, state the assumption you made, and mark any affected finding **Needs Verification**.
- **Verify before reporting.** Re-check every Critical and High finding by following the code path or reproducing it, then drop it or downgrade it if it does not hold. Merge duplicates. Keep Informational items brief.
- **This is not a penetration test.** An AI-assisted review finds a lot, but it cannot prove an application is secure. Use it to catch the common failures before launch, and still commission a human security review for anything holding money, health data, or large amounts of personal data.

> **Overlap note:** this file repeats the core security sections of the generic audit prompt so that it stands on its own. If you run both, merge duplicate findings.

## Step 0: Threat model first

Before reading code, list the realistic abuse cases for this system and keep them as a checklist to test every flow against: account takeover, SIM swap, synthetic or purchased identities and money-mule rings, double spend, webhook forgery or replay, insider and admin misuse, cross-user data access, and abuse of costly endpoints (SMS, identity checks, bank-account lookups). For each, note the assets at risk, the entry points, and which control is meant to stop it. Flag flows where no control exists. This is the check for OWASP A06 (Insecure Design): a missing control is a design flaw that code review alone will not reveal.

Then specifically investigate:

## Authentication and authorization

- Endpoints with missing or incorrect guards, including routes that are public by accident, and controllers where a guard was added to some handlers but not all.
- Server-side permission checks that rely on client-supplied roles, ids, or flags.
- Insecure direct object references: can user A read or change user B's account, order, payment, bank details, or document by changing an id?
- Cross-tenant and cross-role access, such as customer, staff, partner, tenant, and admin boundaries.
- Privilege escalation through mass assignment, role fields accepted in DTOs, or admin endpoints reachable with a customer token.
- Token and session handling: signing algorithm, secret strength and rotation, expiry, refresh, revocation on password or PIN change, and replay.
- OTP, PIN and password flows: brute-force limits, lockouts that can be bypassed by switching channel (web, mobile app, USSD or SMS, API), timing and enumeration differences, and reset flows that leak whether an account exists.
- Rate limiting on login, OTP send and verify, PIN entry, withdrawals, and any endpoint that costs money (SMS, identity checks, bank-account lookups).

## Input validation and injection

- DTOs without validation, `whitelist` and `forbidNonWhitelisted` not enforced, and validators that accept unexpected types, negative numbers, floats where integers are required, or huge values.
- SQL injection through raw queries, string-built `WHERE`, `ORDER BY`, `LIMIT` or `IN` lists, and unsafe interpolation in the ORM's raw-query escape hatch (for example `sequelize.query` or `$queryRaw`).
- NoSQL, command, template, header, log and CSV/formula injection where applicable.
- Unsafe file handling: upload type and size checks, content sniffing, path traversal in file names, public buckets, and signed URL lifetime.
- SSRF through user-supplied URLs, webhook callbacks, or image fetches. Insecure redirects.
- Pagination and filter parameters that allow unbounded queries.
- Validation done only at the controller: do services trust data that other entry points (queue, cron, another channel, admin) can also supply?

## Money, ledger and data integrity

- Floating-point money maths. Amounts must use integer minor units (kobo, cents) or a decimal type, with rounding defined once.
- Balances changed without a database transaction, or with the read and write in separate transactions.
- Missing row locks (`SELECT ... FOR UPDATE`) or optimistic version checks on balance, wallet and allocation updates, so two concurrent requests can both pass a balance check (double spend).
- Ledger entries that do not balance, can be edited or deleted, or can drift from the account totals they summarise.
- Partial failure: the external payout succeeds but the database commit fails, or the reverse. Is there a recorded pending state, a reconciliation job, and a safe way to retry?
- Fees, charges and commissions calculated in more than one place with different rounding.
- Negative, zero, and maximum amounts. Currency or unit mismatches. Overflow.
- Soft-delete, cascade, and orphan-row behaviour. Foreign keys and unique constraints that exist in the code's assumptions but not in the schema.

## Race conditions, concurrency and idempotency

- Non-idempotent endpoints: can a retry, a double tap, or a client timeout create a second payment, withdrawal, deposit, SMS, order, or commission?
- Idempotency keys: are they required on money-moving endpoints, stored with a unique constraint, and bound to the request payload and the user?
- Webhook handlers: signature verification, replay protection, handling of duplicate and out-of-order events, and safe re-processing of the same event id.
- Check-then-act sequences (`findOne` then `create`) without a unique index behind them. To test: fire the same request twice in parallel and compare the results.
- Transaction scope: work that should be inside one transaction but is not, and external calls (HTTP, SMS, email) made while a database transaction or lock is held.
- Deadlock risk from inconsistent lock ordering across services.
- Multiple app instances: in-memory counters, caches, locks, `setInterval` jobs and schedulers that assume a single process, and cron jobs that run on every instance.
- Event emitters and `afterCommit` hooks that fire before the commit or fire when the transaction rolls back.

## Queues, schedulers and background work

- Jobs that are not idempotent or not safe to retry, with no retry limit, backoff, or dead-letter handling.
- Poison messages that block a queue. Jobs with no timeout.
- Cron jobs with no distributed lock, no overlap protection, or that process unbounded batches.
- Lost work on deploy or crash: in-flight jobs, graceful shutdown, and drain behaviour.
- Priority and starvation problems between queues.
- Failures that are only logged and never alerted on.

## Third-party integrations

- Secrets and API keys in code, in git history, in logs, or in client-visible config.
- Missing timeouts, retries without backoff, and retry of non-idempotent calls.
- Assumptions about provider response shape, nullability, and field names, with no handling of unexpected or partial responses.
- Provider outage behaviour: does the user get a clear error, does money stay consistent, and does the system recover on its own?
- Webhook endpoints that are unauthenticated, accept any source, or trust the payload without confirming with the provider.
- Test or mock modes that can be switched on in production by configuration or header.

## API-specific risks (OWASP API Security Top 10:2023)

- **Broken object-level authorization:** every endpoint that takes an id must check that the caller owns or may access that object, not only that the caller is logged in.
- **Broken object property-level authorization:** responses that return fields the caller should not see, and requests that let the caller set fields they should not (role, balance, status, owner).
- **Broken function-level authorization:** admin or internal functions reachable by ordinary users through a guessed route or method.
- **Unrestricted resource consumption:** missing limits on page size, payload size, upload size, query depth or complexity (GraphQL), batch size, WebSocket messages, and requests per user.
- **Unrestricted access to sensitive business flows:** signup, referral, coupon, payout, and booking flows that can be scripted at scale.
- **Improper inventory management:** old API versions, undocumented or forgotten endpoints, and debug or test routes still running.
- **Unsafe consumption of third-party APIs:** trusting provider responses without validation, size limits, or timeouts.
- For a deeper standard to check against, use the OWASP Application Security Verification Standard (ASVS).

## Infrastructure, containers and cloud access

- Container images: pinned base images, scanned for known vulnerabilities, running as a non-root user, and without build tools or secrets left inside.
- Cloud IAM: least-privilege roles for the app, no wildcard permissions, no long-lived keys where short-lived credentials are possible, and separate roles for each service.
- Network exposure: databases, caches, queues and admin interfaces reachable only from where they need to be, with security groups and firewall rules reviewed.
- Infrastructure-as-code and deploy scripts checked for hard-coded secrets and overly open rules.
- Logging and audit trails for infrastructure changes and for access to production data.

## Cryptography

- Password and PIN hashing: a slow, salted algorithm (argon2id, bcrypt, or scrypt) with a sensible cost factor. Flag MD5, SHA-1, plain SHA-256, reversible encryption, or unsalted hashes.
- Randomness: OTPs, reset tokens, API keys, session ids and references must come from a cryptographically secure source (`crypto.randomInt` or `randomBytes`), never `Math.random()` or timestamps.
- Transport: TLS enforced everywhere, including calls to providers and internal services. HSTS set. Certificate validation never disabled (`rejectUnauthorized: false`).
- Algorithms and modes: no ECB, no hard-coded IVs or keys, authenticated encryption (AES-GCM) for data at rest, constant-time comparison for secrets, HMACs and signatures.
- Key management: keys outside the repo, rotation possible without data loss, separate keys per purpose, and no key derived from a guessable value.
- Sensitive data that is stored, logged or sent when it did not need to be (national ID numbers such as BVN, NIN or SSN, full card or account numbers).

## Security misconfiguration

- Production running in debug or development mode. Stack traces, verbose errors, and dev-only modules reachable in production.
- Default or sample credentials, open admin consoles, and permissive default settings left in place on the database, queue, cache, object storage, and reverse proxy.
- Missing security headers (HSTS, `X-Content-Type-Options`, frame and content-security policy where pages are served), permissive CORS (`*` with credentials, reflected origins), and cookie flags (`Secure`, `HttpOnly`, `SameSite`).
- Database, Redis, and queue ports exposed publicly or without authentication. Over-privileged database users (the app connecting as root, or with `DROP` and `ALTER` rights).
- Cloud storage buckets, signed URLs, and file shares that are public or too long-lived.
- Unused routes, methods, features, and test endpoints still enabled. Swagger and API docs public.
- Differences between environments that hide bugs, and staging that holds real data or live provider keys.
- Environment variables validated at startup. The app fails fast rather than running with a missing or default secret.

## Software supply chain and dependencies

- Run a dependency audit (`npm audit`, or the package manager's equivalent) and report known vulnerabilities by severity, reachable or not.
- Outdated, deprecated, or unmaintained packages, especially auth, crypto, parsing, upload, and HTTP libraries. Packages with a single anonymous maintainer or a recent ownership change.
- Lockfile present, committed, and used in CI (`npm ci`). No wildcard or `latest` version ranges. Typosquat-looking package names.
- Install scripts (`postinstall`), and dependencies pulled from git URLs or tarballs instead of a registry.
- CI/CD security: secrets in pipeline logs or build args, unpinned third-party actions or images, write access for untrusted branches or forks, and who can approve and deploy.
- Build and release integrity: reproducible builds, container base images pinned and scanned, an SBOM or equivalent inventory, and a way to find every place a vulnerable package is used.
- Source maps, build artifacts, and `.env` files included in the deployed bundle or image.

## Software and data integrity

- Unsafe deserialization of untrusted data (`eval`, `Function`, `vm`, unsafe YAML or JSON revivers, pickled or serialised objects from queues or caches).
- Anything that trusts data without verifying its origin: webhooks without signature checks, queue messages and cache entries that any process can write, and client-supplied prices, amounts, fees, or user ids.
- Auto-update or plugin mechanisms that load code from outside the repository.
- Cached or queued data that a user could tamper with, and then be trusted later as if the server had produced it.
- Audit data and ledger rows that can be edited or deleted by the application's own database user.
- Migrations, seeders and scripts that can be run by anyone with a deploy key, with no review.

## Data exposure and privacy

- API responses that return more than the caller needs: password or PIN hashes, national ID numbers, full account numbers, internal ids, other users' data, or raw database rows.
- Sensitive values in logs, error messages, stack traces, Sentry or analytics payloads, URLs, and query strings. Check that masking is applied everywhere, including logs from every channel.
- Encryption of sensitive data at rest, key management, and blind-index or hash design for lookups.
- Verbose errors that reveal schema, queries, or internal paths in production.
- Swagger or API docs, debug routes, health or metrics endpoints, and dev-only modules exposed in production.
- CORS, security headers, cookie flags, and TLS expectations.
- Data retention and deletion: photos, documents, biometric or verification images, and OTPs kept longer than needed.

## Database and migrations

- Migrations that are not reversible, lock large tables, mix schema and data changes, or fail halfway and leave the schema in between.
- Missing indexes on columns used in `WHERE`, `JOIN`, `ORDER BY`, and foreign keys. Queries that scan large tables.
- N+1 queries, unbounded `findAll`, loading whole tables into memory, and heavy work inside request handlers.
- Connection pool size against the number of app instances and workers. Long transactions.
- Timezone and date handling: stored versus compared in UTC, day-boundary logic, and daylight or server-timezone assumptions.
- Drift between models and the real schema, including old and new ORM code that both write to the same tables.
- Seeders and dev scripts that could run against production.

## Reliability and failure handling

- Unhandled promise rejections, `async` calls that are not awaited, swallowed errors in `catch`, and empty catch blocks.
- Error responses that vary in shape, leak internals, or return success on failure.
- Mishandling of exceptional conditions (OWASP A10): code that **fails open** (an error in a permission, limit, fraud, or signature check lets the request through), exceptions that leave a transaction, lock, or file handle open, errors caught and ignored in security-relevant code, and inconsistent handling of the same failure in different places. For every guard and check, ask what happens when it throws, times out, or returns null.
- Missing timeouts on any outbound call. Missing circuit breakers on flaky dependencies.
- Startup and shutdown: missing env var checks that fail fast, health checks that report healthy while the database is down, and graceful shutdown that drops requests.
- Assumptions about ordering, timing, nullability, or the shape of data from other modules.
- Memory leaks, unbounded caches, listeners never removed, and large payloads buffered in memory.
- Behaviour on a poor network: client retries, partial responses, and long-running requests that exceed gateway timeouts.

## Observability and operations

- Money-moving and security-relevant actions that leave no audit trail, or an audit row that can be rolled back with the action it describes.
- Logs without request or correlation ids. Logs too noisy to use, or that miss failures.
- Alerts for failed payouts, stuck jobs, reconciliation mismatches, webhook failures, and repeated auth failures.
- Configuration that can only be changed with a deploy when ops need to change it quickly (limits, feature switches).
- Backups, restore testing, and a rollback plan for a bad release or migration.
- Environment separation: staging connected to production data or provider keys, or two instances of the same app racing on shared resources.

## Test coverage of risky paths

- Money movement, authorization, webhooks, and migrations that have no tests, or tests that mock away the part that matters (the database, the lock, the provider).
- Tests that pass because they assert on mocks rather than behaviour.
- Missing concurrency tests for double-submit and double-spend scenarios.

---

## Report format

For every issue found, report:

- **Severity:** Critical, High, Medium, Low, or Informational
- **Category:** Security, Data Integrity, Race Condition, Reliability, Performance, Privacy, or Operations
- **OWASP category:** For security findings, the OWASP Top 10:2025 category (A01 to A10), or "None" if it does not map
- **Location:** Exact file, class, function, endpoint, queue, job, or flow (with line numbers where possible)
- **Issue:** What is wrong
- **Impact:** What can realistically happen in production, including money, data, and legal or regulatory consequences
- **Evidence:** The code path, query, or reproducible condition supporting the finding
- **Reproduction:** Clear steps to trigger or verify the issue (a request sequence, a concurrent script, or a test), where applicable
- **Recommended fix:** A specific, technically actionable remediation
- **Confidence:** Confirmed, High Confidence, or Needs Verification

### Severity guide

- **Critical:** exploitable remotely by an unauthenticated or low-privilege user, with direct loss of money, takeover of accounts, or exposure of other users' sensitive data.
- **High:** serious impact but needs an authenticated user, a specific condition, or chaining with another issue. Also data-integrity bugs that can corrupt money or records.
- **Medium:** limited impact, or hard to exploit, or exploitable only against the user's own data.
- **Low:** minor weakness, hardening gap, or defence-in-depth improvement.
- **Informational:** observation or best-practice note with no direct risk.

Prioritise findings by real-world impact and exploitability. Money loss, account takeover, and cross-user data exposure come first. Distinguish confirmed vulnerabilities from theoretical concerns, and do not report speculative issues without evidence.

Do not modify the code during the initial audit. First produce the complete findings report, grouped by severity and category. After the report, provide:

1. A prioritised remediation plan.
2. A list of quick wins that can be fixed safely with low regression risk.
3. A list of issues requiring architectural changes or deeper investigation.
4. A **Not reviewed** list: everything you could not check and why (no running service, no access, out of scope).
5. A concise release recommendation: **No blocking issues found in what was reviewed**, **Ship with known risks**, or **Do not ship**, with justification. Never say the system is "secure" or "safe". You can only say what you did and did not find.

End the report with an **OWASP coverage table**: one row per category A01 to A10, stating the number of findings, and whether the category was reviewed with no findings, partly reviewed (say what was not), or not applicable (say why). Do not leave a category blank.

Be adversarial in the security review and systematic in the data-integrity review. Do not limit the audit to linting or style. Trace real flows and failure scenarios, challenge assumptions, and look for the problems that appear under real users, concurrent requests, unreliable providers, multiple app instances, and malicious input.

---

## Appendix: OWASP Top 10:2025 mapping

Source: https://owasp.org/Top10/2025/. The 2021 equivalent is shown so older reports and tools can be matched.

| 2025 category | Covered in section(s) above | 2021 equivalent |
|---|---|---|
| A01 Broken Access Control (includes SSRF) | Authentication and authorization; Input validation and injection (SSRF, path traversal) | A01, A10 |
| A02 Security Misconfiguration | Security misconfiguration; Data exposure and privacy (debug routes, CORS, headers) | A05 |
| A03 Software Supply Chain Failures | Software supply chain and dependencies | A06 |
| A04 Cryptographic Failures | Cryptography; Data exposure and privacy (encryption at rest) | A02 |
| A05 Injection | Input validation and injection | A03 |
| A06 Insecure Design | Step 0 threat model; Money, ledger and data integrity; Race conditions, concurrency and idempotency | A04 |
| A07 Authentication Failures | Authentication and authorization (tokens, OTP, PIN, brute force, enumeration) | A07 |
| A08 Software or Data Integrity Failures | Software and data integrity; Third-party integrations (webhooks) | A08 |
| A09 Security Logging and Alerting Failures | Observability and operations (audit trail, alerts, log masking) | A09 |
| A10 Mishandling of Exceptional Conditions | Reliability and failure handling (fail-open checks, swallowed errors) | new in 2025 |

For APIs, also see the section "API-specific risks" (OWASP API Security Top 10:2023).

---

## Licence and credits

Copyright © 2026 she-WritesCode (<https://github.com/she-WritesCode>).

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, adapt, and share it, including commercially, as long as you credit she-WritesCode, link the licence, and say if you changed it.

The security mapping is based on the [OWASP Top 10:2025](https://owasp.org/Top10/2025/). OWASP is a trademark of the OWASP Foundation, and this prompt is not endorsed by it. The 2025 edition was the latest web application list I could verify when this was written.
