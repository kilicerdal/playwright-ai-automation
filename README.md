# eAI Quality Intelligence

[![Offline checks](https://github.com/kilicerdal/playwright-ai-automation/actions/workflows/offline-ci.yml/badge.svg?branch=main)](https://github.com/kilicerdal/playwright-ai-automation/actions/workflows/offline-ci.yml)
![Node 22+](https://img.shields.io/badge/Node-22%2B-339933?logo=nodedotjs) ![Tests: Playwright](https://img.shields.io/badge/Tests-Playwright-2EAD33) [![MIT license](https://img.shields.io/github/license/kilicerdal/playwright-ai-automation)](LICENSE)

A local Playwright/TypeScript commerce lab combining customer journeys, PostgreSQL transactions, controlled defects and inspectable evidence. AI workflow examples are authored offline fixtures.

**Review in five minutes:** [Reviewer journey](docs/REVIEWER_GUIDE.md) · [Setup and test commands](docs/REVIEWER_GUIDE.md#start) · [Evidence and limitations](docs/EVIDENCE.md) · [Current main CI](https://github.com/kilicerdal/playwright-ai-automation/actions?query=branch%3Amain)

> Deterministic offline validation; no live model calls or AWS uploads on the default path.

[![Conceptual overview of playwright-ai-automation; not an execution screenshot](docs/assets/social-preview.png)](docs/REVIEWER_GUIDE.md)

**New: [inventory and pricing mutation testing](#local-source-mutation-testing).** Follow a surviving mutation through an assertion improvement, inspect six inventory and six pricing defects, and watch the captioned local walkthrough.

**Current policy: offline validation.** Journey plans and AI examples are authored offline fixtures. The dedicated offline CI workflow checks the same deterministic behavior using a disposable PostgreSQL service. Live model APIs and AWS uploads remain disabled, as do the five archived workflows. No API key is needed.

[![V5 guided local showcase](docs/images/v5-showcase.png)](https://github.com/kilicerdal/playwright-ai-automation/releases/download/v5.0.0/v5-showcase-demo.webm)

[Watch or download the short demo](https://github.com/kilicerdal/playwright-ai-automation/releases/download/v5.0.0/v5-showcase-demo.webm) · [V5 release](https://github.com/kilicerdal/playwright-ai-automation/releases/tag/v5.0.0) · [Five-minute walkthrough script](docs/v5-walkthrough.md)

**Recorded local v5.0.0 evidence, not the current CI result.** The silent recording captures actual local browser execution. It includes a healthy control, a simulated stock-restoration fault, its observed mismatch, and evidence export. Pauses pace the recording; they do not simulate execution progress.

## Start locally

Prerequisites: Node.js 22+, npm, PostgreSQL binaries on PATH (or `PG_BIN_DIR`), and Playwright browser binaries for browser checks. Install the project once:

```bash
npm ci
npx playwright install chromium firefox webkit
npm run doctor
npm run showcase:launch
```

Open **http://127.0.0.1:4174/#showtime**. The commerce app is at **http://127.0.0.1:4175**. Its synthetic accounts are `demo` and `buyer2`, both using `demo-pass`.

The launcher checks ports, reuses compatible services, checks or starts the disposable loopback PostgreSQL lab, builds the dashboard, and starts missing processes. Ctrl+C stops only resources it started. It does not install packages, download models, call paid APIs, or deploy infrastructure. See [V5 setup and boundaries](docs/version-five.md).

Launch uses existing report snapshots. A fresh checkout may show missing evidence until you run the release checks:

```bash
npm run db:local:start
npm run verify:v5
npm run test:visual
```

The visual baseline is platform-specific. Review it on your target platform rather than silently replacing it.

## Demonstrate it in five minutes

1. Explain the local-only scope and authored provenance.
2. Run `J-CANCEL` in **Healthy control** mode.
3. Select **Simulated fault: missing stock restoration** and run again.
4. Inspect the first divergence: expected stock **20**, observed **18**.
5. Download safe JSON evidence and show the replay command.

```bash
npm run showcase:replay -- --journey=J-CANCEL --fault=missing-restock
```

The fault runs in a separate disposable schema after the healthy control passes. It does not corrupt the ordinary commerce demo. Results distinguish a passed control, a detected fault, and a fault that the selected journey misses. Infrastructure failures receive no defect-detection credit.

![V5 controlled fault evidence](docs/images/v5-fault-evidence.png)

_Historical local V5 recording; reproduce with the journey above. [Evidence inventory](docs/EVIDENCE.md)._

## Verified local scope

The November 17, 2026 [mutation showcase release](https://github.com/kilicerdal/playwright-ai-automation/releases/tag/mutation-showcase-2026-11-17) passed **322 test executions** in a complete local `npm run verify` run on commit `e628893da5802213b4188bfcb8ddffa0ae86786b`:

| Suite                                                            | Executions |
| ---------------------------------------------------------------- | ---------: |
| Main API, security, AI contracts and four browser/device targets |        245 |
| PostgreSQL integration and journey evaluation                    |         62 |
| Showcase UI, mutation evidence, streaming and request guards     |         15 |

The separate mutation campaign detected **6/6 inventory** and **6/6 pricing** source mutations. Its authored learning example first records a surviving mutation, then detects the same mutation after adding a stock assertion. Both healthy controls pass, and the mutated source hashes match. Nested mutation runs are not added to the 322-test total.

The published v5.0.0 baseline previously recorded 301 executions, including a visual regression check. The existing platform-specific visual baseline was not changed or rerun for this update. Eight authored journey controls and the earlier curated pricing faults remain separate evidence.

These counts describe the dated local release. Current hosted offline results are separate and linked by the CI badge above; neither establishes exhaustive mutation coverage or accessibility certification. [Verification history](docs/verification.md) · [Mutation scope and reproduction](docs/local-mutation-testing.md).

## What is implemented

| Area                  | Working behavior                                                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Guided showcase       | Five manually paced stages, presentation mode, keyboard controls                                                              |
| Interactive execution | Actual streamed step observations, independent expectations, safe downloads, replay CLI                                       |
| Durable commerce      | PostgreSQL migrations, immutable order prices, shared inventory, transactional checkout, simulated cancellation/refund        |
| Reliability           | Checkout replay, competing buyers, rollback, customer ownership, session isolation and CSRF                                   |
| AI workflow contracts | Grounded planning, quarantined drafts, cited investigation, review-only locator proposals and advisory impact selection       |
| AI boundaries         | Strict schemas, independent oracles, source/bundle hashes, human-attested candidate review; no generated JavaScript execution |
| Browser checks        | Four browser/device targets, selected axe scans, keyboard journeys, explicit visual baseline                                  |
| Mutation testing      | Twelve targeted source changes, separate inventory/pricing results, and a survivor-to-detected assertion example              |
| Evidence              | HTML, JUnit, JSON, retained failure traces, content hashes and reproducible execution records                                 |
| Delivery definitions  | Dedicated offline CI plus archived sharded/live-AI/AWS definitions; live services and AWS upload disabled                     |

## AI provenance and zero-spend policy

AI helped develop this project. That is separate from a live model generating tests at runtime. Current examples are **authored offline fixtures** and are labeled that way. They do not interpret an arbitrary question or establish model quality.

`npm run verify` runs the complete `verify:v5` local checks, including mutation evidence generation before the showcase tests. Start the disposable PostgreSQL lab first.

Live CLI commands reject execution, the Studio returns 403 for live requests, and the default OpenAI provider fails before constructing a network client. Mocked SDK contract tests can run locally or in the offline workflow. Saved `.env` credentials stay ignored and are not used for live execution. AWS uploads and the five archived workflows remain disabled even if old secrets exist. The offline workflow receives no provider credentials. Re-enabling live providers or AWS operations requires separate authorization.

These are project controls, not an operating-system network sandbox or a guarantee about unrelated account activity. This application is intended for loopback use. Do not expose its synthetic demo accounts or local runner publicly.

## Useful commands

| Command                                                                 | Purpose                                                                  |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `npm run showcase:launch`                                               | Launch the local lab, commerce app and dashboard                         |
| `npm run showcase:launch -- --check`                                    | Check startup and clean up owned resources                               |
| `npm run verify:v5`                                                     | Full local release checks and refreshed evidence                         |
| `npm run test:visual`                                                   | Check the existing platform visual baseline                              |
| `npm run showcase:replay -- --journey=J-CANCEL --fault=missing-restock` | Reproduce a controlled divergence                                        |
| `npm run journeys:evaluate`                                             | Run all authored journey controls and curated faults                     |
| `npm run ai:demo`                                                       | Produce labeled authored AI workflow examples                            |
| `npm run ai:candidates`                                                 | Validate and quarantine authored candidate examples                      |
| `npm run showcase:record`                                               | Record the actual local UI with the existing Playwright encoder          |
| `npm run test:mutation`                                                 | Run the local inventory/pricing mutations and assertion improvement demo |
| `npm run showcase:record-mutation`                                      | Record the mutation walkthrough locally with captions                    |
| `npm run report`                                                        | Open the detailed Playwright report                                      |

## Design and history

- [V5: guided showcase and streaming runner](docs/version-five.md)
- [V4: independent journey model and lifecycle faults](docs/version-four.md)
- [V3: durable commerce and reviewed candidate evaluation](docs/version-three.md)
- [V2: generation gates, sharded CI and historical test inventory](docs/version-two.md)
- [Architecture](docs/architecture.md), [test strategy](docs/test-strategy.md), and [AI workflow design](docs/ai-workflow.md)

Older documents describe earlier capabilities; the current zero-spend policy overrides their live API and deployment instructions. This is a portfolio reference implementation, with synthetic identities and simulated payments/refunds. Production adoption needs real identity and authorization, managed secrets, operational controls, workload testing, and organization-specific review.

## Local source mutation testing

Run `npm run db:local:start`, then `npm run test:mutation` to challenge inventory and pricing assertions with twelve targeted source mutations against local PostgreSQL. The healthy control runs first; survivors and execution errors fail the command. HTML/Markdown/JSON evidence is written under `artifacts/mutation/`. No live models, AWS uploads or deployment are used. Hosted execution requires the dedicated offline workflow and explicit mutation authorization. See [the local mutation guide](docs/local-mutation-testing.md) for scope, reproduction, and limitations.

### See why the assertion matters

![Mutation testing: healthy baseline, source mutations, and weak versus strong checks](docs/images/mutation-testing.png)

_Recorded local mutation release, November 17, 2026; not a fresh hosted run._

[Watch the local walkthrough](docs/media/mutation-walkthrough.webm) · [Captions](docs/media/mutation-walkthrough.vtt) · [Reproduction and scope](docs/local-mutation-testing.md)

The demonstration removes checkout's inventory deduction. A status-only Playwright check still passes on HTTP 201. A stronger check catches the defect: expected stock **6**, observed **8**. Both variants pass against the healthy application first. This is actual local PostgreSQL/Playwright evidence, not a simulated dashboard result.

After running the mutation campaign, build the showcase and open its **Mutation testing** section:

```sh
npm run showcase:build
npm run showcase
# http://127.0.0.1:4174/#mutations
```

The tab presents the report snapshot, source replacements and actual assertion failures. Missing, invalid or source-stale evidence is shown without success counts. To recapture the silent walkthrough with captions while the showcase is running, use `npm run showcase:record-mutation`, then rebuild the showcase. No model calls or external services are involved.

### From surviving to detected

The Mutation testing tab also follows one authored learning example through three steps: the stock-deduction mutation **survives** a status-only test, a persisted-stock assertion is added, then the **same mutation is detected**. Each test version first passes its healthy control, and matching source hashes show that the application mutation did not change. This comparison is separate from the full campaign totals.

![Surviving mutation, added assertion, and detected defect](docs/images/mutation-recovery.png)

_Recorded local assertion-improvement example from the same mutation release; separate from current CI counts._

Inventory and pricing results are shown separately. Mutation titles describe the business defect, while expandable details retain technical IDs, source changes and actual failure evidence.

## Contributing and maintenance

[Contributing](CONTRIBUTING.md) · [Security reporting](SECURITY.md) · [Dependency maintenance](docs/DEPENDENCY_MAINTENANCE.md).

## License

This project's original code is licensed under the [MIT License](LICENSE), copyright (c) 2026 Erdal Kilic. Third-party dependencies and separately attributed materials retain their own licenses.

## Compatibility and maintenance

[Supported versions, quick/full checks, dependency decisions and upgrade policy](docs/MAINTENANCE.md). Historical evidence stays dated; current CI status is linked above.
