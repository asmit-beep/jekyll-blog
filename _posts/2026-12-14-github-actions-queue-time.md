---
layout: post
title: 'GitHub Actions queue time at peak PR traffic: what to measure'
exact_title: true
date: 2026-12-14 15:15:00 +0530
permalink: /github-actions-queue-time/
canonical_url: https://asmit-beep.github.io/jekyll-blog/github-actions-queue-time/
description: 'Measure GitHub Actions queue time during peak PR traffic, diagnose runner waits, calculate capacity, and compare managed runners with self-hosted fleets.'
excerpt: 'Measure GitHub Actions queue time during peak PR traffic, diagnose runner waits, calculate capacity, and compare managed runners with self-hosted fleets.'
categories: [devops, ci]
tags: [github-actions, queue-time, runner-capacity, ci-observability, managed-runners]
---

**GitHub Actions queue time measures how long a job waits before it begins executing on a runner.** During peak pull-request (PR) traffic, measure p50 and p95 queue delays, runnable job arrival rate, available matching runners, concurrency limits and job execution duration. Increase capacity only if ready jobs are genuinely waiting for compute. If dependency gates, approvals or workflow concurrency rules are blocking jobs, changing runner providers will not remove those waits.

A team can have eight-minute builds and still wait half an hour for a required check. Conversely, a runner that starts immediately but executes tests slowly might produce worse feedback than a runner with a short startup delay. The objective is to reduce the time from a new commit to trustworthy CI feedback, not to optimize one isolated timing metric.

*December 14, 2026. This technical guide uses GitHub's public documentation, vendor documentation and illustrative capacity calculations. No independent provider benchmark was conducted.*

## What does GitHub Actions queue time actually measure?

**Queue time should describe waiting for an eligible runner after a job is ready to execute. It must be separated from workflow dispatch delay, upstream job dependencies, approval gates, runner startup and actual test duration. When precise readiness timestamps are unavailable, report the broader observed wait as a proxy rather than calling it pure runner delay.**

A pull request can encounter several waits before the required check completes.

| Stage | Measurement | Typical source |
| --- | --- | --- |
| Trigger and dispatch | Event to workflow creation | GitHub event and run timestamps |
| Dependency or policy wait | Job creation to eligibility | Workflow graph, concurrency rules, approvals |
| Ready-job queue | Eligible job to runner start | Scheduler or job lifecycle telemetry |
| Runner initialization | Runner start to first useful step | Job and step timestamps, provisioning logs |
| Execution | Start to completion | Job timestamps and logs |
| Required-check completion | Commit event to final required check | PR and check-run records |

Depending on the platform, a provisioning interval may overlap the queue interval. Define the timestamp boundaries explicitly to avoid counting the same wait twice.

GitHub's [organization Actions metrics guide](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/viewing-github-actions-metrics-for-your-organization) describes performance metrics including average job runtime, queue time and failures. These provide a useful baseline. A platform team investigating peak-hour incidents also needs the distribution of individual job waits, not only a monthly average.

## Why are GitHub Actions jobs queued during peak hours?

**A queued job may be waiting because every eligible runner is busy, a matching runner is offline, an autoscaling pool has reached its maximum, or an account limit prevents more jobs from running. Other waits may be caused by workflow dependencies, matrix limits, approvals or concurrency groups. Identify the blocking layer before adding compute.**

| Observed symptom | Likely explanation | First thing to check |
| --- | --- | --- |
| All Linux jobs wait when PR traffic spikes | Account or fleet saturation | Active jobs against allowed capacity |
| One runner label waits while others start normally | Label-specific capacity or routing problem | Requested labels, groups and runner health |
| Jobs start immediately after another job finishes | Shared capacity or intentional dependency | Workflow graph and occupied runner slots |
| Only deployments wait | Protection rule or serialized deployment group | Environment approval and concurrency settings |
| A matrix starts only a few jobs at once | Matrix parallelism constraint | The max-parallel setting |
| New self-hosted workers appear slowly | Provisioning, Kubernetes scheduling or registration delay | Autoscaler, node and runner registration events |
| Jobs remain queued despite idle-looking workers | Eligibility mismatch or unhealthy worker | Runner labels, repository access and online status |

GitHub's [self-hosted runner reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners) explains matching jobs to available runners by labels and groups. Its [Actions limits](https://docs.github.com/en/actions/reference/limits) document the queue timeout for self-hosted jobs. A self-hosted job that cannot find a matching runner can wait up to the documented 24-hour limit before automatic cancellation; it need not fail immediately.

