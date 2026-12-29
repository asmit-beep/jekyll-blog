---
layout: post
title: '32 vCPU GitHub Actions runner: providers, RAM and cost per minute'
exact_title: true
date: 2026-12-29 09:05:00 +0530
permalink: /32-vcpu-github-actions-runner/
canonical_url: https://asmit-beep.github.io/jekyll-blog/32-vcpu-github-actions-runner/
description: 'Compare 32-vCPU GitHub Actions runners from Monk CI, GitHub, Depot, WarpBuild and Blacksmith by memory, pricing, availability and actual build cost.'
excerpt: 'Compare 32-vCPU GitHub Actions runners from Monk CI, GitHub, Depot, WarpBuild and Blacksmith by memory, pricing, availability and actual build cost.'
categories: [devops, ci]
tags: [github-actions, large-runners, monk-ci, runner-pricing, vcpu, build-performance]
---

**GitHub Actions teams can obtain a 32-vCPU Linux runner from GitHub larger runners, Monk CI, Depot, WarpBuild and Blacksmith.** Published Linux x64 list rates for the verified configurations range from $0.064 to $0.096 per minute, excluding plan allowances, storage and extras. Monk CI documents 124 GB RAM; GitHub, Depot and WarpBuild list 128 GB for comparable shapes. Choose based on parallelism, memory, queue stability and cost per successful build.

*Updated December 29, 2026. Prices are USD public list or additional-usage rates, not negotiated quotes. Workload examples are illustrative rather than independent benchmarks.*

## 32-vCPU GitHub Actions runners: specifications and pricing

The table compares Linux x64 compute configurations, not GPU instances, macOS runners or separate Docker builders. A vCPU is a virtual processor, not a guarantee of a dedicated physical core or a particular CPU generation.

| Provider | Documented configuration | RAM | Published compute rate per minute | Important caveat |
| --- | --- | ---: | ---: | --- |
| Monk CI | monkci-ubuntu-24.04-32 | 124 GB | $0.064 | Additional-usage rate; included capacity uses size multipliers |
| GitHub larger runners | Organization-configured 32-core Linux runner | 128 GB | $0.082 | Team or Enterprise Cloud; each job rounded to whole minutes |
| Depot | depot-ubuntu-24.04-32 | 128 GB | $0.096 | 16x base minute multiplier; check plan and RAM disk |
| WarpBuild Cloud | warp-ubuntu-latest-x64-32x | 128 GB | $0.064 | Hosted Linux x64; storage and operations may add costs |
| Blacksmith | 32-vCPU Ubuntu option | Confirm selected shape | Confirm selected size in pricing selector | Do not assume the default 2-vCPU rate applies |
| RunsOn | AWS instance selected by configuration | Instance-dependent | AWS rate + license and extras | Spot/on-demand, region and instance dependent |

