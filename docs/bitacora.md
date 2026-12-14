# Bitácora: Fresco QA

Append-only project log. Every relevant milestone adds one entry at the bottom: what was done, why, what comes next. It exists so a new session does not re-derive the project from scratch.

## Rules

- **Append only.** Never edit, reorder or delete an earlier entry.
- **Append without reading.** Adding an entry never requires reading this file. Add the text at the end with a shell append (`printf '...' >> docs/bitacora.md`), nothing else. Read the file only when someone asks, or once at the start of a new session for context.
- **When to write.** When a deliverable is closed (a plan, a session report, a test suite, the pipeline), when a decision changes the course of the project, or when a bug is confirmed. Never for small edits, text tweaks or exploratory work with no result.
- **Entry format.** `## YYYY-MM-DD - short title`, then three lines: `**What**`, `**Why**`, `**Next**`. Entries are in English, carry no secrets, no emails and no passwords, and name sources by file path.
- **Rotation.** When the entry count passes 50, count with `rg -c '^## ' docs/bitacora.md` (a count, not a read), move the file to `docs/bitacora-<first-date>-to-<last-date>.md` and start a new one with this header and the last 15 entries.

---

## 2026-11-19 - Jira provisioned only as far as the course needs

**What**: Created the QA fields in Jira (acceptance test plan and results, AI effort, token usage, QA assignee) and found two projects: QAFRESCO (QA, empty) and FRESCO (the product, with its own project-scoped fields). The field catalog needed a manual swap of the ATP entry after each sync.
**Why**: The course rubric grades deliverables in the repository, not Jira structure. The only Jira item the delivery asks for is a link to a board.
**Next**: Do not provision the remaining 160-odd items of the Jira check. Link the QAFRESCO board in the README.

## 2026-11-19 - Feature Test Plan, test cases and the database session report

**What**: Wrote `docs/feature-test-plan.md` (11 acceptance criteria, 3 personas, risks, questions for the PO), `docs/test-cases.md` (18 cases) and `docs/session-reports/db-session.md` from read-only queries on the shared Supabase project.
**Why**: No Story or specification exists, so the criteria were derived from the public landing page, the FAQ and the database, and the uncertain ones are marked as needing PO confirmation.
**Next**: Keep every case traceable to a criterion. Findings stay candidates until reproduced.

## 2026-11-19 - Staging cannot be automated: captcha on the login form and on the auth API

**What**: The login form and the Supabase Auth password grant of fresco-pre both require a Cloudflare Turnstile token. An automated browser stays on the login page with "wait for the verification", and the API answers `captcha_failed`.
**Why**: The captcha protection belongs to the database project shared by every environment, so it cannot be turned off for staging alone.
**Next**: Authenticated tests run against a local copy of the product. Staging is used for public pages and read-only database checks.

## 2026-11-19 - Local stack and the three personas

**What**: Started the product locally (Docker, local Supabase, edge functions, web app with the public captcha site key empty) and created the personas alergia, vegano and familia through the real signup form. Documented in `docs/session-reports/ui-session.md` with 6 screenshots.
**Why**: The repository doctrine forbids creating the account a test runs as through an admin API in any environment.
**Next**: UI and API tests assume this stack. The pipeline has to start the same stack and create the personas.

## 2026-11-19 - UI and API session reports, with candidate findings

**What**: Wrote the UI and API session reports. The filter counts shown in the UI (562, 267 and 658 recipes) match an independent SQL computation, and 17 of 18 API checks passed. Candidate findings: allergens stored without the user choosing them when picking a vegan diet, a budget of 35 EUR with an estimate of 94.95 EUR and no warning, a recipe photo that shows egg on a recipe without egg, a menu generated mid-week that fills only the remaining days, and inactive recipes readable without a session.
**Why**: These are the discoveries the rubric asks for, but none is confirmed with the PO, so each is written as a candidate with its evidence.
**Next**: Reproduce each one, then record only the confirmed ones in a bugs report.

