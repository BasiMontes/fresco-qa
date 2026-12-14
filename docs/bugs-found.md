# Bugs found: Allergy-safe weekly menu

Defects found while testing the Fresco allergy-safe weekly menu. Sources are the session reports in `docs/session-reports/` and the cases in `docs/test-cases.md`.

**The product owner decided on 2026-11-23; each entry records the decision in its status.** BUG-04 is not a defect; BUG-01, BUG-02 and BUG-10 are confirmed; BUG-03 and BUG-05 are filed at the owner's request; BUG-06 to BUG-09 come from Jira and are not confirmed. No Story or specification exists, so the acceptance criteria (AC) were derived by QA in `docs/feature-test-plan.md`. Six defects were filed in the QAFRESCO Jira project (QAFRESCO-2 to QAFRESCO-7, type "Error", under the epic QAFRESCO-1, created on 2026-11-19, all with status "Tareas por hacer" and priority Medium). They map to this document as follows: QAFRESCO-2 is BUG-02; QAFRESCO-5 is related to BUG-04 but not identical; QAFRESCO-3, 4, 6 and 7 are BUG-06 to BUG-09. BUG-01, BUG-03 and BUG-05 were filed on 2026-11-23 as QAFRESCO-29, QAFRESCO-30 and QAFRESCO-31, and three new defects: BUG-10 as QAFRESCO-32, BUG-11 as QAFRESCO-33 and BUG-12 as QAFRESCO-34. BUG-01 to BUG-05 were observed in one run on a local copy of the product (staging cannot be driven past the captcha, see `docs/session-reports/ui-session.md` section 1), so none has been reproduced a second time. BUG-06 to BUG-09 are transcribed from the Jira descriptions and carry the evidence listed in each entry.

**Retest on 2026-11-26.** BUG-01, BUG-02, BUG-07, BUG-08 and BUG-12 (QAFRESCO-29, 2, 4, 6 and 34), and the label issue QAFRESCO-5, passed on a local stack of the product at `fresco-app` commit `04ee5c6d` and were closed. The same run produced two new defects: BUG-13 (QAFRESCO-36) and BUG-14 (QAFRESCO-37). The "Actual" field of each entry describes the behaviour before the fix.

**Second retest on 2026-11-26.** BUG-05, BUG-09, BUG-10 and BUG-11 (QAFRESCO-31, 7, 32 and 33) passed and were closed. BUG-06 (QAFRESCO-3) failed and stays open. BUG-03 (QAFRESCO-30) was not retested. The app was built from `fresco-app` commit `096f47b2` and ran on a separate local stack, whose database was created at `04ee5c6d` and then upgraded with the two new migrations. The integration and e2e suites passed 64 of 64 there. Read-only queries checked the hosted database.

**Third retest on 2026-11-27.** BUG-03, BUG-06, BUG-13 and BUG-14 (QAFRESCO-30, 3, 36 and 37) passed and were closed, so no filed defect stays open. The app was built from `fresco-app` commit `08dda5d6` and ran on a separate local stack, whose database was created at `8575a2d9`, upgraded with the new migration and then reset from the `08dda5d6` seed. The integration and e2e suites passed 64 of 64 there. Read-only queries checked the hosted database. The same day BUG-15 (QAFRESCO-38) was filed from those queries and is open.

**Partial retest of BUG-15 on 2026-11-28.** The product fixed one of its descriptions (FRESCO-1323, commit `0d295110`). That change passed on a disposable local stack built from `fresco-app` commit `9ee58eb8`: stored text, ingredients, recipe screen, and the migration on the old text and on a different one inside a rolled back transaction. BUG-15 stays open. The hosted database was not queried.

**Retest of BUG-15 on 2026-11-30.** A read-only query on the hosted database found BUG-15 still open: 7 recipes announce spices that appear in neither their ingredients nor their steps, and 37 descriptions hold a listed word without its accent. Both counts match the local run of 2026-11-28. The FRESCO-1323 migration is applied there and the corrected description is stored. No screen of the hosted app was observed.

**Retest of the BUG-15 fix on 2026-11-30.** The product corrected the listed descriptions and eight names (FRESCO-1326, commit `402eaf89`). Read-only queries on the hosted database passed the four checks agreed for that fix: the query of the Jira issue returns only the curry recipe, no active name or description holds a listed word without its accent or "seitan", the 43 descriptions and 8 names hold the approved texts, and the allergens and diet labels of those recipes match the seed from before the fix. BUG-15 stays open: 5 other active recipes announce spices or herbs that appear in neither their ingredients, quantities nor steps. The query of the issue did not search for those phrases. The same sweep produced BUG-16 (QAFRESCO-39). No screen of the hosted app was observed.

**Retest of the second BUG-15 fix on 2026-11-30.** The product corrected the five remaining descriptions (FRESCO-1326, commit `03fc5ef0`, migration `20261130140000`). Read-only queries on the staging database passed every database criterion agreed for both fixes. The owner then showed two corrected recipe pages in the staging app, and BUG-15 (QAFRESCO-38) was closed. Two other defects seen on those screens, BUG-17 and BUG-18, were filed in the product project (FRESCO-1328 and FRESCO-1329) at the owner's request.

**Fix and retest of BUG-16 on 2026-11-30.** At the owner's request the QA session wrote the fix in the product (FRESCO-1331, pull request 1130, migration `20261130145000`), applied it after the owner approved, and retested it, so this retest is not independent. Read-only queries on the hosted database, compared with a copy of the rows taken just before applying, passed the four database criteria. The owner showed one corrected recipe page in the staging app, and BUG-16 (QAFRESCO-39) was closed. Staging and production share that database.

**Closing retests of BUG-17 to BUG-19 on 2026-11-30.** BUG-17 and BUG-18 passed on a disposable local stack at the product staging head and were closed after the owner showed one staging screen. BUG-19 was fixed by the QA session and passed on the hosted database. All three are product tickets.

**BUG-20 on 2026-11-30.** The check of a hosted shopping list showed ingredients under "Otros". BUG-20 was filed as FRESCO-1334, fixed by the QA session (pull request 1136) and closed after a retest on the shared database.

**Household editing, FRESCO-1333, on 2026-12-01.** The household could not be changed after onboarding. The owner filed it as a product task, not a defect, so it has no BUG number. The QA session wrote the change (pull request 1137). The retest ran in a browser on the staging app, at product commit `a0400378`, with a test account: the household card saved and reloaded, the stale list banner appeared, and the updated quantities followed the new household and returned to the first values when it was restored. It is not independent.

