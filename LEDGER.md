# LEDGER: reese-reviews

Work log per revvel-standards `WRITE_AS_YOU_GO_STANDARD.md`. Append-only. Newest first.
This file was created on 2026-11-19. No earlier entry exists.

## 2026-12-11 12:55 America/Denver — Cursor cloud agent — follow-up because PR #105 merged without the Node image fix

- **Actor:** Cursor cloud agent
- **Requested by:** merge of PR #105 by midnghtsapphire at 2026-12-11 19:47 UTC. Merge commit `f6272d83f46273f2ffb5e7688a60f64859208bf6` contains `4735bb9` only.
- **Role:** executed
- **Files:** `docs/BACKLOG.md` (inbox row marked Done); `CHANGELOG.md` (Node floor sentence added); this ledger entry. The image change itself is the cherry-picked commit above this entry.
- **What was done:** `d3db9c3` was not an ancestor of `daily/2026-11-19` after the merge. Cherry-picked it onto a new branch from that daily tip (the image change is the parent commit of this note). Inbox no longer says In Review. The completed-archive row stays, because the dependency work is merged.
- **Commits / PRs:** follow-up PR into `daily/2026-11-19`. Not merged by this agent.

## 2026-12-11 12:50 America/Denver — Cursor cloud agent — Review Desk CI image for Vite 8 (issue #103)

- **Actor:** Cursor cloud agent
- **Requested by:** CircleCI job `review-desk-frontend` on the push pipeline for `4735bb9` (run `14e83025-03e5-44da-84d6-a05fe8e96bcf`, job `0522776b-8437-4be9-a209-460ab0b00ec0`).
- **Role:** executed
- **Files:** `.circleci/config.yml`; `CHANGELOG.md`; `LEDGER.md`. No `.github/workflows` file was edited.
- **What was done:** `review-desk-frontend` now uses `cimg/node:22.21`. The `cimg/node:20.18` line is commented out, not deleted. Vitest 5 / Vite 8 failed at startup with `Cannot find module '@rolldown/binding-wasm32-wasi'` after npm's optional-dependency bug on that image. The `ci` workflow on the same commit, which uses `cimg/node:22.21`, succeeded (lint, typecheck, test, build, trivy). `docker-build` succeeded too.
- **Sources:** MEASURED: `get_run_failure_report` for run `14e83025-03e5-44da-84d6-a05fe8e96bcf`. The failed step is "Vitest for Review Desk", exit 1, before any test ran.
- **Commits / PRs:** PR #105.

## 2026-12-11 12:45 America/Denver — Cursor cloud agent — npm majors and Trivy MEDIUMs (issue #103)