## 2026-11-19 - KATA API tests: 28 ATCs, reviewed twice, closed with waivers

**What**: Adapted the framework to the Supabase auth and wrote the API tests in `tests/integration/menu-safety/` (4 components, 6 files, per-role authentication, a quota helper). Two review rounds with four reviewers each found real defects, now fixed: credentials attached to Allure reports, a rate-limit skip that hid critical tests, quota files firing twice and vacuous isolation controls. All files pass locally and the plan is in `.context/PBI/epics/EPIC-DOJO-allergy-safe-menu/test-specs/api-menu-safety/`.
**Why**: Automation is a graded deliverable and the framework must follow the KATA architecture. Waivers owned by the project: test ids are not Jira keys, two ATCs are kept separate on purpose, and one chain of three ATCs lives in one test.
**Next**: Remove the boilerplate sample tests that fail on this backend, then write the UI tests and the pipeline. Copy the waivers into the automation evaluation document of the delivery.

## 2026-11-19 - Project log created with an append-only rule

**What**: Created `docs/bitacora.md` modelled on the product repository log, with its rules in the header and in the project-owned instructions, and seeded it with six entries from this session.
**Why**: A new session should recover the state of the project from one file without re-deriving it, and an append never needs to read the log.
**Next**: Add an entry when the UI tests, the pipeline and the final documents are closed.

## 2026-11-19 - Local stack went down; how to resume

**What**: At 14:08 UTC the Docker daemon stopped, taking down the local Supabase containers, the edge functions server and the web app. Code, documents, screenshots and memory are on disk; nothing is committed (about 30 paths pending). The API tests were verified passing before the stop.
**Why**: The cause is unknown (the app was closed, or the machine idled). Persona data and menus live in Docker volumes and should return on restart, which is unverified.
**Next**: Restart in this order and check each piece with a real request: start the Docker runtime, start the local Supabase containers, serve the edge functions, then start the web app with the public captcha site key empty (the first start exits once after a framework notice; run it again). Then write the 3 UI tests, remove the boilerplate sample tests, write the pipeline, the bugs report, the automation evaluation, the monitoring script and the README.

## 2026-11-22 - UI tests, CI pipeline, monitoring and defect list closed

**What**: Added four UI ATCs (UI-TC-01, 03, 11, 14), the `tests.yml` workflow that boots the local Supabase stack and seeds the personas, a synthetic monitor of staging, `docs/bugs-found.md` and `docs/automation-eval.md`. The first CI run (d603233) failed 2 of 43 because `CHK-A2` depended on menus left by manual sessions; the test now creates its own victim menu. The second run (2fcdde1) passed 43 of 43 on a fresh database.
**Why**: The delivery needs UI and API automation running in CI, a monitor and a defect list. A CI run on an empty database is the only proof that a test does not rely on leftover local state.
**Next**: Decide on the scheduled `smoke.yml` and `regression.yml` inherited from the boilerplate (they fail daily against staging), give `smoke-ui` a quota-free critical test, and build the presentation. Sources: `docs/automation-eval.md` section 5, `docs/bugs-found.md`.

## 2026-11-22 - Inherited schedules removed and smoke-ui covered

**What**: `smoke.yml` and `regression.yml` now run only on manual dispatch, because their daily schedule failed against staging (captcha on login, empty TMS secrets). UI-TC-14 is tagged `@critical`, so `smoke-ui` runs one test that spends no generation quota, and the tour overlay handler moved into `UiBase`.
**Why**: A schedule that can only fail trains the team to ignore red runs, and a smoke project with no tests proves nothing.
**Next**: Build the presentation. Sources: `.github/workflows/smoke.yml`, `tests/e2e/menu-safety/setDietaryFilters.test.ts`, `docs/automation-eval.md` section 5.

## 2026-11-22 - Correction: QAFRESCO already had six defects, and the course-closing epic