For GitHub-hosted infrastructure, inspect the organization's active jobs and applicable [concurrency limits](https://docs.github.com/en/actions/how-tos/manage-runners/github-hosted-runners/view-current-jobs). An organization-level limit is different from a provider's fleet capacity.

## How do you measure GitHub Actions queue time accurately?

**Collect job-level lifecycle timestamps for each repository, workflow, runner label and attempt. Calculate elapsed waits and execution times separately, then aggregate them by short time window and report percentiles. Keep jobs that never started in a separate backlog or cancellation metric, so an incident cannot disappear from the dashboard simply because those jobs timed out.**

Start with the organization Actions performance view, if your role has access. Next, collect individual jobs from the [workflow jobs REST API](https://docs.github.com/en/rest/actions/workflow-jobs) or the [workflow_job webhook](https://docs.github.com/en/webhooks/webhook-events-and-payloads#workflow_job).

A one-run inspection can be performed from an authenticated GitHub CLI session:

~~~bash
gh api --paginate   "repos/OWNER/REPO/actions/runs/RUN_ID/jobs?filter=all&per_page=100"   --jq '.jobs[] | {
    id, name, status, conclusion, labels,
    created_at, started_at, completed_at,
    runner_name
  }'
~~~

Replace OWNER, REPO and RUN_ID with the values you are authorized to inspect. Retain job attempts separately when analyzing reruns. If creation or readiness timestamps are unavailable, mark the measurement unavailable rather than substituting zero.

For a webhook-based collector, verify the webhook signature, deduplicate event deliveries and record the job identity, attempt, status and event times. Avoid storing source code, job logs or credentials simply to calculate latency.

### A practical event model

Record a queued or waiting event and an in-progress event, then associate them with the same job. If the queued timestamp includes dependency or approval time, label the result an observed wait. Use platform-side scheduling telemetry to isolate pure runner capacity wait whenever possible.

**Observed pre-start wait = job start timestamp − job creation or observed queue timestamp.**

**Execution duration = job completion timestamp − job start timestamp.**

The difference between these numbers matters. A job can spend substantial time waiting without consuming billable execution minutes, yet still delay a developer.

## Which metrics expose peak PR traffic bottlenecks?

**Track p50, p95 and p99 pre-start waits, maximum backlog age, ready-job arrivals per minute, occupied runner slots, execution duration and cancellation rate. Break metrics down by runner label and time window. A single organization-wide average can hide a saturated high-memory Linux pool or the Monday morning traffic burst that delays everyone.**

| Metric | Why it matters |
| --- | --- |
| p50 wait | Typical experience during the observed period |
| p95 wait | Slowest five-percent boundary; useful for service objectives |
| p99 wait | Rare but potentially severe delays |
| Ready jobs per minute | Incoming demand for runner capacity |
| Occupied slots | Actual concurrent execution demand |
| Oldest waiting job | Detects stuck jobs that averages miss |
| Provisioning delay | Exposes cold starts and registration overhead |
| Canceled or never-started jobs | Prevents survivorship bias |
| Time to required checks | Measures the feedback developers actually need |

Use a defined percentile method. For example, the nearest-rank p95 is the value at position ceil(0.95 × N) in a sorted list of N observations.

Imagine 100 jobs: 90 wait 10 seconds, nine wait 180 seconds, and one waits 900 seconds. The average wait is 34.2 seconds, but the p95 is 180 seconds. The worst job waits 15 minutes. An average-only dashboard could make this queue look healthy even though a meaningful fraction of engineers experience delays.

These are illustrative observations, not a benchmark of any runner provider.

Report peak windows separately, such as the busiest 15 minutes of each business day. Keep the timezone consistent and compare equivalent traffic periods before and after an infrastructure change.

## How many GitHub Actions runners do you need for peak traffic?

**A useful first estimate multiplies the arrival rate of ready jobs by their average execution duration, then divides by a target utilization below 100%. This approximates capacity under a sustained load. Add a separate burst test because traffic clustering, long-running jobs, cold starts and different runner shapes can create queues even with adequate average capacity.**

For a homogeneous runner pool where each runner executes one job at a time:

**Estimated slots = ceil(ready jobs per minute × average minutes per job ÷ target utilization).**

