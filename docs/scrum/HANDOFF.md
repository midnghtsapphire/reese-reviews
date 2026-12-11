# Handoff Guide — Reese Reviews

**Date:** April 3, 2026
**Standard:** revvel-standards/MASTER_APP_TEMPLATE.md (Phase 8: Release)

---

## 1. Introduction

This document provides a comprehensive takeover guide for any new developer joining the `reese-reviews.com` project. It outlines the system architecture, required credentials, local setup instructions, and key workflows.

---

## 2. System Architecture

The application is a unified business management and automated review platform built for the "Reese" persona. It integrates Amazon Vine tracking, an ERP Tax Center, and an avatar-based review generation pipeline.

### Core Technologies

*   **Frontend:** React 18, Vite, TypeScript, Tailwind CSS (Glassmorphism UI).
*   **State Management:** Custom stores (`src/stores/`) interacting with Supabase.
*   **Backend & Database:** Supabase (PostgreSQL, Auth, Storage, Edge Functions).
*   **Hosting:** DigitalOcean App Platform (Static Site, SPA routing).
*   **CI/CD:** GitHub Actions (`.github/workflows/ci.yml`, `deploy.yml`), CodeRabbit AI PR reviews.

### Key Integrations

*   **OpenRouter API:** Powers the AI review generation and metadata stripping (`src/services/openRouterService.ts`).
*   **YouTube Data API v3:** Handles automated video publishing and scheduling (`src/services/youtube/youtubeService.ts`).
*   **Plaid & Stripe:** Scaffolded for bank linking and subscription management (UI present, backend pending).

---

## 3. Local Setup Instructions

Follow these steps to run the application locally.

### Prerequisites

1.  Node.js (v22 recommended) and npm.
2.  A Supabase project with the schema applied (`supabase/migrations/20260403_team_a_persistence_migration.sql`).
3.  An OpenRouter API key.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/midnghtsapphire/reese-reviews.git
    cd reese-reviews
    ```

2.  **Install dependencies:**
    ```bash
    npm ci
    ```

3.  **Configure environment variables:**
    Copy the `.env.example` file to `.env` and fill in your Supabase and OpenRouter credentials.
    ```bash
    cp .env.example .env
    ```

4.  **Start the development server:**
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:5173`.

---

## 4. Key Workflows

### Development & Deployment

The project follows the Revvel Concurrent Development Standard.

1.  Create a feature branch: `git checkout -b feat/your-feature-name`.
2.  Commit your changes frequently.
3.  Push your branch and open a Pull Request against `main`.
4.  CodeRabbit will automatically review your PR. Address any comments.
5.  The CI pipeline (lint, typecheck, test, build) must pass before merging.
6.  Upon merge to `main`, the application automatically deploys to DigitalOcean.
7.  **NEVER force-push.** Use `git rebase` to resolve conflicts.

### Review Generation Pipeline

The core value of the application is the automated review generation pipeline.

1.  **Import:** Users import Amazon Vine items via CSV or manual entry.
2.  **Generate:** The `ReviewPublishingWizard` guides the user through generating AI content using OpenRouter.
3.  **Assemble:** An avatar (stock or custom) is selected, and media is uploaded to Supabase Storage.
4.  **Publish:** The finalized review is published to the site and optionally auto-posted to YouTube.

---

## 6. New Documents Added (April 5, 2026)

The following documents were added to address the compliance and agent-completion issues raised in GitHub Issue #issue:

| Document | Purpose |
| :--- | :--- |
| [`docs/BACKLOG.md`](../BACKLOG.md) | **Master product backlog.** Single source of truth for all outstanding work. Agents and users must read this first and update it on every session. |
| [`docs/AGENT_COMPLETION_GUIDE.md`](../AGENT_COMPLETION_GUIDE.md) | **Why agents don't finish apps.** Root cause analysis + the playbook to guarantee completion. Required reading for all agents. |
| [`docs/ROLLOUT_PLAN.md`](../ROLLOUT_PLAN.md) | **Safe live-app rollout procedures.** Risk-tiered deployment strategy + rollback procedures for all failure scenarios. |

### What Was Completed This Session (May 21, 2026 — S2M / Issue: s2m)
- **S2M Abbreviation** — Added `S2M = Ship to Market` to `AGENTS.md` with full glossary table (S2M, WR, PR, ETV, FTC). Also corrected AGENTS.md project-specific context (was still showing Sessiono template).
- **GO_TO_MARKET.md ✅** — Created with deep research: Amazon Vine market size, creator economy data ($250B, Goldman Sachs 2023), IRS ETV guidance, FTC AI disclosure requirements, competitive analysis (Helium 10, Jungle Scout, TurboTax), pricing strategy (Free/$9.99/$24.99), launch strategy (Reddit/YouTube/Facebook/TikTok), SEO keyword targets, and 90-day S2M KPIs.
- **BRAND_GUIDELINES.md ✅** — Created with steel/neutral palette documentation, typography (Playfair Display + Inter), voice/tone guide, logo usage rules, UI component standards, WCAG 2.1 AA requirements, and banned color list.
- **SECURITY.md ✅** — Created with vulnerability reporting protocol, security architecture (auth, RLS, secrets), pre-commit scanning, CI/CD security gates, known gaps and remediation status, and incident response matrix.
- **`.github/copilot-setup-steps.yml` ✅** — Created to fix WR auto-process: pre-installs npm deps, runs test baseline, typecheck, and build so the Copilot coding agent environment is ready immediately.
- **CHANGELOG.md ✅ (RR-507)** — Reformatted to Keep-a-Changelog standard: single `# Changelog` header, consistent `## [X.X.X] - YYYY-MM-DD` version headers, standard sections (Added/Changed/Fixed/Security), version comparison links at bottom.
- **vineReviewStore.test.ts fix ✅** — 2 tests used `reviewDeadline: "2026-05-15"` (past date); auto-overdue logic caused test failures. Updated to `2099-12-31`. All 245 tests now passing.
- **BACKLOG.md** — S2M items added as completed; RR-507 marked Done.