**What**: `docs/bugs-found.md` said the QAFRESCO project had no issues. It had seven since 2026-11-19 (an epic and six errors, QAFRESCO-1 to QAFRESCO-7), created from the UI sessions; only the budget warning matches a defect of the document exactly. The statement was corrected, and the epic QAFRESCO-8 was created to organise the course closing.
**Why**: The first note of 2026-11-19 recorded QAFRESCO as empty at that moment and was later copied forward without checking Jira again.
**Next**: Break the four ceremony pages into cards under QAFRESCO-8 and decide how the three defects without a ticket (BUG-01, BUG-03, BUG-05) are filed. Sources: `docs/bugs-found.md`, the QAFRESCO board.

## 2026-11-23 - Six UI tests, schema validation, traceability matrix and presentation numbers

**What**: Added the traceability matrix and a case template, UI-TC-05 and UI-TC-09 (six UI tests), zod schema validation and 11 API ATCs for schemas and CRUD edge cases, and the portfolio drafts; brought the Spanish and English decks and the speaking script to the same 10-minute format and numbers. CI passes 64 of 64 on a fresh database (run 45158678926). QAFRESCO-15, 24, 25 and 26 are closed.
**Why**: Rubric items for traceability, UI tests, API validation and the presentation. The first CI run of the schema tests failed because one more menu request pushed a persona past the limit of five per hour; the menu deletion test moved to a persona with room.
**Next**: Check the nightly run of the tests workflow (QAFRESCO-27), publish the portfolio drafts, render and rehearse the decks, and decide the open defects and AC-4 with the product owner. Sources: `docs/traceability-matrix.md`, `docs/automation-eval.md`, `docs/portfolio/`.

## 2026-11-25 - GitHub profile README published, QAFRESCO-19 closed

**What**: Created the public repository BasiMontes/BasiMontes with the profile README from `docs/portfolio/github-profile-readme.md` and verified six pinned repositories, fresco-qa among them. Checked the public exposure of this repository before pinning (pattern scan of code and history, CI credentials, personal data); secret scanning stays disabled. In the product repository the LICENSE now names its owner below the template author (pull request 1090, promoted to production).
**Why**: Course closing deliverable (portfolio). The owner asked whether pinning public repositories exposed anything and how protected the product code is.
**Next**: Portfolio cards QAFRESCO-20, 21 and 22, then the 30-day plan (QAFRESCO-28).

## 2026-11-25 - DOJO project page published, QAFRESCO-20 closed

**What**: Published the project page from `docs/portfolio/dojo-project.md` at https://basimontes.github.io/fresco-qa.html with a card linking to it from the home page (repository BasiMontes/BasiMontes.github.io, commit ae073b0). The website pipeline had been failing since 2026-11-06 because a test required exactly one project in progress, so three earlier changes had never been deployed; the rule now allows at most one.
**Why**: Course closing deliverable (portfolio).
**Next**: Portfolio cards QAFRESCO-21 and 22 (the project entry of 22 is already on the home page), then the 30-day plan (QAFRESCO-28).

## 2026-11-25 - QAFRESCO-22 closed without a Certifications section

**What**: The landing page card was closed with four of the five requested sections (About, Skills, Projects, Contact). Certifications stays unmet: the block had been removed on purpose from the website (commit 04020c7 in BasiMontes/BasiMontes.github.io) and the owner chose to keep the site as it is. The Dojo project entry is on the home page.
**Why**: Owner decision; the deviation is recorded in the Jira comment.
**Next**: QAFRESCO-21 (LinkedIn), then QAFRESCO-28 and the course epic QAFRESCO-8.

## 2026-11-26 - QAFRESCO-28 plan approved, QAFRESCO-2 retest paused

