# Pre-Launch Audit Prompt

Run this prompt before launching a vibe-coded project. For a backend-only service, use [backend-audit.md](backend-audit.md) instead, which goes deeper on money, queues and migrations.

---

Perform a comprehensive audit of the application, covering security, reliability, concurrency, accessibility, performance, and UI consistency. The security review must cover every category of the **OWASP Top 10:2025** (see the mapping table at the end), and each security finding must be tagged with its OWASP category.

Review the relevant codebase, architecture, data flows, API interactions, authentication and authorization logic, state management, async operations, error handling, build and deploy configuration, and user-facing interfaces. Trace important flows end-to-end rather than reviewing files in isolation.

## How to run this prompt

- **Do not run it as one giant pass.** The prompt is long, and a single pass produces a shallow, skimmed list. Run it one section at a time (or give each section to a separate agent), then merge the results, remove duplicates, and rank them.
- **Run real tools and attach their output as evidence.** Reading code alone is weak evidence. Examples: `npm audit` (or the pnpm/yarn equivalent), a secret scanner such as gitleaks or trufflehog (include git history), a static analyser such as semgrep, a header and TLS check against the deployed site, Lighthouse for performance, and axe for accessibility. Only test systems you own or are authorised to test.
- **Say what needs a running app.** Contrast, focus order, keyboard behaviour, layout shift, Core Web Vitals, responsive layout, and anything about real network conditions cannot be judged by reading code. They need the app running in a browser. If you could not run the app, mark those findings **Needs Verification** and list them under "Not reviewed".
- **State your assumptions.** If you lack access to something (production configuration, provider dashboards, real data), say so, state the assumption you made, and mark any affected finding **Needs Verification**.
- **Verify before reporting.** Re-check every Critical and High finding by following the code path or reproducing it, then drop it or downgrade it if it does not hold. Merge duplicates. Keep Informational items brief.
- **This is not a penetration test.** An AI-assisted review finds a lot, but it cannot prove an application is secure. Use it to catch the common failures before launch, and still commission a human security review for anything holding money, health data, or large amounts of personal data.

## Step 0: Understand the app and threat-model it

Before hunting for bugs, write down:

- What the app does, who the users and roles are, and what the most valuable assets are (money, personal data, credentials, content, admin power).
- Every entry point: pages, API routes, server functions, webhooks, background jobs, file uploads, third-party callbacks, and any backend-as-a-service rules (Supabase, Firebase, Appwrite, etc.) that the client talks to directly.
- The realistic abuse cases: account takeover, reading or changing another user's data, free use of paid features, spam or cost abuse of any endpoint that sends email, SMS, or calls a paid API, and an attacker who simply opens the browser dev tools.
- For each abuse case, which control is meant to stop it. Flag flows where no control exists. A missing control is a design flaw (OWASP A06) that line-by-line review will not reveal.

Then specifically investigate:

## Vibe-coding specific risks

AI-generated and rapidly assembled code tends to fail in predictable ways. Check these first.

- **Security enforced only in the UI.** Hidden buttons, disabled fields, route guards, and role checks that exist in the front end but not on the server or in database rules. Assume every request can be made by hand.
- **Backend-as-a-service rules left open.** Row-level security disabled or `using (true)`, Firebase rules in test mode, storage buckets set to public, service-role or admin keys shipped to the browser, and anonymous sign-in allowed where it should not be.
- **Secrets in the wrong place.** API keys, tokens or database URLs in the front-end bundle, in `NEXT_PUBLIC_*`, `VITE_*` or similar variables that are public by design, committed `.env` files, git history, and prompts or logs pasted into the repo.
- **Hallucinated or risky dependencies.** Packages that do not exist or were added by name guess ("slopsquatting"), typosquats, abandoned libraries, and several packages doing the same job.
- **Placeholder and demo leftovers.** Hard-coded test users and passwords, `TODO` or `FIXME` in security-relevant code, mock data or mock modes still active, debug routes, `console.log` of sensitive data, disabled TLS verification, and "temporary" auth bypasses.
- **Happy-path-only code.** Handlers that assume the request is well-formed, the user is logged in, the record exists, the API succeeded, and the network is fast.
- **Duplicated and inconsistent logic.** The same rule (permission, price, validation) implemented in several places with slightly different behaviour, so a bug fixed in one remains in another.
- **Dead and unreachable code.** Unused endpoints and components that still ship and still accept requests.
- **Tests that prove nothing.** Tests that mock the thing being tested, assert only that a function was called, or were generated to pass.