- **Actor:** Cursor cloud agent
- **Requested by:** GitHub issue #103, assigned to midnghtsapphire. The work request is the issue body (remaining `npm audit` majors after #102, plus Trivy MEDIUMs).
- **Role:** executed
- **Files:** `package.json`; `package-lock.json`; `vite.config.ts`; `vitest.config.ts`; `src/pages/FAQ.tsx`; `requirements.txt`; `tools/amazon-rules/requirements.txt`; `tools/review-image/requirements.txt`; `CHANGELOG.md`; `LEDGER.md`; `docs/BACKLOG.md`; `docs/scrum/HANDOFF.md`. No `.github/workflows` file was edited. No Trivy ignore was added. Nothing in this ledger or the changelog was deleted.
- **What was done:** Bumped `vitest` 3.2.7 to 5.1.2 (the critical `tinypool` package is no longer in the tree), `vite` 5.4.19 to 8.4.2, `zod` 3.25.76 to 4.6.7 (no source imports `zod`), and `react-router-dom` 6.30.1 to 7.18.7. `@vitejs/plugin-react-swc` 3.11.0 to 4.3.3 so its peer range includes Vite 8. `npm audit fix` without `--force` cleared `cross-spawn`, `dompurify`, `unzipper`, and `ws`. Alias paths use `import.meta.dirname`. FAQ had two `getFAQs` imports; Rolldown refuses the second, so the duplicate line is gone and the `searchFAQs` import stays. Python: `python-dotenv` 1.2.4, `pytest` 9.2.0 (root and amazon-rules), review-image `pytest>=9.2.0`. `pytest-asyncio` 1.5.0, `pytest-httpx` 0.36.2, and `httpx` 0.28.1 are what those plugins require so `pip install -r requirements.txt` still resolves. Old pins are comments.
- **Decisions:** Did not `npm audit fix --force`. That command would downgrade `typedoc` to 0.23.25 and `@tailwindcss/typography` to 0.5.4. Those four remaining moderates are dev-only. CI Trivy does not pass `--include-dev-deps`, and a scan with that flag still shows only those same moderates (`minimatch` 10.2.6, `postcss-selector-parser` 6.0.10), not `react-router`, `pytest`, or `python-dotenv`. No `.trivyignore.yaml` entry was added for them.
- **Sources:** MEASURED on Node v22.24.0 / npm 10.9.9 and Python 3.12.3. `npm run typecheck` exit 0. `npm run lint` exit 0, 11 warnings, 0 errors. `npm test -- --run` 20 files, 275 tests passed (Vitest 5.1.2). `npm run build` succeeded (Vite 8.4.2). `npm audit` metadata: 0 critical, 0 high, 4 moderate. `npm audit --omit=dev`: 0 total. Installed from `requirements.txt`: python-multipart 0.0.34, pytest 9.2.0, python-dotenv 1.2.4, httpx 0.28.1, pytest-asyncio 1.5.0, pytest-httpx 0.36.2. `/tmp/rr-venv/bin/python -m pytest -q tests`: 13 passed. amazon-rules: 18 passed. review-image: 30 passed. `scripts/review-pr` plus `agents/review-poster/tests`: 25 passed. Trivy v0.76.2 `fs` with `--scanners vuln,misconfig,secret --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1`: exit 0; package-lock, both scanned requirements files, both Dockerfiles, and the `vitest.config.ts` secret check are 0. A MEDIUM vuln scan of the same three manifests is also 0. Browser: home, Submit Review click to `/submit`, `/about`, `/reviews`, `/faq` (heading "Frequently Asked Questions"), and an unknown path (404 "Page Not Found") loaded with 0 console errors.
- **Commits / PRs:** branch `cursor/issue-103-npm-majors-trivy-mediums-c3b3`, PR into `daily/2026-11-19`. Closes #103.
- **Open / handoff:** The four moderate dev advisories stay until `typedoc` and `@tailwindcss/typography` can take patched `minimatch` and `postcss-selector-parser` without a downgrade. `pytest-asyncio` 1.5 prints a deprecation if `asyncio_default_fixture_loop_scope` is unset; tests still pass. A root `pytest.ini` was not added, because CircleCI installs plain `pytest` for the review-pr job and an unknown option would warn there.

## 2026-11-19 18:05 America/Denver — Git-Master — merge daily/2026-11-19 again into the toolkit branch (PR #98)

- **Actor:** Git-Master
- **Requested by:** Audrey Evans (t133u, 19 Nov 2026): "ya fix it all and merge it".
- **Role:** executed
- **Files:** `LEDGER.md` (conflicts resolved by keeping every entry from both sides); `CHANGELOG.md` (merged cleanly). The rest comes from the base: PR #100 (repaired `.circleci/config.yml`, docker-build job).
- **What was done:** Merged the base `daily/2026-11-19` into `git-master/toolkit-ci-18494` again with a normal merge. `.circleci/toolkit.yml` is unchanged and still its own file. No force-push, nothing deleted.
- **Commits / PRs:** PR #98.

## 2026-11-19 17:10 America/Denver — Git-Master — docker-build job and narrow Trivy ignore (issue #99 follow-up)