**What**: The 30-day plan (1 to 30 December 2026) was approved and a first post drafted, unpublished, in `docs/portfolio/post-dojo-plan.md`; comment added to QAFRESCO-28, which stays open. `docs/portfolio/landing-page.md` now states the live landing page, and stale wording on the product owner decisions and findings coverage was fixed in `docs/automation-eval.md` and `docs/test-cases.md`. The retest of QAFRESCO-2 was started and paused: the fix (product commit 47850727, pull request 1060) was read, eight outlines were drafted, none was executed, no migration was applied and nothing was written on the bug.
**Why**: The owner chose development first and QA afterwards; another local Supabase project held the database port.
**Next**: Retest QAFRESCO-2 when the owner resumes QA. The owner still has to publish the post, download the certificate, update LinkedIn (QAFRESCO-21) and join the alumni channel.

## 2026-11-26 - LinkedIn card closed (QAFRESCO-21)

**What**: The owner reported LinkedIn as done; QAFRESCO-21 moved to Finalizada and read back. The published profile was not checked from this repo. The featured link for the course project in `docs/portfolio/linkedin.md` now points to the project page (commit 22972d4).
**Why**: Course closing deliverable (portfolio).
**Next**: The certificate, its entry on LinkedIn, the alumni channel and the first post stay in QAFRESCO-28.

## 2026-11-26 - Project page shows the three personas

**What**: Added a persona section (family, egg allergy, vegan and lactose-free) to https://basimontes.github.io/fresco-qa.html and removed the duplicated examples from the exploratory section (website commit 3d5f5cb). The shopping list scaling is stated there as not verified. Website tests: 38 passed, 2 skipped. The push run failed in the deploy step while fetching artifact metadata, and its rerun failed on duplicate artifacts; a manual run (45873791615) published it and the live page was read back.
**Why**: Owner request for the course portfolio.
**Next**: Nothing pending on the page.

## 2026-11-26 - Six defect cards retested and closed, two new defects filed

**What**: Retested QAFRESCO-2, 4, 5, 6, 29 and 34 on a local stack of the product at fresco-app commit 04ee5c6d; all six were commented and closed with the owner approval, and the integration and e2e suites passed 64 of 64. Filed QAFRESCO-36 (no budget warning for the next week) and QAFRESCO-37 (a diet turned off keeps its allergen). Not tested on production or staging. Updated docs/bugs-found.md and docs/test-cases.md.
**Why**: Cards close only after an observed retest; a new scenario gets its own card instead of keeping a fixed one open.
**Next**: Retest the second batch (QAFRESCO-3, 7, 30, 31, 32, 33) when its fixes are deployed, and hand QAFRESCO-36 and 37 to the product session.

## 2026-11-26 - Second retest: four defects closed, one failed

**What**: Retested QAFRESCO-3, 7, 31, 32 and 33 with the app built from fresco-app commit 096f47b2 on a separate local stack; 7, 31, 32 and 33 were commented and closed with the owner approval, and 3 was commented and stays open because two names differ only by an accent. The integration and e2e suites passed 64 of 64. Read-only queries checked the hosted database, where the photo of QAFRESCO-30 had already been replaced. The interface was not tried on production or staging. The CI rerun of commit 9f1edb1 passed, but its deploy step failed without failing the job, so the public results page was not updated. Updated README.md, docs/bugs-found.md, docs/test-cases.md, docs/traceability-matrix.md and docs/automation-eval.md.
**Why**: Cards close only after an observed retest, and a fix that leaves the reported steps failing keeps its card open.
**Next**: Retest QAFRESCO-3, 30, 36 and 37 when the product session reports them, and check the results page after the next scheduled run.

## 2026-11-26 - Results page publishes again

**What**: Runs 45888973401 (second attempt) and 45902431272 passed their tests but did not publish the results page: the deploy step listed the artifacts in the same second the page was uploaded, did not find it, and `continue-on-error` kept the job green. `tests.yml` now builds and uploads the page in one job and deploys it in the next, and a failed deploy adds a warning to the run. Run 45905759562 passed 64 of 64 and the live page showed commit 7c5d255. The fix has been seen working in that one run.
**Why**: A green run was hiding an outdated public page.
**Next**: Retest QAFRESCO-3, 30, 36 and 37 when the product session reports them.