**BUG-21 and two intermittent product scenarios on 2026-12-01.** The stale list banner seen in that retest was filed as FRESCO-1337 and is open. Two shopping list scenarios of the product end-to-end suite had failed intermittently on 2026-11-30. Their causes were read from the CI server logs and matched to each failure by time. The first reloads the page before the bought mark is saved, an inference filed as the product task FRESCO-1336. The second failed twice after the local CI gateway answered 502 to the save, with the cause of that reset unknown; it was added as a comment to the open product task FRESCO-1219. Neither is a product defect with a BUG number.

**BUG-21 closed and FRESCO-1336 fixed on 2026-12-01.** The QA session wrote both changes (product pull requests 1143 and 1144), so neither verification is independent. For FRESCO-1336 the scenario passed 20 repeats without retries on a local stack. The cause is no longer an inference: with the save delayed by three seconds the old step failed after the reload and the new one passed, and with a forced 502 the new step failed with the response status. For BUG-21 the new copy also says that items no longer needed disappear, which the text first proposed in the ticket left out; the owner approved it. The banner was seen on the staging app at product commit `2cca1d18`, at 1280 and 360 pixels wide. The same commit was deployed to production, where the screen was not viewed. The bought marks were not exercised again. FRESCO-1219 stays open. One unrelated scenario, "Tocar «Ver todas» en últimas recetas lleva al catálogo", timed out once in the pull request run of 1143 and passed on its retry; it has no ticket.

**Clean-context retest of BUG-16, BUG-19 and BUG-20 on 2026-12-09.** The retests of BUG-16 and BUG-20 were not independent, and the fix of BUG-19 (FRESCO-1330) was also written by the QA session. A new AI session with no memory of the fixes ran read-only queries on the hosted database against the text of each defect. BUG-16: 657 active descriptions scanned, none claims a diet whose label is false, and the 13 curry recipes that are neither vegan nor gluten free carry plain descriptions. BUG-19: none of the 1305 descriptions holds "coco y con" or repeats a word. The QA session repeated the 657 and the 1305 counts and they matched. BUG-20 could not be checked with queries alone: the aisle is assigned by the Edge Function, not stored, and the only evidence in the database is two stored lists after the fix (60 items, no "Otros" group), which cover few ingredients. It was checked afterwards the same day by running the function itself. The 275 distinct ingredient names of the 657 active recipes were read from the hosted database (`ingredientes_cantidades`, read only) and passed through `pasilloFor` of the product checkout at `staging` (`30b7d629`). Result: 274 names have an aisle and 1 is in "Otros", `nachos sin gluten`, which the product keeps there on purpose (`OTROS_A_PROPOSITO`). Before the fix the same run found 86 of 275. The smaller aisles were read by eye (drinks, frozen, charcuterie, bread, dairy, fish) and hold what their label says. Limits of this run: it used the checkout, not the deployed Edge Function, so the deployed version was not compared; only the names were checked, not quantities or a rendered list; the aisle labels of the larger aisles were not read one by one; and the run was made by the session that repaired the nightly run, not by a person. Limits: it is a fresh session of the same model family working for the same owner, not a second person; its first read of this file showed the fix status lines, and it states it did not use them; wording is matched with regular expressions; the labels themselves were not verified; no screen was observed.

**Clean-context browser retest of BUG-21 and FRESCO-1333 on 2026-12-14.** A new AI session with no memory of either fix was given only the original text of each defect and ran them in a browser, black box, on a local stack of the product at `staging` (`c9a6761a`), with a free-plan test account and Chromium. It did not read the product code, the pull requests or this repository's notes about these defects. Screenshots are kept locally.

- **FRESCO-1333, household editing: passed.** The household card is under Perfil, Preferencias. A change to 4 adults and 1 child saved and survived a reload; quantities scaled by 2.35 (a child counts 0.7 of an adult), 10 adults gave 5 times and 1 adult gave half, each after pressing "Actualizar lista". Restoring 2 adults returned all 50 quantities and the total to the starting values. The limits held (0 adults, 11 adults, 11 children, a total above 10 and -1 children are blocked with a message and nothing is saved).
- **BUG-21, stale list banner: partly decided.** The banner reads as the fixed text, at 1280 and 360 pixels, and the screen matches two of its promises: a bought item stays marked when the new quantity is smaller, and comes back unmarked when more is needed. The tester could not test the other two. It found no way to add an own item to the list, and no action that removes an ingredient from an existing list, so "Lo que añadiste tú se queda" and "Lo que ya no haga falta desaparecerá" were not observed.
- **Observations for the owner, not yet bugs.** None was reproduced by the QA session. (1) The banner also appears after a drag swap or a discarded dish, and "Actualizar lista" then changes nothing. (2) A bought mark follows the quantity the list showed when it was marked: Ajo was marked at 65 dientes, shrank to 7 after lowering the household, and came back unmarked at 13 when the household returned to 2. The wording "si con eso te llega" does not say that. (3) The new quantity of an item that comes back unmarked is the full amount, not only the extra, and the banner does not say it. (4) 1.5 adults is accepted by the field, and the save button then does nothing visible. (5) The household card is easy to miss: the profile page does not mention it.
- **Limits.** Same model family and same owner, not a second person. Only a free plan and Chromium. The effect of a household change on the menu itself was not checked. The result is the tester's report; the QA session checked that the screenshots exist, read one banner capture and found no credential in the tester's working folder.

Severity scale: Major (wrong behaviour on health or money data), Minor (wrong but low impact), Question (behaviour that may be intended). Priority: P1 fix before release, P2 should fix, P3 nice to fix.

## BUG-01 Vegan diet silently stores allergens the user did not choose

| Field | Value |
|---|---|
| Severity / Priority | Medium / P2 (after the PO decision; it was Major as a candidate).  Health data is stored without the user choosing it, and the AC-8 consent only covers what the user declares |
| Area | UI, DB |
| Linked case / AC | TC-16 / AC-1, AC-8 |
| Jira key | QAFRESCO-29 (filed 2026-11-23) |
| Status | **Fixed; retest passed on 2026-11-26** (FRESCO-1308). Confirmed by the PO for `sulfitos` on 2026-11-23: `huevo` and `pescado` contradict a vegan diet and are accepted; `sulfitos` does not. Turning a diet off is a separate defect, BUG-14 |
| Evidence | `docs/session-reports/ui-session.md` section 5 (U-02) and section 4 (stored profile of persona B); screenshot of the diet step with the locked allergens: `session-reports/screenshots/ui/06-onboarding-vegano-bloquea-alergenos.png`; the summary screen lists them too (`08-onboarding-resumen-13-personas.png`) |
| Automated coverage | `UI-TC-16-1`, `UI-TC-16-2`, `UI-TC-16-3`, `UI-TC-16-4` (passed in CI on 2026-11-27, run 45991044433) |