Suppose a Linux pool receives three ready jobs per minute during a sustained peak, and the jobs average eight minutes of execution.

| Input | Illustrative value |
| --- | ---: |
| Ready job arrival rate | 3 jobs/min |
| Average execution duration | 8 min |
| Average slots demanded | 24 |
| Target utilization | 75% |
| Initial capacity estimate | 32 slots |

Twenty-four slots provide no average headroom under those assumptions. Thirty-two slots provide a buffer, but they do not guarantee a particular p95. Capacity must be evaluated against the actual arrival distribution, duration distribution and startup characteristics.

### Why simultaneous PR updates are different

Imagine 40 identical jobs become ready at the same moment, with ten available runners and six minutes per job. Assuming immediate dispatch, no provisioning overhead and no further arrivals:

| Wave | Jobs | Queue wait | Completion from burst |
| --- | ---: | ---: | ---: |
| First | 10 | 0 min | 6 min |
| Second | 10 | 6 min | 12 min |
| Third | 10 | 12 min | 18 min |
| Fourth | 10 | 18 min | 24 min |

The p95 queue delay is 18 minutes. Doubling capacity to 20 slots lowers the modeled p95 to six minutes. This demonstrates why a burst can create a long queue even if a weekly usage report looks modest.

If eight jobs are Windows-only and the other 32 require Linux, size those pools separately. Unused Windows capacity does not automatically execute Linux jobs.

## When should you increase concurrency instead of switching runner providers?

**Increase concurrency when eligible jobs are waiting behind a verified capacity limit and additional parallel execution will not overload shared resources. Fix workflow-level bottlenecks first when jobs are blocked by dependencies, explicit parallelism limits or serialization. Changing the runner vendor will not bypass GitHub's orchestration or safety rules.**

For PR checks where only the latest commit matters, cancel superseded runs using a workflow-specific concurrency group. For example:

~~~yaml
name: PR checks
on:
  pull_request:

permissions:
  contents: read

concurrency:
  group: pr-checks-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./scripts/test.sh
~~~

This is an illustrative workflow; replace the test command and pin approved action versions to full commit SHAs in production. Use cancellation only when abandoning an older run is acceptable. Do not apply it indiscriminately to production deployments, migrations or jobs with external side effects.

GitHub's [workflow concurrency documentation](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) explains that concurrency groups serialize execution and that cancellation behavior is configurable.

Matrix workflows can also limit simultaneous jobs through strategy.max-parallel. Raising it may reduce elapsed time but increase contention for shared test databases, APIs, registries or cache services. Check those dependencies before widening parallelism.

Another approach is to reduce unnecessary job arrivals: run only affected components when that is reliable, remove duplicate triggers, and separate PR validation from lengthy scheduled tasks. Ensure branch protection and required checks still work for skipped or filtered workflows.

## Which runner options should you compare for bursty GitHub Actions workloads?

**Compare GitHub-hosted runners, a self-managed autoscaling fleet, and managed providers such as Blacksmith, Monk CI and Depot against the same peak-hour traffic pattern. Evaluate time to first useful step, p95 observed wait, throughput, startup failures and effective capacity by runner shape. Advertised concurrency is not a measured queue-time guarantee.**

