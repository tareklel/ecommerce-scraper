# Memory

## Summary (entries 2026-02-24 to 2026-11-17)

Full entries: `archive/ecommerce-scraper/memory-archive.md` in the workspace repo
(`tareklel/price-comparison-workspace`), and this file's git history.

**What exists**
- A Scrapy crawler on ECS (eu-central-1) run through `run_crawler.py` (`--urls`, `--urls-source` local or `s3://` CSV, Ounass `--category`, `--plp-efficient`). Sites: Ounass, Level Shoes, Bloomingdale's (SFCC, no Zyte) and Cettire (see the log). Farfetch is blocked by Akamai (`tickets/blocked/`). `context/crawling_methodology.md` is the guide for onboarding a site, and `ecommercecrawl/constants/product_schema.py` is the field contract.
- Ounass goes through Zyte (the `crawler_api` layer). Product pages use `httpResponseBody`, and the browserHtml fallback is off (`OUNASS_PDP_BROWSER_HTML_FALLBACK`). Saudi hosts exit via Zyte geolocation `TR` (`CRAWLER_API_ZYTE_GEOLOCATION_BY_HOST`); prices don't change by exit country. Listings sort by `sortBy=onlineDateWithStock-desc`: the old sort hid ~18% of products each day (fixed 2026-10-23).
- Publish flow: the crawler uploads to `bronze/<env>/crawl-unverified/`. `lambda/bronze_manifest_verifier` checks hash, rows and the quality gate, then copies passing runs (success or degraded) to `crawls/`. It writes markers and a verified manifest (`{run_id, raw_json}` wrapper) and registers Glue partitions, including manifests of failed runs. Statuses: success / degraded / failed (aborted, startup_check, quality, verification, access) / killed (a `crawl-started/` record with no manifest). Every failure carries `meaning` / `what_to_do`. Docs `docs/crawl_run_status.md` and `docs/fail_quality_contract.md` are enforced by tests.
- Access layer (`ecommercecrawl/access.py`): access failures are retried in rounds after a cool-down, with a per-host `access` block and `kind: access` degradations. Principle: an access error is never a content error. Level Shoes listing fetches (plain `requests`) bypass this layer.
- Quality gate (`quality_gate.py`): blank-ratio threshold 0.2, per-site exclusions in `resources/quality_gate_exclusions.json`. Listing-extract rows have their own required-field rule.
- Images: `run_image_pipeline.py` (pending images from Athena → download → `download_log`), then `scripts/image_quality_checker.py` (→ `validated`). Blobs are at `bronze/<env>/images/by-hash/<sha256>.<ext>` with Content-Type set, served by CloudFront `/i/{sha256}.{ext}`. Order: crawl → dbt → image pipeline → checker finished → dbt. Gold needs images both downloaded and validated.
- Ounass PLP-efficient mode (`plp_efficient.py`, `plp_parity.py`; doc `docs/ounass_plp_efficient_crawl.md`; ticket `tickets/ounass_plp_efficient_crawl.md`): known products are refreshed from listings and the rest get product pages (Phase 2, 10k ceiling). Startup checks G1–G11: G8 (gold age, warns at 8 days) and stale-crawl (14 days) only warn, and G4/G11 need ≥ 20 products. Parity G9 runs per host, with on-sale top-ups. Steady state is ~300–400 requests a run. Registry rows are category listings with no brand; brand-scoped rows are a possible future direction.
- Discounts: `0` when there is genuinely no discount, `None` when not observed (silver coalesces nulls).
- CI/CD: GitHub Actions runs pytest, then builds the crawler image and pushes `sha-<7>` and `latest` (auto-deploy). `promote-crawler-image.yml` is for rollback, and `legacy-20260803` is a rollback tag. The laptop can't build images (company HTTPS inspection). Tests that need gitignored saved pages skip in CI. The crawl flow plan is in `tickets/cicd_pipeline.md` ("▶ Next steps") and `docs/cicd_architecture.md`. Schedule decided: daily for 7 days, then about weekly.
- dbt runs in AWS (scraper-pipeline ECS task, 2026-11-09) and on the laptop behind one shared S3 lock, renewed while dbt runs; the same wrapper refreshes the dev API cache whenever gold builds (the EventBridge rule stays off). The website API hides products without images.
- Crawl flow (built 2026-11-10/11, `infra/terraform/orchestration.tf`): Step Functions `ecommerce-scraper-crawl-flow-dev` with helper Lambda `ecommerce-scraper-crawl-flow-helper` (start check, registry reader writing `--urls-source` CSVs, verification wait, gate, summary). Order: registry seed + tests → parallel crawls (`CRAWL_RUN_ID`) → dbt run → image pipeline → quality checker → dbt test → `Run_refresh_cache` only after dbt test passes, so a failing test keeps the last good cache. `make crawl-flow` (`CRAWL_LIMIT`), edge cases in `docs/cicd_architecture.md`. Level Shoes skips gift-with-product items; `--limit` caps listing pages per seed URL (Ounass ignores it).
- Cettire (researched and built from 2026-11-14; `tickets/cettire_crawl.md`, `notes/2026-11-14-cettire-research.md`): pages sit behind DataDome (direct requests 403). Listings come from `search.cettire.com` called directly with the page-config `x-api-key` (now kept in Parameter Store, `docs/cettire_search_key.md`), one call of up to 1,000 per brand group; it returns `title` and `title_ar`, SAR prices, stock, colour, size and 3-4 images, so AR and EN rows come from search. Product pages (Zyte plain HTML) add only the full gallery and English copy; stock and sizes are never taken from them. Allowlist: 64 brands Level Shoes carries, a name-matched first pass (a reviewed brand mapping is still needed). Refused product pages are given up at once (`access_no_defer`). Cost estimate $1-3 a month. An affiliate programme exists (Partnerize); no feed confirmed. Registry rows are English only, one per listing (user, 2026-11-15); the spider still writes EN and AR rows from each URL. Efficient mode (2026-11-16): known products skip the product page and keep the gallery from scraper-pipeline's `gold_cettire_pdp_known` export; new ones get a page, up to `CETTIRE_MAX_PRODUCT_PAGES` (2000) a run, only while `CETTIRE_FETCH_PRODUCT_PAGES` is on. Level Shoes gender, category and subcategory fall back to the listing URL when the page lacks them (2026-11-16).
- Terraform state: both repos in this repo's versioned S3 state bucket (scraper-pipeline under its own key), S3 lock files (`use_lockfile`), Terraform 1.10+ required.
- Secrets: one Secrets Manager secret `ecommerce-scraper/env` with Make helpers. Never put values in `.env` or Terraform.
- When a dbt step fails, the run email adds a "dbt said:" block read from that dbt task's CloudWatch log (`lambda/crawl_flow_helper/handler.py`), with a CloudWatch link (2026-11-17).
- Run plumbing (2026-11-13): EventBridge Scheduler starts the flow at 02:00 Asia/Dubai (`aws_scheduler_schedule.crawl_flow`, `make schedule-status|on|off`); a summary email goes to SNS `ecommerce-scraper-crawl-flow-runs` after every run (address only in gitignored `infra/terraform/local.auto.tfvars`); `make crawl-flow STOP_AFTER=crawls` for crawls-only tests; `make crawl-flow` refuses when the dbt image lacks the newest registry CSV (`scripts/check_crawl_registry.py`, `SKIP_REGISTRY_CHECK=1`); crawls that raise and write nothing fail as `crash` with `first_error` in the manifest.

