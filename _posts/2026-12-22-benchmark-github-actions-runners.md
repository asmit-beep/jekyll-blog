---
layout: post
title: 'How to benchmark GitHub Actions runners on your own repository'
exact_title: true
date: 2026-12-22 18:00:00 +0530
permalink: /benchmark-github-actions-runners/
canonical_url: https://asmit-beep.github.io/jekyll-blog/benchmark-github-actions-runners/
description: 'Benchmark GitHub Actions runners with a two-runner workflow, isolated cold and warm caches, median and p95 timings, and true cost per workflow run.'
excerpt: 'Benchmark GitHub Actions runners with a two-runner workflow, isolated cold and warm caches, median and p95 timings, and true cost per workflow run.'
categories: [devops, ci]
tags: [github-actions, ci-benchmarks, managed-runners, monk-ci, cache, github-hosted-runners]
---

**Benchmark GitHub Actions runners by running the same commit, commands and cache condition on a baseline runner and a candidate runner, then comparing queue or startup overhead, dependency install, build, test, total wall-clock time, billed minutes and cost per successful run.** Vendor speed claims are a starting hypothesis. A fair result comes from repeated matched trials on your own repository, with cold and warm caches reported separately, and with median and p95 values instead of a single lucky run.

A runner that looks faster in a marketing chart can still lose on your workload if cache restores are slow, the machine size does not match, or billing rounds short jobs up. The useful question is how long a developer waits for a trustworthy check, and what that check actually costs after retries, storage and plan fees.

*Updated December 22, 2026. This is a measurement guide. Product details come from GitHub and provider documentation. Example tables are blank scorecards or hypothetical arithmetic, not independently measured runner benchmarks.*

## What should a GitHub Actions runner benchmark measure?

**Measure the full path from a ready job to a successful result: observed wait before the first step, dependency install, build, test, total job wall-clock time, billed minutes and cost.** Keep failed attempts in the dataset. A fast failure that needs two retries is a slower and more expensive outcome than a slightly longer first-pass success.

| Metric | What it captures | Why it belongs in the comparison |
| --- | --- | --- |
| Queue or startup overhead | Job creation to runner start, plus time until the first useful step | Developers wait here even when billed minutes have not started |
| Dependency install | Cache restore plus package install | Cache architecture often dominates this step |
| Build | Compile, bundle or image build | CPU, memory, disk and Docker layer reuse show up here |
| Test | Unit, integration or other required checks | Parallelism and I/O can change this independently of compile time |
| Total wall-clock time | First step through job completion | Closest single number to "how long did this job take after it started" |
| Developer wait time | Observed wait plus job wall-clock time | The feedback loop the team actually feels |
| Billed minutes | Provider billing increment applied to execution | Invoice math, which can differ from stopwatch time |
| Cost per successful run | Rate × billed minutes, plus attributable extras, divided by successes | The number to use when comparing providers |

GitHub's [workflow jobs API](https://docs.github.com/en/rest/actions/workflow-jobs) exposes `created_at`, `started_at` and `completed_at` for each job. Use those timestamps for observed pre-start wait. Treat that wait as a proxy: it can include scheduling, runner registration and provisioning, and it is still the delay before useful work begins. For a deeper treatment of peak-hour waits, see [GitHub Actions queue time](/jekyll-blog/github-actions-queue-time/).

Define the boundaries before the first trial and keep them fixed. If one provider dashboard reports "duration" and another reports "runtime excluding queue," convert both to the same lifecycle timestamps.

## How do you set up a fair two-runner comparison?

**Pin one commit, one workflow file, one operating system family and comparable machine sizes. Change only the runner label. Keep secrets, services, test commands and cache logic the same, and isolate cache keys so one runner cannot inherit the other runner's warm state.**

Use this checklist before collecting numbers:

1. Choose a representative non-deployment job: the check developers wait on most often.
2. Record the exact commit SHA, lockfile hash, runner labels, vCPU, RAM and architecture.
3. Match sizes. GitHub's standard Linux runner is a 2-core machine. A candidate `latest` label may map to a much larger machine, so compare like with like first, then optionally test a larger size as a separate experiment.
4. Keep GitHub-hosted runners as the control unless the current production baseline is already a third-party label.
5. Authorize only a trusted pilot repository.
6. Run during a quiet window for execution benchmarks. Measure queue behavior separately during peak traffic.
7. Discard setup failures caused by missing labels, unpaid plans or unauthorized repositories. Those are eligibility results, not speed results.
8. Store every trial, including misses, retries and cache anomalies.

`workflow_dispatch` workflows run from the default branch, so merge the benchmark workflow before collecting official trials. Pass the commit under test as the checkout ref if you need to freeze the application code while iterating on the workflow itself.