Preconditions: local stack running, no existing account for persona B.

Steps:
1. Sign up a new account (persona B, `VEGANO`) through the signup form.
2. In the diet step of the onboarding choose only "vegano" and "sin lactosa". Select no allergen.
3. Tick the health-data consent and finish the onboarding.
4. Read the stored profile (read-only query on the local database).

Expected: no allergen is stored, or the summary shows every allergen the user did not choose.

Actual: the stored profile held `pescado`, `sulfitos` and `huevo`, and the diet step showed them as selected. The summary screen lists them as "Alérgenos a evitar" (checked live).

Note: the effect is over-restriction (fewer recipes), not an unsafe menu.

PO decision (2026-11-23): an implied allergen is fine when it contradicts the diet; otherwise it must be reviewed and corrected. Cause found in the product code: `DIETA_IMPLIED_ALERGENOS` in `lib/constants/dietary-options.ts` (FRESCO-275) implies `huevo`, `pescado` and `sulfitos` for vegano and `pescado` and `sulfitos` for vegetariano, on the grounds that no recipe of the catalogue carries both. In the local catalogue 2 active vegan recipes carry `sulfitos` (and 3 vegetarian), so the rule no longer holds; with `huevo` and with `pescado` there are 0 vegan recipes.

## BUG-02 Menu over the weekly budget shows no warning

| Field | Value |
|---|---|
| Severity / Priority | Major / P2. The onboarding promises a warning for a budget the menu does not respect |
| Area | UI, DB |
| Linked case / AC | TC-17 / AC-11 |
| Jira key | QAFRESCO-2 (priority Medium). Same defect, different run: the Jira run shows 97.32 EUR against a 90 EUR budget and empty warnings, in the account `qa-alergia` of `fresco-pre`; this entry shows 94.95 EUR against 35 EUR on the local stack |
| Status | **Fixed for the current week; retest passed on 2026-11-26** (FRESCO-1269). Confirmed by the PO on 2026-11-23. A menu for the next week still gets no warning: BUG-13 |
| Evidence | [Menu, persona B](session-reports/screenshots/ui/05-local-vegano-menu.png) (estimated 94.95 EUR); `docs/session-reports/ui-session.md` section 5 (U-04) |
| Automated coverage | `UI-TC-17-1`, `UI-TC-17-2`, `UI-TC-17-3` (passed in CI on 2026-11-27, run 45979520910) |

Preconditions: persona B with a weekly budget of 35 EUR.

Steps:
1. In the onboarding set the weekly budget to 35 EUR, objective "save money", 1 adult.
2. Finish the onboarding and generate the menu.
3. Read the menu screens for a budget warning, then read the stored warnings of the menu.

Expected: a warning that the menu exceeds the budget.

Actual: the estimated cost is 94.95 EUR, no warning is displayed and the stored warnings are empty.

Note: the two cost figures may come from different calculations, which would make this a mismatch between estimate and rule rather than a missing rule.

## BUG-03 Recipe photo shows egg on a recipe without egg

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3. Data is correct and the filter is not affected, but the photo contradicts the allergen data for an egg-allergic user |
| Area | UI |
| Linked case / AC | TC-18 / AC-1 |
| Jira key | QAFRESCO-30 (filed 2026-11-23) |
| Status | **Fixed; retest passed on 2026-11-27** (FRESCO-1318). Filed at the PO's request on 2026-11-23. A database built from the seed at `08dda5d6` shows the reviewed photos: no egg on this recipe and no prawns on the vegan "Crema de calabacín". The hosted rows point to the same files |
| Evidence | [Menu, persona A](session-reports/screenshots/ui/04-local-alergia-menu.png); `docs/session-reports/ui-session.md` section 5 (U-05) |
| Automated coverage | None |

Preconditions: persona A (`ALERGIA`, declares `huevo`) with a generated menu.

Steps:
1. Log in as persona A and open the menu.
2. Find the recipe "Ensalada de kale con manzana".
3. Compare its photo with its ingredients and allergens.

Expected: the photo does not show a declared allergen that the recipe does not list.

Actual: the photo shows halved boiled eggs. The recipe lists kale, apple and walnuts, and its allergen is `frutos_de_cascara`. The image is an external stock photo.

## BUG-04 Menu generated mid-week leaves the past days empty

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3. May be intended; the landing page promises 21 dishes from Monday to Sunday |
| Area | UI, API |
| Linked case / AC | TC-11 / AC-3 (PO question 6 in the plan) |
| Jira key | None for the empty slots. Related to QAFRESCO-5 (priority Medium): the same mid-week generation, seen as past days labelled "Excluida por ti". The two may share a cause but are not claimed to be identical |
| Status | **Not a defect** (PO, 2026-11-23): a menu created mid-week leaves the past days empty by design, because weeks start on Monday. QAFRESCO-5 covered the label only: it now reads "Sin planificar", passed retest on 2026-11-26 (FRESCO-1312) and is closed |
| Evidence | `docs/session-reports/ui-session.md` section 4 (12 of 21 slots, all three personas) and section 5 (U-03); `docs/session-reports/api-session.md` section 4 (E3: 21 of 21 for future weeks) |
| Automated coverage | Partial. `UI-TC-11` covers only the future-week half (21 slots, 14 distinct comida and cena names). The mid-week half was dropped on purpose because it depends on the run date and on the PO answer |

Preconditions: a persona with a completed profile; the current date is a Thursday of the week being generated.

Steps:
1. Log in as persona C (`FAMILIA`) on a Thursday.
2. Generate the menu for the current week.
3. Count the slots that hold a recipe.

Expected: 21 slots with a recipe, as promised, unless the PO confirms that past days stay empty.

Actual: 12 of 21 slots filled; Monday to Wednesday are empty. A menu for a future week, generated through the API, had 21 of 21.

## BUG-05 Inactive recipes are readable without a session