## Security vulnerabilities and data exposure

- Authentication and authorization flaws, including missing server-side permission checks, privilege escalation, insecure direct object references, and cross-tenant data access.
- Sensitive information exposed through client-side code, environment variables, API responses, logs, analytics, URLs, local storage, session storage, cookies, error messages, or source maps.
- Injection risks, including SQL, command, template, prompt, HTML, and script injection where applicable. For AI features, check prompt injection, untrusted content reaching a model with tools or data access, and model output rendered or executed without sanitisation.
- XSS, CSRF, SSRF, insecure redirects, unsafe file uploads, path traversal, weak session handling, insecure token storage, and missing security boundaries.
- Overly permissive database rules, API endpoints, CORS policies, storage buckets, webhook handlers, or third-party integrations.
- Secrets, API keys, credentials, internal endpoints, personal data, or implementation details that could be unintentionally exposed.
- Missing validation and sanitisation at trust boundaries. Do not assume client-side validation is sufficient.
- Business-logic abuse: client-supplied prices, quantities, discounts, user ids or roles that the server trusts, coupon and referral abuse, and skipping steps in a multi-step flow.
- Rate limiting and abuse controls on login, signup, password reset, OTP, search, uploads, and any endpoint that costs money to run.

## Authentication and session management

- Password storage and policy, reset and magic-link flows (token entropy, expiry, single use), email enumeration through error messages or timing, and account-recovery bypass.
- Session and token lifetime, refresh, revocation on logout and password change, and storage (prefer `HttpOnly`, `Secure`, `SameSite` cookies over `localStorage` for session tokens).
- OAuth and social login: `state` and PKCE, redirect URI validation, and account-linking takeover through unverified emails.
- MFA where the data or money justifies it, and brute-force protection that cannot be bypassed by changing IP, header, or channel.
- Admin areas: separate and stronger controls, and no way to reach them by guessing a URL.

## Cryptography and data protection

- Hashing and encryption choices: argon2id, bcrypt or scrypt for passwords. No MD5, SHA-1 or plain SHA-256 for secrets. Authenticated encryption for data at rest.
- Secure randomness for tokens, ids, codes and keys (never `Math.random()`).
- TLS everywhere, HSTS, and no disabled certificate validation.
- Keys and secrets stored outside the repo, rotatable, and scoped to one purpose.
- Personal and sensitive data: collected only if needed, encrypted where appropriate, retained no longer than needed, and deletable on request.

## Security misconfiguration

- Production running with debug on, verbose errors, source maps public, and dev tooling or sample admin accounts enabled.
- Missing or weak security headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and frame protection.
- CORS that allows any origin with credentials, or reflects the request origin.
- Cookie flags, open ports, exposed databases or admin panels, over-privileged service accounts and API keys, and public cloud storage.
- Default credentials and default configuration on every service in the stack.
- Third-party scripts loaded without need or without Subresource Integrity, and analytics, chat or tag-manager scripts that can read form fields.
- Environment variables validated at startup, so the app fails fast rather than running with a missing or default secret.
- Staging that uses production data or live keys, and production that uses test keys.

## Software supply chain and deployment integrity

- Dependency audit (`npm audit` or equivalent): known vulnerabilities by severity and whether they are reachable.
- Outdated, deprecated or unmaintained packages, especially in auth, crypto, parsing, upload and HTTP.
- Lockfile committed and used in CI, no `latest` or wildcard ranges, no unexpected install scripts, and no dependencies from raw git URLs or tarballs.
- CI/CD and hosting: secrets in logs or build args, unpinned third-party actions and images, who can deploy, and preview deployments that expose secrets or real data.
- Build output: source maps, `.env` files, test fixtures and internal docs not shipped to production.
- Untrusted data handled unsafely: deserialization, `eval`, `dangerouslySetInnerHTML`, and unverified webhooks, queue messages or cached values.

## Race conditions, concurrency, and state integrity

