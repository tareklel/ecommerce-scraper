# CI/CD and Orchestration Architecture

The planned AWS setup for deploying and running the crawl pipeline, kept as a
long-term reference. **Status (2026-11-03): mostly not built.** Green-blue boxes
in the diagrams are planned; the rest exists. The order of work is in
`tickets/cicd_pipeline.md` ("▶ Next steps"), and step numbers below refer to it.

Update this doc whenever a step changes what's here, and add a change log row.
Names of planned items are proposals until built. Everything runs in dev until
`../scraper-pipeline/ticket/migrate-validated-dev-to-prod.md` passes.

The diagrams are Mermaid, so they stay editable as text. GitHub renders them;
VS Code's preview needs a Mermaid extension.

---

## What happens on each run

Step Functions decides the order; ECS and Lambda do the work. A failed crawl
doesn't stop the other sites. Frequency: weekly, Mondays 02:00 Dubai (since
2026-12-29, after two daily trials).
Design agreed and built 2026-11-10 (step 3; details and decisions in
`tickets/cicd_pipeline.md`; code in `infra/terraform/orchestration.tf` and
`lambda/crawl_flow_helper/`). First runs 2026-11-10. Start it with
`make crawl-flow` (optional `CRAWL_LIMIT=` listing pages per URL for Level
Shoes and Bloomingdale's, `START_AT=images`, `STOP_AFTER=crawls`). To test a
crawler change, `make crawl-flow CRAWL_LIMIT=1 STOP_AFTER=crawls` runs only
the crawls and their checks, then the summary email: about 5–10 minutes, no
dbt, images or cache refresh. A short run without `STOP_AFTER` takes about 20
minutes, mostly dbt and ECS task start-ups (Ounass ignores the limit).

**Before a crawl start** (2026-11-13), `make crawl-flow` runs
`scripts/check_crawl_registry.py`: it refuses to start when the dbt image
(`price-comparison-dbt:latest`, which carries the seeds) doesn't contain the
newest scraper-pipeline `main` commit that changed `crawl_plp_registry.csv`,
and prints the active sites and URL counts from the CSV at the image's commit.
What's pushed is the source of truth; local edits are never read.
`SKIP_REGISTRY_CHECK=1` skips the check. A registry change is: edit, commit,
push, wait for the dbt image build, `make crawl-flow`.

```mermaid
flowchart TD
  sched["EventBridge Scheduler<br/>Mondays 02:00 Dubai, weekly"]
  manual["make crawl-flow<br/>start by hand, any time"]
  sched -->|"start_at: crawl"| s1
  manual -->|"start_at: crawl or images"| s1

  subgraph sfn["Step Functions: ecommerce-scraper-crawl-flow-dev"]
    s1["1. Start check<br/>refuse if another run is running<br/>or a task isn't on the latest image<br/>make run IDs"]
    s2["2. Seed the registry<br/>dbt seed --select crawl_plp_registry + its tests"]
    s3["3. List crawls from the registry<br/>active rows per site"]
    s4["4. Crawl in parallel, each with CRAWL_RUN_ID<br/>a failed crawl is caught; others go on"]
    s5["5. Wait for verification per crawl<br/>no marker 15 min after the task ends = killed"]
    s6{"6. Any crawl published?<br/>success or degraded"}
    s7["7. dbt run (full)"]
    s8["8. Image pipeline<br/>--run-id from step 1"]
    s9{"9. Its marker?"}
    s10["10. Quality checker<br/>run by the flow, which waits"]
    s11["11. dbt run --select<br/>silver_product_image_download_status+"]
    s12{"12. dbt test (full)<br/>passed?"}
    s14["13. Refresh the API cache<br/>dbt_job.py refresh-cache, under the lock"]
    s13["14. Summary<br/>counts to check, crawl statuses, images, dbt,<br/>counts per site, Zyte cost"]
    s1 -->|"start_at: crawl"| s2 --> s3 --> s4 --> s5 --> s6
    s1 -.->|"start_at: images"| s8
    s6 -->|yes| s7 --> s8 --> s9
    s6 -.->|"no: flow failed"| s13
    s9 -->|"_SUCCESS or _FAILED"| s10 --> s11
    s9 -.->|"none: nothing to download"| s11
    s8 -.->|"task crashed: flow failed"| s13
    s11 --> s12
    s12 -->|yes| s14 --> s13
    s12 -.->|"no: cache keeps the last good data; flow failed"| s13
  end

  dbt1["ECS: dbt task"]
  reg[("Athena table<br/>crawl_plp_registry")]
  s2 -->|runs| dbt1 -->|writes| reg

  helper["Lambda: crawl_flow_helper"]
  urls[("S3: crawl-inputs/run/site.csv<br/>Level Shoes, Bloomingdale's")]
  s1 -->|calls| helper
  s3 -->|calls| helper
  helper -->|"reads (Athena)"| reg
  helper -->|writes| urls

  scraper["ECS: scraper, per site"]
  exportfn["Lambda: PLP-efficient export<br/>Ounass, reads the registry"]
  unverified[("S3: crawl-unverified/")]
  s4 -->|runs| scraper
  scraper -->|"Ounass: gets inputs"| exportfn
  scraper -->|"others: --urls-source"| urls
  scraper -->|uploads| unverified

  verifier["Lambda: verifier"]
  markers[("S3: crawls/markers/<br/>_SUCCESS or _FAILED per run")]
  unverified -.->|"S3 event"| verifier
  verifier -->|writes| markers
  s5 -.->|"polls via helper"| markers

  dbt2["ECS: dbt task"]
  silver[("Athena + Glue<br/>silver and gold")]
  s7 -->|runs| dbt2 -->|builds| silver

  images["ECS: image pipeline"]
  blobs[("S3: images/by-hash<br/>+ download_log marker")]
  s8 -->|runs| images -->|writes| blobs
  s9 -.->|"finds via helper"| blobs

  checker["ECS: quality checker"]
  results[("S3: image_validated<br/>gold serves validated only")]
  s10 -->|runs| checker -->|writes| results

  dbt3["ECS: dbt task"]
  gold[("Athena + Glue<br/>image status, gold, nav")]
  apicache["Lambda: API cache export"]
  s11 -->|runs| dbt3 -->|builds| gold
  dbt4["ECS: dbt task<br/>refresh-cache"]
  s14 -->|runs| dbt4 -->|invokes| apicache

  sns["SNS topic<br/>ecommerce-scraper-crawl-flow-runs"]
  inbox["Your inbox"]
  s13 -->|"Notify step: subject + summary, every run"| sns -->|emails| inbox

  classDef planned fill:#ddf0f5,stroke:#0b6f8a,color:#16232d
```

**Which crawl each registry row becomes** (step 3): one crawl per site with
active rows; a site with none isn't crawled.

| Registry `site` | Spider | How it reads its URLs |
|---|---|---|
| `ounass` | `ounass --plp-efficient` | The PLP-efficient export reads the seeded table itself |
| `level-shoes` | `level` | `--urls-source s3://…/crawl-inputs/<run>/level-shoes.csv`, written by step 3 |
| `bloomingdales` | `bloomingdales` | `--urls-source s3://…/crawl-inputs/<run>/bloomingdales.csv`, written by step 3 |
| `cettire` | `cettire` | `--urls-source s3://…/crawl-inputs/<run>/cettire.csv`, written by step 3. One registry row per listing (English only); the spider writes EN and AR rows from it |

**Two dbt runs, one cache refresh, after the tests:** the full run after the
crawls builds new prices; the second run rebuilds only the 4 image-dependent
models after the quality checker. The flow's dbt steps run with
`--no-cache-refresh`, and the cache is refreshed once, only after `dbt test`
passes (decided 2026-11-11, after the second test run served a price-0 gift
product in dev). New products stay hidden until they have images: the website
API's filter, live in dev since 2026-11-09.

### Edge cases (agreed 2026-11-10)

Rule: handle what would otherwise hang or break the flow, plus cheap guards.
Everything else stops and reports; the summary (step 13) always says what
happened.

| Case | How often | What the flow does | Result |
|---|---|---|---|
| A crawl dies without a manifest (killed, out of memory) | Rare | Step 5 stops waiting 15 minutes after the task ends | That crawl is `killed`; the others go on |
| One crawl fails (blocked, bad input) | Now and then | Caught in its own branch | Others go on; gold gets the good crawls |
| Every crawl failed or was killed | Rare | Step 6 skips dbt and images | Summary; flow **failed** |
| A crawl is `degraded` | Common | Counts as published | Listed in the summary |
| Another flow run is still running | Possible once scheduled daily | Step 1 refuses to start | New run **failed** at once; the running one is untouched |
| A crawler, image or checker task would run an image other than `latest`, or a task version Terraform replaced | Seen 2026-11-19 (a task version registered by hand on 2026-07-30 with a July image had run every night) | The state machine names each task's exact Terraform revision, so a hand-made version is never run; step 1 also checks those revisions are `ACTIVE` and on `latest` | Nothing runs; "REFUSED at start" email names the task and image. Fix through Terraform, or roll back by moving `latest` |
| Step 1 refuses for any reason | Rare | Refusal emailed before the run fails | "REFUSED at start" email with the reason; before 2026-11-19 a refusal sent no email |
| The dbt image is older than the latest registry commit | After a registry push, until the image build passes | `make crawl-flow` refuses to start | Nothing runs; wait for (or fix) the dbt image build |
| Registry seed or its tests fail | Only after a bad registry edit | Step 2 stops before any crawl | No Zyte spend; flow **failed** |
| A site has no active registry rows | By choice | Step 3 leaves it out | Not crawled |
| Nothing to download (no new image URLs) | Common on repeat crawls | Step 9 finds no marker, skips the checker | Step 11 still runs |
| Some image downloads failed (`_FAILED`) | Rare (never yet in dev) | Checker runs anyway | Downloaded images still reach gold |
| Image pipeline or checker task crashes | Rare | Stop and report, no second dbt run | Prices already live from step 7; the next run or an images-only start retries the images; flow **failed** |
| `dbt run` fails | Rare | Stop and report | The previous gold and cache stay; flow **failed** |
| Cache refresh fails (refresh step exit 77) | Rare; also if `gold_site_nav` is missing or invalid (the dev export reads it since 2026-11-10, release `20261110T071721Z-472182ed`) | The refresh step fails | The cache stays at the previous version; flow **failed** |
| `dbt test` fails | Seen on 2026-11-10 (new categories brought unmapped labels and a price-0 gift) | No cache refresh | Gold has the new data but the API keeps the last tested version; flow **failed** so it gets looked at |
| Any dbt step fails (registry seed, dbt run, dbt test, cache refresh) | Now and then | The summary reads that task's log (`/ecs/price-comparison-dbt-dev`) | Email lists dbt's errors (up to 10, warnings left out) and the `Done. PASS=...` line, or the log's last lines when dbt printed none, plus a link to the log |
| A count falls more than 10% since the previous run (crawled rows, in gold, with images; per site), a site vanishes from gold, or Zyte's real cost more than doubles (and is over $1) | Should be rare; the three past losses ran for weeks unseen | Summary compares with the counts saved by the previous full run (`bronze/dev/crawl-flow/run-counts/latest.json`); `--limit` and crawls-only runs are neither compared nor saved | "Counts to check" at the top of the email and "· N to check" in the subject. Warning only: run status unchanged |
| Zyte's usage report can't be read (no key in Parameter Store, wrong key, Zyte down or slow) | Possible | One retry after 3 s (not for a refused key) | The Zyte section is one line, "Zyte cost: not available (reason)"; the rest of the email and the run result are unchanged |
| The laptop holds the dbt lock | When you run dbt during a flow | The dbt task waits up to 2 hours | Then fails visibly (exit 75) if still held |
| A crawl or the flow runs too long | Rare | Time limits: 10 hours per crawl, 24 hours per flow | That crawl counts as failed; the flow **fails** |

**Notes:**
- The S3 notification that started the quality checker is removed (2026-11-10;
  the flow runs it). `make ecs-run-quality-checker DT= RUN_ID=` is for
  emergencies; the `image_pipeline_trigger` Lambda is now unused.
- Every dbt run (laptop or cloud) goes through one wrapper with the shared
  lock; the cloud dbt task waits up to 2 hours for it.
- Never `--full-refresh` the Ounass silver models
  (`docs/ounass_plp_efficient_crawl.md`, section 7).

---

## Every dbt run: lock, run, refresh the cache

Laptop side built 2026-11-09 (`../scraper-pipeline/scripts/dbt_job.py`, details
in its `docs/DBT.md`); the cloud task will use the same script. Prod targets
take their own lock (`locks/dbt-prod.lock`) and refresh nothing.
dbt and Athena have no lock across runs, so this is the only guard against two
runs overlapping. Calling `.venv/bin/dbt` directly skips it.

```mermaid
flowchart TD
  start["dbt command<br/>make target or cloud task"]
  writes{"Touches tables?<br/>run, seed, test, build"}
  direct["Run dbt, no lock<br/>parse, debug, docs"]
  take["Create locks/dbt-dev.lock<br/>S3 conditional write"]
  expired{"Lock expired?"}
  takeover["Replace it,<br/>only if unchanged since read"]
  caller{"Who asked?"}
  refuse["Stop<br/>show holder and start time"]
  retry["Wait, retry,<br/>fail visibly if never free"]
  run["Run dbt, renew lock every 2 min<br/>cloud refuses --full-refresh"]
  lost["Stop dbt<br/>lock taken over: no refresh, no release"]
  gold{"gold_product_serving_latest built?<br/>from target/run_results.json"}
  cache["Invoke API cache Lambda (dev)<br/>and wait"]
  cacheok{"Refresh succeeded?"}
  ok{"dbt succeeded?"}
  done["Release lock<br/>success"]
  failed["Release lock<br/>report failure"]

  start --> writes
  writes -->|no| direct
  writes -->|yes| take
  take -->|created| run
  take -->|already exists| expired
  expired -->|yes| takeover --> run
  expired -->|no| caller
  caller -->|laptop| refuse
  caller -->|state machine| retry --> take
  run -.->|"renewal finds lock taken"| lost
  run --> gold
  gold -->|"yes, even if other models failed"| cache --> cacheok
  gold -->|no| ok
  cacheok -->|yes| ok
  cacheok -->|"no: cache stale"| failed
  ok -->|yes| done
  ok -->|no| failed

  classDef planned fill:#ddf0f5,stroke:#0b6f8a,color:#16232d
```

While dbt runs, the wrapper renews the lock every 2 minutes; it expires 10
minutes after the last renewal. If the process dies before releasing (a killed
task, a closed laptop), the lock expires within 10 minutes; `make dbt-unlock`
clears it sooner. If a renewal finds the lock was taken over, or renewal keeps
failing (network) until the lock is about to expire, dbt is stopped. The cache
refreshes whenever gold built, even if other models failed, so the cache always
matches gold; the run still reports the failure.

The crawl flow passes `--no-cache-refresh` to every dbt step and refreshes the
cache once with `dbt_job.py refresh-cache` after `dbt test` passes; that command
takes the same lock, so the export never reads gold mid-build. Laptop `make`
targets still refresh whenever gold builds. The website API hides products
without images (`../price-comparison-web/tickets/hide_products_without_images.md`).

---

## How code reaches AWS

A push to GitHub starts a build, which logs in to AWS with short-lived
credentials and pushes an image. Running tasks pick up that image on their next
start.

The flow's crawler, image and checker tasks always run `ecommerce-scraper:latest`.
The state machine names each by its exact Terraform revision, and the start check
refuses a run if any of them is on another tag. Never register a task version by
hand or pin one to another tag; roll back by moving `latest`
(`promote-crawler-image.yml`). When Terraform replaces one of these task
definitions, apply the state machine in the same apply
(`tickets/run_latest_image_only.md`).

```mermaid
flowchart LR
  crawler["ecommerce-scraper<br/>crawler code"]
  pipeline["scraper-pipeline<br/>dbt models, registry CSV"]
  infra["infra/terraform<br/>in both repos"]

  buildcrawler["GitHub Actions<br/>test, build image"]
  builddbt["GitHub Actions<br/>build dbt image"]
  applytf["Terraform plan and apply<br/>laptop now, Actions at step 7"]:::planned

  oidc["OIDC + IAM<br/>short-lived login, no stored keys<br/>crawler role exists, others planned"]

  ecrcrawler[("ECR: ecommerce-scraper<br/>tags sha-... and latest")]
  ecrdbt[("ECR: dbt image")]
  awsres["Scheduler, Step Functions,<br/>ECS, Lambda, SNS, IAM"]
  tfstate[("S3: Terraform state<br/>versioned, S3 lock files")]

  crawler -->|push| buildcrawler -->|assumes| oidc
  pipeline -->|push| builddbt -->|assumes| oidc
  infra -->|change| applytf -->|assumes| oidc
  oidc -->|pushes| ecrcrawler
  oidc -->|pushes| ecrdbt
  oidc -->|applies| awsres
  awsres -.->|"records state"| tfstate

  web["price-comparison-web<br/>discuss last, no plan yet (step 11)"]:::later

  classDef planned fill:#ddf0f5,stroke:#0b6f8a,color:#16232d
  classDef later fill:none,stroke:#888888,stroke-dasharray:4 4
```

---

## AWS services

| Service | Job | Status |
|---|---|---|
| EventBridge Scheduler | Starts the flow on a cron | Planned |
| Step Functions | Runs the steps in order, with waits and branches | Exists (`ecommerce-scraper-crawl-flow-dev`, 2026-11-10; first run pending) |
| ECS on Fargate | Runs scraper, image and quality tasks, plus a dbt task | Exists (dbt task tested 2026-11-09) |
| Lambda | Verifier, export and API cache; `crawl_flow_helper` (start check, registry reader, verification and marker checks, summary) | Exists (helper 2026-11-10); `image_pipeline_trigger` unused |
| ECR | Stores container images | Exists, including `price-comparison-dbt` |
| S3 | Crawl data, images, URL lists, Terraform state | Exists |
| Athena + Glue | dbt builds and queries the tables here | Exists |
| SNS | Sends the run summary and failure alerts | Planned |
| IAM + OIDC | Logins for GitHub; roles for the scheduler and flow | Exists; more roles planned |
| Secrets Manager | Holds crawler secrets such as the Zyte key | Exists |
| Systems Manager Parameter Store | Holds Zyte's read-only usage ("stats") key and organization ID for the summary (`/ecommerce-scraper/zyte-stats/api-key` SecureString, `.../organization-id`), entered by hand; the helper may read only that folder. Parameter Store, not Secrets Manager: free, and the helper can't reach the crawler's secrets. Also Cettire's search key (`/ecommerce-scraper/cettire/search-api-key` SecureString), read and renewed by the crawler itself, which may touch that one parameter only | Exists (2026-11-19; Cettire key 2026-11-20) |
| CloudWatch Logs | Logs from each task | Exists |

Region: `eu-central-1`.

---

## Where each setting lives

Git holds the settings and AWS holds the deployed copy. Only the on/off switch
lives in AWS alone, so pausing doesn't need a commit.

| Setting | Name | Location | Change with |
|---|---|---|---|
| Run frequency | `crawl_schedule_expression` | `infra/terraform/variables.tf` | Terraform |
| Automatic stop (empty = none; used for the daily trials) | `crawl_schedule_end_date` | `infra/terraform/variables.tf` | Terraform |
| On or off | schedule `state` | AWS; Terraform ignores it | `make schedule-on` / `make schedule-off` |
| Timezone | `crawl_schedule_timezone` (`Asia/Dubai`) | `infra/terraform/variables.tf` | Terraform |
| Target and its role | the schedule resource | `infra/terraform/orchestration.tf` | Terraform |
| Steps in the flow | the state machine definition | `infra/terraform/orchestration.tf` | Terraform |
| What gets crawled | `crawl_plp_registry.csv` | `../scraper-pipeline/canonical_seeds/` | commit, push; the flow seeds it first |
| Warning thresholds | `OUNASS_PLP_EFFICIENT_*` | `ecommercecrawl/settings.py` | commit, push |
| Run email "Counts to check" limits | `COUNT_DROP_SHARE` (10%), `COUNT_CHECK_MIN_PREVIOUS` (50), `ZYTE_COST_RISE_FACTOR` (2), `ZYTE_COST_CHECK_MIN_USD` ($1) | `lambda/crawl_flow_helper/handler.py` | commit, push, targeted apply of the helper Lambda |
| Zyte usage key | `/ecommerce-scraper/zyte-stats/api-key`, `/ecommerce-scraper/zyte-stats/organization-id` | AWS Parameter Store only | by hand (console), never in Git or Terraform |
| Cettire search key | `/ecommerce-scraper/cettire/search-api-key` | AWS Parameter Store only | the Cettire spider, when the saved key is missing or rejected; never in Git or Terraform. See `docs/cettire_search_key.md` |
| Pages to renew that key from | `resources/cettire/key-pages.json` (up to 10 product addresses) | S3 bucket | the Cettire spider, every run that got products |

---

## Change log

| Date | Change | Commit |
|---|---|---|
| 2026-11-03 | Doc created from the agreed plan (mostly not built) | — |
| 2026-11-04 | Step 1 done: both repos' Terraform state in S3, versioned, with S3 lock files | — |
| 2026-11-09 | Step 2 plan: API cache refreshes when gold builds (wrapper, not the EventBridge rule); shared dbt lock; wrapper diagram added | — |
| 2026-11-09 | Lock renewed while dbt runs; website API hides products without images, so the first refresh in a flow is safe | — |
| 2026-11-09 | Wrapper built (laptop side): refresh whenever gold built even if dbt failed; lock-lost path; prod gets its own lock | — |
| 2026-11-09 | Cloud dbt task built (dev): ECR repo, task, IAM, image workflow; first image build and run pending | — |
| 2026-11-09 | Step 2 done: cloud dbt task tested (seed, full run with cache refresh, full test, lock both ways) | — |
| 2026-11-10 | Step 3 design agreed: run IDs passed to crawls, registry read for every site, checker in the flow, second dbt run only the image models, images-only start | — |
| 2026-11-10 | Edge cases table added (step 3) | — |
| 2026-11-10 | Step 3 built and applied: state machine, helper Lambda, checker S3 trigger removed; first run pending | — |
| 2026-11-11 | Cache refresh moved after `dbt test` (flow's dbt steps use `--no-cache-refresh`; new refresh step); `CRAWL_LIMIT` works for Level Shoes and Bloomingdale's | — |
| 2026-11-13 | Step 4: `make crawl-flow` checks the dbt image has the latest pushed registry and prints the active sites | — |
| 2026-11-13 | Step 5a: summary emailed after every run (SNS topic, `Notify` state; subject, cache line, blocked-by-site section, console link). The address lives only in the gitignored `infra/terraform/local.auto.tfvars` | — |
| 2026-11-13 | Step 5b: a crawl that raised and wrote nothing is `crash` (marker `_FAIL_CRASH`, manifest `first_error`), shown with its error in the summary email | — |
| 2026-11-13 | `STOP_AFTER=crawls`: a crawls-only test run (flow input `stop_after`) | — |
| 2026-11-13 | Summary email adds a mapping-gaps line (brand spellings to review, products dropped from gold) from scraper-pipeline's `silver_mapping_gaps` | — |
| 2026-11-16 | Summary email adds per-site counts: rows crawled this run -> in gold -> with images | — |
| 2026-11-17 | Summary email says why a dbt step failed, from the dbt task's log (helper gets `logs:GetLogEvents` on that log group only) | — |
| 2026-11-18 | Fix: `check_crawl` unpacks the verifier's manifest (`raw_json`), so the email shows `degraded`, degradations and rows crawled (before this, every published crawl read as `success` with no row count) | — |
| 2026-11-19 | Flow runs only `latest`: exact Terraform task revisions in the state machine; start check refuses a task not `ACTIVE` or not on `latest` (helper gets `ecs:DescribeTaskDefinition`); refusals are emailed. A hand-registered image-task version (July image) had run since 2026-07-30 | — |
| 2026-11-19 | Summary email: "Counts to check" (day-on-day drops over 10% per site, Zyte cost more than doubled) at the top; each full run's counts saved under `bronze/dev/crawl-flow/run-counts/`; Zyte section with the real cost, requests and 520s per site from Zyte's Stats API (key in Parameter Store; a failed read never fails the email). Helper timeout 180 -> 300 s | — |
| 2026-11-13 | Step 6 built: schedule 02:00 Dubai daily, 2026-11-14 to 2026-11-20 (end date), scheduler role (`states:StartExecution` on the flow only), `make schedule-on/off/status`. Scheduled runs skip the `make crawl-flow` registry check | — |
| 2026-11-20 | Cettire search key saved in Parameter Store and renewed by the spider when rejected (the 11-20 run failed on 12 Zyte 520s reading it); crawler task role may read/write that one parameter | — |
| 2026-11-23 | Crawler task sets `CETTIRE_FETCH_PRODUCT_PAGES` from the Terraform variable `cettire_fetch_product_pages`, now `"false"`: Cettire listings run, product pages off (Zyte refused on every page since 11-20). Switch back: variable `"true"` and a targeted apply of the crawler task and the flow (`tickets/cettire_crawl.md`) | — |
| 2026-12-29 | Schedule weekly: `cron(0 2 ? * MON *)` Asia/Dubai, end date cleared (user, 2026-12-28); first scheduled run 2027-01-04 | — |
