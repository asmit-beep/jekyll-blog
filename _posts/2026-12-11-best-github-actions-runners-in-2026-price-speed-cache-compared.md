---
layout: post
title: 'GitHub Actions cost per build: how to calculate what a runner really costs'
exact_title: true
date: 2026-12-11 09:10:00 +0530
last_modified_at: 2026-12-14 13:44:00 +0530
permalink: /github-actions-cost-per-build/
canonical_url: https://asmit-beep.github.io/jekyll-blog/github-actions-cost-per-build/
description: 'Calculate GitHub Actions cost per build using runner rates, execution minutes, retries and included usage. Compare cache, storage and security costs fairly.'
excerpt: 'Calculate GitHub Actions cost per build using runner rates, execution minutes, retries and included usage. Compare cache, storage and security costs fairly.'
categories: [devops, ci]
tags: [github-actions, ci-costs, runner-pricing, cost-per-build, cache]
---

**GitHub Actions cost per build is the total cost of all runner attempts, cache and storage usage, remote builders and applicable plan charges, divided by the number of successful builds.** For a single runner rate, start with the billable minutes consumed by original jobs and retries, subtract eligible included minutes, multiply by the per-minute rate, and add remaining fees. Calculate this over a billing period, not just one successful run.

A runner that costs less per minute can still be more expensive if its jobs take longer, fail more often, or require extra storage. Conversely, a higher-priced machine can lower the cost of a successful build if it finishes sufficiently quickly.

*Methodology: documented vendor billing terms and illustrative calculations, not independently measured product benchmarks. All examples use USD and are hypothetical unless a published rate is explicitly identified.*

## What is the formula for GitHub Actions cost per build?

**Calculate the total billable job minutes for the period, including failed attempts and retries, deduct the included minutes that actually apply, and multiply the remainder by the runner rate. Add subscription, storage, cache, remote builder and other usage charges. Divide the resulting total by the number of successful builds.**

For a single runner type with one uniform rate:

- **Total attempted minutes = initial attempts × average initial duration + retries × average retry duration.**
- **Paid minutes = max(0, total attempted minutes − eligible included minutes).**
- **Runner compute cost = paid minutes × per-minute rate.**
- **Cost per successful build = (runner compute cost + allocated subscription + cache/storage + other charges) ÷ successful builds.**

If every attempt takes approximately the same time, an equivalent estimate is: total attempted minutes = number of initial builds × minutes per attempt × (1 + average additional retries per initial build).

A retry is an **additional attempt**, not the original attempt. If 100 builds each need one retry, count 200 attempts. If a workflow only reruns a failed job, count only the actual rerun minutes rather than charging for a full workflow again.

For different runner shapes or operating systems, calculate each SKU separately. If a plan provides a monetary credit instead of minutes, subtract the eligible credit from the applicable compute charges, not from the raw minutes. Don't subtract both minutes and their equivalent dollar value.

