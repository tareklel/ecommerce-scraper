# Ticket: CI/CD for the Crawler, Data Pipeline and Website

**Status: in progress; follow "▶ Next steps" below.** The crawler image
slice is done. Written 2026-10-13 after deploy problems surfaced while
building the Ounass PLP-efficient crawl. The sections after "Next steps"
record why CI/CD is needed, the target, and history.

Scope spans all three repos (`ecommerce-scraper`, `../scraper-pipeline`,
`../price-comparison-web`). It lives here because the most urgent piece (the
crawler image) is in this repo.

---

## ▶ Next steps (updated 2026-11-02)

Work top to bottom and tick items off as they finish. Check each item against
the repos before starting, because this list can go out of date.
Diagrams, AWS services and config locations: `docs/cicd_architecture.md`. Update
it whenever a step changes what's there.

**Decided 2026-11-02 (user):**
- Orchestrate with **Step Functions**: first test runs by hand, then from an
  EventBridge schedule (step 6).
- **Run daily for 7 days, then switch to about weekly** while the site is
  unfinished (user, 2026-11-03). Thresholds are already set for weekly: G8 warn
  age 8 days, stale-crawl warning 14 days. **Weekly since 2026-12-29**
  (Mondays 02:00 Dubai, no end date; user, 2026-12-28), see step 6.
- **What gets crawled comes from `../scraper-pipeline/canonical_seeds/crawl_plp_registry.csv`**
  (`is_active` per listing): version-controlled, reviewed and tested, no
  second list. Sites to run = sites with active rows. A CSV edit takes effect
  only after `dbt seed`, so the flow seeds first (steps 3 and 4).
- **Images stay on** in every run: gold only serves validated images.
- Runs use dev until `../scraper-pipeline/ticket/migrate-validated-dev-to-prod.md`
  passes.

**Verified 2026-11-02:** dbt has no cloud job yet; scraper-pipeline and
price-comparison-web have no `.github/workflows`.

**Steps:**

- [x] **1. Move scraper-pipeline's Terraform state to S3 with locking.** Done
  2026-11-04. It shares this repo's state bucket under its own key
  (`scraper-pipeline/eu-central-1/terraform.tfstate`). Both repos now use S3 lock
  files, and the bucket has versioning on. Resources matched the local copy and
  the plan was identical before and after; nothing was applied. Local backup:
  `~/tfstate-backups/scraper-pipeline-pre-s3-20261104.tfstate`. The migration
  reset the state's serial and lineage, so restoring that backup needs
  `terraform state push -force`.
- [x] **2. Run dbt in AWS (dev). Done 2026-11-09.** This blocks the flow in step 3. Plan is in
  `../scraper-pipeline/ticket/migrate-dbt-to-cloud-jobs.md`: a dbt container
  image built by GitHub Actions (same pattern as the crawler image), run as an
  ECS task. Watch for:
  - **Never `--full-refresh` the Ounass silver models**
    (`docs/ounass_plp_efficient_crawl.md`, section 7).
  - **Plan agreed 2026-11-09, not built:** "▶ Agreed plan" in that ticket.
    Dev only; one S3 lock shared by laptop and cloud dbt runs; the API cache
    refreshes whenever gold builds, called by the same wrapper (the EventBridge
    rule stays off). The lock is renewed while dbt runs, so a crashed run's
    lock expires within minutes.
  - **Built 2026-11-09:** the wrapper and lock, laptop side
    (`scripts/dbt_job.py`; `make dbt-lock-status`, `make dbt-unlock`). Checked
    in dev. Dev API cache Lambda redeployed; first wrapper run refreshed the
    cache (23/23 models, 43/43 tests).
  - **Built and tested 2026-11-09:** the cloud task (image, workflow, ECR,
    ECS task `price-comparison-dbt-dev`, IAM). `make dbt-job-dev ARGS="..."`
    runs it from the laptop. Cloud registry seed + tests, full run 24/24 (with
    automatic dev cache refresh) and full test 46/46 passed; the lock held both
    ways. The state machine (step 3) starts the same task definition with a
    command override.
  - **Website API hides products without images** (agreed 2026-11-09):
    `../price-comparison-web/tickets/hide_products_without_images.md`. Build it
    before step 3, so the refresh after the flow's first gold build doesn't show
    new products without pictures.