Compare runner labels only after confirming the provider's documented size. For example, [Monk CI's migration guide](https://monkci.com/docs/migration-wizard) lists `monkci-ubuntu-24.04-2` as 2 vCPU and 7 GB RAM, and `monkci-ubuntu-latest` as 32 vCPU. Those are different experiments. Blacksmith documents labels such as `blacksmith-2vcpu-ubuntu-2404`. Depot documents labels such as `depot-ubuntu-24.04`. WarpBuild documents size-specific labels such as `warp-ubuntu-latest-x64-2x`. RunsOn uses labels defined by the stack you deploy in AWS. Always copy the current label from the provider docs rather than guessing.

## Two-runner GitHub Actions benchmark workflow

**The workflow below accepts a baseline runner, a candidate runner, a cache mode of `cold` or `warm`, and a trial label. Both jobs check out the same commit, restore or skip cache according to the selected mode, then time install, build and test separately.** Replace the sample Node.js commands with the install, build and test commands from the job you actually care about. Keep those commands identical in both jobs.

Save it as `.github/workflows/benchmark-runners.yml`. Pin third-party actions to full commit SHAs in production. The template uses version tags so the structure stays readable.

{% raw %}
~~~yaml
name: Two-runner CI benchmark

on:
  workflow_dispatch:
    inputs:
      baseline_runner:
        description: Baseline runner label
        required: true
        default: ubuntu-24.04
        type: string
      candidate_runner:
        description: Candidate runner label
        required: true
        default: monkci-ubuntu-24.04-2
        type: string
      cache_mode:
        description: cold isolates cache keys; warm expects a primed hit
        required: true
        default: cold
        type: choice
        options:
          - cold
          - warm
      trial_label:
        description: Trial or series label, for example cold-03 or warm-series-a
        required: true
        default: trial-1
        type: string
      git_ref:
        description: Commit SHA or ref to benchmark
        required: true
        default: master
        type: string

permissions:
  contents: read
  actions: read

jobs:
  baseline:
    name: baseline
    runs-on: ${{ inputs.baseline_runner }}
    timeout-minutes: 45
    steps:
      - name: Record job start
        id: start
        run: echo "epoch_ms=$(date +%s%3N)" >> "$GITHUB_OUTPUT"

      - name: Check out the commit under test
        uses: actions/checkout@v4
        with:
          ref: ${{ inputs.git_ref }}

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Build cache key
        id: cache_key
        env:
          CACHE_MODE: ${{ inputs.cache_mode }}
          TRIAL_LABEL: ${{ inputs.trial_label }}
          RUNNER_ROLE: baseline
        run: |
          set -euo pipefail
          lock_hash=$(sha256sum package-lock.json | awk '{print $1}')
          if [ "$CACHE_MODE" = "cold" ]; then
            key="bench-cold-${TRIAL_LABEL}-${GITHUB_RUN_ID}-${GITHUB_RUN_ATTEMPT}-${RUNNER_ROLE}-${lock_hash}"
          else
            key="bench-warm-${TRIAL_LABEL}-${RUNNER_ROLE}-${RUNNER_OS}-${lock_hash}"
          fi
          echo "key=$key" >> "$GITHUB_OUTPUT"
          echo "Cache mode=$CACHE_MODE"
          echo "Cache key=$key"

      - name: Restore dependency cache
        id: cache
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ steps.cache_key.outputs.key }}

      - name: Time dependency install
        id: install
        env:
          CACHE_MODE: ${{ inputs.cache_mode }}
          CACHE_HIT: ${{ steps.cache.outputs.cache-hit }}
          TRIAL_LABEL: ${{ inputs.trial_label }}
        run: |
          set -euo pipefail
          echo "cache-hit=${CACHE_HIT:-false}"
          if [ "$CACHE_MODE" = "cold" ] && [ "${CACHE_HIT:-false}" = "true" ]; then
            echo "Cold run restored an existing cache; isolate the key prefix and rerun."
            exit 1
          fi
          if [ "$CACHE_MODE" = "warm" ] && [[ "$TRIAL_LABEL" != prime* ]] && [ "${CACHE_HIT:-false}" != "true" ]; then
            echo "Warm run missed the cache; prime this series and verify the hit before recording."
            exit 1
          fi
          start=$(date +%s%3N)
          npm ci
          end=$(date +%s%3N)
          echo "duration_ms=$((end - start))" >> "$GITHUB_OUTPUT"

      - name: Time build
        id: build
        run: |
          set -euo pipefail
          start=$(date +%s%3N)
          npm run build --if-present
          end=$(date +%s%3N)
          echo "duration_ms=$((end - start))" >> "$GITHUB_OUTPUT"

      - name: Time test
        id: test
        run: |
          set -euo pipefail
          start=$(date +%s%3N)
          npm test
          end=$(date +%s%3N)
          echo "duration_ms=$((end - start))" >> "$GITHUB_OUTPUT"

      - name: Write timing breakdown
        if: always()
        env:
          CACHE_MODE: ${{ inputs.cache_mode }}
          TRIAL_LABEL: ${{ inputs.trial_label }}
          RUNNER_LABEL: ${{ inputs.baseline_runner }}
          CACHE_HIT: ${{ steps.cache.outputs.cache-hit }}
          INSTALL_MS: ${{ steps.install.outputs.duration_ms }}
          BUILD_MS: ${{ steps.build.outputs.duration_ms }}
          TEST_MS: ${{ steps.test.outputs.duration_ms }}
          JOB_START_MS: ${{ steps.start.outputs.epoch_ms }}
        run: |
          set -euo pipefail
          python3 - <<'PY'
          import json, os, urllib.request
          from datetime import datetime, timezone

          def parse_ts(value):
              if not value:
                  return None
              return datetime.fromisoformat(value.replace("Z", "+00:00"))

          job_name = os.environ["GITHUB_JOB"]
          token = os.environ["GITHUB_TOKEN"]
          repo = os.environ["GITHUB_REPOSITORY"]
          run_id = os.environ["GITHUB_RUN_ID"]
          url = f"https://api.github.com/repos/{repo}/actions/runs/{run_id}/jobs?per_page=100"
          req = urllib.request.Request(
              url,
              headers={
                  "Authorization": f"Bearer {token}",
                  "Accept": "application/vnd.github+json",
                  "X-GitHub-Api-Version": "2022-11-28",
              },
          )
          with urllib.request.urlopen(req) as resp:
              jobs = json.load(resp)["jobs"]
          job = next(item for item in jobs if item["name"] == job_name)
          created = parse_ts(job.get("created_at"))
          started = parse_ts(job.get("started_at"))
          queue_startup_s = None
          if created and started:
              queue_startup_s = round((started - created).total_seconds(), 3)

          now_ms = int(datetime.now(timezone.utc).timestamp() * 1000)
          job_start_ms = int(os.environ.get("JOB_START_MS") or now_ms)
          wall_ms = now_ms - job_start_ms

          def ms(name):
              raw = os.environ.get(name) or ""
              return int(raw) if raw.isdigit() else None

          report = {
              "role": job_name,
              "runner_label": os.environ["RUNNER_LABEL"],
              "trial_label": os.environ["TRIAL_LABEL"],
              "cache_mode": os.environ["CACHE_MODE"],
              "cache_hit": os.environ.get("CACHE_HIT") or "false",
              "sha": os.environ["GITHUB_SHA"],
              "run_id": run_id,
              "run_attempt": os.environ["GITHUB_RUN_ATTEMPT"],
              "queue_startup_seconds": queue_startup_s,
              "install_ms": ms("INSTALL_MS"),
              "build_ms": ms("BUILD_MS"),
              "test_ms": ms("TEST_MS"),
              "job_wall_ms": wall_ms,
              "developer_wait_seconds": None
              if queue_startup_s is None
              else round(queue_startup_s + (wall_ms / 1000), 3),
              "job_conclusion_so_far": os.environ.get("JOB_STATUS", ""),
          }
          print(json.dumps(report, indent=2))
          with open("timing-baseline.json", "w", encoding="utf-8") as fh:
              json.dump(report, fh, indent=2)
          PY

      - name: Upload timing artifact
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: timing-baseline-${{ inputs.trial_label }}-${{ github.run_id }}
          path: timing-baseline.json

  candidate:
    name: candidate
    runs-on: ${{ inputs.candidate_runner }}
    timeout-minutes: 45
    steps:
      - name: Record job start
        id: start
        run: echo "epoch_ms=$(date +%s%3N)" >> "$GITHUB_OUTPUT"

      - name: Check out the commit under test
        uses: actions/checkout@v4
        with:
          ref: ${{ inputs.git_ref }}

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Build cache key
        id: cache_key
        env:
          CACHE_MODE: ${{ inputs.cache_mode }}
          TRIAL_LABEL: ${{ inputs.trial_label }}
          RUNNER_ROLE: candidate
        run: |
          set -euo pipefail
          lock_hash=$(sha256sum package-lock.json | awk '{print $1}')
          if [ "$CACHE_MODE" = "cold" ]; then
            key="bench-cold-${TRIAL_LABEL}-${GITHUB_RUN_ID}-${GITHUB_RUN_ATTEMPT}-${RUNNER_ROLE}-${lock_hash}"
          else
            key="bench-warm-${TRIAL_LABEL}-${RUNNER_ROLE}-${RUNNER_OS}-${lock_hash}"
          fi
          echo "key=$key" >> "$GITHUB_OUTPUT"
          echo "Cache mode=$CACHE_MODE"
          echo "Cache key=$key"

      - name: Restore dependency cache
        id: cache
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ steps.cache_key.outputs.key }}

      - name: Time dependency install
        id: install
        env:
          CACHE_MODE: ${{ inputs.cache_mode }}
          CACHE_HIT: ${{ steps.cache.outputs.cache-hit }}
          TRIAL_LABEL: ${{ inputs.trial_label }}
        run: |
          set -euo pipefail
          echo "cache-hit=${CACHE_HIT:-false}"
          if [ "$CACHE_MODE" = "cold" ] && [ "${CACHE_HIT:-false}" = "true" ]; then
            echo "Cold run restored an existing cache; isolate the key prefix and rerun."
            exit 1
          fi
          if [ "$CACHE_MODE" = "warm" ] && [[ "$TRIAL_LABEL" != prime* ]] && [ "${CACHE_HIT:-false}" != "true" ]; then
            echo "Warm run missed the cache; prime this series and verify the hit before recording."
            exit 1
          fi
          start=$(date +%s%3N)
          npm ci
          end=$(date +%s%3N)
          echo "duration_ms=$((end - start))" >> "$GITHUB_OUTPUT"

      - name: Time build
        id: build
        run: |
          set -euo pipefail
          start=$(date +%s%3N)
          npm run build --if-present
          end=$(date +%s%3N)
          echo "duration_ms=$((end - start))" >> "$GITHUB_OUTPUT"

      - name: Time test
        id: test
        run: |
          set -euo pipefail
          start=$(date +%s%3N)
          npm test
          end=$(date +%s%3N)
          echo "duration_ms=$((end - start))" >> "$GITHUB_OUTPUT"

      - name: Write timing breakdown
        if: always()
        env:
          CACHE_MODE: ${{ inputs.cache_mode }}
          TRIAL_LABEL: ${{ inputs.trial_label }}
          RUNNER_LABEL: ${{ inputs.candidate_runner }}
          CACHE_HIT: ${{ steps.cache.outputs.cache-hit }}
          INSTALL_MS: ${{ steps.install.outputs.duration_ms }}
          BUILD_MS: ${{ steps.build.outputs.duration_ms }}
          TEST_MS: ${{ steps.test.outputs.duration_ms }}
          JOB_START_MS: ${{ steps.start.outputs.epoch_ms }}
        run: |
          set -euo pipefail
          python3 - <<'PY'
          import json, os, urllib.request
          from datetime import datetime, timezone

          def parse_ts(value):
              if not value:
                  return None
              return datetime.fromisoformat(value.replace("Z", "+00:00"))

          job_name = os.environ["GITHUB_JOB"]
          token = os.environ["GITHUB_TOKEN"]
          repo = os.environ["GITHUB_REPOSITORY"]
          run_id = os.environ["GITHUB_RUN_ID"]
          url = f"https://api.github.com/repos/{repo}/actions/runs/{run_id}/jobs?per_page=100"
          req = urllib.request.Request(
              url,
              headers={
                  "Authorization": f"Bearer {token}",
                  "Accept": "application/vnd.github+json",
                  "X-GitHub-Api-Version": "2022-11-28",
              },
          )
          with urllib.request.urlopen(req) as resp:
              jobs = json.load(resp)["jobs"]
          job = next(item for item in jobs if item["name"] == job_name)
          created = parse_ts(job.get("created_at"))
          started = parse_ts(job.get("started_at"))
          queue_startup_s = None
          if created and started:
              queue_startup_s = round((started - created).total_seconds(), 3)

          now_ms = int(datetime.now(timezone.utc).timestamp() * 1000)
          job_start_ms = int(os.environ.get("JOB_START_MS") or now_ms)
          wall_ms = now_ms - job_start_ms

          def ms(name):
              raw = os.environ.get(name) or ""
              return int(raw) if raw.isdigit() else None

          report = {
              "role": job_name,
              "runner_label": os.environ["RUNNER_LABEL"],
              "trial_label": os.environ["TRIAL_LABEL"],
              "cache_mode": os.environ["CACHE_MODE"],
              "cache_hit": os.environ.get("CACHE_HIT") or "false",
              "sha": os.environ["GITHUB_SHA"],
              "run_id": run_id,
              "run_attempt": os.environ["GITHUB_RUN_ATTEMPT"],
              "queue_startup_seconds": queue_startup_s,
              "install_ms": ms("INSTALL_MS"),
              "build_ms": ms("BUILD_MS"),
              "test_ms": ms("TEST_MS"),
              "job_wall_ms": wall_ms,
              "developer_wait_seconds": None
              if queue_startup_s is None
              else round(queue_startup_s + (wall_ms / 1000), 3),
              "job_conclusion_so_far": os.environ.get("JOB_STATUS", ""),
          }
          print(json.dumps(report, indent=2))
          with open("timing-candidate.json", "w", encoding="utf-8") as fh:
              json.dump(report, fh, indent=2)
          PY

      - name: Upload timing artifact
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: timing-candidate-${{ inputs.trial_label }}-${{ github.run_id }}
          path: timing-candidate.json