- Duplicate submissions caused by repeated clicks, retries, refreshes, or concurrent requests. To test: send the same request twice in parallel and compare the results.
- Non-idempotent operations that can create duplicate records, payments, messages, bookings, jobs, or side effects. Idempotency keys on anything that moves money or sends something.
- Check-then-act sequences without a unique constraint or lock behind them.
- Stale state, optimistic update failures, lost updates, conflicting writes, and out-of-order async responses.
- Effects, subscriptions, listeners, timers, and requests that are not correctly cleaned up.
- UI states where actions remain available while an operation is already in progress.
- Cache invalidation problems and inconsistencies between client state, server state, and persisted data.
- Multi-tab, multi-device, and poor-network scenarios where relevant.
- Serverless or multi-instance deployments that assume in-memory state, single-process timers, or a single running copy.

## Reliability and failure handling

- Unhandled promise rejections, swallowed errors, silent failures, infinite loading states, broken retry loops, and incomplete rollback behaviour.
- **Fail-open logic** (OWASP A10): a permission, limit, or validation check that lets the request through when it throws, times out, or returns null. For every guard, ask what happens when it fails.
- Missing loading, empty, error, offline, timeout, and partial-success states.
- Failure paths that leave data or the UI in an inconsistent state.
- Assumptions about API responses, nullability, ordering, timing, or network availability that could cause production failures.
- Missing timeouts on outbound calls, and retries of non-idempotent requests.
- Error boundaries, a custom 404 and 500 page, and error reporting that does not leak internals to the user.
- Memory leaks, unnecessary rerenders, expensive operations, and obvious performance bottlenecks that materially affect the user experience.

## Performance and cost

- Core Web Vitals (LCP, INP, CLS), bundle size, unoptimised images and fonts, render-blocking scripts, and heavy dependencies for small jobs.
- N+1 queries, unbounded lists without pagination or virtualisation, missing indexes, and expensive work done on every request.
- Missing caching headers or caches that can serve one user's data to another.
- Costs that a user can run up: unbounded AI or API calls, file storage, emails, and background jobs. Spending caps and alerts.

## Accessibility

- Semantic HTML and correct use of landmarks, headings, labels, lists, tables, buttons, and links.
- Keyboard navigation, logical tab order, focus visibility, focus trapping, and focus restoration.
- Missing or incorrect accessible names, labels, descriptions, and ARIA attributes.
- Colour contrast, text legibility, touch-target sizes, zoom behaviour, reduced-motion support, and reliance on colour alone to communicate meaning.
- Screen-reader behaviour for modals, menus, dropdowns, tabs, toasts, validation errors, loading states, and dynamically updated content.
- Forms with unclear instructions, inaccessible validation, missing autocomplete attributes, or poor error recovery.
- Images with meaningful alternative text, decorative images hidden from assistive technology, and captions or transcripts for media.
- Test against WCAG 2.2 AA expectations where applicable.

## Visual and interaction consistency

- Inconsistent spacing, typography, colour usage, border radii, shadows, icon sizing, alignment, component dimensions, and responsive behaviour.
- Components that visually appear identical but behave differently, or behave identically but are implemented inconsistently.
- Incorrect or inconsistent use of design tokens and shared components.
- Hover, focus, active, selected, disabled, loading, success, warning, destructive, and error states that are missing or inconsistent.
- Layout shifts, clipping, overflow, truncation, wrapping issues, breakpoint problems, and inconsistent empty states.
- Copy inconsistencies, terminology drift, inconsistent capitalisation, punctuation, date formats, number formats, and action labels.
- Leftover placeholder text, lorem ipsum, default favicon and titles, and broken or dead links.

## Responsive and edge-case behaviour

- Review narrow mobile screens, tablets, desktop layouts, unusually wide screens, zoomed interfaces, and large text settings.
- Check long names, long email addresses, translated or expanded text, empty values, very large datasets, zero-result states, and malformed or unexpected content.
- Identify assumptions that only work with ideal content or a specific viewport size.
- Browser and device support: the browsers the audience really uses, including older mobile browsers, and behaviour with JavaScript slow or blocked.

## Privacy, legal and launch readiness

- Privacy policy and terms that match what the app actually collects and shares. Consent for cookies, analytics and marketing where the law requires it.
- Data subject requests: export and deletion paths that really work.
- Analytics, session replay and error tools that capture personal data, form contents, or tokens.
- Production monitoring: error tracking, uptime checks, alerting, and logs that exist, are searchable, and hide sensitive values.
- Backups and a tested restore, a rollback plan for a bad release, and a named person who can respond to an incident.
- Email deliverability setup (SPF, DKIM, DMARC) if the app sends email, and `robots.txt`, sitemap and metadata that do not expose private pages.

