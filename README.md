# Wayfarer Claims Lab

An independent, fictional Singapore travel claims demonstration, not an insurance policy or real claims service. No real money or messages. No sign-in, secrets, backend, payments, CDN, analytics, or required model download. All examples and document text are invented. The public page is self-contained and fits on ordinary phones.

## Two-minute walkthrough

1. **Flight watch**: choose 179 minutes, then 180 and 420. A simulated verified observation crosses midnight. One S$120 benefit settles; repeated events do not pay twice. Change to Forecast or Ambiguous to see the source gate.
2. **Overview → Review a bag loss**: the compensation decision is absent, so the amount is pending. Add S$140 decision. The calculation is S$380 − S$140 − S$25 = S$215. Choose Senior officer, enter a demo rationale, approve, and inspect Audit & receipts. A standard officer cannot approve it.
3. **Rule studio**: increase authority to S$400. The clean S$380 claim would be automatically eligible, but the prior actual claim retains its original result.
4. **Guest intake**: pick any category, edit fictional details, generate sample evidence, review and submit. The same record appears in the officer desk. Reset starts fresh.

## Build and deploy

`node build.js` regenerates index.html from template.html, engine.js and ui.js. Runtime has zero dependencies. Serve the repository root at any path, or open index.html directly. On GitHub, create an authorised public repository, push the current branch, then Settings → Pages → Deploy from branch → select the branch and root. Keep the .nojekyll marker. Test the final HTTPS URL in a signed-out browser; local verification does not prove service availability. No release claimed here.

Engine tests: `node test.js`. Browser tests: install Playwright (development only) and `npm install --prefix .test-deps --save-exact @sparticuz/chromium@158.0.1`, then `node browser-test.js`. Captured images are synthetic screenshots only. Browser harness serves /demo/ and tests Chromium. Test dependency folder is not committed nor distributed to visitors.

## Architecture and cost (checked 23 Dec 2026)