### What Was Completed This Session (April 25, 2026)
- **Product Image Scraper** — new `productImageScraper.ts` service scrapes images from Amazon listing, Amazon international reviews (UK/DE/JP/CA/AU/IN), Walmart, and Target. Demo mode fallback when no proxy configured. 19 new tests.
- **Automation Mode Selector** — 5 modes (Full Auto / Video Only / Photos Only / Review Only / Manual) controlling what gets AI-generated per item. Global default in toolbar + per-item selector in add form. Mode badge on item cards. Generation logic conditionally skips steps based on mode.
- **`amazonUrl` field** — ASIN auto-extraction from pasted Amazon URLs.
- **Supabase migration** — `20260425_vine_automation_fields.sql` adds `amazon_url`, `automation_mode`, `scraped_images` columns.
- **6 Devin Review bug fixes** — image type classification, photos_only mode OpenRouter independence, bulk generate manual item filtering, scrapedData conditional writing, form default sync, migration for new columns.
- **Tests:** 247 passing (228 existing + 19 new). Build, lint, typecheck all clean.
- **PR #51:** https://github.com/midnghtsapphire/reese-reviews/pull/51

### What Was Completed This Session (April 28, 2026)
- **Navbar cleanup (Business tabs)** — removed duplicate authenticated-only Business links and off-brand purple inline styling, leaving a single consistent Business entry in the main nav.
- **Regression test** — added `src/components/Navbar.test.tsx` to ensure only one Business menu item renders.
- **Tests:** `npm test` passes locally.