| Field | Value |
|---|---|
| Severity / Priority | Question / P3. Possibly an intended public catalogue; no private data is exposed |
| Area | API |
| Linked case / AC | none (PO question, `docs/session-reports/api-session.md` finding API-01) |
| Jira key | QAFRESCO-31 (filed 2026-11-23) |
| Status | **Fixed; retest passed on 2026-11-26** (FRESCO-1315). The owner decided that without a session only active recipes can be read. Before the migration an anonymous request read 629 inactive recipes, after it none; a signed-in user still reads them, and the hosted database has the new policy |
| Evidence | `docs/session-reports/api-session.md` sections 2, 3 and 5 |
| Automated coverage | None, by decision: it is a PO question and not a rule (`.context/PBI/epics/EPIC-DOJO-allergy-safe-menu/test-specs/api-menu-safety/spec.md`) |

Preconditions: the local stack running and the public API key; no session.

Steps:
1. Send `GET /rest/v1/recipes` with the public key and no user token.
2. Repeat with the filter `activo=false`.

Expected: unknown. Inactive recipes are withdrawn or unpublished, so the PO must say whether they should be public.

Actual: both calls return 200 and the second returns an inactive recipe.

## BUG-06 Active catalogue holds recipes with a repeated name

| Field | Value |
|---|---|
| Jira key / title | QAFRESCO-3 / "El catálogo activo tiene recetas con el nombre repetido" |
| Severity / Priority | Minor (Jira severity "Baja") / Jira priority Medium |
| Area | UI, DB |
| Linked case / AC | none in `docs/test-cases.md` |
| Status | **Fixed; second retest passed on 2026-11-27** (FRESCO-1317). The first retest, on 2026-11-26, failed because "Crema de calabacin" and "Crema de calabacín" were still two active recipes. The one with fresh cheese is now "Crema de calabacín con queso fresco"; no active name repeats when case, accents and outer spaces are ignored (654 active), and the hosted database has the migration |
| Evidence | Evidence only in the Jira issue (read-only query counts and example names). No session report or screenshot in this repository covers it |
| Automated coverage | None |

Steps (from the Jira description):
1. With any account, open `/recetas`.
2. Search for "Crema de calabacín".

Expected: one recipe per name.

Actual: two cards with the same name. The Jira query reports 14 names with more than one active recipe (28 rows), for example "Cocido madrileño", "Fabada asturiana" and "Pad thai de gambas". Repeated names in total are 94, almost all inactive rows.

Open point (from Jira): whether the pairs are intended variants or a load duplicate; the ingredients of each pair were not compared.

## BUG-07 Onboarding summary does not reflect the meals chosen per day

| Field | Value |
|---|---|
| Jira key / title | QAFRESCO-4 / "El resumen del onboarding no refleja la selección de comidas por día" |
| Severity / Priority | Minor (Jira severity "Baja") / Jira priority Medium |
| Area | UI, DB |
| Linked case / AC | none in `docs/test-cases.md` |
| Status | **Fixed; retest passed on 2026-11-26** (FRESCO-1311). Reported in Jira as QAFRESCO-4 |
| Evidence | Evidence only in the Jira issue (summary text and `user_profiles.planning_selection`). No session report or screenshot in this repository covers it |
| Automated coverage | None |

Steps: the Jira description gives evidence but no numbered steps. Account `qa-vegano` on `fresco-pre`, plan Free.

Expected: the summary shows exactly the chosen meals, slot by slot.

Actual: the summary lists the days Lun, Mar, Mié, Jue, Vie and Dom with the meals "Comida, Cena", while the stored `planning_selection` has Friday with lunch only, Sunday with dinner only and Saturday empty. The calendar shows Friday without dinner and Sunday without lunch.

Open point (from Jira): whether the person chose that split on purpose. If so, the defect is only that the summary does not reflect it; if not, the defect is in the saving.

## BUG-08 Vegan recipes are tagged only "Vegetariano" for a vegan profile

| Field | Value |
|---|---|
| Jira key / title | QAFRESCO-6 / "Las recetas veganas se etiquetan solo como Vegetariano para un perfil vegano" |
| Severity / Priority | Minor (Jira severity "Baja"; a clarity observation, not a filter failure) / Jira priority Medium |
| Area | UI |
| Linked case / AC | TC-03 |
| Status | **Fixed; retest passed on 2026-11-26** (FRESCO-1310). Reported in Jira as QAFRESCO-6 |
| Evidence | `docs/session-reports/ui-session.md` section 5 (U-06) and [Menu, persona B](session-reports/screenshots/ui/05-local-vegano-menu.png); the Jira issue adds the stored diet flags |
| Automated coverage | None |

Preconditions: an account with the diets vegano and sin lactosa.

Steps (from the Jira description):
1. Open `/recetas`.
2. Read the tags of "Tinga de setas" or "Arroz con verduras".

Expected: the tag shows the most specific diet ("Vegano") or both.

Actual: only "Vegetariano" is shown, while the stored recipe has `vegano: true` and `vegetariano: true`. In the UI session every recipe card shows a single diet tag and the menu of the vegan persona reads "Vegetariano".

Open point (from Jira): whether the interface picks the more general tag on purpose.

## BUG-09 Reconcile cron may downgrade Pro plans granted without a subscription

| Field | Value |
|---|---|
| Jira key / title | QAFRESCO-7 / "El cron degrada a Free los Pro concedidos sin suscripción, contra lo que documenta grant-pro" |
| Severity / Priority | Medium per the Jira impact note (free Pro pilots would lose the plan nightly), unexecuted / Jira priority Medium |
| Area | Billing, scheduled job (backend) |
| Linked case / AC | none in `docs/test-cases.md` |
| Status | **Fixed; retest passed on 2026-11-26** (FRESCO-1313). On the local job a grant in force stayed Pro; expired, undated, longer than 60 days and `family` rows without a subscription went to Free, and the profile owner could not change the end date. The part of the job that calls Stripe was not observed |
| Evidence | Evidence only in the Jira issue: a reading of the product code (`grant-pro` script, `lib/billing/reconcile.ts`, `app/api/cron/stripe-reconcile/route.ts`, migration `20260828174500`). That code is not in this repository and was not run |
| Automated coverage | None |

Steps: the Jira description gives none; the proposed check is to grant Pro to a test account, wait for the daily run at 04:17 UTC and read `user_profiles.plan`.

Expected: a Pro grant without a charge and with an end date survives until that date.

Actual (probable, not executed): the orphan sweep selects profiles with plan `pro` or `family` and no `stripe_subscription_id` and downgrades them to Free, with no exception for a future `plan_expires_at`, which contradicts the header of the product `grant-pro` script.

## BUG-10 No recipe carries the altramuces tag, so declaring lupin excludes nothing