~~~
{% endraw %}

The two jobs run in parallel so both see the same repository state. If your organization is already near its concurrency limit, run the same workflow twice with one candidate at a time, or measure queue time in a separate peak-load test. Parallel jobs are useful for execution timing. They are a poor substitute for a dedicated queue study.

Each job prints a JSON object and uploads it as an artifact. Copy those fields into the scorecard. If the jobs API call fails, record queue or startup overhead as unavailable. Do not write zero.

`actions/cache` saves a new entry after a successful job when the key missed. Cold trials therefore include save time in total wall-clock duration. That is realistic for a first run on a new key. If you also want a pure uncached install with no save, add a separate experiment and label it clearly.

## How do you test cold cache and warm cache correctly?

**A cold run must miss. A warm run must hit. Isolate cold keys with a unique prefix that includes the trial identity, prime warm keys with a discarded run, and verify the cache-hit output before a timing enters the scorecard.** Mixing those states produces a blended average that describes neither a fresh branch nor a repeated pull-request check.

GitHub's [dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) treats an exact key match as a hit. A miss can still restore a partial match when `restore-keys` is set. For benchmarking, omit `restore-keys` so a "warm" result cannot hide a partial restore.

### Cold-cache procedure

1. Set `cache_mode` to `cold`.
2. Use a new `trial_label` for every cold trial, such as `cold-01`, `cold-02` and so on.
3. Confirm the generated key includes that trial label, the run ID, the attempt and the runner role.
4. Confirm the log shows `cache-hit=false`. The workflow fails the install step if a cold run hits.
5. Record restore time, install time and the cache save that happens after success.
6. Repeat on both runners. Do not reuse a cold key.