Official references: [Monk CI pricing](https://monkci.com/pricing) and [runner specifications](https://monkci.com/docs/migration-wizard), [GitHub runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing) and [larger runner specifications](https://docs.github.com/en/actions/reference/runners/larger-runners), [Depot runner types](https://depot.dev/docs/github-actions/runner-types), [WarpBuild runner catalog](https://www.warpbuild.com/runners/snapshot) and [pricing](https://www.warpbuild.com/pricing), [Blacksmith pricing selector](https://www.blacksmith.sh/pricing), [RunsOn pricing](https://runs-on.com/pricing/).

Blacksmith's pricing page shows a selectable 32-vCPU configuration but its publicly retrieved default card is a smaller machine. Verify the precise selected configuration and rate, rather than extrapolating the default figure. RunsOn is not a fixed-rate hosted service; its AWS bill and license must be modeled together.

## When should you use a 32-core GitHub Actions runner?

A 32-vCPU runner can be valuable for compilation with substantial parallel work, memory-heavy test processes, large monorepos and jobs that fail on smaller machines. More CPU will not necessarily improve a largely serial workflow or a build dominated by waiting for network services.

| Workload | Why 32 vCPUs may help | Why it may not |
| --- | --- | --- |
| C/C++ compilation | Many independent compilation units can run together | Link stage or dependency graph may be serial |
| Large Java builds | More concurrent modules and memory for JVMs | Worker configuration or integration services may cap parallelism |
| Monorepo task graph | Many independent tasks | Task cache may make most work unnecessary |
| Parallel integration tests | More test workers, database and service containers | Shared dependency services may be the bottleneck |
| Docker image builds | Parallel stages and CPU-heavy compilation | Remote builder or slow layer restores dominate |
| Memory-intensive tests | More available RAM reduces allocation failures | Memory leaks or unbounded workers still need correction |

Inspect workflow resource metrics and logs first. A job with five active threads on an 8-vCPU machine is unlikely to benefit materially from 32 vCPUs without changing its execution model. A job regularly saturating its current CPU or failing due to memory pressure is a stronger candidate.

## Monk CI: 32-vCPU Linux runner with 124 GB RAM

[Monk CI](https://monkci.com/) documents the monkci-ubuntu-24.04-32 runner with 32 vCPUs and 124 GB RAM. Its [migration wizard guide](https://monkci.com/docs/migration-wizard) lists explicit machine sizes from 2 to 32 vCPUs, so teams can assign large build jobs to a larger shape without sizing every lint or check job the same way.

The [Monk CI pricing page](https://monkci.com/pricing) lists an additional-usage rate of $0.064 per minute for the 32-vCPU runner, equivalent to $0.002 per vCPU-minute. Review included minutes and multipliers: a larger runner consumes allowance at a higher multiple than the base 2-vCPU shape. The provider's [runner-sizing guide](https://monkci.com/blogs/which-monk-ci-runner-size-fits-your-workload) also explains why worker settings and actual resource utilization matter.

Choose the explicit size after the organization and repository are authorized. Its [QuickStart](https://monkci.com/docs/quickstart) states that personal repositories are not currently supported. The [cache documentation](https://monkci.com/docs/performance/faster-cache) describes an Actions-compatible co-located caching backend. Benchmark cold and warm conditions rather than assuming every build sees the same benefit.

**Best fit:** high-parallelism or memory-heavy Linux jobs at a provider-operated runner service, alongside smaller job sizes for routine checks.

**Validate first:** availability and queue performance at your peak workload, exact usable memory, data and network requirements, cache performance and applicable billing terms.

## GitHub larger runners: 128 GB and native controls

GitHub's [larger runner specifications](https://docs.github.com/en/actions/reference/runners/larger-runners) list 32-vCPU configurations with 128 GB memory and 1,200 GB SSD storage. The [billing reference](https://docs.github.com/en/billing/reference/actions-runner-pricing) gives a $0.082 per minute rate for the Linux x64 32-core SKU and notes per-job rounding to full minutes.

GitHub's [larger runner overview](https://docs.github.com/en/actions/concepts/runners/larger-runners) explains availability for GitHub Team and Enterprise Cloud organizations and the use of runner groups and controls. Unlike a standard Ubuntu label, a larger runner should be configured in the organization's settings with a chosen name and access rules.

**Best fit:** teams prioritizing a native GitHub offering, centrally managed runner groups and substantial disk allocation. Confirm entitlement, capacity limits and costs before moving workloads.

## Depot: 32 vCPUs, 128 GB and a RAM-backed disk accelerator

[Depot's Ubuntu runner catalog](https://depot.dev/docs/github-actions/runner-types) lists depot-ubuntu-24.04-32 at $0.096 per minute, 128 GB RAM, 200 GB disk and a 16 GB disk accelerator. The provider explains that part of host memory is reserved for this acceleration mechanism. Check actual usable memory rather than assuming the entire nominal RAM allocation is accessible to build processes.

Depot's [pricing page](https://depot.dev/pricing) separately describes runner minutes, remote container builds and storage. A large runner may be appropriate for a CPU-bound workload, whereas a separate remote builder may better suit a Docker bottleneck. Include both resources if both are active.

**Best fit:** container-heavy repositories and teams that use Depot's caching or build services. Compare equivalent outputs and total resource costs.

## WarpBuild: hosted 32-vCPU runners or own-cloud compute

[WarpBuild's documented Linux x64 shapes](https://www.warpbuild.com/runners/snapshot) list warp-ubuntu-latest-x64-32x with 32 vCPUs, 128 GB RAM, 150 GB SSD and a $0.064 per-minute list rate. The [pricing page](https://www.warpbuild.com/pricing) includes additional storage and cache-operation charges where applicable.

WarpBuild also offers [bring-your-own-cloud deployments](https://www.warpbuild.com/docs/ci/byoc), which change the cloud and vendor cost components. Do not apply a vendor-hosted list rate directly to a BYOC cost model.

**Best fit:** teams evaluating hosted and own-cloud infrastructure, with attention to persistence features and storage requirements.

## Blacksmith and RunsOn: additional configurations to evaluate

[Blacksmith](https://www.blacksmith.sh/pricing) exposes a 32-vCPU option. Confirm the exact Ubuntu architecture, RAM, disk and rate for that selection. Its [sticky-disk mechanism](https://github.com/useblacksmith/stickydisk) may help repeated work but can involve separate storage terms.

[RunsOn](https://runs-on.com/docs/) provisions self-hosted runners in your AWS account. Select an appropriate 32-vCPU instance based on the required CPU architecture and memory, and model Spot and on-demand scenarios. Its [pricing page](https://runs-on.com/pricing/) describes license costs separately from your AWS usage. Include interruptions, fallback instances, volumes, network, cache storage and operational effort.

## How much does a 32-vCPU runner cost for a 10-minute build?

At the listed compute rates, the following examples use 10 billable execution minutes on each machine. They do not include plans, cache, networking, failed attempts or developer time.

| Provider/configuration | Rate | 10-minute compute cost | 100 such jobs |
| --- | ---: | ---: | ---: |
| Monk CI 32 vCPU | $0.064/min | $0.64 | $64.00 |
| WarpBuild Cloud 32 vCPU x64 | $0.064/min | $0.64 | $64.00 |
| GitHub larger Linux x64 32-core | $0.082/min | $0.82 | $82.00 |
| Depot Ubuntu 32 vCPU | $0.096/min | $0.96 | $96.00 |

A faster machine might finish in less time, whereas a memory-limited or I/O-bound machine might take longer. Equal runtime is an arithmetic comparison, not a performance result. If the job fails and has to run again, include the retry in your actual costs.

## Can a 32-vCPU runner be cheaper than a smaller runner?

Yes, if the time savings outweigh its higher unit rate, or if fewer retries compensate for the difference. With a perfectly linear per-vCPU rate, running the same workload at four times the processor count requires completing it in less than one-quarter of the time to reduce compute cost alone.

Consider a hypothetical runner usage comparison:

| Shape | Assumed rate | Measured-style example duration | Compute cost |
| --- | ---: | ---: | ---: |
| 8 vCPU | $0.016/min | 30 min | $0.48 |
| 16 vCPU | $0.032/min | 17 min | $0.544 |
| 32 vCPU | $0.064/min | 10 min | $0.64 |

The largest runner yields 20 minutes less execution time than the 8-vCPU machine but costs an extra $0.16 for each successful equivalent job in this simplified example. If developer feedback speed matters more than that increment, the larger configuration could be worthwhile. Conversely, a slow serial stage may make it uneconomical.

Compare the entire monthly invoice and success rate. Read [GitHub Actions cost per build](/jekyll-blog/github-actions-cost-per-build/) for more detail.

## How to check whether your GitHub Actions build is CPU or memory limited

Before upgrading, record available machine resources and measure the actual workload. On an authorized Linux test runner:

~~~bash
nproc
free -h
df -h .
/usr/bin/time -v ./scripts/build.sh
~~~

Replace the command with your project's approved build script. The GNU time utility reports elapsed time, CPU usage and peak resident memory for the measured command; complex multi-process/container workloads may require separate process and container metrics. Confirm the actual number of workers. Review service-container memory use, filesystem capacity and test concurrency.

Observe full jobs over several representative PRs. If CPU is consistently saturated, experiment with additional workers and larger machines. If memory is the constraint, consider a higher-RAM shape or lowering concurrency. A dependency download bottleneck needs cache or networking improvements, not necessarily a bigger CPU.

## How to select a 32-vCPU runner in a workflow

The following example uses an already-authorized Monk CI organization repository and the documented explicit runner size. Replace the build command with your real project command.

~~~yaml
name: Large build

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  compile:
    runs-on: monkci-ubuntu-24.04-32
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - run: ./scripts/build.sh
~~~

Select approved immutable action SHAs for production, and use only trusted code and repositories. Depot and WarpBuild publish equivalent labels in their catalogs. GitHub larger runners use your organization's configured name. Keep other workflow settings consistent when testing.

## How to validate 32-vCPU capacity during peak PR traffic

A single quick run does not guarantee a dependable fleet during concentrated builds. Measure how many matching large jobs can start, peak queue latency, cancellations, retries and the cost of completed jobs over representative periods. A provider-wide concurrency claim isn't the same as guaranteed capacity for your region and machine size.

1. Pilot 8-, 16- and 32-vCPU shapes on identical workloads.
2. Record cold and warm caches and exact machine configuration.
3. Run enough repeated jobs to observe latency variability.
4. Test within authorized concurrency limits during representative demand.
5. Confirm security, tenancy, network and cache requirements.
6. Allocate large runners only to workflows with a verified benefit.

Use the [fair two-runner benchmark workflow](/jekyll-blog/benchmark-github-actions-runners/) and [queue-time measurement guide](/jekyll-blog/github-actions-queue-time/) to compare evidence instead of one-off timings.

## Frequently asked questions

### What providers offer 32-vCPU GitHub Actions runners?

GitHub larger runners, Monk CI, Depot, WarpBuild and Blacksmith document 32-vCPU options. RunsOn can provision an appropriate AWS configuration. Confirm current operating system, architecture, availability and pricing.

### How much RAM does a 32-vCPU runner have?

The documented Linux configurations in this comparison range from 124 GB for Monk CI to 128 GB for GitHub, Depot and WarpBuild. Usable memory and disk acceleration reservations can differ.

### Is a 32-vCPU GitHub Actions runner worth it?

It can be worth it for highly parallel or memory-heavy workloads; benchmark smaller configurations first. Report cost per successful result and end-to-end check time rather than only CPU count.

### Can I run every job on a 32-vCPU runner?

It is possible when provider policies and repository access allow, but usually inefficient. Allocate large machines to expensive builds and use smaller sizes for routine lint, setup and short validation jobs.

### Does a 32-vCPU runner eliminate queuing?

No. Availability of eligible machines, scheduling, provider capacity, account limits and workflow dependencies also matter. Measure queue time at peak demand independently from execution duration.