- [x] **3. Build the state machine (dev, Terraform). Done 2026-11-11:** full
  run green end to end (execution `929c20b5-…`, below).
  - **Built:** `CRAWL_RUN_ID` in `ecommercecrawl/spiders/mastercrawl.py` (+ tests);
    `lambda/crawl_flow_helper/` (+ `tests/test_crawl_flow_helper.py`, 21 tests);
    `infra/terraform/orchestration.tf` (state machine
    `ecommerce-scraper-crawl-flow-dev`, helper Lambda, two IAM roles,
    user-approved; applied with `-target` in two stages, the definition passed
    AWS's validator); the checker's S3 notification removed from `lambda.tf`;
    `make crawl-flow` and `make ecs-run-quality-checker`. The registry seed and
    its tests run as one task (`dbt build --select crawl_plp_registry`).
  - **Smoke-tested by invoking the helper directly:** start check, registry
    read (3 crawls, 4 URLs each; test CSVs deleted), verification check (a real
    Nov 2 Ounass run read as success) and image marker lookup. One fix on the
    way: `s3:GetBucketLocation` had to leave the prefix-conditioned statement
    (Athena's bucket check has no prefix), user-approved.
  - **First test run 2026-11-10** (`make crawl-flow CRAWL_LIMIT=20`, execution
    `dee7644b-…`, 30 min): every step ran and the flow succeeded with 1 of 3
    crawls published. Ounass success (6,454 rows); seed 3/3, dbt run 24/24,
    images `_SUCCESS`, quality checker, images+ run 4/4, dbt test 46/46; the API
    cache refreshed after both dbt runs. Level Shoes and Bloomingdale's failed
    on site changes, and the flow handled both as designed:
    - Level Shoes: new products have a cut-down `analytics` block (only
      `constructor.variationId`), so `x['analytics']['item_id']` raised
      KeyError and stopped the crawl before any request. Fixed: the listing
      getters return None for missing keys (the PDP parser fills them), with
      `vpn`/`brandName` as fallbacks for the id and brand.
    - Bloomingdale's: breadcrumbs moved from microdata to JSON-LD, so gender,
      category and subcategory were blank on every row (quality gate). Fixed:
      JSON-LD first, microdata fallback. The labels it gives (curly
      `Women’s Bags`, Arabic) are already in `dim_map_site_category_subcategory`.
    - Gap seen: when a crawl writes no rows the crawler reports `quality` and
      points at a `quality_report.json` that doesn't exist; the real cause was
      only in the log. Fixed in step 5b (`crash`).
  - **Second test run 2026-11-10** (execution `300a4856-…`, image
    `sha-eb80d54`): all three crawls **success** (Bloomingdale's 117 rows with
    categories; Level Shoes a full 4,818-PDP crawl in 72 min because `--limit`
    was ignored); dbt run, images, quality checker, images+ run passed; flow
    **failed** at `dbt test` (3 of 46):
    - Bloomingdale's unisex branch (`Unisex › Bags › Tote Bags`, one Bottega
      Veneta product) not in the category map, and Arabic brand labels from the
      site's own spelling because `dim_map_brand` has only English spellings for
      Level Shoes and Bloomingdale's. Both scraper-pipeline: brand fix (b)
      approved and built by that session 2026-11-11 (i18n takes brand,
      category and subcategory from the product dim); unisex → women in
      `../scraper-pipeline/ticket/bloomingdales-unisex-mapping.md`; 16 missing
      Level Shoes brands (115 products dropped from gold) in
      `../scraper-pipeline/ticket/brand-map-gaps.md`.
    - A Level Shoes `gift-with-product` item at price 0: the crawler now skips
      them.
    - Found: the cache was refreshed before the tests, so the price-0 gift was
      served in dev.
  - **Built 2026-11-11 (user-approved):** cache refresh only after `dbt test`
    passes (`dbt_job.py exec --no-cache-refresh` for every flow dbt step, new
    `refresh-cache` command and `Run_refresh_cache` step); `--limit` caps
    listing pages per URL for Level Shoes and Bloomingdale's (Ounass still
    ignores it; changing it means touching PLP-efficient); the summary shows an
    ECS task's exit code and stop reason instead of raw JSON.
  - **Deployed 2026-11-11:** ecommerce-scraper `d7ce530`, scraper-pipeline
    `882fe8f` (wrapper); targeted apply of the helper Lambda and state machine
    (0 added, 2 changed). Short run (`CRAWL_LIMIT=1`, `c413745c-…`): 3 crawls
    success in 3-10 min, failed at `dbt test` on the unisex Bottega Veneta bag
    only, and the cache was not refreshed, as designed. scraper-pipeline then
    added the unisex → women rows and brand map fixes (`d043b14`; products with
    no brand 131 → 1).
  - **Full run 2026-11-11** (`make crawl-flow`, execution `929c20b5-…`, 86
    min): flow **succeeded**. Bloomingdale's 3 min, Ounass 7 min, Level Shoes
    73 min (4 `gift-with-product` items skipped), all success; dbt run, images
    `_SUCCESS`, quality checker, images+ run passed; `dbt test` 48 pass, 1 warn
    (`test_silver_product_fact_nonpositive_price`: 3 rows gold already leaves
    out), 0 errors; then `Run_refresh_cache` refreshed the dev API cache.
  - Diagram: `docs/cicd_architecture.md`, "What happens
  on each run". Includes the registry reader for every site (formerly part of
  step 4).
  - **Steps:**
    1. Start check (helper Lambda): refuse if another flow run is running;
       make a run ID per crawl and one for the image pipeline.
    2. `dbt seed --select crawl_plp_registry` plus its tests (cloud dbt task),
       before any crawl or Zyte spend. A failure stops the flow.
    3. List crawls from the registry (helper Lambda): one crawl per site with
       active rows. Ounass → `ounass --plp-efficient` (its export reads the
       seeded table). `level-shoes` → spider `level`, `bloomingdales` →
       `bloomingdales`: one Athena query per site
       (`select url ... where site = ... and is_active`), written to
       `s3://…/bronze/dev/crawl-inputs/<run>/<site>.csv` (one `url` column) and
       passed as `--urls-source`. An optional `limit` in the start input is
       added to every crawl (for cheap test runs).
    4. Crawls in parallel, each with env `CRAWL_RUN_ID`. A failed crawl is
       caught; the others go on.
    5. Wait for verification per crawl: poll its markers every minute; no
       marker 15 minutes after the task ends = `killed`.
    6. Any crawl published (success or degraded)? If none: summary, flow
       failed.
    7. `dbt run` (full), no cache refresh (changed 2026-11-11).
    8. Image pipeline with `--run-id` from step 1. If its task crashes: summary,
       flow failed (step 7 already published prices; the next run or an
       images-only start retries the images).
    9. Find its marker (helper Lambda). None = nothing to download: skip to 11.
    10. Quality checker (`--dt --run-id`), started by the flow, which waits. It
        runs on `_SUCCESS` and `_FAILED` (a partly failed download still has
        images to validate; today's trigger skipped those).
    11. `dbt run --select silver_product_image_download_status+` (4 models:
        image status, image gold, serving gold, `gold_site_nav`), no cache
        refresh.
    12. `dbt test` (full). A failure is reported and the cache keeps the last
        good data; a pass goes on to the cache refresh (13, added 2026-11-11).
    13. Summary (helper Lambda): each crawl's status and degradations, images
        downloaded and validated, dbt results. Emailed after every run
        (step 5).
  - **Images-only start:** input `{"start_at": "images"}` runs steps 1 and
    8–13. Use it instead of `make ecs-run-image-pipeline`, which will no longer
    start the checker.
  - **Decisions (user, 2026-11-10):** crawls get their run ID from the flow
    (`CRAWL_RUN_ID`, read by `mastercrawl.py`; unset = today's behaviour); the
    checker runs on `_FAILED` too; the S3 notification that starts the checker
    is removed (`infra/terraform/lambda.tf`), with
    `make ecs-run-quality-checker DT= RUN_ID=` kept for emergencies; time
    limits 10 hours per crawl, 24 hours per flow; the second dbt run builds only
    `silver_product_image_download_status+`.
  - **Edge cases:** full table (case, frequency, handling, result) in
    `docs/cicd_architecture.md`, "Edge cases". Summary: handled: killed crawl (verification timeout), nothing to
    download, a failed crawl (caught per branch), every crawl failed, an
    overlapping flow run. Not handled on purpose: image pipeline or checker
    crash (stop and report), `dbt test` failure (report), laptop holding the
    dbt lock (the dbt task waits up to 2 hours), degraded crawls (count as
    published).
  - **To build:** the `CRAWL_RUN_ID` change plus a test (pushing redeploys the
    crawler image); `lambda/crawl_flow_helper` plus tests;
    `infra/terraform/orchestration.tf` (state machine, its role, the helper's
    role; IAM needs explicit approval); remove the checker's S3 notification;
    `make crawl-flow` and `make ecs-run-quality-checker`.
  - **First test run:** Ounass PLP-efficient plus Level Shoes and Bloomingdale's
    from the registry, with a small `limit`. Waiting on the user's new registry
    URLs.
- [x] **4. Drive runs from the registry, with one start command. Done
  2026-11-13.** The registry reader itself is in step 3. A run is:
  1. Edit `crawl_plp_registry.csv` (scraper-pipeline `canonical_seeds/`) if
     needed, commit and push. CI rebuilds the dbt image, which carries the
     seeds.
  2. `make crawl-flow`. Built: `scripts/check_crawl_registry.py` (+ tests)
     refuses to start when `price-comparison-dbt:latest` doesn't contain the
     newest `main` commit that changed the registry (GitHub compare API), and
     prints the active sites and URL counts from the CSV at the image's commit.
     Only crawl starts are checked (`START_AT=images` doesn't seed);
     `SKIP_REGISTRY_CHECK=1` skips it. What's pushed is the source of truth;
     local edits are never read.
  3. Check the result. A run that hits `OUNASS_PLP_EFFICIENT_MAX_PHASE2_PDPS`
     (10,000) is already `degraded` with "Phase 2 skipped: …" in its
     degradations, which the flow summary prints; nothing to add.

  Decided 2026-11-13 (user): **no separate CSV check in CI.** The flow's first
  step already seeds the registry and runs its dbt tests before any crawl or
  Zyte spend, so a second set of rules would only catch the same mistakes a
  few minutes earlier. The one gap, a Level Shoes or Bloomingdale's URL on the
  wrong host, goes into the registry's dbt tests (asked of the scraper-pipeline
  session 2026-11-13).

  **Whole-site off** means flipping every row of that site to `is_active`
  false. Fine for now; revisit if it becomes annoying.

  The registry's columns already fit every site; new rows need canonical
  `site`, `gender`, `category`, `subcategory` and `brand` values
  (`test_crawl_plp_registry_canonical`), and Ounass rows need `/api/` URLs on a
  known host (`test_crawl_plp_registry_ounass_url`).

  Adding other sites is safe for Ounass (checked 2026-11-02): both export
  queries filter on `site = 'ounass'` and `is_active = true`. As a backstop, the
  crawler's G1 skips any row for another site, though more than 25% bad rows
  would stop the run.
- [x] **5. Add run alerts. Done 2026-11-13** (5a email, 5b `crash`; checked
  by `CRAWL_LIMIT=1` run `34994259-…`). See "Crawl run alerting" below: one summary per
  run, and an alert on `failed` / `killed`. Report access problems apart from
  content problems.
  - **5a built and applied 2026-11-13 (user-approved, incl. IAM):** a `Notify`
    state after `Summary` publishes to SNS topic
    `ecommerce-scraper-crawl-flow-runs` (email, after every run; a failed
    email doesn't change the run's result). Subject like "Crawl flow dev
    SUCCEEDED: 3/3 crawls published" / "… FAILED at dbt test". The text adds
    one line per degradation, a "Blocked by the site:" section (access
    failures and access degradations), whether the API cache refreshed, and a
    console link. State machine role gained `sns:Publish` on that topic only.
    The address is variable `crawl_alert_email`, set only in the gitignored
    `infra/terraform/local.auto.tfvars` (never in a tracked file; at step 7 it
    becomes a GitHub secret). Targeted apply: 2 added, 3 changed.
    Tested 2026-11-13: subscription confirmed; images-only run `a4e4812c-…`
    succeeded and the email "Crawl flow dev SUCCEEDED (images only)" arrived.
  - **5b built 2026-11-13 (user-approved):** a crawl that raised and wrote no
    rows reported `quality` and pointed at a `quality_report.json` that didn't
    exist. Now `PostCrawlPipeline` attaches a `FirstErrorRecorder` log handler
    for the crawl and records the first error that carries an exception
    (failing callback or `start()`; checked against a real Scrapy 2.13 crawl)
    as manifest `first_error` (`error`, `location`, `logged_as`). New failure
    reason `crash` (after `access`, before `quality`): no rows, no blocking, an
    error recorded. The verifier writes `_FAIL_CRASH` with `first_error`; the
    flow summary shows e.g. `failed (crash: KeyError: 'item_id'
    (level_rules.py:31))`. A run with rows and errors is unchanged (the gate
    decides). `docs/crawl_run_status.md` updated. 9 new tests (548 pass).
  - **Mapping-gaps line (user, 2026-11-13; suggested by the scraper-pipeline
    session):** when the full dbt run happened, the summary/email adds
    "Mapping gaps: N brand spelling(s) to review (scraper-pipeline: make
    seed-suggestions); M product drop(s) from gold" from
    `silver_mapping_gaps` (Athena, from the helper). A product missing two
    mappings counts twice. A failed query becomes the line itself, never a
    failed summary. Helper role gains Glue read on that one table (data
    already readable under `dbt/dev/`).
  - **Count lines (user, 2026-11-16):** each crawl line shows the language
    rows it wrote (from its verified manifest), and when the full dbt run
    happened the summary adds, per site, "N crawled -> M in gold -> K with
    images" (`gold_product_serving_latest`, rows with at least one served
    image = what the website shows). Gold keeps earlier runs' products, so it
    can exceed one crawl; a sudden gap is the signal. A failed query becomes
    the line. Helper role gains Glue read on that table (user-approved).
    Built and pushed; the targeted apply (helper Lambda + its policy, plan 0
    added, 2 changed) is pending the user's permission.
  - **Crawls-only test runs (user, 2026-11-13):** `make crawl-flow
    CRAWL_LIMIT=1 STOP_AFTER=crawls` (flow input `stop_after: "crawls"`) stops
    after the crawls and their checks, then sends the summary. For testing
    crawler changes in about 5–10 minutes; a full short run takes about 20,
    mostly dbt and task start-ups.