| Field | Value |
|---|---|
| Severity / Priority | Medium / P2. Lupin is one of the 14 allergens that must be declared in the EU; the menu does not break, but the promise of exclusion cannot be checked for it |
| Area | DB, catalogue |
| Linked case / AC | TC-05 / AC-1 |
| Jira key | QAFRESCO-32 (filed 2026-11-23) |
| Status | **Closed; retest passed on 2026-11-26** (FRESCO-1316). Confirmed by the PO on 2026-11-23. The owner decided to tag no recipe because none names lupin. The database rejects an active recipe that names it without the tag, and a tagged recipe is excluded for a profile that declares it. A processed ingredient that contains lupin without naming it is not covered |
| Evidence | Read-only query on the local database: 0 active recipes with `altramuces` (34 with `sulfitos`); finding F-06 in `docs/session-reports/db-session.md` |
| Automated coverage | `UI-TC-05` checks that the allergen is saved and that the menu generates; it cannot prove the exclusion |

Steps:
1. In the preferences of a profile, select "Altramuces" and save.
2. Query the active recipes whose `alergenos` contain `altramuces`.

Expected: the recipes that contain lupin carry the tag, so the filter excludes them for whoever declares it; if none contains it, that is checked and documented.

Actual: the profile is saved and the menu generates, but 0 active recipes carry the tag, so the filter has nothing to exclude.

## BUG-11 The FAQ promises regenerating a single slot and the product does not offer it

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3. No food-safety effect; a public promise that the product does not keep |
| Area | UI copy, landing |
| Linked case / AC | TC-09 / AC-4 |
| Jira key | QAFRESCO-33 (filed 2026-11-23) |
| Status | **Text corrected; retest passed on 2026-11-26** (FRESCO-1314). The FAQ and the Free plan now describe the flows that exist, and adding to the menu, swapping by dragging and replacing an ingredient worked. Regenerating a single slot was not built |
| Evidence | `components/landing/faq-data.ts` line 23 ("regenerar solo ese slot"); `rg` for regenera and reroll finds only copy; the real flows are analysed in `.context/PBI/epics/EPIC-DOJO-allergy-safe-menu/test-specs/menu-safety-p1-gaps/spec.md` section 2 |
| Automated coverage | `UI-TC-09` covers the flow that exists ("Añadir al menú") |

Steps:
1. Read the FAQ answer to "¿Puedo cambiar recetas del menú?".
2. Look in the product for a way to regenerate one slot with a new recipe chosen by the system.

Expected: the product does what the FAQ says, or the FAQ says what the product does.

Actual: the product replaces a slot with the recipe the user picks ("Añadir al menú"), swaps two slots by dragging and substitutes ingredients, but never regenerates a slot.

## BUG-12 The onboarding accepts more than 10 people in total and shows an unrelated error when saving

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3. Rare case (11 people or more), but the person cannot finish the signup and the message does not say why |
| Area | UI, validation |
| Linked case / AC | TC-08 / AC-6 |
| Jira key | QAFRESCO-34 (filed) |
| Status | **Fixed; retest passed on 2026-11-26** (FRESCO-1309). Reproduced live before the fix |
| Evidence | `session-reports/screenshots/ui/07-onboarding-hogar-13-personas.png` and `08-onboarding-resumen-13-personas.png`; product code `lib/validation/onboarding.ts` and the constraint `check_num_personas_max` |
| Automated coverage | None; fixed, still to automate |

Steps:
1. Sign up and complete the first two onboarding steps (personal data, diet with its consent).
2. In "¿Quiénes cocináis en casa?" enter 8 adults and 5 children.
3. Press "Ver resumen" and then "Empezar".

Expected: the screen stops at 10 people in total with a message that explains it, or the save works.

Actual: the step says "se calculan para 13 personas" and lets the person continue. "Empezar" does not advance: `POST /rest/v1/user_profiles` sends `num_personas: 13` and gets 400 (23514, `check_num_personas_max`). The screen shows "Algún dato del perfil es demasiado largo: hasta 30 elementos por lista, 80 caracteres en el nombre y 500 en los textos libres".

## BUG-13 The next week's menu gets no budget warning

| Field | Value |
|---|---|
| Severity / Priority | Medium / P2. The person sets a budget, plans the next week and gets no warning |
| Area | UI, DB |
| Linked case / AC | TC-17 / AC-11 |
| Jira key | QAFRESCO-36 (filed 2026-11-26) |
| Status | **Fixed; retest passed on 2026-11-27** (FRESCO-1320). Found in the retest of QAFRESCO-2. The calendar warns for the week on screen, current or next, and a past week keeps its stored warning. The app still shows no cost for the next week |
| Evidence | Evidence in the Jira issue; its screenshot is kept outside this repository |
| Automated coverage | `UI-TC-17-1`, `UI-TC-17-2`, `UI-TC-17-3` (passed in CI on 2026-11-27, run 45979520910) |

Preconditions: local stack running, an account of 10 people with a weekly budget of 35 EUR and a menu for the current week that shows the warning (4 meals, 127.82 EUR).

Steps:
1. In the calendar move to the next week and generate its menu.
2. Read the warnings in the calendar, open the menu screen and return to the next week.

Expected: a menu over the weekly budget shows a warning.

Actual: the next week's menu (10 meals) shows no warning in the calendar before or after opening the menu screen, which only shows the current week's warnings; the menu is stored without an estimated cost and without warnings. The app shows no cost for that week, so the excess was not measured. With the budget changed in the local database, the calendar also kept the stored warning until the menu screen was opened.

Note: from a reading of the code, not confirmed, the warning is computed only when the menu screen renders the current week.

## BUG-14 Turning a diet off keeps its allergen selected and saved

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3. The allergen is visible and can be removed; if it stays, health data the person did not declare is stored |
| Area | UI, DB |
| Linked case / AC | TC-16 / AC-1, AC-8 |
| Jira key | QAFRESCO-37 (filed 2026-11-26, Jira priority Low) |
| Status | **Closed; retest passed on 2026-11-27** (FRESCO-1321) against a narrower expected result than the one QA proposed. Only an allergen that the diet added in the same edit is removed. A saved one stays, unlocked and removable, so the steps below still end with `pescado` selected, now on purpose |
| Evidence | Evidence in the Jira issue; its screenshot is kept outside this repository |
| Automated coverage | `UI-TC-16-1`, `UI-TC-16-2`, `UI-TC-16-3`, `UI-TC-16-4` (passed in CI on 2026-11-27, run 45991044433) |

Preconditions: local stack running, an account with the diet vegetarian, so `pescado` is selected and locked.