## 2026-11-27 - Third retest: the last four defects closed

**What**: Retested QAFRESCO-3, 30, 36 and 37 with the app built from fresco-app commit 08dda5d6 on a separate local stack. All 27 checks passed and the integration and e2e suites passed 64 of 64; the four cards were commented and closed with the owner approval, so no filed defect is open. QAFRESCO-37 closed against a narrower expected result: only an allergen added by the diet in the same edit is removed. Read-only queries checked the hosted database. The interface was not tried on production or staging. Updated README.md, docs/bugs-found.md, docs/test-cases.md, docs/traceability-matrix.md, docs/automation-eval.md and docs/portfolio/post-dojo-plan.md.
**Why**: Cards close only after an observed retest.
**Next**: Automate TC-16 and both halves of TC-17.

## 2026-11-27 - TC-17 automated for the current and next week

**What**: Added `UI-TC-17-1`, `17-2` and `17-3` in `tests/e2e/menu-safety/warnOverBudgetMenu.test.ts`, a menu screen component and a fourth persona, `presupuesto`. Both tests passed twice on fresco-app 08dda5d6 and failed on 8575a2d9, before the BUG-13 fix. The integration and e2e run passed 66 of 66. Not yet run in CI.
**Why**: TC-17 was a defect area checked only by hand.
**Next**: Review the change in a clean context, push it and check the CI run.

## 2026-11-27 - Review of the budget tests, and a catalogue text defect

**What**: A separate reviewer rejected the TC-17 change: the "no warning" check of the calendar could pass while the page was still hidden. That finding and eight smaller ones were corrected. Filed QAFRESCO-38 (BUG-15) from read-only queries on the hosted database.
**Why**: A check that cannot fail reports coverage that does not exist.
**Next**: Push the change and check the CI run.

## 2026-11-27 - Budget tests pass in CI

**What**: Commit 7eb3779 ran in CI (run 45979520910): 66 of 66, with `UI-TC-17-1` and `UI-TC-17-2` passing on their first run there; the unit tests passed and the results page shows the commit.
**Why**: A test counts as coverage once it runs in the pipeline.
**Next**: Automate TC-16, TC-07 and TC-12 (`docs/portfolio/post-dojo-plan.md`).

## 2026-11-27 - TC-16 automated: diets add only the allergens they should

**What**: Added `UI-TC-16-1` to `16-4` in `tests/e2e/menu-safety/keepDietAllergensHonest.test.ts` with an onboarding screen component; each of the four tests signs up its own account. A separate reviewer rejected the first version (stale test manifest, no case for a hand-chosen allergen that a diet also implies, and ten smaller findings) and the findings were corrected. The tests passed twice on fresco-app 1cfac440 and failed on the versions before each fix and on a copy altered to delete hand-chosen allergens. Not yet run in CI.
**Why**: Both defects were checked only by hand and touch health data.
**Next**: Push the change and check the CI run. TC-07 needs its scaling rule and TC-12 a disposable account.

## 2026-11-27 - Diet tests pass in CI

**What**: Commit 3415b42 ran in CI (run 45991044433): 70 of 70, with `UI-TC-16-1` to `16-4` passing on their first run there; the unit tests passed and the results page shows the commit. 13 of 18 test cases are automated.
**Why**: A test counts as coverage once it runs in the pipeline.
**Next**: TC-07 needs its scaling rule and TC-12 a disposable account.

## 2026-11-27 - TC-12 automated: deleting the account removes the data

**What**: Added `UI-TC-12-1` to `12-3` in `tests/e2e/menu-safety/deleteAccountData.test.ts`, a profile screen component and a database reader. The owner approved reading the local database with the service role key and decided that a clear-text user id in the erasure record is intended while the analytics deletion is pending. The tests passed twice on fresco-app 0d295110; on a copy that reports a deletion without deleting, `12-1` and `12-2` failed; on a copy that skips the password check, `12-3` failed. A separate reviewer rejected the first version: the expected erasure record copied the stored one, and a failing run would write the service role key to the trace. The first finding and eight smaller ones were corrected; the owner accepted the key in the trace, for a disposable local stack only. Not yet run in CI.
**Why**: Deleting health data had been designed and never executed.
**Next**: Push the change and check the CI run. TC-07 needs its scaling rule.