The unique prefix is what isolates the run from yesterday's production cache and from the other runner in the same workflow. Role is part of the key because some providers still speak the GitHub cache API, and a shared key would let the faster job populate state the slower job later restores.

If the workload also uses Docker, add a second cold experiment that builds the image with no reusable layers, then a warm experiment that rebuilds after a source-only change. Package cache and Docker layer cache answer different questions.

### Warm-cache procedure

1. Choose a stable series label, for example `warm-series-a`. Keep that label unchanged for every measured warm trial in the series.
2. Dispatch once with `trial_label` set to `prime-warm-series-a`. The workflow allows a miss on labels that start with `prime`. That run populates the cache and stays out of the scorecard.
3. Open the prime logs and confirm both jobs saved a cache for the expected key.
4. Dispatch measured warm trials with `cache_mode=warm` and `trial_label=warm-series-a`.
5. Confirm `cache-hit=true` on both jobs. The workflow fails a measured warm run that misses.
6. Record restore duration separately from the remaining install work. A hit that takes longer to download and extract than a clean install is still a hit, and it is still a slow check.

Warm keys include the series label, runner role, operating system and lockfile hash. They omit the run ID so later trials can hit. If the lockfile changes, start a new series.

Provider caches are usually namespaced by provider. A warm GitHub-hosted cache does not prime Monk CI, Blacksmith, Depot, WarpBuild or RunsOn. Prime each candidate on its own label.