Steps:
1. Open the preferences and turn off "Vegetariano".
2. Save without touching the allergens.
3. Read the stored profile.

Expected (proposed by QA): an allergen selected only because of the diet is removed with it, and one chosen by hand stays.

Agreed result (recorded by the product session on 2026-11-26, accepted by the owner when closing the card on 2026-11-27): an allergen added by the diet in the current edit leaves with it. A saved profile does not record who added an allergen, so a saved one stays.

Actual: `pescado` stays selected and unlocked, and the profile is saved without the diet and with `pescado`. The onboarding shows the same on screen; that state was not saved there. The gluten-free diet was not tried.

## BUG-15 Recipe descriptions without accents, or announcing spices the recipe does not list

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3 (Jira priority Low). Visible text; no effect on the allergen filter has been checked |
| Area | DB, catalogue |
| Linked case / AC | none in `docs/test-cases.md` |
| Jira key | QAFRESCO-38 (filed 2026-11-27) |
| Status | **Fixed; retest passed on 2026-11-30** (FRESCO-1323 and FRESCO-1326, two rounds) |
| Evidence | Read-only queries on the hosted database on 2026-11-27, reproduced in the Jira issue. Retest of 2026-11-28 on a local seeded database, comment on the Jira issue; the corrected description was observed on screen, and the remaining cases were counted by query without rechecking their steps. Retest of 2026-11-30, read-only query on the hosted database, comment on the Jira issue; ingredients and steps of the remaining spice cases were reviewed. Retest of the FRESCO-1326 fix on 2026-11-30, read-only queries on the hosted database compared with the seed from before the fix, comment on the Jira issue; no screen observed. Retest of the second fix on 2026-11-30, read-only queries on the staging database and the owner's screenshots of "Muesli con leche" and "Bowl de yogur y fruta", comment on the Jira issue |
| Automated coverage | None |

Steps:
1. Open the recipe page of "Tortitas" from the library.
2. Read the description under the title.

Expected (proposed by QA): the description is written with its accents and only names what the recipe has.

Actual: 8 active recipes say "con especias" and list no spice in their ingredients or steps, salt and garlic aside. At least 38 active descriptions hold a word without its accent, mostly "mediterraneo" (17) and "guarnicion" (16).

Open point: whether "con especias" is filler text or those recipes miss ingredients, in which case their allergens need a review.

## BUG-16 Curry descriptions claim vegan and gluten free against the recipe labels

| Field | Value |
|---|---|
| Severity / Priority | Major / P2, proposed by QA (Jira priority High). Visible text contradicts labels withdrawn for food safety |
| Area | DB, catalogue |
| Linked case / AC | none in `docs/test-cases.md` |
| Jira key | QAFRESCO-39 (filed 2026-11-30) |
| Status | **Fixed; retest passed on 2026-11-30** (FRESCO-1331). The owner decided the same day to remove the claim sentence from the ten descriptions |
| Evidence | Read-only query on the hosted database on 2026-11-30, 10 rows, reproduced in the Jira issue. A second query the same day checked seven diet claims on every active description: only those 10 rows contradict their labels. The product code was read to confirm that the recipe page shows the description, the granted diet labels and the allergens. No screen observed then; the diet and allergen filter was not exercised. Retest of the fix on 2026-11-30, read-only queries on the hosted database and the owner's screenshot of "Curry de leche de coco con lima", comment on the Jira issue |
| Automated coverage | None in this repository. The product repository holds a seed test for diet claims, added by FRESCO-1331 |

Steps:
1. Open the recipe page of "Curry de leche de coco con lima" from the library.
2. Compare the description with the diet labels and allergens on the same page.

Expected (proposed by QA): the description claims no diet that the recipe labels do not grant.

Actual: 10 active recipes say "apta vegana, sin gluten" while their `vegano`, `sin_gluten` and `vegetariano` labels are false and they declare mustard and soy. The product migrations `20261104110000` and `20261104120000` withdrew those labels because the recipes do not specify the curry paste; the descriptions kept the claim.

Agreed result: each description keeps its dish and drops "apta vegana, sin gluten, sin lácteos y keto".

## BUG-17 The recipe category sits against the title on the recipe page

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3 (Jira priority Low). Visual only |
| Area | UI |
| Linked case / AC | none in `docs/test-cases.md` |
| Jira key | FRESCO-1328 (filed 2026-11-30, product project) |
| Status | **Fixed; retest passed on 2026-11-30** (pull request 1129). Four criteria on a local stack, desktop and mobile; the gap seen in the owner's staging screenshot |
| Evidence | The owner's screenshots of the staging app on 2026-11-30. The product code was read: the category line and the title have no spacing between them |
| Automated coverage | None |

Steps:
1. Open the recipe page of "Bowl de yogur y fruta" from the library.
2. Look at the category and the title under the photo.

Expected (proposed by QA): a visible gap separates the category from the title.

Actual: the category touches the top of the title.

## BUG-18 Three recipe categories are shown without their accent

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3 (Jira priority Low). Visible text |
| Area | UI, DB |
| Linked case / AC | none in `docs/test-cases.md` |
| Jira key | FRESCO-1329 (filed 2026-11-30, product project) |
| Status | **Fixed; retest passed on 2026-11-30** (pull request 1129). All four screens on a local stack; "LÁCTEOS" seen in the owner's staging screenshot |
| Evidence | The owner's screenshot of the staging app on 2026-11-30 and a read-only count on the staging database. The product code was read: the stored category value is printed as it is |
| Automated coverage | None |

Steps:
1. Open the recipe page of "Bowl de yogur y fruta" from the library.
2. Read the category above the title.

Expected (proposed by QA): "LÁCTEOS", "REPOSTERÍA" and "SÁNDWICH".

Actual: the stored values `lacteos`, `reposteria` and `sandwich` are shown without accents. Only "LACTEOS" was seen on screen.

Open point: the stored value is also a key in the product code, so the visible label is better changed apart from it.

## BUG-19 Four descriptions read "Boles de coco y con semillas de girasol"

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3 (Jira priority Low). Visible text |
| Area | DB, catalogue |
| Linked case / AC | none in `docs/test-cases.md` |
| Jira key | FRESCO-1330 (filed 2026-11-30, product project) |
| Status | **Fixed; retest passed on 2026-11-30** (pull request 1132). Read-only queries on the hosted database; no screen observed, retest not independent |
| Evidence | Read-only query on the staging database on 2026-11-30, 4 rows. No screen observed |
| Automated coverage | None |