## 2026-11-27 - Account deletion tests pass in CI

**What**: Commit 4005ec8 ran in CI (run 46008428254): 73 of 73, with `UI-TC-12-1` to `12-3` passing on their first run there; the unit tests passed and the results page shows the commit. 14 of 18 test cases are automated.
**Why**: A test counts as coverage once it runs in the pipeline.
**Next**: TC-07 needs its scaling rule.

## 2026-11-28 - TC-07 automated: the shopping list scales with the household

**What**: Added `UI-TC-07-1` in `tests/e2e/menu-safety/scaleShoppingList.test.ts`, with a shopping list screen component, a list API component and two utilities with unit tests. The scaling rule was already recorded (proportional to the number of people, children count as adults, improvement QAFRESCO-35), although the previous entries listed it as missing. The test passed twice on fresco-app 9ee58eb8 and failed on a copy that does not scale, on a copy that files fruit and vegetables under drinks, and with the names hidden. A separate reviewer rejected the first version because the aisles were only compared with the stored list; that finding and three minor ones were corrected. Commit 005abf6 ran in CI (run 46163001864): the first attempt stopped before any test because the edge runtime crashed, the second passed 74 of 74. 15 of 18 test cases are automated.
**Why**: It was the last test case not automated and not manual by design.
**Next**: No test case is left to automate; TC-06, TC-13 and TC-18 stay manual.

## 2026-11-28 - Partial retest of the recipe descriptions (QAFRESCO-38)

**What**: Retested FRESCO-1323 on a disposable local stack built from fresco-app 9ee58eb8. The courgette cream now says what it contains, on the database and on the recipe screen, and its migration changes the old text without touching a different one. QAFRESCO-38 stays open: 7 of 8 recipes still announce spices they do not list, and 37 descriptions still hold a listed word without its accent. The owner approved the comment on the Jira issue. The hosted database was not queried.
**Why**: One of the cases of the open defect had a fix on the product main branch.
**Next**: Retest QAFRESCO-38 again when the other descriptions are fixed.

## 2026-11-30 - QAFRESCO-35, 38 and 39 closed, product defects fixed

**What**: Retested and closed the two catalogue text defects (QAFRESCO-38 and QAFRESCO-39) and delivered the child serving rule (QAFRESCO-35). Filed and closed three product defects seen on the way (FRESCO-1328 to FRESCO-1330). At the owner's request this QA session wrote the product fixes FRESCO-1330 to FRESCO-1332, so their retests are not independent. TC-07 now covers a family with children. Evidence levels per bug are in `docs/bugs-found.md`.
**Why**: The owner asked to clear the QA board.
**Next**: Only the owner's course closing tasks remain on the board (QAFRESCO-28). A shopping list generated on the hosted database by an account with children has not been observed.

## 2026-12-01 - Household editing delivered and retested; aisle defect recorded

**What**: Recorded two product items from 2026-11-30 and 2026-12-01. FRESCO-1334 (BUG-20): catalogue ingredients listed under "Otros", fixed, promoted and closed on 2026-11-30. FRESCO-1333: the household can now be edited from the preferences; it was merged, its migration applied, promoted, retested in a browser on the staging app with a test account, and closed on 2026-12-01. The QA session wrote both product changes, so neither retest is independent. The first browser sign-in of that retest left the test account password in two local, ignored Playwright snapshots; they were deleted and a search of the session folders found no other copy. The README bug table was brought up to date.
**Why**: The owner asked to finish FRESCO-1333 and to bring the QA documents up to date.
**Next**: Two intermittent end-to-end scenarios of the product's shopping list have no ticket. QAFRESCO-28 stays open.