* Chosen: GitHub Pages public repository on GitHub Free; static committed index.html, no build service dependency or live calls. [Official terms and soft limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), [deployment guide](https://docs.github.com/en/pages/quickstart). Noncommercial portfolio demonstration, not SaaS. Published site limit 1 GB, soft bandwidth 100 GB/month; availability may be throttled or stopped if exceeded. No guarantee of unlimited access.
* Alternative: [GitLab Pages free](https://docs.gitlab.com/user/project/pages/) supports static HTML and default-domain HTTPS but uses CI/CD; [free compute quota](https://docs.gitlab.com/ci/pipelines/compute_minutes/) 400 minutes/month. Not chosen to avoid an extra account/pipeline.
* Uncompressed HTML ~35 KB: approximately 3.5 MB for 100 and 35 MB for 1,000 initial visits, ignoring HTTP overhead, cache and compression. Default target S$0 recurring/S$0 per visit for both hosting within quotas and local inference. No fonts or external asset downloads; system typefaces. Original synthetic training data, JS model and code. Development-only browser tooling is not shipped. China network accessibility, real signed-out HTTPS hosting and slow-connection measurements not established by local test.
* Interfaces: synthetic feed produces verified/forecast/failure observation; document classifier returns type/null + log-score margin and timing; parser returns source spans and typed fields; assessment accepts a case, evidence, bound rule snapshot and remaining aggregate, returns recommendation and blockers; payment adapter uses instruction/attempt/ledger states; draft outbox has no send path. Future production requires protected APIs, durable storage/transactions, independent authentication & authorisation, audited retention, secured identity, API validation and a transactional outbox with idempotent payment reconciliation.

## Rule catalogue and traceability

All rates/limits are **Demo policy**, fictional; Workflow = lifecycle behavior; Public safeguard = device-only simulation. P1 coverage uses issued date 1 March 2032 and trip 10–18 April inclusive; P3 endorsement includes C03 as of 14 April. P2/D1 fixed S$120 after 180 min (once per event); D2 S$40/full 6h capped S$160; D3 min(requested, substantiated, 450) less confirmed recovery, prior same-bag D2 and S$25 excess, cap S$900; D4 eligible cost less recovery and excess, cap S$600; D5 S$60/full 24h up to five units. Aggregate S$2,000/traveller. P3 routing compares originally requested or fixed scheduled benefit to S$250, equality requires senior review. Incomplete evidence blocks automation; prior referral lock remains. See engine.js for editable catalogue and formula rules. Rule studio edits a subset of operational settings, versions new examples, isolates replay. Original issued demo clauses are not rewritten in existing cases.

| Scope | Implementation | Observed |
|---|---|---|
| W1 | Guest stepper, policy/role/category, generator, receipt, retry | Browser T01 partial |
| W2 | Simulated clock, observation validation, frozen start, claim key | Browser T03/T04 partial |
| W3 | Local NB, typed line parser, evidence groups, conflicts, coverage, amount and referral | Engine T02–T10, T14 partial |
| W4 | Queue, detail, source spans, template brief, role decision | Browser T06/T11 partial |
| W5 | Simulated attempts, ledger, held outbox, reconciliation | Browser T12 partial |
| W6 | Versioned numeric settings, isolated clean replay | T13 partial |
| W7 | In-memory log, relationship IDs, JSON export | Browser T15 partial |
| C01–C12 | Category-dependent complete/missing packet and formula/manual route | Engine T02 all 12 |
| D1–D5 | Formula functions using integer cents | Engine T03/T06–T09 |

## Actual verification and limitations

11 grouped engine tests passed, including all 12 complete/missing packets, threshold/freshness, conflict/supersession, authority equality, prior D2, aggregate, fixed benefit calculations, coverage/exclusion/FX/representative gates, isolated replay and filename-independent typed extraction. Five browser groups passed: guest declaration/retry; flight crossing, baggage senior review and confirmed payment; unknown reconciliation; what-if isolation; refresh, narrow mobile layout, independent context, offline after load, no browser storage or external requests/page errors.

Acceptance granularity (partial means demonstrated some but not every required subcase): T01 partial (no durable submission token or full claimant/contact separation); T02 partial (12 categories complete/missing, specialist no payout; not all subtypes); T03 engine passed; T04 partial (midnight/duplicate/anomaly; marketing alias not implemented); T05 partial (canonical key; simultaneous, full correction and multi-traveller tests not verified); T06 engine passed, UI missing→215; T07 engine passed; T08 engine passed; T09 engine passed; T10 partial (not every condition/endorsement tested); T11 partial (senior authority enforced, correction/decline cases not comprehensively tested); T12 partial (unknown checked, pending/failed modes available but no exhaustive retry tests); T13 partial (isolated replay and original ledger tested; outbox invariance not independently asserted); T14 partial (actual text content, duplicate, malformed and embedded instructions; **no OCR/image/PDF**); T15 partial (offline/no storage/reset independent, export privacy not exhaustively audited); T16 partial (Chromium mobile/desktop/local subpath/refresh; no full keyboard accessibility or real HTTPS check).

Genuine AI: locally trained multinomial Naive Bayes synthetic document-heading classifier, executing in browser. Tiny held-out authored set (8 snippets, not externally independent) 8/8 labels including unknowns, exact-heading baseline 3/8. No claim of generalisation or real-world accuracy. Source spans and fields are deterministic typed line parsing, not OCR; summaries and drafts are deterministic templates, not generative AI. No formal independent accuracy/unsafe approval benchmark. Unsupported document formats are explicitly rejected: TXT only, maximum 32 KB. Files remain in memory; no upload to server.

Known material gaps: rules and categories are intentionally simplified, no exhaustive subtype/evidence-equivalents editor; a single item/expense rather than comprehensive multi-item allocation; synthetic feed has no real trip matching or marketing alias resolution; corrections, cross-benefit expense controls and multi-traveller/concurrent settlement not production-grade; dates/role/contact details simplified; no OCR or image/PDF analysis; no secure login, real source or persistence; exports are JSON-only; no complete rule effective-date administration; no operator-grade filter/search, manual extraction correction or exhaustive accessibility review. No real claimant should use this. No real policy or legitimate entitlement is implied. A production release requires independent security, actuarial, legal, accessibility, privacy, and performance review.