Steps:
1. Open the recipe page of "Boles de coco con limón" from the library.
2. Read the description under the title.

Expected (proposed by QA): "Boles de coco con semillas de girasol", with the rest of each sentence kept.

Actual: the sentence holds an extra "y" after "coco".

## BUG-20 Catalogue ingredients listed under "Otros" instead of their aisle

| Field | Value |
|---|---|
| Severity / Priority | Minor / P2 (Jira priority Medium). The list loses its grouping by aisle for those items |
| Area | Edge Function, shopping list |
| Linked case / AC | TC-07 / AC-5. TC-07 compares the aisles on screen with the stored list, so it did not detect the gap |
| Jira key | FRESCO-1334 (filed 2026-11-30, product project) |
| Status | **Fixed; retest passed on 2026-11-30** (pull request 1136). The QA session wrote the fix, so the retest is not independent |
| Evidence | On 2026-11-30 the aisle function of the product (`9065b54f`) ran over the catalogue ingredients, read without writing: 86 of 275 ingredients in active recipes fell into "Otros", in 191 of 639 active recipes. A list generated on the shared database showed two of them there. Retest on the shared database after the deployment: one list of 20 items with no "Otros" section, text pasted by the owner and compared with the stored list |
| Automated coverage | None in this repository. The product repository holds two tests added with the fix |

Steps:
1. Generate the shopping list of a menu whose recipes use "queso gruyere" or "membrillo".
2. Look at the aisle that holds each ingredient.

Expected (proposed by QA): every ingredient of an active recipe appears in its aisle, and "Otros" holds only what is chosen on purpose.

Actual: the aisle map matches names exactly, and the names it did not know appeared under "Otros".

Open point: names that enter a list through ingredient substitutions were not reviewed.

## BUG-21 The stale list banner promises to keep everything marked as bought

| Field | Value |
|---|---|
| Severity / Priority | Minor / P3 (Jira priority Low). The item comes back unmarked, so it stays visible |
| Area | UI copy, shopping list |
| Linked case / AC | none |
| Jira key | FRESCO-1337 (filed 2026-12-01, product project) |
| Status | **Closed** on 2026-12-01 (product pull request 1144). Retest by the fixing session not independent; clean-context browser retest on 2026-12-14 decided two of the four banner promises, two not testable |
| Evidence | Browser retest of FRESCO-1333 on the staging app on 2026-12-01, product commit `a0400378`: 39 of 40 items pending with the banner shown, 40 pending after updating the list (screenshots kept locally). Product code read: the merge keeps the mark only when name and unit match and the needed quantity does not grow. Retest of the new copy on the staging app, commit `2cca1d18`, at 1280 and 360 pixels; the household was restored and the list matched its starting state (screenshots kept locally) |
| Automated coverage | None in this repository |

Steps:
1. Generate the shopping list and mark an item as bought.
2. Change the household or the menu so that more of that item is needed.
3. Open the list, read the banner and press "Actualizar lista".

Expected (proposed by QA): the banner says that a bought item comes back unmarked when more of it is needed.

Actual: the banner says "conservamos lo que ya tienes marcado como comprado y lo que añadiste tú", and the item comes back unmarked. The rule is intentional (FRESCO-1010); only the text was wrong.

Fixed text: "Tu menú o tu hogar han cambiado desde que generaste esta lista. Actualízala para que incluya los cambios. Lo que añadiste tú se queda, y lo comprado sigue marcado si con eso te llega; si ahora necesitas más, volverá a salir sin marcar. Lo que ya no haga falta desaparecerá."

## Summary

| ID | Title | Severity | Priority | Area | Case | Jira | Evidence level | Automated |
|---|---|---|---|---|---|---|---|---|
| BUG-01 | Vegan and vegetarian diets store sulfitos unchosen | Medium | P2 | UI, DB | TC-16 | QAFRESCO-29 (closed 2026-11-26) | One UI run, stored profile read in the DB; retest passed | `UI-TC-16-*` |
| BUG-02 | No warning when the menu exceeds the budget | Major | P2 | UI, DB | TC-17 | QAFRESCO-2 (closed 2026-11-26) | One UI run, screenshot, stored warnings read in the DB; retest passed for the current week | `UI-TC-17-*` |
| BUG-03 | Photo shows egg on a recipe without egg | Minor | P3 | UI | TC-18 | QAFRESCO-30 (closed 2026-11-27) | One UI run, screenshot; retest passed | No |
| BUG-04 | Mid-week menu is partial (12 of 21): not a defect, by design | n/a | n/a | UI, API | TC-11 | Not a defect; QAFRESCO-5, about the label, closed 2026-11-26 | One UI run on all three personas, contrasted with the API | Partial (`UI-TC-11`, future week only) |
| BUG-05 | Inactive recipes readable anonymously | Question | P3 | API | none | QAFRESCO-31 (closed 2026-11-26) | One API run (script, not a test); retest passed | No |
| BUG-06 | Repeated recipe names in the active catalogue | Minor | Jira Medium | UI, DB | none | QAFRESCO-3 (closed 2026-11-27) | Jira issue (read-only query); first retest failed, second passed | No |
| BUG-07 | Onboarding summary ignores the per-day meal selection | Minor | Jira Medium | UI, DB | none | QAFRESCO-4 (closed 2026-11-26) | Jira issue; retest passed | No |
| BUG-08 | Vegan recipes tagged only Vegetariano | Minor | Jira Medium | UI | TC-03 | QAFRESCO-6 (closed 2026-11-26) | UI session U-06 with screenshot, plus Jira; retest passed | No |
| BUG-09 | Cron may downgrade Pro grants without a subscription | Medium | Jira Medium | Billing, cron | none | QAFRESCO-7 (closed 2026-11-26) | Jira issue (code reading); retest passed on the local job | No |
| BUG-10 | No recipe carries the altramuces tag | Medium | P2 | DB | TC-05 | QAFRESCO-32 (closed 2026-11-26) | Read-only query, 0 recipes; retest passed | No |
| BUG-11 | FAQ promises regenerating one slot; the product does not offer it | Minor | P3 | UI copy | TC-09 | QAFRESCO-33 (closed 2026-11-26) | `rg` on the product code, FAQ text; retest passed | Flow that exists: `UI-TC-09` |
| BUG-12 | The onboarding accepts more than 10 people in total and shows an unrelated error | Minor | P3 | UI, validation | TC-08 | QAFRESCO-34 (closed 2026-11-26) | Reproduced live, two screenshots and the failing request; retest passed | No |
| BUG-13 | The next week's menu gets no budget warning | Medium | P2 | UI, DB | TC-17 | QAFRESCO-36 (closed 2026-11-27) | One UI run, stored menu read in the DB; retest passed | `UI-TC-17-*` |
| BUG-14 | Turning a diet off keeps its allergen selected and saved | Minor | P3 | UI, DB | TC-16 | QAFRESCO-37 (closed 2026-11-27) | One UI run, stored profile read in the DB; retest passed on the agreed result | `UI-TC-16-*` |
| BUG-15 | Recipe descriptions without accents or announcing absent spices | Minor | P3 | DB, catalogue | none | QAFRESCO-38 (closed 2026-11-30) | Read-only queries on the hosted database; two fix rounds retested, the second passed; two recipe pages seen in the owner's screenshots | No |
| BUG-16 | Curry descriptions claim vegan and gluten free against the labels | Major | P2 | DB, catalogue | none | QAFRESCO-39 (closed 2026-11-30) | Read-only query on the hosted database, 10 rows; fix retested there, one recipe page seen in the owner's screenshot; retest not independent | No |
| BUG-17 | The recipe category sits against the title | Minor | P3 | UI | none | FRESCO-1328 (closed 2026-11-30) | Owner's screenshots on staging, product code read | No |
| BUG-18 | Three recipe categories shown without their accent | Minor | P3 | UI, DB | none | FRESCO-1329 (closed 2026-11-30) | Owner's screenshot on staging, read-only count | No |
| BUG-19 | Four descriptions with an extra word | Minor | P3 | DB, catalogue | none | FRESCO-1330 (closed 2026-11-30) | Read-only query on the staging database; no screen observed | No |
| BUG-20 | Catalogue ingredients listed under "Otros" | Minor | P2 | Edge Function | TC-07 | FRESCO-1334 (closed 2026-11-30) | Product function run over the catalogue on 2026-11-30 and again on 2026-12-09 (1 of 275 in "Otros", on purpose); one list retested on the shared database; retest not made by a person | No |
| BUG-21 | Stale list banner promises to keep every bought mark | Minor | P3 | UI copy | none | FRESCO-1337 (closed 2026-12-01) | One browser run on staging, screenshots, product code read; retest of the new copy not independent | No |