- [x] **6. Add the schedule: daily for 7 days, then weekly.** Weekly since
  2026-12-29 (entry at the end of the history below).
  - **Built 2026-11-13 (user-approved, incl. IAM):** `aws_scheduler_schedule.crawl_flow`
    (`ecommerce-scraper-crawl-flow-dev`) starts the flow with
    `{"start_at": "crawl"}` at 02:00 `Asia/Dubai` daily; `end_date`
    2026-11-20T20:00Z, so 7 runs (2026-11-14 to 2026-11-20). No retries (the
    next run is the retry; the flow refuses overlaps). Role
    `ecommerce-scraper-crawl-flow-scheduler`: `states:StartExecution` on the
    flow only, assumable by EventBridge Scheduler from this account.
    `scripts/crawl_schedule.py` + `make schedule-status|on|off` (reads the
    schedule, changes only `State`, sends the rest back). Known gap: scheduled
    runs skip the `make crawl-flow` registry check (it needs GitHub), so a
    failed dbt image build means the run seeds the previous registry.
    Applied 2026-11-13 (targeted, with the helper's mapping-gaps change: 3
    added, 2 changed; re-plan clean); `make schedule-status`: ENABLED, ends
    2026-11-21 00:00 Dubai. First run 2026-11-14 02:00 Dubai.
    **Extended 2026-11-20 (user):** the 7-day trial had errors (Cettire
    search-key and Zyte 520 failures, Level Shoes details layout change), so 3
    more daily runs, 2026-11-21 to 2026-11-23. `crawl_schedule_end_date` is now
    2026-11-23T20:00Z (applied, targeted, 0/1/0; `make schedule-status`: ENABLED,
    ends 2026-11-24 00:00 Dubai).
    **Extended again 2026-11-23 (user):** 2 more daily runs, 2026-11-24 and
    2026-11-25 (Cettire product pages now off, see `tickets/cettire_crawl.md`).
    `crawl_schedule_end_date` is now 2026-11-25T20:00Z (ends 2026-11-26 00:00
    Dubai).
    **Next:** regroup with the user on Tuesday 2026-11-24: review the 10 runs,
    then decide weekly or daily (check the sold-out cutoff first) and clear or
    move `crawl_schedule_end_date`. The prod data migration waits for this.
    **Restarted 2026-12-15 (user):** the regroup didn't happen and no run
    started after 2026-11-26 00:00 Dubai, so dev data was about 3 weeks stale.
    Daily again for a week: 7 runs, 2026-12-16 to 2026-12-22 at 02:00 Dubai
    (`crawl_schedule_end_date` 2026-12-22T20:00Z, ends 2026-12-23 00:00 Dubai).
    What to watch: the first run after the gap (Ounass startup warnings G8
    gold age and stale-crawl, so a larger Phase 2; products that dropped out of
    gold under the 14-day unseen rule coming back; Cettire search key still
    accepted; counts and Zyte cost in the email), then whether the runs after
    it settle back to the 11-25 levels. Then decide weekly or daily.
    Applied 2026-12-15 (targeted, 0/1/0; `make schedule-status`: ENABLED, ends
    2026-12-23 00:00 Dubai). Baseline, last run before the gap (2026-11-25,
    flow 1h30): crawled / in gold / with images per site: Ounass 6,350 /
    6,760 / 6,760; Level Shoes 4,351 / 4,844 / 4,844; Bloomingdale's 1,444 /
    1,384 / 1,382; Cettire 15,664 / 16,616 / 16,616; Zyte $0.12.
    **First run after the gap, 2026-12-16** (flow `f86b21b8`, 1h38, all 4
    crawls success, cache refreshed): crawled / in gold: Ounass 6,846 / 6,801;
    Level Shoes 4,331 / 4,334; Bloomingdale's 1,441 / 1,290; Cettire 15,038 /
    15,038. Gold now about equals tonight's crawl: everything not seen tonight
    was last seen 11-25 (21 days), so the 14-day rule dropped it. That is
    the Level Shoes -11% flag (crawled was 4,351 on 11-25). Expect gold to
    rise above crawled again over the week as products seen on other nights
    add up. Ounass: G8 (gold 20.9 days old) and STALE (6,264 products)
    warnings as expected; Phase 2 1,179 product pages (586 new, 593 known but
    missing from listings), Zyte $0.92 / 1,317 requests, no 520s. Cettire: no
    Zyte use, so the stored search key still works. Mapping gaps: 27 brand
    spellings, 228 product drops (scraper-pipeline).
    **Second run, 2026-12-17** (flow `f86b2309`, 1h28, all 4 crawls success,
    cache refreshed, no count flags): crawled / in gold: Ounass 6,397 / 6,913;
    Level Shoes 4,375 / 4,414; Bloomingdale's 1,446 / 1,318; Cettire 15,092 /
    15,236. Gold is rising above crawled again, as expected. Ounass back to
    steady state: Zyte $0.26 / 376 requests, no 520s. Cettire: no Zyte use, key
    still fine. Mapping gaps: 27 spellings, 238 product drops.
    **12-18 to 12-22:** Level Shoes crashed every night (its API moved to
    `api.levelshoes.com`, fixed 2026-12-28 in `1185ca2`). The run emails said
    SUCCEEDED 3/4 with "Counts to check: none", because a crawl with no row
    count isn't compared, so the crash was easy to miss.
    **Run by hand 2026-12-28** (flow `1a0d1425`, 1h32, user): Level Shoes back
    (4,338 crawled / 4,598 in gold); Ounass 6,495 / 7,159, Zyte $0.43;
    Cettire 15,170 / 16,788; Bloomingdale's degraded, 1,007 / 1,403 (English
    shoulder-bag listing skipped after its first batch: guest login token sent
    14 minutes late and refused, fixed 2026-12-29, see
    `tickets/done/bloomingdales_crawl.md`).
    **Weekly from 2026-12-28 (user):** `cron(0 2 ? * MON *)` Asia/Dubai,
    `crawl_schedule_end_date` cleared (about $1 a run, so no need to stop it
    unwatched). First scheduled run 2027-01-04. Applied 2026-12-29 (targeted,
    0/1/0; `make schedule-status`: ENABLED, ends never). Sold-out cutoff
    checked first: Ounass's product page list drops a product sold out 3+
    days, so weekly drops it after one sold-out sighting; if it shows on a
    listing again it's crawled as new and gold gets its stock back. Cost: a
    few extra product pages after restocks, no lost data. Accepted. The prod
    nightly flow (step 12) replaces this schedule.
  - Crawls-only test run measured 2026-11-13 (`b3453a08-…`): about 9 minutes
    from start to email.
  - Config lives in this repo's Terraform: a new
    `infra/terraform/orchestration.tf` (schedule and state machine), with
    `crawl_schedule_expression` and `crawl_schedule_end_date` in
    `variables.tf`. Region `eu-central-1`.
  - Start: daily, for example `cron(0 2 * * ? *)`, with `end_date` 7 days out so
    it stops by itself if nobody is watching.
  - After 7 days, review the runs, then set weekly, for example
    `cron(0 2 ? * SUN *)`, and clear `end_date`. Before going weekly, check the
    sold-out cutoff: products sold out 3+ days are dropped and not rechecked,
    so one weekly sighting may be enough to drop them.
  - On/off is the schedule's `state`. Use `lifecycle { ignore_changes = [state] }`
    so Terraform doesn't switch it back, plus `make schedule-on` /
    `make schedule-off`. `aws scheduler update-schedule` needs the full
    definition resent, not just the state.
  - Idle state machines cost nothing, and missed runs aren't caught up.
  - Update `tickets/crawl_scheduler.md`, which still describes daily per-site
    rules that start ECS directly.
  - PLP-efficient Part 7 needs a daily schedule for 1–2 weeks of shadow mode;
    revisit the frequency when it starts.