## How many runs should you collect?

**Collect enough successful trials to report a median and a p95 for each runner and each cache mode. Eight to ten measured runs per cell is a practical minimum for a first decision. One run is an anecdote.**

Use a matrix like this:

| Cell | Prime first? | Measured trials | Report |
| --- | --- | --- | --- |
| Baseline, cold | No | 8 to 10 | Median and p95 |
| Candidate, cold | No | 8 to 10 | Median and p95 |
| Baseline, warm | Yes, discarded | 8 to 10 | Median and p95 |
| Candidate, warm | Yes, discarded | 8 to 10 | Median and p95 |

Keep cold and warm rows apart. Keep runner sizes apart. If a trial fails, record the failure and rerun only after classifying it as infrastructure, workflow or application. Include retry cost in the monthly model even if the scorecard's duration columns use successful attempts.

For percentiles, sort the successful observations and use a defined method. Nearest-rank p95 is the value at position `ceil(0.95 × N)`. With ten observations, that is the tenth value, so a single slow outlier becomes the p95. That is acceptable for a small pilot if you also publish the median and the raw list. With twenty observations, p95 sits nearer the tail without being identical to the maximum.

Do not average cold and warm runs. Do not drop the slowest run because it "looks wrong" unless the logs show a cancelled job, a cache-mode violation or an unrelated outage. Note those exclusions.