## 2026-12-01 - Two intermittent scenarios explained and the list banner defect filed

**What**: Read the CI logs of the two intermittent shopping list scenarios of the product. One reloads before the bought mark is saved (inferred, FRESCO-1336). The other followed a 502 from the local CI gateway on the save, cause unknown (comment on FRESCO-1219). Filed the stale list banner wording as FRESCO-1337 (BUG-21). Details in `docs/bugs-found.md`.
**Why**: Both items were pending from the FRESCO-1333 session.
**Next**: FRESCO-1336, FRESCO-1337 and FRESCO-1219 are open in the product project. The product feature and API maps are still to be refreshed. QAFRESCO-28 stays open.

## 2026-12-01 - List banner and flaky shopping scenario fixed, released and closed

**What**: The QA session fixed FRESCO-1336 (the end-to-end step now waits for the bought mark to be saved, product pull request 1143) and FRESCO-1337, BUG-21 (new banner copy, pull request 1144). Local run: 20 of 20 repeats without retries, and the cause reproduced by delaying the save. The staging run on `2cca1d18` passed all end-to-end tests without retries. The banner was retested in a browser on the staging app with a test account. Another session promoted `2cca1d18` to production, and both tickets are closed. Neither verification is independent.
**Why**: Both items were pending after being filed the same day.
**Next**: FRESCO-1219 stays open. One timeout of the "Ver todas" scenario in a pull request run has no ticket. The banner was not viewed in production. The product feature and API maps are still to be refreshed. QAFRESCO-28 stays open.

## 2026-12-09 - Nightly Tests run repaired and clean-context retest

**What**: The scheduled Tests run was red on every scheduled run from 2026-12-01 to 2026-12-08, and nothing in this log mentions it. Two product changes caused it. FRESCO-1340 moved the budget message out of the warnings banner into `budget_warning_note`, so UI-TC-17-1 and UI-TC-17-2 matched no element. FRESCO-1346 then wrote the amount with a decimal comma (`136,31€`), while the tests expected a point. The first fix (locators, commit `f618a0d`) was not enough: the run on that commit was still red for the second reason. The second fix (`budgetWarningText` and the excess parser read the es-ES format, commit `7a57169`) turned the run green (run 48263386740, UI-TC-17-1, -2 and -3 pass). BUG-16, BUG-19 and BUG-20 were retested by a fresh session with read-only queries on the hosted database: the first two pass, BUG-20 cannot be checked that way. Details in `docs/bugs-found.md`.
**Why**: The red nightly run went unnoticed for eight days, and several retests were written and run by the same session. The cause was only inferred from the log and the product commit until the first fix failed and the real run showed the second.
**Next**: The next scheduled run is the first nightly after the fix; the green run so far was triggered by a push. BUG-20 was rerun the same day by calling the product aisle function over the 275 ingredient names of the active recipes: 1 in "Otros", on purpose (details and limits in `docs/bugs-found.md`). The deployed Edge Function was not compared with the checkout. The new closable budget warning (FRESCO-1340) has no test. The workflow checks out the product `main` with no pinned ref, so the next product UI change can break it again.

## 2026-12-14 - Clean-context browser retest of BUG-21 and FRESCO-1333

**What**: A new AI session with no memory of the fixes retested FRESCO-1333 (household editing, passed) and BUG-21 (stale list banner, partly decided) in a browser, black box, on a local stack of the product at `staging`. The banner matches two of its four promises; "what you added stays" and "what is no longer needed disappears" could not be tested because the tester found no UI to add an own item or to remove an ingredient from a list. It also reported five observations that are not bugs yet. Details, limits and the observations are in `docs/bugs-found.md`.
**Why**: The README admitted that BUG-21 and FRESCO-1333 had no independent retest, and the course reviewers asked how independence is guaranteed when the project is the owner's own.
**Next**: The owner decides which observations become product tickets. A person outside the sessions has still not reviewed any retest. If someone can add or remove list items from a screen the tester did not find, rerun the two untested promises.