| Option | Why evaluate it | Limitation to test |
| --- | --- | --- |
| [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/larger-runners) | Native controls and larger runner pools with configurable capacity | Account limits, pool warm-up and available shapes can constrain bursts |
| [Actions Runner Controller](https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/deploy-runner-scale-sets) | Kubernetes-based autoscaling inside infrastructure you manage | Pod and node startup, cluster quotas and ongoing operational work |
| [Blacksmith](https://www.blacksmith.sh/blog/how-blacksmith-runs-10-million-jobs-per-day) | Managed scheduling and compute for high-volume GitHub Actions | Measure allocation latency during simultaneous demand for your specific runner shape |
| [Monk CI](https://monkci.com/docs) | Managed Linux runners, advertised unrestricted provider concurrency and CI observability | GitHub-side waits still apply; verify startup behavior, architecture and plan fit |
| [Depot](https://depot.dev/docs/github-actions/overview) | Managed GitHub Actions runners; vendor documents no provider concurrency limit | Orchestration gates remain; separate Docker builders may add a different capacity dependency |

These are architectural choices, not a ranking. Blacksmith's scheduler article describes its own capacity management; Monk CI and Depot describe their own service offerings. Their published statements must be tested under your actual workload.

Monk CI is particularly relevant if jobs spend time restoring dependencies or executing CPU-heavy steps after starting. Shorter execution durations can release occupied capacity sooner. Its [Analytics documentation](https://monkci.com/docs/observability/analytics) describes filtered job throughput and time metrics, which can help investigate workload changes. For p95 queue comparisons, use a consistent lifecycle dataset across all candidates rather than assuming each dashboard defines queue time identically.

For Actions Runner Controller (ARC), evaluate the minimum idle capacity, maximum scale-set size, node availability and registration latency. A larger maximum alone does not help if the Kubernetes cluster cannot schedule more pods or provision nodes quickly enough.

## How should you run a fair peak-load pilot?

**Replay an authorized, representative workload at normal and peak traffic levels, keeping repository, commit, runner shape, operating system, cache state and workflow graph as consistent as possible. Compare queue and startup distributions, throughput and successful required-check completion. Do not declare a provider faster from one unloaded run or a vendor-selected benchmark.**

A sensible test plan has four stages.

1. Establish a baseline using recent production telemetry and select one reproducible workflow.
2. Run controlled batches at normal load, the observed peak, and a short approved burst above it.
3. Repeat across candidates and across comparable time windows, recording the full timing breakdown.
4. Compare cost, reliability, capacity, security requirements and operational workload before expanding migration.

Avoid deliberately overwhelming shared systems. Use approved quotas, non-production credentials and a representative test repository. Keep cache conditions equivalent, or report cold and warm results separately.

| Pilot scorecard | Baseline | Candidate |
| --- | --- | --- |
| Median observed wait | Measure | Measure |
| p95 observed wait | Measure | Measure |
| p95 time to required checks | Measure | Measure |
| Successful jobs per minute | Measure | Measure |
| Never-started or canceled jobs | Measure | Measure |
| Billed compute and add-ons | Measure | Measure |
| Required security controls | Pass/fail | Pass/fail |

A team might accept an initial service objective of p95 ready-job wait below 60 seconds during its normal business-hour peak. That is an example target, not an industry standard. Set the objective based on developer needs and the cost of meeting it.

If queues fall but required checks take longer, investigate execution or cache contention. If queues remain long while runner occupancy stays low, look at orchestration, eligibility and provisioning before purchasing more machines.

## Frequently asked questions

**GitHub Actions jobs can wait for several independent reasons, and a managed runner only addresses the parts of the process it controls. The most useful troubleshooting approach is to combine job lifecycle measurements, runner availability and workflow configuration before drawing conclusions about peak capacity or deciding whether to migrate.**

### Why is my GitHub Actions workflow waiting for a runner?

Check whether an online, idle runner matches the job's requested labels and repository permissions. Then inspect account limits and the provider's available capacity. Dependencies and environment approvals may also delay execution.

### What is a good GitHub Actions queue time?

There is no universal threshold. Choose a percentile-based objective tied to the team's required-check feedback expectations, and measure during peak traffic rather than only during quiet periods.

### Will unlimited runner concurrency eliminate all queues?

No. Provider-side capacity policies cannot remove workflow dependencies, approvals, matrix limits, GitHub control-plane delays or intentional concurrency groups. Actual startup delays still require measurement.

### How do I monitor self-hosted runner utilization?

Measure occupied eligible runners divided by available eligible capacity over time. For autoscaling fleets, also track assigned jobs, idle workers, provisioning delays and capacity ceilings. Report each runner label separately.

### Is it better to use Monk CI, Blacksmith or Depot instead of scaling self-hosted runners?

Managed runners can reduce the effort of fleet management, but the right choice depends on peak demand, security requirements, supported workloads, pricing and measured startup performance. Compare them against your current fleet with the same workload.

## Final takeaway

**Reduce GitHub Actions queue time by first locating the actual wait, then measuring p95 latency and matching capacity to peak ready-job demand. Cancel superseded checks when safe, remove unnecessary work and benchmark runner options only after workflow-level limits are understood. The outcome to optimize is reliable PR feedback under real load.**

Start with the busiest runner label and its longest waits. One targeted change often produces more actionable evidence than migrating the entire fleet at once.

Related reading: [GitHub Actions cost per build](../github-actions-cost-per-build/) and [Debug GitHub Actions failures](../debug-github-actions-failures-debug-logging-ssh-and-ai-tools/).