### What Was Completed Previous Session (April 6, 2026 — Sprint 4 fifth iteration)
- **RR-411 ✅** — Matched site background to the logo backdrop:
  - Added shared page gradient variables using the logo colors (#0f0f1a → #1a1a2e → #16213e), applied to the body and `gradient-dark-surface`, and mirrored into accessibility modes so the whole page matches the logo background.
  - Tests: `npm test` (226 passing). Build: `npm run build` (success; existing chunk size warning remains).

### What Was Completed Last Session (April 5, 2026 — Sprint 4 fourth iteration)
- **RR-501 ✅** — 38 unit tests for `plaidClient.ts`:
  - `src/lib/plaidClient.test.ts`: AMAZON_VINE_FLAG_RULES integrity (rule fields, vine/seller/prime specifics), `classifyTransaction` (Vine, AWS, Adobe, BestBuy, unrecognized), `getPlaidTransactions`/`savePlaidTransactions`/`updatePlaidTransaction` CRUD + error paths, `getPlaidAccounts`, `PlaidConfig` lifecycle, `getPlaidDeductionSummary` (taxYear filter, write_off_percentage, by_category grouping), DEMO_ACCOUNTS/DEMO_TRANSACTIONS empty check.
- **RR-502 ✅** — 65 unit tests for `reviewPipeline.ts`:
  - `src/lib/reviewPipeline.test.ts`: `extractProsAndCons` (positive/negative/caps/fallback/empty), `generateExcerpt` (short/long/sentence-break/ellipsis/default), `generateVerdict` (sentence extraction/rating fallbacks), `convertToPipelineReview` (full AmazonReview→PipelineReview conversion, AvatarChoice, isFeatured, affiliateLink), `enrichReview` (AvatarChoice: reese|revvel, status advance, enrichedAt), `markEnriched`, `publishReview` (no-dup upsert, reviewStore sync), `bulkPublish`, `unpublishReview`, `overrideCategory`, `deletePipelineReview`, query helpers, `bulkImport`/`incrementalSync`.
  - Total test suite: **226 tests, all passing**.
- **RR-405 ✅** — MetaAutoPost.tsx brand color fix:
  - Replaced off-brand `border-purple-500`, `text-purple-400`, `bg-purple-500`, `bg-slate-800`, `bg-slate-700` with `steel-border`, `text-primary`, `bg-primary`, `glass-card`, `bg-muted` (steel/glass brand palette).

### What Was Completed Last Session (April 5, 2026 — Sprint 4 third iteration)
- **RR-404 ✅** — Stripe checkout: `src/lib/stripeClient.ts` + `PaymentsDashboard.tsx` rewrite; `@stripe/stripe-js` v9.
- **RR-406 ✅** — TypeDoc pipeline: `typedoc.json` + `npm run docs` + CI job.
- **RR-409 ✅** — Marked done (App.tsx already fully lazy-loads all routes).

### What Was Completed This Session (August 8, 2026 — Issue #69 / RR-508)

- **Corrupted deploy workflow fixed** — `.github/workflows/deploy.yml` had two workflows mashed into one file (from `auto-package-badges[bot]`). Rewrote as a single valid pipeline: `ci` (lint + typecheck + test + build) → DigitalOcean `deploy` → `notify`.
- **Secrets redacted from `.do/app.yaml`** — removed committed Supabase URL/key and OpenRouter API key; env vars are now `type: SECRET` only. **Human must rotate the leaked OpenRouter key in Doppler/DO.**
- **Dependency audit** — `npm audit fix` cleared critical/high advisories reachable without breaking upgrades (Vitest ≥3.2.6, postcss, rollup, ws). Remaining: moderate vite/esbuild (needs Vite 8 major) and react-router (needs v7 major).
- **Lint** — fixed `react-hooks/exhaustive-deps` warnings in `ReviewEnricher.tsx`.
- **Tests** — 251 passing including new `deployWorkflow.test.ts` guards. Lint 0 errors, typecheck clean, build succeeds.
- **Note on issue body:** CircleCI job 10890 URL points at `midnghtsapphire/revvel-standards`, not this repo. That failure cannot be fixed from reese-reviews; open/track it in revvel-standards (similar open issues: #16904, #16865).

### What Was Completed This Session (November 19, 2026 — github-free-toolkit PR check, PR #98)

- Git-Master added `.circleci/toolkit.yml` with an advisory `pr-hygiene-check` job (WR revvel-standards#18494). Review found that it skipped itself because `CIRCLE_PULL_REQUEST` is empty on CircleCI GitHub App pipelines; it now looks the PR number up from the pipeline value or the GitHub commit-to-PR API instead. It never fails the build.
- The job needs the CircleCI context `github-free-toolkit` (read-only `GH_TOKEN`, created by Secret) and the `toolkit` pipeline Secret registered for `.circleci/toolkit.yml`.
- Not in this PR: the repair of `.circleci/config.yml` (PR #100) and the dependency CVE fixes, which another worker owns.
- Next agent: after PR #98 merges, check one run's step log to confirm the check ran, then read `docs/BACKLOG.md` as usual. — Git-Master

### What Was Completed This Session (December 11, 2026 — Issue #103)

- **npm majors:** `vitest` 5.1.2, `vite` 8.4.2, `zod` 4.6.7, `react-router-dom` 7.18.7, `@vitejs/plugin-react-swc` 4.3.3. `npm audit` critical and high are 0. Four moderate dev advisories remain because the suggested fix downgrades `typedoc` and `@tailwindcss/typography`.
- **Trivy MEDIUMs:** `react-router` via the 7.18.7 bump, `pytest` 9.2.0, `python-dotenv` 1.2.4. Trivy v0.76.2 reports 0 on the scanned manifests. No new ignore entry.
- **Python:** `python-multipart>=0.0.30` installs 0.0.34. Root tests 13 passed, amazon-rules 18, review-image 30, review-pr plus review-poster 25.
- **JS:** typecheck clean, lint 0 errors / 11 warnings, 275 tests, production build succeeds. Browser check of `/`, `/submit`, `/about`, `/reviews`, `/faq`, and a 404 had 0 console errors.
- **Next agent:** read `docs/BACKLOG.md`. The four moderate dev advisories are the leftover from this issue. Do not downgrade `typedoc` or `@tailwindcss/typography` to clear them.

### What's Next (Highest Priority for Next Session)

1. **Rotate leaked OpenRouter key** (human / Doppler) — previously committed in `.do/app.yaml`
2. **RR-601** — Wire CrossMarketSeeder to live OpenRouter API (High)
3. **RR-602** — Implement real HeyGen avatar video generation (High)
4. **RR-503** — Add TSDoc comments to all `src/lib/*.ts` files (Medium)
5. **Backend scraper proxy** — build the proxy service at `VITE_SCRAPER_PROXY_URL` to handle real image scraping (Amazon/Walmart/Target) in production mode
6. **RR-604** — Newsletter confirmation email via Supabase Edge Function

> Next agent: **read `docs/BACKLOG.md` first.** Pick the highest-priority `To Do` item. Update its status. Update this HANDOFF.md when done.

*   **Supabase Issues:** Verify your `.env` credentials and ensure RLS policies are correctly configured. Check the Supabase dashboard logs for errors.
*   **Build Failures:** The CI pipeline runs `npx tsc --noEmit` and `npm run build`. Ensure all TypeScript errors are resolved locally before pushing.
*   **Deployment Errors:** Check the DigitalOcean App Platform deployment logs. Ensure the `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` environment variables are set in the DigitalOcean dashboard.
*   **Standards:** Refer to the `revvel-standards` repository for detailed guidelines on code review, auto-documentation, and the master app template.