- [ ] **7. Terraform plan on PR, apply on merge (both repos).** Deploy the
  pending 2026-07-30 API-cache code deliberately through it. Until then, keep
  using targeted applies: an untargeted apply can ship that code to prod.
- [ ] **8. dbt in CI** (`dbt parse` / compile and Python tests on PRs).
- [ ] **9. Nightly Terraform drift check.**
- [ ] **10. Replace `tests/fixtures/bloomingdales_pdp.html`** with a small
  synthetic fixture, so CI covers Bloomingdale's `extract_product`.
- [ ] **11. CI/CD for the website (web UI).** Planned 2026-11-13 with the
  user in the website repo: `../price-comparison-web/tickets/cicd.md` (not
  built). Same rules as here (`main` deploys dev, prod is an approved
  promotion of the same `sha-` artifacts, OIDC roles, targeted Terraform with
  S3 state and lock files, protected `prod-` tags); differences: a manual
  approval and a screenshot review of dev before promoting, and API and site
  promoted together. Its step 1 moves `infra/`'s local `terraform.tfstate`
  (seen 2026-11-03) to S3, as step 1 did here.

- [ ] **12. Prod crawl and the release flow (design agreed with the user
  2026-12-16 and 2026-12-17).** The overview for all three repos, with diagrams
  of the three flows, is in the workspace repo: `launch/release-flow.md` (`tareklel/price-comparison-workspace`).
  Prod is an approved promotion of a build dev already ran; no prod branch.
  **Decided:**
  - **One nightly crawl feeds prod and dev** (user's proposal, 2026-12-16). The
    scheduled flow crawls once with the crawler build approved for prod and
    writes `bronze/prod/`; that night's raw data, photo records and new photos are
    copied to dev (one-way, prod to dev). Then the prod pipeline (pinned dbt build)
    and the dev pipeline (`latest`) run side by side into their own tables, each
    with its tests and export; one fails without stopping the other. One run email
    covers both, with a dev vs prod comparison. Rejected: two nightly crawls (twice
    the Zyte cost and retailer traffic; Cettire blocked Zyte after three heavy
    nights in November).
  - **An Approve click per crawler release** (2026-12-17). A crawler build reaches
    the prod crawl only after the user taps Approve in GitHub. Auto-deploy
    (2026-10-15) stays for dev. Rejected: automatic promotion after a passing dev
    test crawl. The rule in `context/AGENTS.md` that the flow runs only `latest`
    changes for prod when this is built: dev runs `latest`, prod runs the promoted
    build; still never a hand-registered task.
  - **Dev crawls** (2026-12-17): the same flow started with a "dev" option (latest
    crawler build, a small sample or only dev-only registry rows, writes dev
    only), from `make crawl-flow` or a "Run dev crawl" button in GitHub, so the
    phone and cloud sessions can start one. Most crawler changes are tested with a
    small one (5–10 minutes); risky ones (new retailer, site redesign) with one
    full dev crawl before approval. Dev-only registry rows:
    `../scraper-pipeline/ticket/registry-environment-mark.md` (later).
  **To do** (after the pipeline's prod tables, prod dbt task and prod exports
  exist, `../scraper-pipeline/ticket/migrate-validated-dev-to-prod.md`):
  - [ ] Restructure Terraform: shared pieces once (images, GitHub sign-in, keys),
        a dev and a prod copy of the per-environment pieces (flow, helper,
        verifier, image tasks, schedule, run email). Today one `app_env` variable
        (dev) drives everything and the flow fixes dev in places
        (`orchestration.tf`); dev must come through unchanged in the plan.
  - [ ] The one nightly flow: prod crawl, copy to dev, both pipelines, one email.
  - [ ] Prod crawler build promoted with approval: extend
        `promote-crawler-image.yml`; the user back as required reviewer on the
        `production` environment.
  - [ ] The flow's "dev" option, started by `make crawl-flow`. The "Run dev
        crawl" GitHub button comes after launch (workspace `launch/release-flow.md`).
  - [ ] Before the first prod crawl: confirm Ounass's start-up checks pass on
        the backfilled prod data. Prod is not empty: a one-time, approved copy of
        dev's last 14 days (from the 2026-12-16 run, photos included) fills it
        first (user, 2026-12-17, confirmed 2026-12-22;
        `../scraper-pipeline/ticket/migrate-validated-dev-to-prod.md`), so Ounass
        knows its products and doesn't fetch every product page. Ounass's and
        Cettire's known-products exports must read prod gold for the prod crawl.
  - [ ] First prod crawl started by hand, then the schedule moves to the prod flow
        at the frequency decided after the 2026-12-16 to 12-22 runs (step 6).

---

## Objective

Make deployments repeatable, visible and off the laptop:

- **`main` is what runs in dev; prod is an explicit, approved promotion.**
- Every change to infrastructure shows its effect (a `terraform plan`)
  before it's applied.
- You can always tell exactly which commit is running in the cloud.
- Builds and deploys don't depend on the laptop's network.

---

## Why (evidence, 2026-10-13)

There is no CI/CD in any repo (no `.github/workflows`); every deploy is a
manual `make` / `terraform apply` from the laptop. In one session this
produced:

1. **Crawler image 2+ months behind `main`.** ECR `ecommerce-scraper:latest`
   was pushed 2026-08-03. Since then `28c7fc7` (browserHtml fallback made
   opt-in, a Zyte cost fix) and `2e1a482` (Content-Type on S3 image uploads)
   never reached the cloud. Cloud crawls still use the more expensive
   behaviour.
2. **API-cache Lambda code undeployed for 2.5 months.**
   `scripts/export_api_cache.py` changed 2026-07-30 (Product Schema V2), but
   both the dev and prod Lambdas still run the 2026-07-10 code, while
   `scraper-pipeline/ticket/migrate-validated-dev-to-prod.md` says "prod
   Lambda code already deployed".
3. **An untargeted `terraform apply` would have shipped (2) to prod as a side
   effect** of an unrelated change. It was avoided only by reading the plan by
   hand and using `-target`.
4. **The laptop can't build.** The company network inspects HTTPS, so
   `docker build` (pip inside the container) and `pip install` fail with
   `CERTIFICATE_VERIFY_FAILED`. Workarounds involve exporting or trusting the
   company certificate, which `context/AGENTS.md` rules out (and which
   endpoint security has flagged before).
5. **scraper-pipeline's Terraform state is a local file on OneDrive**
   (`terraform/terraform.tfstate`), with no remote backend and no locking.
   OneDrive already corrupted that repo's `.venv` (symlinks turned into text
   files). Losing or mangling the state file means Terraform no longer knows
   what it manages. ecommerce-scraper already uses an S3 backend.