## Observed in the retests, not filed

- A cooked slot whose recipe is retired stays in the calendar, but opening it says the recipe was not found. The recipe page did not change with these fixes.
- After replacing `gambas` with `tofu firme`, the recipe steps still say to sauté the prawns.
- The "how it works" section of the landing page still says "Cambia lo que no te convenza con un toque".
- The photo of the vegan "Crema de calabacín" showed prawns in the seed data. Fixed with BUG-03 and checked on 2026-11-27.
- The next week's menu stores no estimated cost and the app shows none for it (2026-11-27).
- The description of "Crema de calabacín con queso fresco", first seen in the seed, is part of BUG-15.

- Ten curry recipes list no curry paste or powder among their ingredients, quantities or steps (2026-11-30). Not filed by the owner's decision: on 2026-11-04 the product withdrew the diet labels and kept the ingredients (FRESCO-1092 and FRESCO-1118). The effect on the shopping list was not tested.

## Dropped after verification

- Free-text allergen ignored by the filter (TC-13): not a defect on this evidence. The onboarding offers no free-text field for allergens and states that the free-text diet field is not used to filter (U-08 in `docs/session-reports/ui-session.md`). The only exposure is a profile written outside the UI, observed in the data (F-01 in `docs/session-reports/db-session.md`).

## What was not verified

- BUG-20 retest on 2026-11-30: one list, in which only two ingredients had been under "Otros" before. The hosted screen was not seen.
- FRESCO-1333 retest on 2026-12-01: the list offered no suggestion, so keeping added suggestions was not tried. Past weeks and the production URL were not checked.
- BUG-16 retest on 2026-11-30: one of the ten recipe pages was seen, the diet and allergen filter was not exercised, and nobody other than its author reviewed the fix.
- BUG-15 closing retest on 2026-11-30: the recipe of the reported steps, "Tortitas", was not seen on screen because the test account excludes egg; its text was checked in the database. No other corrected recipe beyond the two shown was seen, and production was not tested. The QA browser could not pass the sign-in challenge of the staging app.
- BUG-17 and BUG-18: mobile widths, dark mode, library filters and history were not checked.
- BUG-15 and BUG-16 on 2026-11-30: the allergen and label comparison used the seed from before the fix, not an earlier copy of the hosted rows.
- The PO decided on 2026-11-23 on BUG-01 to BUG-05 and BUG-10. BUG-06 to BUG-09 come from Jira and are not confirmed with the PO. None was reproduced a second time before the retests of 2026-11-26.
- Staging: the captcha blocked every authenticated flow in the UI session, so its evidence comes from the local stack. The Jira issues QAFRESCO-2, 4, 5 and 6 cite staging accounts (`qa-alergia`, `qa-vegano`); how those sessions got past the captcha is not recorded in this repository.
- BUG-02 and QAFRESCO-2 report different figures (94.95 EUR against 35 EUR, and 97.32 EUR against 90 EUR); the match is on the behaviour, not on the run.
- BUG-04 and QAFRESCO-5: whether both come from the same mid-week generation rule was not checked.
- BUG-06, BUG-07 and BUG-09: their original evidence is only in the Jira issues; no session report or case in this repository covers them. BUG-09 started as a reading of product code and was first run in the second retest.
- BUG-07: whether the stored per-day selection was chosen on purpose.
- BUG-01: the control that adds the allergens is `DIETA_IMPLIED_ALERGENOS` in the product code; the summary screen lists them, as checked live.
- BUG-02: whether the estimate and the budget rule use different calculations.
- Older menus in the shared database that contain a declared allergen (F-02, F-03 in `docs/session-reports/db-session.md`) are unresolved and are not listed as defects.
- In the testing up to 2026-11-26, shopping list, profile edits after generation, account deletion and export were not exercised. Slot swap was tried only in the second retest of 2026-11-26.
- The retests of 2026-11-26 tried the interface only on local stacks, not on production or staging. Legacy allergens, a past week, budget values, old warnings, Pro grants and a retired recipe were prepared by writing to a local database. The reconcile job used a dummy Stripe key.
- The retest of 2026-11-27 also used only a local stack. The household size, budgets, a past week, an unrelated warning, one menu slot and profile resets were written to the local database. The screen checks ran with the app on port 3100 behind a browser mapping of `localhost:3000`, because another project held port 3000. Budget changes through the interface were not tried.