## How do you calculate true cost per workflow run?

**Cost per workflow run is billed minutes multiplied by the per-minute rate, after applying the provider's minimum billing increment, plus attributable cache, storage, builder and plan charges. Developer wait time is a separate number: observed queue or startup delay plus job wall-clock time.** A cheaper minute can still produce a more expensive check if the job runs longer, rounds up more aggressively, or needs paid cache storage.

Use this sequence:

1. Read billed duration from the provider or from GitHub's usage records. Stopwatch seconds are not always billed seconds.
2. Apply the documented increment. [GitHub rounds each job's minutes and partial minutes up to the nearest whole minute](https://docs.github.com/en/billing/reference/actions-runner-pricing). [Depot documents per-second tracking, whole-minute billing at month end, and no one-minute minimum per run](https://depot.dev/docs/github-actions/overview). Other providers publish their own rules; if the increment is unclear, mark billed minutes unknown until the invoice or usage export confirms them.
3. Multiply billed minutes by the rate for that exact SKU.
4. Add cache storage, cache operations, sticky disks, remote builders, static IPs and a fair share of subscription fees.
5. Subtract only included usage that actually applies to this workload.
6. Divide by successful equivalent runs when you roll the model up to a week or a month.

GitHub's current standard Linux 2-core x64 rate is [$0.006 per minute](https://docs.github.com/en/billing/reference/actions-runner-pricing). Included compute is a monetary allowance, not a universal pile of free minutes, and public-repository standard runners follow separate rules. Use the [GitHub Actions billing guide](https://docs.github.com/en/billing/concepts/product-billing/github-actions) for the account you are measuring.

The following arithmetic is hypothetical. It shows the method. It is not a measurement of any named provider.

| Input | Runner A | Runner B |
| --- | ---: | ---: |
| Observed job wall-clock time | 4 min 10 s | 3 min 5 s |
| Billing increment | Round up to 1 minute | Round up to 1 minute |
| Billed minutes | 5 | 4 |
| Assumed rate | $0.006 | $0.008 |
| Compute cost | $0.030 | $0.032 |
| Observed wait before start | 20 s | 8 s |
| Developer wait time | 4 min 30 s | 3 min 13 s |

Runner B finishes sooner and bills fewer minutes, yet the higher rate makes this one run slightly more expensive. Across a month, included minutes, retries and storage can reverse that again. For the full monthly model, use [GitHub Actions cost per build](/jekyll-blog/github-actions-cost-per-build/).

Track developer wait time even when queue time is unbilled. A two-minute job that waits six minutes for a runner is an eight-minute feedback loop.

## Blank scorecard for your own runs

**Fill this table with your workflow outputs. Empty cells are intentional. Do not paste vendor marketing numbers into a results table.**

| Scorecard field | Baseline cold | Candidate cold | Baseline warm | Candidate warm |
| --- | --- | --- | --- | --- |
| Runner label | | | | |
| vCPU / RAM / arch | | | | |
| Commit SHA | | | | |
| Trials recorded | | | | |
| Cache hit rate | | | | |
| Median queue/startup (s) | | | | |
| p95 queue/startup (s) | | | | |
| Median install (s) | | | | |
| p95 install (s) | | | | |
| Median build (s) | | | | |
| p95 build (s) | | | | |
| Median test (s) | | | | |
| p95 test (s) | | | | |
| Median job wall-clock (s) | | | | |
| p95 job wall-clock (s) | | | | |
| Median developer wait (s) | | | | |
| Median billed minutes | | | | |
| Rate per minute | | | | |
| Median compute cost per run | | | | |
| Success rate | | | | |

Add a notes column for image differences, missing tools, cache save failures and retry causes. If a candidate cannot run the job at all, that is the result.

## Which runner options belong in the comparison?

**Keep GitHub-hosted runners as the control, then compare managed and self-hosted alternatives on hosting model, cache architecture, setup work and pricing structure.** The notes below summarize public documentation as of December 2026. They are selection criteria for a pilot, not a ranking and not a substitute for the scorecard.

| Option | Setup model | Cache architecture | Pricing structure to model | What to verify in the pilot |
| --- | --- | --- | --- | --- |
| [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) | Native `runs-on` labels, no extra vendor app | GitHub Actions cache, 10 GB included per repository by default | Per-minute SKU rates; job minutes rounded up | Queue time, included usage, larger-runner eligibility |
| [Monk CI](https://monkci.com/docs) | GitHub App on an organization; change the runner label | Actions-compatible cache served from a backend documented as co-located with runners; Docker layer reuse documented separately | Trial and paid plans with included minutes; extra usage by runner size; cache allowances | Organization eligibility, size mapping, restore time, billed minutes |
| [Blacksmith](https://docs.blacksmith.sh/blacksmith-runners/overview) | GitHub App; size-specific labels | Accelerated cache; optional sticky disks and Docker layer caching | Per-minute compute; storage and static IP add-ons listed separately | Label-to-size match, cache hit behavior, add-on cost |
| [Depot](https://depot.dev/docs/github-actions/overview) | GitHub App on an organization; one-line label change | Depot Cache for compatible Actions cache operations; separate remote container builders | Plan fee, included minutes, extra minutes, cache storage, builder usage | Org-only support, builder wait, cache retention |
| [WarpBuild](https://www.warpbuild.com/docs/ci/what-is-warpbuild) | Hosted runners or bring-your-own-cloud | Transparent cache on supported runners; optional persistent folders or machine state | Hosted per-minute rates; cache storage and operations; BYOC plus the cloud bill | Feature availability by deployment, Windows cache limits, storage fees |
| [RunsOn](https://runs-on.com/docs/) | Stack in the customer's AWS account | Magic Cache backed by S3 in that account; optional sticky disks | Annual license by launch volume, plus AWS compute, disk, network and S3 | Quotas, interruption behavior, operational ownership |

Primary sources: [Monk CI pricing](https://monkci.com/pricing), [Blacksmith pricing](https://www.blacksmith.sh/pricing), [Depot pricing](https://depot.dev/pricing), [WarpBuild pricing](https://www.warpbuild.com/pricing), [RunsOn pricing](https://runs-on.com/pricing/). Recheck those pages on the day you model cost. Sale prices, included minutes and add-on rates change.

### GitHub-hosted runners

GitHub-hosted runners are the default control because the workflow, billing and cache already live in the same platform. Standard public-repository usage and private-repository usage follow different billing rules. Larger runners add SKU choices and concurrency controls, and they are billed even in public repositories. Measure them when a job is CPU-bound and the standard 2-core machine is the bottleneck.

The operational advantage is simplicity. The measurement risk is assuming that `ubuntu-latest` is a stable hardware description. Pin `ubuntu-24.04` or another explicit label during a benchmark so an image rollout cannot change the control mid-series.

### Monk CI

Monk CI is a managed runner layer under GitHub Actions. The [QuickStart](https://monkci.com/docs/quickstart) currently requires a GitHub organization, owner authorization and repository selection. After that, a pilot can keep the same workflow steps and change `runs-on`, which is the property this benchmark workflow is built to test.

That drop-in label change is the practical edge for teams evaluating alternatives. The candidate job in the template can point at a size-matched label such as `monkci-ubuntu-24.04-2` while the baseline stays on `ubuntu-24.04`. Existing `actions/cache` steps stay in place, so cold and warm procedures remain comparable. Monk CI documents a co-located, Actions-compatible cache backend; treat published restore-time figures as vendor claims and record your own restore and install timings.

Cost-to-speed is the second reason to include Monk CI in a shortlist. The pricing page lists extra usage starting at $0.004 per minute for a 2-vCPU Linux runner, with larger sizes billed at higher per-minute rates, plus plan minutes and cache allowances. GitHub lists standard Linux 2-core x64 usage at $0.006 per minute. Those list prices only become a saving if measured billed minutes, retries and extras produce a lower cost per successful run. Use the trial minutes to fill the scorecard before moving a required check.

Check organization eligibility, architecture, network policy and cache retention. Personal repositories are outside the current QuickStart scope. `monkci-ubuntu-latest` is documented as a 32-vCPU machine, so it is a separate sizing experiment from a 2-core GitHub control.

### Blacksmith

Blacksmith is a provider-operated runner service with size-specific labels and optional sticky disks or Docker layer caching. Its pricing page advertises speed and per-minute savings relative to GitHub; those statements are vendor claims until your scorecard confirms them. Model compute and storage separately. If a job depends on sticky-disk state, benchmark that configuration explicitly, because a clean ephemeral runner is a different cache architecture.

Blacksmith remains a relevant baseline if it is already in production. The [Blacksmith alternatives](/jekyll-blog/blacksmith-alternatives/) comparison covers migration trade-offs among Monk CI, Depot, WarpBuild and RunsOn when a team is leaving that setup.

### Depot

Depot GitHub Actions runners are documented as ephemeral EC2 instances assigned per job, with Depot Cache used for compatible cache operations. Depot CI is a separate workflow engine. Organization repositories are required for the GitHub Actions runner product. Remote container builds can add builder minutes while the runner waits, so a Docker-heavy workflow needs both clocks on the scorecard.

Depot's billing notes are useful when short jobs dominate: per-second tracking with month-end whole-minute billing changes the cost of a 70-second job compared with per-job round-up. Confirm the current plan before applying that rule.

### WarpBuild

WarpBuild offers hosted runners and bring-your-own-cloud deployments. Caching can be transparent on supported runners, and persistent storage products are separate from ordinary dependency cache. Hosted cache storage and operations are billed on their own meters. BYOC changes the invoice again because compute lands on the customer's cloud account.

Use WarpBuild in the pilot when cloud placement or a wider runner catalog is part of the requirement. Confirm which cache mode the chosen runner actually uses, and keep Windows jobs on a separate track if cache support differs by operating system.

### RunsOn

RunsOn provisions runner compute in the customer's AWS account. Magic Cache can serve compatible Actions cache traffic from S3 in that account. The product license and the AWS bill are separate. Spot capacity can lower compute cost and can also add interruption retries, which belong in cost per successful run.

This option fits platform teams that already operate AWS networking, quotas and incident response. Include engineering time in the decision even if you keep it off the infrastructure invoice.

## How should you read the results and decide?

**Choose the runner that meets security requirements, completes the required check reliably, and improves median and p95 developer wait time at an acceptable cost per successful run.** A candidate that wins only on cold cache, only on a larger machine, or only on the fastest single trial has not yet earned a production label change.

A practical decision sequence:

1. Reject any option that fails the security or eligibility checklist.
2. Compare warm-cache median and p95 wall-clock time on matched sizes. That is the common pull-request path.
3. Compare cold-cache results for new branches, lockfile bumps and cache evictions.
4. Compare queue or startup overhead during a representative busy window.
5. Convert billed minutes and extras into cost per successful run.
6. Move one non-critical workflow, watch failures and spend, then expand.

If install time dominates, cache architecture matters more than peak CPU. If build or test time dominates, machine size and disk matter more. If queue time dominates, capacity and concurrency matter more than a faster compile. The timing breakdown exists so those causes stay visible.

Monk CI is a sensible first candidate when the repository belongs to a GitHub organization, the job already uses standard Actions cache steps, and the team wants a small `runs-on` change with a size-matched Linux label. That is a pilot recommendation, not a universal speed claim. Depot is a strong candidate when remote container builds are already part of the path. WarpBuild is worth measuring when hosted versus own-cloud placement is undecided. RunsOn is worth measuring when compute must stay in AWS. Blacksmith remains a valid comparison point if it is the incumbent. GitHub-hosted runners stay in the table until a candidate beats them on the metrics the team actually cares about.

## Frequently asked questions

### Can I trust a vendor benchmark of GitHub Actions runners?

Use it as a hypothesis. Recreate the workload on your repository, with your lockfile, cache state and runner size. Publish your own median and p95 values.

### Should the baseline and candidate jobs run in parallel?

Parallel execution is convenient for matched execution timings. If the account is concurrency-constrained, run them separately so one job does not queue behind the other. Study peak queue time in its own test.

### Why did my warm run miss the cache?

The series label may have changed, the lockfile hash may have changed, the prime run may have failed before save, or the candidate may use a separate cache namespace. Prime again, verify the hit, then resume measured trials.

### Do I need to delete caches between cold runs?

A unique cold key prefix is usually enough, because the new key cannot hit an old entry. Deleting caches is optional cleanup. Never delete production keys from a shared repository without an explicit retention plan.

### Is cost per run the same as developer wait time?

Cost per run is an invoice calculation based on billed minutes and extras. Developer wait time is elapsed time from ready job to finished job. Report both.

### Where does this fit if I am comparing Blacksmith alternatives?

Use this workflow to measure any shortlist from the [Blacksmith alternatives](/jekyll-blog/blacksmith-alternatives/) guide. Keep the same commit and cache mode while you rotate candidate labels.

## Final takeaway

**Benchmark GitHub Actions runners with matched jobs, isolated cold caches, verified warm hits, repeated trials and a cost model that uses billed minutes rather than marketing speedups.** Fill the scorecard from your own artifacts. Then change one production label, keep the previous label ready to restore, and watch median duration, p95 duration, failure rate and spend.

Start with the required check that developers wait on most often. One carefully measured workflow is more useful than a fleet-wide migration based on a single advertised multiplier.

Related reading: [Blacksmith alternatives](/jekyll-blog/blacksmith-alternatives/), [GitHub Actions cost per build](/jekyll-blog/github-actions-cost-per-build/) and [GitHub Actions queue time](/jekyll-blog/github-actions-queue-time/).