6. **No version traceability.** Images are only tagged `latest`, so "is the
   cloud on the latest code?" can only be answered by comparing dates.

---

## Rough target

| Layer | Every PR / push | On merge to `main` | Prod |
|---|---|---|---|
| Crawler image (this repo) | `pytest` | build, push `<sha>` to ECR | manual "promote `<sha>` to `latest`" |
| Lambdas + infra (Terraform, both repos) | `fmt`, `validate`, `plan` posted on the PR | apply to dev | apply to prod behind a required approval |
| dbt (scraper-pipeline) | `dbt parse` / compile, Python tests | `dbt build` changed models in dev | same, behind approval |
| Website (price-comparison-web), to be discussed last (step 11) | lint, tests, build | deploy to dev | approval → prod |

Cross-cutting:
- **Auth:** GitHub Actions → AWS via **OIDC**, with narrow per-job roles and
  no stored AWS keys.
- **Traceability:** images tagged by commit SHA; the crawl manifest could
  record the image SHA each crawl ran with.
- **Drift detection:** a nightly `terraform plan` that alerts if AWS differs
  from `main`.
- **Crawl run alerting (added 2026-10-19):** today a degraded or failed crawl
  is only visible by querying `crawl_manifest_raw` in Athena: no SNS topic,
  CloudWatch alarm or metric filter exists. Wanted:
  - an alert when a run is `failed` (any `failure_reason`) or `killed`
    (a `crawl_started_raw` record with no manifest);
  - an alert, or a daily digest, when a run is `degraded`, listing its
    `degradations`;
  - access problems (a hostname blocked by Ounass) reported apart from content
    problems, since they need different responses (see
    `docs/ounass_plp_efficient_crawl.md`, section 5);
  - likely mechanism: a CloudWatch metric filter on the crawler's end-of-run
    `RUN DEGRADED` / `ACCESS` log lines (log group `/ecs/<ecs_name>`), or the
    verifier Lambda publishing to SNS when it writes a failure marker.
  Context: run statuses defined in PLP-efficient Part 4b
  (`tickets/ounass_plp_efficient_crawl.md`).

