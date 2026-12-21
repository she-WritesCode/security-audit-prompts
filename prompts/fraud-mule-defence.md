# Fraud and Money-Mule Defence Review Prompt

Run this prompt against a payments, wallet, savings, lending or marketplace product to find gaps in its defences against synthetic identities, money mules, account takeover and fraud rings, and to produce a phased plan to close them. It pairs with the backend security audit prompt: that one finds code vulnerabilities, this one finds **abuse paths that work even when the code is bug-free**.

---

Perform a fraud-defence review of this product. Cover how a bad actor can open accounts, put money in, move money out, and recruit others to do the same, and judge whether the product detects and stops each step without blocking honest users.

Review the codebase, architecture, data model, onboarding and verification flows, deposit and withdrawal paths, payment-provider integrations, limits and rules, monitoring and alerting, and the operational process around reviews and freezes. Trace complete lifecycles (sign-up to cash-out) rather than single files.

## How to run this prompt

- **Do not run it as one pass.** Run one section at a time (or one agent per section), then merge, remove duplicates, and rank.
- **Use data where you can.** Ask for read-only queries or exports (never production write access) to measure the patterns below. A finding backed by numbers outranks one based on reading code.
- **State assumptions and limits.** If you cannot see something (provider rules, production data, fraud-vendor configuration), say so and mark affected findings **Needs Verification**.
- **Do not change code or production data.** The output is a report and a plan.
- **This is not legal or compliance advice.** Reporting duties (such as suspicious-transaction reports) and data-protection rules vary by country. Flag them for a qualified compliance adviser.

## Step 0: Understand the product and the attacker

Before reading code, write down:

- What money can enter, move and leave the product (bank transfer, card, wallet, cash agents, mobile channels, crypto), and which of those are instant and irreversible.
- Who the users are, who vouches for them, and what verification each tier needs.
- The reference attack, to test every flow against:
  1. **Identity:** an account passes KYC using a real person's ID number, document or face that the fraudster bought or borrowed. The signup email, phone and device have nothing to do with that identity.
  2. **Inflow:** a transfer arrives from a third party whose name matches neither the account holder nor the signup details.
  3. **Outflow:** minutes later the money leaves to a different account, wallet or on-chain address.
  4. **Ring:** one "probe" account tests whether the platform freezes it. If it cashes out cleanly, the rest of the ring arrives within days.
  Several different real people can appear in one lifecycle.
- The other abuse cases that apply here: account takeover, SIM swap, card or chargeback fraud, authorised push-payment scams, first-party fraud (a real user abusing credit or promotions), insider misuse, and agent or merchant collusion.
- For each abuse case: which control is meant to stop it, who owns it, and whether there is any control at all.

## 1. Onboarding and identity

- Which identity attributes are verified, against what source, and which are only collected? Is verification at sign-up or deferred?
- Does one national ID, phone number, device or face map to exactly one account? What happens on a second attempt? Are duplicates blocked, flagged or silently allowed?
- Liveness and face match: is the face compared to the ID photo and to other accounts' faces? Can a recorded or relayed liveness check pass? Can the reference photo be changed later without re-verification?
- Consistency checks between ID name, phone-number registered name, email and signup behaviour. Which mismatches are scored and which are ignored?
- Disposable emails and phones, virtual numbers, recycled numbers, and bulk-signup patterns from one network.
- Assisted onboarding (agents, merchants, partners): can an agent create accounts that are never really used by a real person? Is each agent's account quality measured?
- Sold identities: are there signals that the person using the account is not the person verified (new device with immediate large transaction, behaviour change, different face on re-verification)?

## 2. Inflow (deposits and top-ups)

