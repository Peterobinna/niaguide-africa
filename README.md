# NiaGuide Africa

Source-based AI guidance for Nigerian university students aged 18-25. Students select an expert, ask a question and inspect supporting passages. AI does not represent or speak for experts. No model training or fine-tuning.

Repository: [Peterobinna/niaguide-africa](https://github.com/Peterobinna/niaguide-africa). Installation instructions below target `main`.

Application: [niaguide-africa.vercel.app](https://niaguide-africa.vercel.app). A deployed service may change independently of a local checkout; record the commit and configuration when reproducing results.

Documentation updated 1 December 2026. This update does not represent a new test run.

## Reports and demonstration

The October assessment files below are historical records, not the latest signed capstone report.

- [Technical report - PDF, five pages](docs/final-product/NiaGuide_Africa_Final_Technical_Report.pdf)
- [Feature/scope table](docs/final-product/SCOPE_ALIGNMENT.md)
- [Testing methods and results](docs/final-product/TESTING_AND_RESULTS.md)
- [Walkthrough Video](https://drive.google.com/file/d/1a59qBcylRGq4s7rvqSYOvx1E6w5DZF06/view?usp=drive_link)
- [Delivery status and remaining steps](docs/final-product/DELIVERY_STATUS.md)

Later evidence: [November testing report](docs/final-product/TESTING_REPORT_2026-11-24.md), [testing summary](docs/final-product/TESTING_SUMMARY_2026-11-24.md), and [paired retrieval results](docs/benchmark/paired-results-2026-11-24.json). The walkthrough link is retained from the submission; its current sharing permissions have not been rechecked in this documentation update.

The older [initial evidence PDF](docs/submission/NiaGuide_Africa_Submission_Evidence.pdf) and [verification history](docs/VERIFICATION.md) are historical, not the current final report.

Historical initial-product demonstration: [Earlier demo video](https://drive.google.com/file/d/1R6rwuW7qhNdAyiyo0ZcjYGGjWyFvZE5s/view?usp=sharing). This is separate from the final walkthrough linked above.

Design references: [Project specification](docs/PROJECT_SPEC.md) and [Design system](docs/DESIGN_SYSTEM.md).

## Current functionality

- Directory, field/country/status filters, expert profiles and continuous chat.
- Historical 31 October snapshot: **24 real profiles, 16 available collections, 211 approved documents, 3,880 passages**. Counts do not certify source rights or audio accuracy.
- Server-side planning, ranked lexical search, evidence selection, citation checks and one bounded generation repair.
- Supabase sign-in, account history, saves, feedback/report controls and protected admin overview/status API.
- October browser records include a successful Joyce answer/source/save journey and an Adesina storage failure **22P05**. That historical failure still needs controlled diagnosis.
- November developer-performed journeys were reported working on desktop Chrome, Microsoft Edge and Opera 140.0.6074.36, and Vivo Y36 Android/Chrome. These checks do not establish compatibility with every device or browser.
- Operator SQL ingestion works; full admin document upload/review UI and research export are incomplete. Embedding rebuild, voice input and audio output are not implemented.

See the scope table: approximately 20 approved collections and vector search were planned; current coverage and lexical retrieval differ.

## Tools and requirements

| Layer | Technology |
|---|---|
| Runtime | Node.js/npm; recorded Windows environments: Node 24.11.1/npm 11.6.2 and later Node 26.13.1/npm 11.20.0 |
| App/UI | Next.js 16.4.6 App Router, React 19.3.0 |
| Language/style | TypeScript 6.0.3, Tailwind 4.3.3, Lucide |
| Validation | Zod 4.6.7 |
| Data/auth | Supabase Auth/PostgreSQL/private storage schema, SDK 2.117.2 |
| AI | Server-side OpenAI SDK 7.23.0; configurable model, default gpt-4.1-mini |
| Search | PostgreSQL full-text ranking plus model query reformulation; no embedding calls |

Exact packages are locked in package-lock.json. Installation/first build needs internet for packages and fonts. Live mode needs Supabase/OpenAI connectivity. No GPU/native mobile runtime is required for the browser client; low-end hardware minimum not benchmarked.

## Installation

Install Git and Node.js/npm first. The versions above are recorded environments, not a complete compatibility matrix.

```sh
git clone --branch main https://github.com/Peterobinna/niaguide-africa.git
cd niaguide-africa
npm ci
```

Configure exactly one mode below. On Windows PowerShell, `npm.cmd` can replace `npm` if script execution is blocked. Restart your terminal after installing Git or Node.js. Keep the committed lockfile; if `npm ci` fails, check that `package.json` and `package-lock.json` come from the same commit before changing dependencies.

### Fresh fictional demo

```sh
npm ci
npm run setup:demo
npm run dev
```

setup:demo creates a demo-only .env.local and refuses to overwrite an existing one. Choose fictional Amara Okeke and ask "How can I explore a career and practise a new skill?" Demo responses are retrieved fictional notes, not live model output; history/feedback stay in the browser. Do not overwrite an existing live configuration.

### Live configuration

For a fresh installation, copy .env.example to .env.local and enter your own values. Never commit/show .env.local.

| Variable | Purpose |
|---|---|
| NEXT_PUBLIC_SUPABASE_URL | Supabase endpoint |
| NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY | Browser-safe key; RLS still essential |
| OPENAI_API_KEY | Server-only credential |
| OPENAI_MODEL | Optional supported structured-output model |
| NEXT_PUBLIC_DEMO_MODE | false live / true fictional demo; rebuild after changing |

For a **new database only**, review/apply migrations in filename order: foundation, catalogue, ranked retrieval, then `202611230001_short_questions.sql`. Configure Supabase auth site URL/callback allowlist. Existing live tables already exist: **do not rerun foundation/catalogue migrations**. Sources need recorded reuse basis, review and linked passages before activation. Do not grant ordinary users source-write/admin access. Document ingestion UI is deferred.

Production:

```sh
npm run build
npm start
```

## Tests and reproducible evidence

```sh
npm run lint
npm run typecheck
npm test
npm run test:db
npm run build
```

Recorded October checks passed lint/typecheck/build and 19 unit tests. Later developer-provided dependency-update logs recorded 21 passing tests, lint/typecheck/build success and zero reported audit findings at that time. These logs are not a new run or a guarantee of security. `npm run test:db` separately exercises the short-question migration in temporary PGlite, without connecting to production or proving production account isolation.

To reproduce the historical HTTP checks, keep `npm start -- --port 3100` running in one terminal and run this in another:

```sh
node docs/final-product/check-http.mjs
```

ASSESSMENT_BASE can select another address. Results overwrite docs/final-product/evidence/http-results.json. This script uses unauthenticated requests and makes no model calls. The older smoke script expects demo mode. Reruns may change timings; update report values if needed.

October recorded local home-page GETs had median 10 ms and p95 13 ms (10 sequential samples); one Joyce answer displayed 8,758 ms. November's five displayed answer-processing times were 7.975, 6.879, 8.564, 5.436 and 6.069 seconds (median 6.879 s), on desktop Chrome over Wi-Fi. Displayed processing time excludes subsequent saving and is not browser-to-result latency. None of these small sequential samples establishes concurrent-user performance.

November manual retests reported short questions saved to history, saved answers retained after refresh, both feedback choices retained, and report confirmation followed by a cleared form. The internal eight-question benchmark found the preselected passage in 1/8 original-search cases and 3/8 combined-search cases. This is retrieval target-hit evidence, not answer accuracy or a comparison with external tools.

## Repository structure

```text
src/app/                Pages, auth callback and API routes
src/app/api/ask/        Request validation, retrieval, generation and storage
src/components/         Reusable form, chat, answer, navigation and history UI
src/lib/                Types, planning, ranking, evidence and service helpers
supabase/migrations/    Tables, RLS, RPCs and ranked retrieval
tests/                  Grounding/conversation regressions
scripts/                Setup, test runner and opt-in diagnostics
docs/final-product/     Five-page report, scope/results, walkthrough guide
docs/original-planning/ Historical planning
```

Local import artifacts may contain licensed full transcripts. Public website excerpt permission is not automatically permission to redistribute complete transcripts in a public repository; confirm redistribution scope before publication. Exclude private participant/research data.

## Request lifecycle and engineering

1. AskForm POSTs expertId, question and bounded recent context to /api/ask.
2. Server validates input, authenticates, reserves an hourly attempt and checks the expert.
3. Structured planner clarifies once or supplies search phrases; earlier conversation is context, not evidence.
4. Database filters approved, rights-cleared expert passages. Up to four searches are deduplicated/rank-fused into at most four passages.
5. Model chooses evidence IDs. Server attaches original quotations and checks output structure and evidence references; one invalid-output repair is allowed. These checks do not prove that the evidence supports every claim.
6. store_guidance saves the result and citations; browser displays an answer, limitation or service error.

Functions, callbacks and composition provide abstraction/separation of concerns. Reusable components are not proof of class inheritance or polymorphism. Exact quotation provenance does not establish semantic correctness.

## Security and limitations

Keys remain server-side; environment files ignored except safe example. RLS/user ownership and source approval/rights gates remain enabled. Live attempts limited to 10/hour/account. Output renders as text; source URLs HTTP(S). Only two bounded exchanges reach the model as context; refresh/expert switch/New chat clear tab context, not saved history.

Outstanding validation includes the historical 22P05 failure, direct cross-account/API and ordinary-user admin access checks, independent semantic-faithfulness assessment, matched external-tool/user-task comparison, concurrent-user end-to-end performance, and broader hardware/accessibility testing. Source rights, transcript accuracy and retention practices require continuing review. The limited device checks and exploratory evaluations above do not establish full NFR compliance. A build pass is not production readiness.

## Deployment and troubleshooting

The application URL above is hosted on Vercel with Supabase providing authentication and data. For another deployment, see the [deployment plan](docs/DEPLOYMENT_PLAN.md), configure environment variables in the host, and set Supabase site/callback URLs for that domain. Rebuild after changing public environment settings. A local clone does not automatically update the hosted app.

- **Demo setup refuses to run:** an existing `.env.local` is deliberately preserved. Review the existing mode before making changes.
- **No eligible sources:** a fresh database needs reviewed source documents and passages. The public code is not a copy of the live corpus.
- **Login/callback fails:** check Supabase site URL, allowed redirects and the configured project URL/key.
- **Hourly allowance reached:** live mode limits attempts to 10 per hour per account. Tests should use an isolated environment and an agreed load plan.
- **Answer cannot be saved:** retain the error category and investigate database/migration state. Do not assume every saving error is the historical 22P05 issue.
- **Installation or build fails:** capture the command, Node/npm versions and error without exposing credentials. Do not use forced dependency upgrades as a substitute for diagnosis.

For a new live setup, all four migration files must be reviewed in order. Applying migrations to an existing project requires checking which have already run; do not recreate its foundation or catalogue. Clone/install instructions do not provision accounts, source permissions or external-service billing.

## Assistance and disclosure

OpenAI Codex assisted with planning, implementation, debugging, tests and documentation. Student review, explanation and course acknowledgement requirements remain the student's responsibility; no claim of independent authorship/full personal code review.

"AI-generated guidance based on selected published sources. NiaGuide does not represent, impersonate or speak on behalf of the featured expert. Check the cited sources before making important decisions."

## Short-question update — 23 November 2026

The form, API and rewritten planner question use a 2–1,200 character rule. A new migration, `supabase/migrations/202611230001_short_questions.sql`, replaces the old 12-character database minimum. Existing databases need this migration too; deploying the app alone does not change the database. Do not rerun the foundation migration on a live database.

`npm run test:db` reproduces the old short-question failure and checks the migration in a temporary local PostgreSQL engine. It keeps existing records and tests short inputs, length limits, authentication, source checks and function permissions. It does not connect to Supabase or certify live RLS/account isolation. See `docs/SHORT_QUESTION_UPDATE.md` for rollout and verification.