**Crawler image build fixes (2026-10-23):** the `poetry install` step in
the `dockerfile` failed intermittently (`ChefInstallError`): Poetry installs
into its own environment, downgrading `packaging` mid-install while a
parallel source build read it. Fixed with `installer.parallel false`. The
workflow's path filter also only listed `Dockerfile`, while the file is
`dockerfile`, so dockerfile edits never triggered a build; both names are
listed now. Longer term: install Poetry in its own virtualenv in the image.

**Order of work:** see "▶ Next steps" at the top of this ticket.


### Orchestration proposal (2026-10-22; decided 2026-11-02, see "Next steps")

**Today nothing runs on a schedule:** crawls (`make ecs-run`), dbt
(`make dbt-run` on a laptop) and the image pipeline
(`make ecs-run-image-pipeline`) are all started by hand. Only two links are
automatic: the verifier Lambda (crawl manifest → markers, publish) and the
image quality checker (after the image pipeline's `_SUCCESS`).

**Flow wanted (about weekly for now, started by hand):**
1. **Crawls** in parallel (one ECS task per site/mode; Ounass PLP-efficient
   included). A failed crawl doesn't stop the others.
2. **Wait for verification:** read each run's `run_status` (verified
   manifest) before going on. Optionally re-try a crawl that failed with
   `failure_reason: access` a few hours later (blocking comes in windows).