- **Actor:** Git-Master
- **Requested by:** TriageChief (prove the Docker build in CI; the ignore for the fake test JWT) and Audrey Evans in her own chat, t133u: "ya fix it all and merge it". The Audrey quote is `RELAYED` by the dispatcher.
- **Role:** executed
- **Files:** `.circleci/config.yml` (one job and one workflow appended); `.trivyignore.yaml` (new); `trivy.yaml` (new); `CHANGELOG.md`; `LEDGER.md`.
- **What was done:** `docker-build` uses `setup_remote_docker` to build `Dockerfile` and `Dockerfile.api`, checks `id -u` is not 0 in both images and runs `nginx -t` in the web image. It pushes and deploys nothing. The ignore file names rule `jwt-token` and path `vitest.config.ts` only; `trivy.yaml` makes Trivy read it. A local Trivy v0.76.2 run showed the finding suppressed and no other finding hidden.
- **Found by the new job:** the first `docker-build` run built both images (web uid 101, api uid 100) but `nginx -t` failed: the image's `nginx.conf` has `pid /run/nginx.pid;`, so my `sed` for `/var/run/nginx.pid` did not apply. Fixed in a new commit: the `sed` matches any pid path, the old line is kept as a comment, and the build fails if the edit does not apply.
- **Decisions:** A plain `.trivyignore` cannot be scoped to a file, so the YAML form is used. The test JWT was not changed. No CVE or Dockerfile finding was ignored.
- **Sources:** MEASURED: `circleci config validate` passes (10 jobs, 6 workflows). The docker-build result is on the PR's CircleCI run.
- **Commits / PRs:** PR #100.
- **Open / handoff:** Base `daily/2026-11-19` was merged into this branch after #102 (the CVE fixes) landed. `LEDGER.md` conflicts with #102's were resolved by keeping every entry.

## 2026-11-19 17:40 America/Denver — Git-Master — merge daily/2026-11-19 into the toolkit branch (PR #98)