## Log (last 10 entry days, newest first)

## 2026-12-17 - Prod crawl design agreed (step 12)
- `tickets/cicd_pipeline.md` step 12 rewritten: one nightly crawl with the approved crawler build feeds prod and is copied to dev, both pipelines side by side; an Approve click per crawler release (user); dev crawls are the same flow with a "dev" option, from `make crawl-flow` or a GitHub button. To-do list for building it. Overview and diagrams: workspace `launch/release-flow.md`. Docs only.
- Same day: dropped the pointer to a step-number map in step 12 (the user had it removed from the workspace ticket; the workspace `AGENTS.md` now asks for links instead of bare step numbers).
- Same day: second run of the restarted daily schedule (flow `f86b2309`, 1h28): all four sites success, no count flags; gold rising above crawled again; Ounass back to ~376 requests ($0.26). Recorded in `tickets/cicd_pipeline.md` step 6.

## 2026-12-16 - Release flow recorded; prod crawl question open
- `tickets/cicd_pipeline.md` step 12: prod is an approved promotion of a build dev ran (no prod branch). Open: prod gets its own crawl (A) or the one scheduled crawl feeds prod with a nightly copy to dev (B, recommended). Cross-repo flow: workspace `launch/release-flow.md`. Docs only.

## 2026-12-16 - First run after the gap: all crawls succeeded
- Flow `f86b21b8` (1h38): all four sites success, cache refreshed. Gold now about equals the night's crawl (unseen since 11-25 dropped by the 14-day rule), which is the Level Shoes -11% flag. Ounass Phase 2 1,179 pages, Zyte $0.92; Cettire key still works. Details in `tickets/cicd_pipeline.md` step 6.
- Memory: 2026-11-16 moved to the workspace archive; its lasting facts are in the summary.