3. **dbt build** (silver + gold), if at least one crawl published.
4. **Image pipeline** (reads the dbt-built image catalog), then the image
   **quality checker**, and **wait for it to finish**: gold only serves
   images that are downloaded and validated (`image_validated`).
5. **dbt build again** (or only the image models), so downloaded images
   reach gold. On 2026-10-22 a dbt run started 7 minutes before the quality
   checker finished and left all 16,087 new images out of gold; today the
   checker is started by a Lambda, outside any flow, so the orchestration
   should run it as an explicit step instead.
6. **Notify:** one summary per run of every crawl's status and degradations;
   an alert on `failed` / `killed` (the "Crawl run alerting" item above).

**Recommended tool: AWS Step Functions + EventBridge Scheduler.**
- Everything is already ECS tasks and Lambdas in one AWS account; Step
  Functions starts ECS tasks and waits for them (`ecs:runTask.sync`), has
  retries, waits, branches and parallel steps built in, and shows each run
  as a diagram with per-step logs.
- Cost: pennies a month (charged per state transition); EventBridge
  Scheduler starts it on a cron.
- Defined in Terraform next to the existing ECS/Lambda resources.
- **Prerequisite:** dbt must run in AWS: a dbt container image (from
  scraper-pipeline) run as an ECS task, built by the same GitHub Actions
  pattern as the crawler image.

**Alternatives considered:** Airflow (MWAA): powerful but ~$350+/month
minimum and heavy to run for a handful of steps. Dagster / Prefect: good
data-asset tooling, but another service and account to run. dbt Cloud:
only covers the dbt step. Revisit Dagster if the pipeline grows into many
interdependent data assets.

---

## Done: crawler image via GitHub Actions (2026-10-15; kept as history)

First slice of this ticket, pulled forward because the cloud crawler image
is stale and the laptop can't build it.

**Facts checked 2026-10-15:**
- ECR `ecommerce-scraper:latest` pushed 2026-08-03 08:51 +04
  (`sha256:751475c4…`). ECS task `ecommerce-scraper` runs `:latest`, so moving
  that tag is the deploy.
- A local `make ecr-push` attempt failed at the Dockerfile's
  `pip install poetry` (`CERTIFICATE_VERIFY_FAILED`). Nothing was pushed, but
  its `docker-prune` emptied local Docker. The user may still try a manual
  push from their own terminal (commands: build `--no-cache`,
  `make ecr-login`, tag `latest` + `<sha>`, push both).
- **No IAM OIDC provider exists** in account `565562062476`; one must be
  created.
- `gh` CLI installed and logged in as `tareklel`.
- The repo `tareklel/ecommerce-scraper` is **public**:
  - Actions minutes are free and unlimited;
  - environment approval gates are available on the free plan;
  - the AWS role must trust only `main` and the `production` environment,
    never PRs (anyone can open one).
- This repo's Terraform is initialised with the S3 backend
  (`ecommerce-tf-state-eu-central-1-565562062476`), aws provider `~> 6.0`.

**Proposed setup (not yet written; review files before anything is
applied or pushed):**
1. `.github/workflows/crawler-image.yml`: on push to `main` touching
   `ecommercecrawl/`, `run_*.py`, `scripts/`, `Dockerfile`, `pyproject.toml`,
   `poetry.lock` (plus manual run).
   - test job: Python 3.11 + Poetry 1.8.5 (as in the Dockerfile), then
     `poetry run pytest`.
   - build job (needs test): OIDC → AWS, buildx `linux/amd64` with GHA
     layer cache, push **`sha-<7>`** only. It never moves `latest`.
2. `.github/workflows/promote-crawler-image.yml`: manual input `sha-…`, in
   the `production` environment (the user is the required reviewer).
   Re-tags that image as `latest` via ECR `batch-get-image` + `put-image`, so
   there's no rebuild. Rollback = promote an older SHA.
3. `infra/terraform/github_actions.tf`:
   - the OIDC provider `token.actions.githubusercontent.com`
     (audience `sts.amazonaws.com`);
   - role `ecommerce-scraper-github-actions`, trust `sub` =
     `repo:tareklel/ecommerce-scraper:ref:refs/heads/main` **or**
     `repo:tareklel/ecommerce-scraper:environment:production`. Jobs that use
     an environment get the environment form of `sub`, so both are needed.
   - permissions: `ecr:GetAuthorizationToken` plus push/pull/describe on the
     `ecommerce-scraper` repository only;
   - output the role ARN.
4. **ECR lifecycle fix** (`infra/terraform/ecr.tf`): today's rule "keep last
   10, any tag" can expire the image tagged `latest`. Plan: expire untagged
   images after a few days and keep the last ~20 `sha-` images. **Verify in
   AWS docs first** how a `tagPrefixList` rule treats an image tagged both
   `sha-…` and `latest`. If it can still expire it, choose another design.