---

## Report format

For every issue found, report:

- **Severity:** Critical, High, Medium, Low, or Informational
- **Category:** Security, Race Condition, Reliability, Accessibility, Performance, Visual Consistency, or Privacy
- **OWASP category:** For security findings, the OWASP Top 10:2025 category (A01 to A10), or "None" if it does not map
- **Location:** Exact file, component, function, endpoint, or flow
- **Issue:** What is wrong
- **Impact:** What can realistically happen in production
- **Evidence:** The code path, behaviour, or reproducible condition supporting the finding
- **Reproduction:** Clear steps to trigger or verify the issue where applicable
- **Recommended fix:** A specific, technically actionable remediation
- **Confidence:** Confirmed, High Confidence, or Needs Verification

### Severity guide

- **Critical:** exploitable remotely by an unauthenticated or low-privilege user, with direct loss of money, takeover of accounts, or exposure of other users' sensitive data.
- **High:** serious impact but needs an authenticated user, a specific condition, or chaining with another issue. Also data-integrity bugs that can corrupt money or records.
- **Medium:** limited impact, or hard to exploit, or exploitable only against the user's own data.
- **Low:** minor weakness, hardening gap, or defence-in-depth improvement.
- **Informational:** observation or best-practice note with no direct risk.

Prioritise findings by real-world impact and exploitability. Distinguish confirmed vulnerabilities from theoretical concerns and avoid reporting speculative issues without evidence.

Do not modify the code during the initial audit. First produce the complete findings report, grouped by severity and category. After the report, provide:

1. An **OWASP coverage table**: one row per category A01 to A10, stating the number of findings, and whether the category was reviewed with no findings, partly reviewed (say what was not), or not applicable (say why). Do not leave a category blank.
2. A prioritised remediation plan.
3. A list of quick wins that can be fixed safely with low regression risk.
4. A list of issues requiring architectural changes or deeper investigation.
5. A **Not reviewed** list: everything you could not check and why (no running app, no access, out of scope).
6. A concise release recommendation: **No blocking issues found in what was reviewed**, **Ship with known risks**, or **Do not ship**, with justification. Never say the application is "secure" or "safe". You can only say what you did and did not find.

Be adversarial in the security review, systematic in the accessibility review, and precise in the UI review. Do not limit the audit to obvious linting or styling issues. Trace actual user flows and failure scenarios, challenge assumptions, and identify problems that are likely to emerge under real users, unreliable networks, concurrent actions, and malicious input.

---

## Appendix: OWASP Top 10:2025 mapping

Source: <https://owasp.org/Top10/2025/>. The 2021 equivalent is shown so older reports and tools can be matched.

| 2025 category | Covered in section(s) above | 2021 equivalent |
|---|---|---|
| A01 Broken Access Control (includes SSRF) | Vibe-coding risks; Security vulnerabilities and data exposure; Authentication and session management | A01, A10 |
| A02 Security Misconfiguration | Security misconfiguration | A05 |
| A03 Software Supply Chain Failures | Software supply chain and deployment integrity; Vibe-coding risks (hallucinated packages) | A06 |
| A04 Cryptographic Failures | Cryptography and data protection | A02 |
| A05 Injection | Security vulnerabilities and data exposure (including XSS and prompt injection) | A03 |
| A06 Insecure Design | Step 0 threat model; Race conditions, concurrency, and state integrity; business-logic abuse | A04 |
| A07 Authentication Failures | Authentication and session management | A07 |
| A08 Software or Data Integrity Failures | Software supply chain and deployment integrity (unsafe deserialization, unverified webhooks) | A08 |
| A09 Security Logging and Alerting Failures | Privacy, legal and launch readiness (monitoring); Reliability and failure handling | A09 |
| A10 Mishandling of Exceptional Conditions | Reliability and failure handling (fail-open logic, swallowed errors) | new in 2025 |

---

## Licence and credits

Copyright © 2026 she-WritesCode (<https://github.com/she-WritesCode>).

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, adapt, and share it, including commercially, as long as you credit she-WritesCode, link the licence, and say if you changed it.

The security mapping is based on the [OWASP Top 10:2025](https://owasp.org/Top10/2025/). OWASP is a trademark of the OWASP Foundation, and this prompt is not endorsed by it. The 2025 edition was the latest web application list I could verify when this was written.