- Is the **sender's name and account** captured on each inbound transfer? Is it compared to the account holder? What happens on a mismatch: credited normally, held, refused?
- Are third-party payers handled deliberately (a trusted-payer list, family or employer payers) so honest users are not blocked?
- Are deposits from the same sender account to several of your users detected?
- Is there a delay or hold between a mismatched deposit and the ability to withdraw it?
- Provider callbacks: can an inflow be forged or duplicated (see the backend audit prompt)? Is each credit confirmed with the provider and unique on the bank's reference?
- Card and wallet funding: chargeback and dispute handling, 3-D Secure, BIN and country checks, and reserves against reversals.
- Cash-in through agents: reconciliation, float limits, and detection of agents who deposit for many unrelated accounts.

## 3. Outflow (withdrawals, transfers, swaps)

- Is the destination account name matched to the verified identity? What name-matching rules exist, and do they handle compound, reordered, maiden and cultural name variations without locking out real users?
- Destination account changes: is there a cooldown, a step-up check and a notification when a payout account is added or changed? Can a new payout account receive a large withdrawal at once?
- Time between deposit and withdrawal, and the share of balance withdrawn. Is "deposit then drain" detected?
- Limits: per transaction, per day, per month, by account age and tier. Are they configurable without a deploy? Do they differ by channel (app, USSD, agent, API)?
- Step-up for risky withdrawals: PIN, OTP, face check, agent confirmation, delay. Are they triggered by risk, not applied to everyone?
- Crypto, gift-card, airtime and wallet-to-wallet exits: are the fastest, least reversible exits the best controlled?
- Fail-open behaviour: if the risk check errors or times out, does the withdrawal go through?

## 4. Device, behaviour and channel signals

- Device fingerprint, IP and network reputation, emulator and rooted-device detection, and impossible-travel checks. Where are they captured, stored and used?
- Behavioural signals: typing and navigation speed, copy-paste of PINs, scripted flows, and time-of-day patterns.
- Channels with weak signals (USSD, SMS, agent-assisted): what replaces device data? SIM-swap checks, new-number cooldowns, PIN-attempt tracking shared with other channels.
- Session and credential changes followed by a withdrawal (password reset, new device, new phone, new payout account).
- Can an attacker lock a real user out on purpose by triggering their PIN or OTP lockout?

## 5. Linking and ring detection

- Is there a way to see accounts that share a device, IP at signup, payout account, sender account, phone-number pattern, email pattern, address, referral code or agent?
- Is there a graph or scheduled job that connects them, and an action when one member is confirmed as fraud (hold the others, raise sensitivity for new sign-ups that share attributes)?
- Referral, promotion and bonus abuse: a ring farming rewards.
- Time clustering: many sign-ups, first deposits or first withdrawals within the same hours.
- Does a confirmed fraud account's data (device, bank account, face, ID number) go on an internal blocklist that new sign-ups are checked against?

## 6. Rules, scoring and decisions

- Where do rules live (code, config, a vendor engine)? Who can change them, and is every change logged and reviewable?
- Is there a score with `allow`, `step-up`, `hold` and `block` outcomes, or only hard yes and no rules?
- Is there a **shadow mode** to test a new rule against real traffic before it acts?
- Is every decision stored with its reasons, so ops can explain it and the rule can be tuned?
- Are responses generic so a probing fraudster learns nothing about which rule fired?
- New-account treatment: lower limits that rise with age and clean history.

## 7. Monitoring, alerting and operations

- Which events raise alerts (mismatched inflow, fast cash-out, shared payout account, repeated failures, ring contagion)? Do alerts block anything, or only notify?
- Are counters and velocity checks shared across all app instances (a shared store), or per process? Do they survive a restart?
- Is there a case queue for held transactions, with an owner, a service-level target, and an escalation for items that sit too long?
- Freeze and unfreeze: who can do it, what is the process, and what is communicated to the customer?
- Metrics: fraud losses, blocked amounts, hold volume, false-positive rate, review time, and time from first fraud to freeze.
- Post-incident process: how a confirmed case updates rules, blocklists and the ring graph.
- Out-of-hours coverage. Fraud rings attack at weekends and night-time.

## 8. Customer impact and false positives