5. GitHub settings via `gh`: create the `production` environment with the
   user as required reviewer; store the role ARN as repo variable
   `AWS_CRAWLER_IMAGE_ROLE_ARN`.
6. After it works: push the workflows, let CI build `sha-<HEAD>`, promote it.
   That also fixes today's stale cloud image. Keep `make ecr-push` as a
   manual fallback; update this ticket and `context/memory.md`.

**Needs explicit approval, each separately:** the Terraform apply (new OIDC
provider and IAM role), the GitHub environment and variable, and pushing
the workflows to `main` (which triggers the first build).

**Progress (2026-10-15):**
- [x] Steps 1–4 written: `.github/workflows/crawler-image.yml`,
  `.github/workflows/promote-crawler-image.yml`,
  `infra/terraform/github_actions.tf` (+ `github_repository` variable, role
  ARN output), new `ecr.tf` lifecycle policy. Terraform fmt and validate OK;
  workflow YAML parses.
- [x] ECR multi-tag question resolved from AWS docs: a tag-prefix rule
  matches if **any** tag matches, so a `sha-` rule alone could expire
  `latest`. But a higher-priority rule that matches an image shields it from
  lower ones, so rule 1 (`latest`, keep 1) protects the live image.
- [x] **Terraform applied** (approved): 4 added, 1 replaced (lifecycle
  policy), 0 changed. Role:
  `arn:aws:iam::565562062476:role/ecommerce-scraper-github-actions`.
  Lifecycle preview: only 4 untagged July 28–29 leftovers expire; `latest`,
  `schema-v2-dev-20260730` and the parts `latest` references are kept.
- [x] Step 5 (2026-10-15, run by the user): GitHub `production` environment
  (required reviewer: tareklel, `prevent_self_review: false`, deployment
  branch policy `main` only) and repo variable `AWS_CRAWLER_IMAGE_ROLE_ARN`.
  No secrets were created: OIDC issues short-lived credentials per run.
  Rebuild: `terraform apply` in `infra/terraform` plus
  `gh api -X PUT repos/tareklel/ecommerce-scraper/environments/production`
  (reviewer id 16095919), `.../deployment-branch-policies -f name=main`, and
  `gh variable set AWS_CRAWLER_IMAGE_ROLE_ARN`. In zsh don't name a
  variable `UID`; it's read-only.
- [x] 2026-10-15: the current live image (2026-08-03,
  `sha256:751475c4…`) is also tagged **`legacy-20260803`**. No lifecycle rule
  matches `legacy-`, so it's kept permanently as a rollback target; the
  promote workflow accepts `legacy-YYYYMMDD` as well as `sha-…`.
- [x] Step 6a: pushed `f27b920` + `6dee88c`. First CI run (`38741337257`) failed
  in the test job: 15 tests read saved real product pages
  (`tests/farfetch_html_fixtures/*.html`, `tests/fixtures/bloomingdales_pdp.html`)
  that are gitignored and so absent in CI. They must not be committed
  (downloaded product data, `context/AGENTS.md`). Fix: those tests now skip,
  with a stated reason, when the page is absent; locally they still run.
  Simulated CI result: 284 passed, 15 skipped.
- [x] Step 6b: CI green (`38741812757`, 284 passed / 15 skipped), then the
  user promoted `sha-f3737dd`. **Cloud crawler up to date as of 2026-10-15
  13:27 UTC** (`latest` = `sha256:503f669f…`); the old image is kept as
  `legacy-20260803`.
- [x] **Switched to auto-deploy (option A, 2026-10-15):** a manual approval
  per deploy was too much friction for a solo workflow. `crawler-image.yml`
  now pushes `sha-<7>` **and** `latest` once tests pass, and its run
  summary names the previously live image. `promote-crawler-image.yml` is
  kept for rollback or deploying an older build. The `production`
  environment no longer needs a reviewer (branch policy `main` only
  remains). Consequence: any crawler-code change pushed to `main` goes live
  at the next crawl, so keep `main` deployable.
- [x] Auto-deploy verified 2026-10-15: run `38743279982` (push of
  `6f94c7f`) tested, built and moved `latest` to `sha-6f94c7f`
  (`sha256:b440ea60…`) with no manual step.
- [ ] Follow-up: replace `tests/fixtures/bloomingdales_pdp.html` with a small
  **synthetic** fixture (Bloomingdale's is a live crawler, so CI should
  cover `extract_product`). Farfetch fixtures can stay local-only; that
  crawler is blocked.

## Known constraints and pitfalls

- **ECR cleanup rule can delete the live image.** `infra/terraform/ecr.tf`
  keeps "the last 10 images, any tag". With per-commit SHA images and manual
  promotion, an older image tagged `latest` would be expired after 10 newer
  builds, and ECS would have nothing to pull. The rule must exclude `latest`.
- **ECS runs `:latest`**, so moving that tag *is* the deploy. Auto-moving it on
  every merge would ship every commit straight to cloud crawls.
- **Creating OIDC providers and roles is a permissions change in AWS:** each
  needs explicit approval (`context/AGENTS.md`).
- **Docs-only commits** should be filtered out so they don't trigger builds.

## Cost estimate (2026-10-13)

- **GitHub Actions:** ~30 commits/month peak × ~8 min ≈ 220 min, well
  inside the 2,000 free Linux minutes/month for private repos.
- **ECR:** about $0.47/month today (10 × ~465 MB); per-commit builds don't add
  to it while the cap is 10.
- AWS CodeBuild would cost about the same; GitHub Actions is preferred for its
  simpler setup and logs next to commits.

---

## Related

- `tickets/crawl_scheduler.md`: scheduled crawls would run the deployed image.
- `../scraper-pipeline/ticket/migrate-dbt-to-cloud-jobs.md`: dbt cloud jobs
  (fold into step 4).
- `../scraper-pipeline/ticket/migrate-validated-dev-to-prod.md`: holds the
  pending API-cache Lambda redeploy note.
- `tickets/ounass_plp_efficient_crawl.md`: where these problems surfaced.