GitHub describes its [billing rules](https://docs.github.com/en/billing/concepts/product-billing/github-actions) and [runner prices](https://docs.github.com/en/billing/reference/actions-runner-pricing) in separate references. Use the billing rules that apply to your account and date.

## How do you calculate cost per successful build with real numbers?

**For 1,000 initial builds, 100 additional retries, and 12 billable minutes per attempt, total usage is 13,200 minutes. With 3,000 eligible included minutes and a $0.006 per-minute rate, paid compute costs $61.20. If all 1,000 builds eventually succeed, compute costs about $0.0612 per successful build.**

Here is the full monthly example. The allowance and workload are illustrative, not a statement that every GitHub plan includes 3,000 minutes.

| Input or calculation | Value |
| --- | ---: |
| Initial builds | 1,000 |
| Additional retries | 100 |
| Total attempts | 1,100 |
| Billable minutes per attempt | 12 |
| Total attempted minutes | 13,200 |
| Eligible included minutes | 3,000 |
| Paid minutes | 10,200 |
| Per-minute rate | $0.006 |
| Paid runner compute | $61.20 |
| Successful builds | 1,000 |
| Compute cost per successful build | $0.0612 |
| Illustrative allocated plan cost | $20.00 |
| Illustrative storage and cache costs | $5.00 |
| Total attributable monthly cost | $86.20 |
| Fully loaded cost per successful build | $0.0862 |

GitHub's published pricing reference lists $0.006 per minute for the standard Linux 2-core x64 runner's paid usage. The plan allocation, cache fee, retry count and duration above are assumptions. They must be replaced with actual invoice and workload data.

### What if some builds never succeed?

If 50 of the 1,000 initial builds ultimately fail, the successful-build denominator becomes 950. Assuming total attributable cost remains $86.20, the cost per successful build rises to $86.20 ÷ 950 = **$0.0907**, rounded to four decimal places.

Do not remove failed-run charges from the numerator. They are part of the cost of delivering working builds.

### What if retries are shorter than the original job?

Suppose initial attempts take 12 minutes and the 100 retries take only 4 minutes each. Usage becomes 12,400 minutes instead of 13,200. After the same illustrative 3,000-minute allowance, the compute charge becomes 9,400 × $0.006 = **$56.40**.

Measure actual retry durations rather than assuming all retries are full-length builds.

## When is a faster or cheaper runner actually worth switching to?

**A faster runner reduces compute cost only when its higher or lower per-minute rate, multiplied by actual execution time and retry usage, produces a smaller bill. Included usage and fixed fees can reverse the result. Compare total monthly cost per successful build before deciding whether a migration pays off.**

The following two configurations are hypothetical, not named-provider benchmark results. Both deliver the same 1,000 successful builds.

| Monthly input | Configuration A | Configuration B |
| --- | ---: | ---: |
| Initial builds | 1,000 | 1,000 |
| Additional retries | 100 | 50 |
| Billable minutes per attempt | 12 | 8 |
| Total attempted minutes | 13,200 | 8,400 |
| Included minutes | 3,000 | 1,000 |
| Paid minutes | 10,200 | 7,400 |
| Rate per paid minute | $0.006 | $0.004 |
| Paid compute | $61.20 | $29.60 |
| Allocated subscription | $20.00 | $49.00 |
| Cache and storage | $5.00 | $12.00 |
| Total monthly cost | $86.20 | $90.60 |
| Cost per successful build | $0.0862 | $0.0906 |

Configuration B saves $31.60 in paid compute, but its higher subscription and storage fees make it $4.40 more expensive overall. Its shorter runtime could still justify the premium for a team whose engineers wait on builds. Keep that productivity benefit separate from invoice savings.

### Break-even runtime for a larger runner

When allowances and other charges are identical or excluded, compute-only break-even occurs when:

**New runtime ÷ old runtime = old rate ÷ new rate.**

If a job runs for 12 minutes at $0.006 per minute and a larger runner costs $0.012 per minute, the larger runner must finish in 6 minutes to tie the compute cost. At 5 minutes it costs $0.060 instead of $0.072; at 8 minutes it costs $0.096.

This rule assumes identical retry rates and no additional fees. It does not apply unchanged to tiered billing or materially different cache behavior.

## How do included minutes, parallel jobs and billing rounding affect cost?

**Included usage reduces only eligible compute charges, while parallel jobs consume their own runner time even if they finish sooner in wall-clock time. Billing increments can also increase charges for short jobs. Model each runner type and job separately, then reconcile the calculated usage with the provider invoice.**

GitHub documents job-level rounding to whole minutes for applicable hosted runner billing. A different provider may use a different billing increment. Use the relevant [runner pricing reference](https://docs.github.com/en/billing/reference/actions-runner-pricing) and the account's metered usage rather than assuming all platforms bill seconds in the same way.

| Workflow design | Elapsed time, ignoring overhead | Combined job minutes |
| --- | ---: | ---: |
| One job taking 20 minutes | 20 min | 20 min |
| Four parallel jobs taking 5 minutes each | 5 min | 20 min |
| Four parallel jobs taking 7 minutes each, including repeated setup | 7 min | 28 min |

At a hypothetical uniform $0.006/minute, the first two configurations each consume $0.12 in compute before allowances, while the third consumes $0.168. Parallelism saves waiting time, but repeating setup may increase the bill.

Short jobs also need attention. If ten jobs each take 10 seconds and are individually rounded to a full minute, their billed duration is ten minutes, not 100 seconds. The exact billing increment is provider-specific.

Treat monthly included compute as a shared resource. If other repositories consume it first, the allowance available to the workflow being evaluated may be lower than expected. For mixed-SKU plans, use the actual eligible credit or rate multiplier.

## How does caching change the cost of a GitHub Actions build?

**Caching lowers cost when the runner time avoided by reusing dependencies or Docker layers is worth more than cache retrieval, saving and storage charges. A cache hit alone does not establish savings. Measure restore and save times, compare them with rebuilding from scratch, and include any persistent storage or remote builder fees.**

### Dependency cache break-even

Assume a dependency install takes 4 minutes without caching. A warm cache takes 45 seconds to restore and another 15 seconds to process, avoiding 3 minutes of work per hit. A cold attempt takes 4 minutes plus 1 minute to save the new cache.

At a hypothetical $0.006 per minute and 1,000 executions, with 800 hits and 200 misses:

| Cache effect | Minutes |
| --- | ---: |
| Uncached installation total | 4,000 |
| Cached hit time (800 × 1 min) | 800 |
| Cached miss time (200 × 5 min) | 1,000 |
| Total cached workflow time for this step | 1,800 |
| Minutes saved | 2,200 |
| Gross compute savings | $13.20 |

If storage and cache operation charges add $8, net savings are $5.20. If they add $20, this cache configuration costs $6.80 more than clean installation. This calculation assumes all saved minutes would otherwise be billed, and ignores billing rounding differences.

An Actions cache is not the same as a Docker layer cache. With Docker, a remote BuildKit builder can consume its own compute minutes while the runner waits. If both services are billed, include both. A persistent builder can avoid some cache export and import work, but retention and isolation policies can affect how often it actually helps.

See [Docker's cache backend reference](https://docs.docker.com/build/cache/backends/) and [GitHub Actions cache backend guide](https://docs.docker.com/build/cache/backends/gha/) for implementation differences.

Measure cold cache, warm cache, dependency changes and cache eviction. A high hit rate on a single branch is not enough to estimate costs across all repositories.

## How do five runner providers affect the cost calculation?

**GitHub, Blacksmith, Depot, Monk CI and WarpBuild all require different billing inputs. Rather than ranking them by advertised speed, compare paid minutes, included usage, storage, builder charges and optional features on the same workload. Each has a cost or operational limitation that can change the final result.**

| Provider | Cost factor to model | Genuine weakness or trade-off |
| --- | --- | --- |
| [GitHub-hosted runners](https://docs.github.com/en/billing/reference/actions-runner-pricing) | SKU rates, eligible included compute, per-job rounding | Larger runners and repetitive cold setup can increase cost; native convenience does not guarantee the lowest bill. |
| [Blacksmith](https://www.blacksmith.sh/pricing) | Compute rate, applicable included usage and persistent storage | Cache-dependent savings can disappoint on short or rarely repeated jobs; storage adds another cost variable. |
| [Depot](https://depot.dev/pricing) | Runner usage, subscription and remote builder minutes | Remote container builds can introduce overlapping compute charges and image transfer overhead. |
| [Monk CI](https://monkci.com/pricing) | Runner-size multipliers, plan allowances, cache and AI credits | Additional AI usage and plan fees can reduce compute savings, especially for small teams with limited usage; verify platform and architecture fit. |
| [WarpBuild](https://www.warpbuild.com/pricing) | Runner size, cache operations, persistent storage and snapshots | Separate usage meters and optional infrastructure features make budgeting more complex. |

Monk CI's public pricing page lists an additional-minute rate starting at $0.004 for a 2-vCPU Linux runner. This is an add-on rate, not an all-inclusive subscription cost. GitHub lists paid standard Linux 2-core x64 usage at $0.006 per minute. Neither figure establishes which service is cheaper for a given team.

For all five, record the plan, eligible credits, exact runner shape, billing increment and all paid add-ons from current pricing terms. Treat an unconfirmed fee as unknown, not zero.

## How does CI security affect the real cost of a runner?

**Security changes CI cost through isolation, access controls, private networking, audit requirements and the potential expense of compromised jobs or credentials. A cheaper runner is not economical if it creates unacceptable incident risk. Compare security controls alongside actual infrastructure charges, and never treat weaker isolation as an automatic cost-saving opportunity.**

| Security control | Cost or operational consequence |
| --- | --- |
| Fresh job environments | Setup time may increase, but persistent contamination risk is reduced. |
| Cache separation by trust level | May reduce hit rates and increase storage; prevents unsafe cross-boundary reuse. |
| Least-privilege credentials | Requires setup and maintenance, but limits the consequences of compromised jobs. |
| Private networking | May introduce dedicated connectivity or data-transfer charges. |
| Audit logs and retention | May require additional storage or higher-tier features. |
| Human review of AI-generated fixes | Adds review time but can prevent unsafe or incorrect automated changes. |

GitHub's [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) explains the risks associated with untrusted code, secrets and self-hosted runner environments. The workload and trust model should determine the required controls before cost optimization begins.

Avoid speculative dollar estimates of breach risk. Instead, identify required controls, obtain vendor evidence and budget for the work needed to satisfy them. No provider should be considered a passing option until it meets those requirements.

## How can you measure cost per build before changing providers?

**Run the same workflow on comparable runner configurations using a fixed commit, architecture, toolchain and cache condition. Record billed execution time, retries, successful completions, cache and builder usage, and plan allocations. Compare median and slower-tail completion times alongside actual cost per successful build, not only the fastest recorded run.**

Use the existing runner as a control and pilot one or two candidates. Keep the test environment as consistent as possible.

1. Select representative test, compilation and Docker workflows.
2. Record the runner SKU, billing increment, and available allowance.
3. Measure initial attempts and retries separately.
4. Test cold and warm cache states and a dependency change.
5. Track billed job minutes separately from queue and elapsed time.
6. Include storage, remote builder usage and optional AI charges.
7. Reconcile estimates with the usage dashboard or invoice.

A spreadsheet can use these columns: provider, workflow, runner SKU, initial billable minutes, retry billable minutes, eligible credit, compute charge, allocated fixed charges, cache and storage, remote builder, other charges, and successful builds.

A monthly report should show both marginal compute cost and fully allocated cost. For a provider used by many repositories, allocate fixed fees consistently, for example in proportion to paid or total runner usage. Document the method so it is comparable across billing periods.

The operational metric to track beside cost is time to a validated result. A faster failure followed by three retries is not necessarily a better developer experience. See the related [GitHub Actions failure debugging guide](../debug-github-actions-failures-debug-logging-ssh-and-ai-tools/) for diagnosis and retry reduction.

## Frequently asked questions about GitHub Actions build costs

**GitHub Actions build costs depend on paid execution minutes, plan entitlements, workload duration, retries and optional infrastructure. The most useful comparison is cost per successful build, measured over the same time period and with equivalent workloads. These questions address common mistakes in calculating the cost of individual jobs and workflows.**

### Is cost per build the same as cost per runner minute?

No. A runner minute is a billing unit; cost per build includes the time consumed by all relevant job attempts, plus applicable fees. A cheaper minute does not necessarily produce a cheaper build.

### Do failed GitHub Actions jobs cost money?

Failed and rerun jobs can consume billable runner time. Whether there is an additional cash charge depends on allowances, repository eligibility and the selected billing model. Count the actual usage rather than assuming failures are free.

### How much does a 10-minute GitHub Actions build cost?

At $0.006 per minute, a single job using exactly ten billed minutes costs $0.06 in gross compute before credits or other charges. A workflow with multiple parallel jobs or retries can cost more.

### Can switching to a managed runner reduce the bill?

Yes, if lower rates, shorter runtime or fewer retries outweigh the new plan, cache and storage charges. Compare against current native GitHub costs after eligible included usage.

### Is Monk CI cheaper than Blacksmith or Depot?

There is no universal answer. Their pricing structures and optional features differ. Use the same measured workload, plan terms and cost-per-successful-build formula to compare them. The related [Depot, Blacksmith and Monk CI comparison](../depot-vs-blacksmith-vs-monk-ci-price-cache-and-docker-builds/) covers their different build architectures.

### Should I count engineering time as part of build cost?

Track it separately from the infrastructure invoice. Faster feedback can have business value, but a shorter elapsed build does not automatically translate into equal recovered productive time.

## Final takeaway

**The right runner is the one that delivers a reliable build at an acceptable fully loaded cost, not simply the lowest advertised price per minute. Count retries, deduct eligible included usage, include storage and additional services, and divide by successful builds. Apply the same security requirements to every candidate.**

Start with a month of actual CI usage, model a candidate's pricing, then run a small pilot. If a migration lowers cost without weakening security or reliability, expand it. If it only reduces one billing line while increasing total cost, reconsider the investment.