- Which honest users will each control block (compound or maiden names, family payers, informal-income users, shared phones, no smartphone)?
- Is there a clear, quick path to resolve a hold (documents, face check, agent visit)? How long does it take?
- Do limits and holds disproportionately affect some groups? Are customers told in plain language what to do next?
- Are victims whose identity was sold treated as victims? Is there a script and a route for them?

## 9. Data, privacy and compliance readiness

- What risk data is collected (device, location, biometrics), on what legal basis, for how long, and who can see it?
- Are biometric and ID data encrypted, minimised and deletable on request?
- Are suspicious-activity reporting duties, record-keeping periods and regulator or partner-bank obligations known and assigned to an owner? (Flag for a compliance adviser. Do not give legal conclusions.)
- Data sharing with fraud-intelligence vendors, partner banks and other fintechs: what is shared, under what agreement?

## 10. Build, buy or partner

- Which signals are worth building in-house, and which are better bought (device intelligence, identity and document verification, sanctions and PEP screening, transaction monitoring)?
- Integration points for a vendor: sign-up, first deposit, first withdrawal, payout-account change.
- Cost against loss avoided, and the risk of a single vendor outage (fail-open or fail-closed?).

---

## Report format

For every gap found, report:

- **Severity:** Critical, High, Medium, Low, or Informational
- **Stage:** Onboarding, Inflow, Outflow, Device and Behaviour, Ring Detection, Rules and Scoring, Operations, Customer Impact, or Compliance
- **Abuse case:** Which attack in Step 0 this enables
- **Location:** File, function, flow, rule, or process (with line numbers where possible)
- **Gap:** What control is missing or weak
- **Impact:** What a fraudster can realistically do, and the rough loss or harm
- **Evidence:** The code path, query result, configuration, or observed behaviour
- **Detection today:** Would the team notice? How fast?
- **Recommended control:** A specific, buildable fix, including the action (allow, step-up, hold, block) and where it plugs in
- **False-positive risk:** Which honest users it might affect, and how to soften that
- **Confidence:** Confirmed, High Confidence, or Needs Verification

### Severity guide

- **Critical:** a fraudster can move money out with no meaningful control, and repeat it at scale.
- **High:** a control exists but is easy to bypass, or only covers one channel.
- **Medium:** partial control, slow detection, or heavy reliance on manual review.
- **Low:** a hardening or measurement gap.
- **Informational:** observation or best practice.

Prioritise by loss potential and by how easily a ring could repeat the attack. Distinguish what you confirmed from what you inferred.

## Deliverables

1. **Findings report**, grouped by stage and severity.
2. **Attack walkthrough:** the reference attack from Step 0 traced through this product, step by step, showing where it is stopped, where it is only logged, and where it succeeds.
3. **Baseline measurements:** the numbers you were able to pull (for example mismatched-name deposits, withdrawals within an hour of the first deposit, payout accounts or sender accounts shared by several users). Say which you could not measure.
4. **Phased plan:** each phase shippable on its own, ordered by value for effort. For each phase: scope, the controls, how to ship in shadow mode first, success metrics, and dependencies. A typical order is: measure, quick limits and cooldowns, inflow identity check, risk score and hold queue, ring detection, channel-specific controls, operations and compliance.
5. **Proposed scoring table:** starting signals and weights, with a note that they must be tuned from real data.
6. **Not reviewed:** everything you could not assess and why.
7. **Open questions** for the product, risk and compliance owners.
8. **Summary verdict:** the biggest three exposures, and whether the product could detect and stop the reference attack today. Do not claim the product is "fraud-proof". State only what you found.

Be adversarial about how the controls can be gamed, practical about what a small team can ship, and careful about honest users. A control that blocks real customers is also a failure.

---

## Licence and credits

Copyright © 2026 she-WritesCode (<https://github.com/she-WritesCode>).

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may copy, adapt, and share it, including commercially, as long as you credit she-WritesCode, link the licence, and say if you changed it.