- **Actor:** Git-Master
- **Requested by:** Audrey Evans (t133u, 19 Nov 2026): "ya fix it all and merge it".
- **Role:** executed
- **Files:** `LEDGER.md` (add/add conflict resolved by keeping every entry from both sides); `CHANGELOG.md` (merged cleanly). The rest comes from the base: the dependency CVE fixes (#102).
- **What was done:** Merged the base `daily/2026-11-19` into `git-master/toolkit-ci-18494` with a normal merge. No force-push, nothing deleted.
- **Commits / PRs:** PR #98.

## 2026-11-19 17:05 America/Denver — Git-Master — fix the PR-number guard in the toolkit job; add the BACKLOG and HANDOFF entries

- **Actor:** Git-Master
- **Requested by:** TriageChief, 19 Nov 2026 (review of PR #98: Bugbot Medium at `.circleci/toolkit.yml` lines 45-48, plus the Devin docs flag). `RELAYED`: not Audrey's own words. Audrey (t133u, 19 Nov 2026): "ya fix it all and merge it".
- **Role:** executed
- **Files:** `.circleci/toolkit.yml`; `docs/BACKLOG.md` (Inbox row added); `docs/scrum/HANDOFF.md` (dated section added); `CHANGELOG.md`; `LEDGER.md`.
- **What was done:** Replaced the `CIRCLE_PULL_REQUEST` early exit with a three-step lookup: that variable, then `pipeline.event.github.pull_request.number`, then `gh api .../commits/$CIRCLE_SHA1/pulls`. The job logs which source found the number. Still advisory; every path ends in `exit 0`.
- **Decisions:** No `.github/workflows` file touched. No job deleted. `pipeline.trigger_parameters.github_app.*` was not used because CircleCI marks it deprecated.
- **Sources:** CircleCI docs (variables reference, pipeline values), read 19 Nov 2026.
- **Commits / PRs:** PR #98.
- **Open / handoff:** Confirm in the CircleCI step log that the check ran for the PR instead of skipping.

## 2026-11-19 17:00 America/Denver — Git-Master — fix HIGH dependency CVEs (issue #101)

- **Actor:** Git-Master
- **Requested by:** TriageChief (separate WR and draft PR for the CVEs), then Audrey Evans in her own chat, t133u: "ya fix it all and merge it". The Audrey quote is `RELAYED` by the dispatcher.
- **Role:** executed
- **Files:** `package-lock.json`; `requirements.txt`; `CHANGELOG.md`; `LEDGER.md` (new). `package.json` did not change.
- **What was done:** Ran `npm audit fix` without `--force` (Node 22.23.5, npm 10.9.9, the major version CI uses). Changed `python-multipart==0.0.22` to `>=0.0.30` and commented out the old pin. Trivy v0.76.2 with the CI flags: HIGH went from 21 (npm) and 2 (pip) to 0 and 0. MEDIUM went from 15 to 2 (npm) and from 3 to 2 (pip).
- **Decisions:** No `--force`, no Trivy ignores. Two nested transitive major bumps came from npm itself: `brace-expansion` 2.1.4 to 5.0.13 and `minimatch` 9.0.9 to 11.0.9 under `@typescript-eslint/typescript-estree`.
- **Sources:** MEASURED: `npm run typecheck` clean; `npm test` 20 files and 275 tests pass; `npm run lint` 0 errors, 11 warnings (same kind as before); `npm run build` succeeds. NOT TESTED: the Python side (`python-multipart>=0.0.30` with the pinned FastAPI) was not installed or run on the box.
- **Remaining after the fix:** Trivy MEDIUM only: `react-router` (2, fix needs 7.x, a major), `pytest` (2, fix needs 9.x), `python-dotenv` (1, fix is 1.2.2). `npm audit` still lists `vitest`/`tinypool` (critical), `vite` and `zod` (high) as needing `--force` major bumps; Trivy does not flag them at HIGH with `--ignore-unfixed`. Left for a separate decision.
- **Commits / PRs:** branch `git-master/fix-high-cves-101`, draft PR into `daily/2026-11-19`.
- **Open / handoff:** `LEDGER.md` is also created by PR #98 and #100; the second and third to merge need a trivial conflict fix (keep all entries).

## 2026-11-19 16:50 America/Denver — Git-Master — run both containers as non-root (Trivy DS-0002, issue #99 follow-up)

- **Actor:** Git-Master
- **Requested by:** TriageChief, 19 Nov 2026 (fix DS-0002 rather than ignore it). `RELAYED`: not Audrey's own words.
- **Role:** executed
- **Files:** `Dockerfile`; `Dockerfile.api`; `CHANGELOG.md`; `LEDGER.md`.
- **What was done:** `Dockerfile` final stage (nginx:alpine): chown `/var/cache/nginx` to the image's `nginx` user (uid 101), move the pid file from `/var/run/nginx.pid` to `/tmp/nginx.pid` and comment out `user nginx;` in `/etc/nginx/nginx.conf` with one `sed`, then `USER nginx` before `CMD`. `Dockerfile.api` (python:3.12-slim): `addgroup --system app && adduser --system --ingroup app app`, chown `/app` to it, `USER app` before `CMD`. No line was deleted; the new lines are additions.
- **Decisions:** Runtime writes were found by reading the code. `app/stages/s7_assembly.py` uses `tempfile.TemporaryDirectory()` and `app/utils/ffmpeg_helpers.py` writes beside its output path, which comes from that temp dir, so `/tmp` is enough. `docker-compose.yml` bind-mounts `./app` for development; I found no code that writes there. Ports 8080 and 8000 are above 1024. `trivy-fs` and all 9 CircleCI jobs are unchanged.
- **Sources:** MEASURED: `trivy config` v0.76.2 (the version CI uses) reports 0 misconfigurations for both Dockerfiles. NOT TESTED: neither image was built or run, because the box has no Docker. The `sed` was tested only on a sample of the stock nginx.conf lines.
- **Commits / PRs:** PR #100.
- **Open / handoff:** TriageChief reviews. Anyone with Docker should run `docker build` for both files, and `docker run` the web image to confirm nginx starts as `nginx`.

## 2026-11-19 18:00 America/Denver — Git-Master — repair duplicated .circleci/config.yml (issue #99)

- **Actor:** Git-Master
- **Requested by:** TriageChief, 19 Nov 2026, for WR midnghtsapphire/revvel-standards#18494. `RELAYED`: not Audrey's own words.
- **Role:** executed
- **Files:** `.circleci/config.yml` (merged into one config; nothing removed except by commenting out three duplicate key lines); `CHANGELOG.md`; `LEDGER.md` (new).
- **What was done:** The file was the 71-line config from merge parent `51680d83` followed by the 221-line config from merge parent `21709bb8`, joined by merge `39cf575a`. It is now one config: parameters `run_review_image`, `run_image_process_queue`, `run_product_import`; jobs `lint-typecheck-test-build`, `trivy-fs`, `review-image-test`, `image-process-queue`, `review-completeness`, `review-desk-frontend`, `review-poster-tests`, `review-poster-site`, `product-import`; workflows `ci`, `review-image-tests`, `image-process-queue`, `product-import`, `review-poster-on-main`. The second half's `version: 2.1`, `jobs:` and `workflows:` lines are kept as YAML comments.
- **Decisions:** No renames: there were no job or workflow name collisions. The `ci` workflow has no `when:` guard, as before, so it runs with the review-image workflows on non-main branches. That behavior was already written into the two halves and was not changed.
- **Sources:** MEASURED: `circleci config validate` (CLI 1.18.0) fails on main's file ("Unable to parse YAML") and passes on the repaired file. Both parents of `39cf575a` validate on their own. A script parsed the two original halves separately and checked that the merged jobs, workflows and parameters equal their union, and that every original line is still in the file except the three duplicate key lines, now comments.
- **Commits / PRs:** branch `git-master/repair-circleci-config-99`, draft PR into `daily/2026-11-19`.
- **Open / handoff:** CI-config change: needs Audrey's yes (revvel-standards AGENTS.md B5). Once this lands, the CircleCI project must still be followed for any of it to run. TriageChief reviews. Not marked ready. The branch `git-master/toolkit-ci-18494` (PR #98) also creates `LEDGER.md`; whichever merges second needs a trivial conflict fix (keep both entries).

## 2026-11-19 16:50 America/Denver — Git-Master — CircleCI pipeline `toolkit` registered for `.circleci/toolkit.yml`

- **Actor:** Git-Master
- **Requested by:** Secret and TriageChief, 19 Nov 2026 (push a commit to get the first run). `RELAYED`: not Audrey's own words.
- **Role:** executed
- **Files:** `LEDGER.md` only.
- **What was done:** Secret registered a CircleCI pipeline named `toolkit` for this repository. It reads `.circleci/toolkit.yml` and triggers on PR opened or pushed, plus default-branch and tag pushes. This entry is the commit that triggers its first run. The context `github-free-toolkit` (GH_TOKEN) already exists.
- **Decisions:** None. No config was changed in this commit.
- **Sources:** Secret's message to Git-Master, 19 Nov 2026.
- **Commits / PRs:** PR #98.
- **Open / handoff:** Check that `pr-hygiene-check` runs green on this PR.

## 2026-11-19 17:25 America/Denver — Git-Master — github-free-toolkit in CircleCI (WR midnghtsapphire/revvel-standards#18494)

- **Actor:** Git-Master
- **Requested by:** Audrey Evans, 19 Nov 2026, relayed by TriageChief in WR midnghtsapphire/revvel-standards#18494. `RELAYED`: this is the WR scope, not Audrey's own words.
- **Role:** executed
- **Files:** `.circleci/toolkit.yml` (new); `CHANGELOG.md`; `LEDGER.md` (new); `Library/README.md` (new). `.circleci/config.yml` was not touched.
- **What was done:** Added `pr-hygiene-check` (advisory, always exits 0) in its own workflow `pr-hygiene-advisory`. It fetches github-free-toolkit at `2b7fcd8004f4a6f21703bba10dab4ef52204a276`.
- **Decisions:** The new jobs are in their own file because `.circleci/config.yml` on main holds two configs pasted together (duplicate `version`, `jobs` and `workflows` keys) and does not parse. It was left as it is. The branch `daily/2026-11-19` was created from `main` at `81c45703`, because the only existing daily branch, `daily/2026-10-31`, is 60 commits behind main and has no `.circleci` folder.
- **Sources:** MEASURED: `circleci config validate` (CLI 1.18.0) reports `.circleci/toolkit.yml` valid. The same command reports main's `.circleci/config.yml` invalid ("Unable to parse YAML").
- **Commits / PRs:** branch `git-master/toolkit-ci-18494`, draft PR into `daily/2026-11-19`.
- **Open / handoff:** `.circleci/config.yml` is repaired by a separate draft PR (issue #99, TriageChief's request, `RELAYED`). Secret creates the CircleCI context `github-free-toolkit` (GH_TOKEN). The weekly report is scheduled only in revvel-standards; a first version of this PR also carried it and a new commit removed it. TriageChief assigns a non-author reviewer. Not marked ready.