## 2026-12-15 - Daily schedule restarted for a week after a 3-week gap
- No run since 2026-11-25 (the 11-24 regroup didn't happen), so dev products were ~3 weeks stale. User: daily again this week to watch the first runs after the gap. `crawl_schedule_end_date` 2026-12-22T20:00Z: 7 runs, 12-16 to 12-22 at 02:00 Dubai. What to watch and the 11-25 baseline counts are in `tickets/cicd_pipeline.md` step 6. Applied (targeted, 0/1/0); schedule ENABLED, ends 2026-12-23 00:00 Dubai.
- Memory: 2026-11-15 moved to the workspace archive; its lasting Cettire fact (English-only registry rows) is in the summary.

## 2026-11-27 - Cettire: Zyte gets through with a mobile device (user test)
- User's Zyte request with `device: "mobile"`, `geolocation: "AU"`, `followRedirect: true` returned a product page that the crawler's requests got 520 on. Recorded in `tickets/cettire_crawl.md` and the key doc's open items, with what is still untested (no AU, page contents, listings, volume). No code change; product pages stay off.
- Memory: 2026-11-14 moved to the workspace archive; its lasting Cettire facts are in the summary.

## 2026-11-24 - Product brief names the product
- `context/product-brief.md`: "[Name TBD]" is now Kayaliya (كاياليا, kayaliya.com), decided 2026-11-20 (`../price-comparison-web/tickets/name_and_domain.md`). Docs only.

## 2026-11-23 - Cettire product pages switched off (temporary, switchable)
- 11-21/22/23 runs: Cettire degraded, not failed: ~15.8k rows from search each night, but every product page refused by Zyte (520 `download/temporary-error`, 4 attempts each, unbilled); 11-21 and 11-22 flows took 6h18. Search key fine (`51200e93`).
- User decision: listings keep running, product pages off until Zyte gets through. New Terraform variable `cettire_fetch_product_pages` (`"false"`) sets `CETTIRE_FETCH_PRODUCT_PAGES` on the crawler task. Targeted apply 1 added / 3 changed / 1 destroyed (task revision 3; flow, helper and flow IAM policy follow the revision; policy text checked identical). Switch back: `"true"` + same targeted apply (`tickets/cettire_crawl.md`). Re-plan clean; dev test (`--limit 1`, uploads off) on revision 3: 40 rows, pass, no Zyte requests (its 20 products were all known, so the off path itself rests on the unit tests).
- Found: DEBUG logging printed the Parameter Store reply, so the Cettire search key was in CloudWatch in plain text on every run since 11-20.

## 2026-11-23 - Schedule +2 days; AWS SDK loggers kept at INFO
- User: 2 more daily runs, 11-24 and 11-25 (`crawl_schedule_end_date` 2026-11-25T20:00Z; targeted apply 0/1/0; schedule ENABLED, ends 2026-11-26 00:00 Dubai). `tickets/cicd_pipeline.md` step 6 updated.
- `settings.py` holds `botocore`/`boto3`/`s3transfer` at INFO whatever `LOG_LEVEL` is, so the search key no longer reaches CloudWatch (test fails without the fix; 689 pass). Old copies in `/ecs/ecommerce-scraper` not deleted: 7-day retention clears them by 11-30.

## 2026-11-21 - Cettire: Zyte blocked on every page; product pages now cut off after 20 refusals
- 11-20 run: 0 of 2,000 product pages (all Zyte 520), run 6 h (flow finished 04:19, not ~23:30). Probe 11-21: a product page refused with no exit country, SA, AE, GB, another country path and browser mode; Cettire `robots.txt` and Ounass fine, so Cettire blocks Zyte, likely after 3 nights of 2,000 pages (11-16/17/18 got ~99.5%). Search service still accepts the stored key. 5,956 of 8,160 products already have descriptions.
- New `CETTIRE_PDP_STOP_AFTER_REFUSALS` (default 20): after that many refused pages in a row the spider stops product pages for the run; `StoppedProductPagesMiddleware` (`ecommercecrawl/middlewares.py`, priority 50) drops already-queued ones before download; products are written from search data. 5 new tests.

## 2026-11-20 - Daily trial extended by 3 runs, regroup 2026-11-24
- User decision after the trial's errors: daily runs 2026-11-21 to 2026-11-23 (`crawl_schedule_end_date` 2026-11-23T20:00Z in `infra/terraform/variables.tf`, targeted apply 0/1/0, status confirmed). Weekly-or-daily decided with the user on Tuesday 2026-11-24 (`tickets/cicd_pipeline.md` step 6).

## 2026-11-20 - Level Shoes details and Arabic size/fit captured again
- Level Shoes changed its product page: detail bullets are now `<div data-testid="lineitems-item">` (was `<li>`), and the Arabic size/fit heading is `المقاس والتصميم` (was `المقاس والملاءمة`). So dev silver had details for 17 of 2,339 products and Arabic size/fit for none. `extract_product_details` in `level_rules.py` reads both layouts and headings; 2 tests on hand-written HTML in the new layout. Checked on live en/ar pages; takes effect from the next crawl. Old saved test pages (`tests/levels_html_fixtures/pdp/`) are all the old layout.

## 2026-11-20 - Cettire search key kept in Parameter Store, renewed by the spider
- The 11-20 Cettire run failed (`crash`, 0 rows): the key was never stored and Zyte got 520 on all 12 tries to read it from a page. Spider now reads `/ecommerce-scraper/cettire/search-api-key` (SecureString); missing/rejected -> read via Zyte and saved back; Zyte refused -> run fails; saved fails -> run goes on `degraded` (new kind `setup`). `CETTIRE_SEARCH_API_KEY` setting removed (user design).
- Crawler task role may read/write that one parameter (`aws_iam_role_policy.ecs_task_cettire_search_key`, applied 1/0/0, user-approved). 7 new tests, 674 pass. Ticket, `docs/cicd_architecture.md`, `docs/crawl_run_status.md` updated.
- Then Zyte refused every Cettire page (listing plain + browser fallback `e2e9dae`, a product page, TR geolocation). First key loaded by hand from the 11-14 probe pages (user-approved, fingerprint `51200e93`); still accepted: dev test run read it from Parameter Store, no Zyte, 38 rows, quality pass. Next proposed: renew from saved product addresses, fingerprint log.
- Built: renewal tries up to 10 product addresses saved by the last run (`s3://<bucket>/resources/cettire/key-pages.json`, no new IAM: bucket write already allowed) before the listing pages, plain then browser; key logged by fingerprint only. 681 tests pass.
- Documented in `docs/cettire_search_key.md` (user: "i dont want to guess it next time"); `context/AGENTS.md` now requires that doc to change with the behaviour.

## 2026-11-19 - Affiliate and legal check deferred until after launch
- User decision: no affiliate or terms research before launch ("do things first, ask forgiveness later"); launch, get traffic, then ask affiliate networks for feeds, competitors first, then crawled retailers. Only our own legal pages stay before launch (website ticket `about_and_legal_pages.md`, suggested contents listed). `tickets/affiliate_and_legal_check.md` rescoped.

## 2026-11-19 - Run email: counts to check day on day, Zyte's real cost
- `lambda/crawl_flow_helper/handler.py` summary: "Counts to check" at the top (per site, crawled rows / in gold / with images fell >10% since the previous full run, or Zyte cost more than doubled and >$1; warning only); each full run's counts saved to `bronze/dev/crawl-flow/run-counts/` (`--limit` and crawls-only runs neither compared nor saved). Zyte section: real cost, requests and 520s per site from Zyte's Stats API, key in Parameter Store `/ecommerce-scraper/zyte-stats/` (user choice over Secrets Manager); any failure is one "not available" line, never a failed email.
- Rule: no estimated costs in the email (user: "i dont want estimates"). "Site says" totals deferred. Deployed and checked live (Cettire $0.26 / 2,492 requests, Ounass $0.14 / 314 over the 11-19 run); fix: Zyte sends numbers as decimal strings. Ticket `tickets/run_count_reconciliation.md`; doc `docs/cicd_architecture.md`; 15 new tests.

## 2026-11-19 - Cettire images: the image task ran a July image; flow now runs only `latest`
- The 11-19 run still had Cettire 15,944 in gold, 0 with images: the image task family had a revision 3 registered by hand on 2026-07-30 with `ecommerce-scraper:schema-v2-dev-20260730`, and the flow (family name, no revision) ran it every night, so `ba26ece` never ran. Terraform showed no changes (its revision 2 is on `latest`). Revision 3 deregistered (user-approved); an images-only run picked up the 30,458 Cettire images on revision 2 / `latest`.
- Guard (`tickets/run_latest_image_only.md`): state machine names exact Terraform task revisions; helper `start` refuses unless each is ACTIVE and on `:latest` (`FLOW_TASK_DEFINITIONS`, IAM `ecs:DescribeTaskDefinition`); refusals now emailed (`NotifyRefused`). Rule added to `context/AGENTS.md`; `docs/cicd_architecture.md` updated. 653 tests pass. Applied 2026-11-19 (user-approved, 0/3/0); live `start` invoke passed.

## 2026-11-18 - Launch report moved to the workspace repo
- `notes/2026-11-13-state-of-price-comparison.md` now lives in `tareklel/price-comparison-workspace` as `launch/2026-11-13-state-of-price-comparison.md`, next to the live tracker `launch/LAUNCH.md`; a pointer stays here so ticket references still resolve.

## 2026-11-18 - Memory compacted
- Summary of entries up to 2026-11-03 plus the last 10 entry days; older entries moved word for word to the workspace repo's `archive/ecommerce-scraper/memory-archive.md`. `context/AGENTS.md`: entries of 1–3 lines, and the 10-entry-day roll-over rule.

## 2026-11-18 - Bloomingdale's listings page through the Commerce API again
- The storefront rebuild (PWA Kit) removed the "show more" / `Search-UpdateGrid` paging; the old cgid regex picked a promo block's ID and each listing gave only its first ~28 products (English shoulder bags: 27 of 457), which is why scraper-pipeline's 14-day unseen rule left 64 Bloomingdale's products in gold.
- Spider now: page settings (`commerceAPI.parameters`) + listing cgid (`refine_1=cgid%3D...`) -> anonymous guest login (PKCE authorize 303 -> token, via `/mobify/proxy/api`; user-approved probe) -> `product-search` 48 per call until `total` -> product pages built as `<brand>-<English name>-<productId>.html` (matched the site's links 25/25 in both languages). First batch still crawled from the page; any failure is a run degradation. New generic hook: a spider's `run_degradations` reach the manifest. Dead UpdateGrid rules removed.
- Local crawl `--limit 2`: 99 rows (was 27 for the whole listing), quality pass. Tests: 646 pass. Ticket `tickets/done/bloomingdales_crawl.md` has a dated update.

## 2026-11-18 - Cettire images: the downloader rejected the site
- The 2026-11-17 run email showed Cettire 15,832 rows in gold, 0 with images. `ecommercecrawl/image_downloader.py` `SITE_ALIASES` had no `cettire`, so `normalize_site` raised and every Cettire job was logged `skipped_invalid` / `invalid_job_input` (61,185 since 2026-11-15). Those log rows carry no site, key or URL, so they never match the pending-images query and the same jobs came back every run.
- Added `cettire` to `SITE_ALIASES` and a Cettire branch in `get_site_headers` (plain user-agent, `https://www.cettire.com/` referer). The CDN (`d3vfig6e0r0snz.cloudfront.net`) served a direct download (200, JPEG), checked through `download_one_job` locally.
- Tests: `normalize_site("cettire")`, the Cettire headers, and a guard that every site in the crawl flow helper's `SITES` is accepted by `normalize_site`.
- The next image step downloads the whole backlog (61,185 images); the step's timeout is 3 hours.
- Found, not fixed yet: the crawl flow helper's `check_crawl` reads `bronze/.../manifests/.../data.json` as the manifest, but the verifier writes `{run_id, raw_json}` with the manifest as a JSON string inside `raw_json`. So every published crawl shows `success` (never `degraded`), with no degradations and no row count ("? crawled" in the email).
- Fixed the same day: `check_crawl` unpacks `raw_json` before reading `run_status`, `degradations` and `artifacts.rows`; the test now uses the verifier's wrapped format. Helper Lambda deployed (code only); a live `check_crawl` on the 2026-11-17 Cettire run returned `rows: 15588`. None of the 35 manifests since 2026-11-10 was `degraded`, so no degraded run had been hidden.
