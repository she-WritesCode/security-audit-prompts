# Security Audit Prompts

Three copy-paste prompts for AI coding assistants. They audit a web app, a backend, and a product's defences against fraud and money mules. Each one makes the assistant trace real flows, back findings with evidence, and report in a fixed format. It also lists what it did not check.

They were written for vibe-coded and fast-built products, and they work for any codebase.

## The prompts

| Prompt | Use it to | Covers |
|---|---|---|
| [prompts/app-audit.md](prompts/app-audit.md) | Review a web or mobile app before launch | Security, auth, concurrency, reliability, accessibility, performance, UI consistency, privacy, and vibe-coding failure modes (UI-only security, open BaaS rules, secrets in client bundles, hallucinated packages) |
| [prompts/backend-audit.md](prompts/backend-audit.md) | Review an API or backend before launch | Authorization and IDOR, injection, money and ledger integrity, idempotency, webhooks, queues, third-party integrations, cryptography, misconfiguration, supply chain, API-specific risks, infrastructure |
| [prompts/fraud-mule-defence.md](prompts/fraud-mule-defence.md) | Find gaps in fraud and mule defences (payments, wallets, savings, lending) | Synthetic identities, mismatched inflows, fast cash-out, device and channel signals, ring detection, scoring, operations, false positives |

All security checks map to the [OWASP Top 10:2025](https://owasp.org/Top10/2025/), and every report ends with an A01 to A10 coverage table so no category is skipped silently.

## How to use

1. Open your project in an AI coding assistant that can read the repository and run commands.
2. Paste the prompt, or point the assistant at the file.
3. **Run it in passes**, one section at a time or one agent per section, then merge. Each prompt is long, and one giant pass gives a shallow result. Each prompt explains this in its "How to run" section.
4. Let the assistant run real tools and attach their output: a dependency audit, a secret scanner, a static analyser, Lighthouse and axe for front ends.
5. Read the **Not reviewed** list at the end. It tells you what still needs a human.

Suggested order for a product that handles money: backend audit, then app audit, then the fraud review.

## What these prompts are not

- **Not a penetration test.** An AI-assisted review finds many common failures. It cannot prove software is secure. Commission a human security review for anything that holds money, health data, or large amounts of personal data.
- **Not legal or compliance advice.** The fraud prompt flags regulatory duties for a qualified adviser. It does not interpret them.
- **Only test systems you own or are authorised to test.**
- **Review the output.** Assistants produce false positives and miss things. Each prompt asks the assistant to re-verify High and Critical findings and to mark uncertain ones "Needs Verification", but you are still the reviewer.

## Contributing

Issues and pull requests are welcome: missing checks, wrong or outdated advice, clearer wording, new frameworks or platforms. If you change a prompt, say what failure it now catches and, if you can, show an example of it working.

## Licence

Copyright © 2026 she-WritesCode.

Licensed under [CC BY 4.0](LICENSE). You may copy, adapt and share this work, including commercially, if you credit she-WritesCode, link the licence, and say if you changed it.

The security mapping is based on the OWASP Top 10:2025. OWASP is a trademark of the OWASP Foundation, and this project is not endorsed by it.
