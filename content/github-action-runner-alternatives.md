---
title: GitHub Action Runner Alternatives
subtitle: "Cheaper hosted 3rd party solutions"
tags: ["GitHub Action Runner"]
ss: preview/gh_action_runner_alt.jpg
aliases:
  - /gh_action_runner_alt/
---

_Last Updated: Dec 11th 2026_

A while ago, I wrote about my attempt and reasoning behind [managing my own fleet of self-hosted GitHub Action Runners](/blog/2025-04-25-self-hosted-github-runners/). I've since learnt that there are quite a few hosted alternative runners that are both faster and cheaper than GitHub's default runners. This article is just a quick summary of what I've found.

## Hosted Runners

These are essentially "full service" GitHub Action Runners. You don't have to do anything else except to create an account, setup billing, then change the `runs-on` label in your GitHub Action YAML file. It's easy to adopt but you're still essentially running on servers that are managed by the service providers. If you prefer to bring your own cloud services (AWS, Azure etc.), check out the [BYOC section below](#bring-your-own-cloud-byoc)!

### Linux Runners Comparison

| Provider | Free Tier | Paid Pricing (2vCPU, 8GB) | Performance | Special Features |
|----------|-----------|----------------------|-------------|------------------|
| [Avrea](https://avrea.com/) | 3,000 minutes/month ($12 credit) | $0.004/min | 2x faster builds, 10x with cache hits | Bare-metal AMD EPYC, SSH access |
| [Bitrise](https://bitrise.io/) | 14-day trial | $15/month for 2,400 minutes, then $0.00625/min via higher tiers | None claimed | Mobile CI focused |
| [Blacksmith](https://www.blacksmith.sh/) | 3,000 minutes/month | $0.004/min | 2x faster builds, 4x faster cache | Unlimited concurrency, gaming CPUs |
| [BuildPulse](https://buildpulse.io/products/runners) | 3,000 minutes/month, no card | $0.004/min | 2x faster | Also runs CircleCI and Semaphore jobs, 250GB cache and shared egress IPs included |
| [CRACI](https://craci.com/) | €10 one-time credit, no card | €0.004/min (~$0.0046)\*\* | 2x faster | Per-job VM, build-time SBOMs, egress policy, EU data, ARM64 at same price |
| [Depot](http://depot.dev/) | 7-day trial | $20 for 2,000 minutes, then $0.006/min | Up to 3x faster, 10x faster cache | Docker-focused |
| GitHub | 2,000 minutes/month | $0.006/min | Baseline | Official support |
| [InstaBox](https://instabox.sh/docs/use-cases/ci) | Free tier (1 concurrent 4vCPU, 8GB job) | $20/month ($20 credit), then $0.00057/min\*\*\* | None claimed | Per-job Firecracker microVM, per-second billing, snapshot warm starts |
| [Namespace](https://namespace.so/) | 30-day trial | $0.004/min | 2x-10x faster | 250GB storage, SSH access |
| [RunJob](https://runjob.eu/) | 400 vCPU-minutes/month, 800 GB-minutes/month | €0.00002/vCPU second + €0.000001/GB second | 2x faster | Fine grained per vCPU per GB RAM usage billing |
| [Sengi](https://sengi.run/) | 3,000 credits/month, no card (3,000 Basic or 1,000 Premium minutes) | $0.001/min (Basic) | Basic: none claimed; Premium ($0.003/min) ~2x faster | Premium tier on Ryzen 9 7950X3D, caches included |
| [Skipbox](https://skipbox.dev/) | One-time trial: 7 days or 3,000 minutes, no card | $39/month flat (4vCPU, 16GB), unlimited minutes | Docker layers and package caches kept between jobs | Dedicated VM per account, fork PRs on a fresh VM |
| [Tenki](https://tenki.cloud/) | $100 one-time credit | $0.008/min\* | 30% faster | Bundled AI Code Reviewer service |
| [Ubicloud](https://www.ubicloud.com/) | ~1,250 minutes/month ($2.50 credit) | $0.002/min (Premium) | 2x faster | Open source, Hetzner hardware |
| [WarpBuild](https://www.warpbuild.com/) | ❌ None | $0.004/min | 2x faster | Unlimited concurrency |

_\* Tenki's 2vCPU runner only comes with 4GB RAM, so this is the price of their 4vCPU, 8GB runner._

_\*\* CRACI's 2vCPU runner comes with 6GB RAM (3GB per vCPU), so there's no 2vCPU, 8GB option._

_\*\*\* InstaBox's 8GB runner is `instabox-medium` (4vCPU, 8GB) at $0.034/hr ($0.00057/min), billed per second._

### macOS Runners Comparison

| Provider | Free tier | Paid Pricing | Hardware | Performance | Special Features |
|----------|-----------|--------------|----------|-------------|------------------|
| [Avrea](https://avrea.com/) | 150 minutes/month ($12 credit) | $0.08/min | M5 Max | 2x faster builds, 10x with cache hits | SSH access, Xcode build caching |
| [Bitrise](https://bitrise.io/) | 14-day trial | $15/month for 500 minutes, then $0.03/min via higher tiers | M4 (5 vCPU, 14GB) | None claimed | Mobile CI focused |
| [Blacksmith](https://www.blacksmith.sh/) | ~98 minutes/month | $0.08/min | M4 Macs | 2x faster builds, 4x faster cache | Unlimited concurrency |
| [Depot](http://depot.dev/) | 7-day trial | $20 for 100 minutes, then $0.08/min | M2 / M4 | Up to 3x faster, 10x faster cache | Docker-focused |
| [GetMac](https://getmac.io/) | 100 minutes/month | ~$0.012/min | M4 Macs | 3x faster builds | SSH/VNC access, 100% renewable energy |
| GitHub | 200 minutes/month | $0.062/min | Intel Mac + M2 Pro XL ($0.102/min) | Baseline | Official support |
| [InstaBox](https://instabox.sh/docs/use-cases/ci) | ❌ None | $20/month ($20 credit), then $0.04/min | Apple Silicon (6 vCPU, 8GB) | None claimed | Per-second billing, no 24h min, Xcode 26.6 + 27.2, ~8s pre-warmed iOS simulators |
| [Namespace](https://namespace.so/) | 30-day trial | $0.09/min | M5 Max (some M4 Pro) | Up to 3x faster | SSH/VNC access |
| [Tenki](https://tenki.cloud/) | $100 one-time credit | $0.12/min\* | M4 Pro | 30% faster | Bundled AI Code Reviewer service |
| [WarpBuild](https://www.warpbuild.com/) | ❌ None | $0.08/min | M4 Pro | 25% faster | Unlimited concurrency |

_\* Tenki prices macOS per vCPU, so this is their 6vCPU, 16GB runner, the closest match to what the others here offer at their listed price._

### Windows Runners Comparison

| Provider | Free tier | Paid Pricing | Performance | Special Features |
|----------|-----------|--------------|----------|-------------|------------------|
| [Avrea](https://avrea.com/) | 1,500 minutes/month ($12 credit) | $0.008/min | 2x faster builds, 10x with cache hits | Bare-metal AMD EPYC, SSH access |
| [Blacksmith](https://www.blacksmith.sh/) | 1,500 minutes/month | $0.008/min | 2x faster builds, 4x faster cache | Unlimited concurrency |
| [Depot](http://depot.dev/) | 7-day trial | $20 for 1,000 minutes, then $0.008/min | Up to 3x faster, 10x faster cache | Docker-focused |
| GitHub | ~1197 minutes/month | $0.01/min | Baseline | Official support |
| [Namespace](https://namespace.so/) | 30-day trial | $100 for 50,000 minutes, then $0.008/min | 2x-10x faster | 250GB storage, SSH/VNC access |
| [WarpBuild](https://www.warpbuild.com/) | ❌ None | $0.016/min\* | 3x faster | Unlimited concurrency |

_\* WarpBuild no longer offers a 2vCPU Windows runner, so this is the price of their smallest one, 4vCPU with 16GB RAM._

## Bring Your Own Cloud (BYOC)

Unlike the full service hosted runners, BYOC is designed for users who are already using an existing cloud service (or have their own bare-metal hosts) would prefer to use that as the action runners instead of using the external party's server.

| Provider | Free Tier | Pricing | Supported Cloud | Supported Images |
|----------|-----------|---------|-----------------|------------------|
| [Actuated](https://actuated.com/) | ❌ None | $150/month for the first server, $125/month per extra server | Any bare-metal hosts and / or VM with nested virtualisation | Linux (x86_64 and Arm), GPU |
| [Cirun](https://cirun.io/) | Free for public repositories | $29/month for 3 private repositories, $79/month for 10 private repositories | All major cloud services and / or on-prem servers | Ubuntu, Windows, macOS, Custom Images |
| [Codemany](https://codemany.com/) | 14 days free trial | $20/month for 2 machines, +$10/month per extra machine | Your own Apple silicon Macs and Linux machines (systemd) | macOS, Linux (optional VM per job) |
| [RunsOn](https://runs-on.com/) | 15 days free trial (free for open source, non-profit and personal non-commercial use) | 300€/year | AWS | Ubuntu, Windows, GPU, Custom Images |
| [Sprinters.sh](https://sprinters.sh/) | Free for public repositories | $0.01/job | AWS | Ubuntu |
| [WarpBuild](https://www.warpbuild.com/) | ❌ None | $0.002/min | AWS, GCP, Azure | Linux, Windows |

## Widget

I built a very basic widget that _tries to_ take into account of the "supposed" faster speed (leading to less action minutes) with each of their rates so you can find out which platform fits you best based on your usage (with GitHub's Action Runner minutes as baseline comparison).

{{< gh_action_runner_widget >}}

_Note (Speed): loosely defined based on acclaimed performance but not verified in any way, shape, or form._

_Note (RunJob): RunJob (formerly listed here as puzl.cloud) has a rather complex calculation that heavily depends on how your job was ran rather than a fix per machine per minutes cost so I'm using best guess estimate (of around $0.0008 - $0.0025). Check out [their pricing page](https://runjob.eu/) for more details._

_Note (Tenki): Tenki prices by vCPU, so the calculator uses their 4vCPU, 8GB runner on Linux and their 6vCPU, 16GB runner on macOS to match the size of the other providers._

_Note (WarpBuild): WarpBuild's smallest Windows runner is 4vCPU, 16GB, so the calculator uses that on Windows._

_Note (CRACI): CRACI's 2vCPU runner only comes with 6GB RAM, and the calculator uses its USD price ($0.0046/min). The €10 one-time credit isn't counted as free minutes._

_Note (Skipbox): Skipbox is not included in the widget as it uses flat monthly pricing ($39/month for plan S with unlimited minutes, 1 concurrent job) instead of per-minute billing. It gets cheaper the more minutes you run, so check out [their pricing page](https://skipbox.dev/pricing) to see where it breaks even for your usage._

_Note (InstaBox): InstaBox's Pro plan ($20/month) includes $20 in usage credit (~35,087 minutes on 4vCPU, 8GB Linux at $0.00057/min, or 500 minutes on 6vCPU, 8GB macOS at $0.04/min), billed per second. Linux also has a free plan (1 concurrent job) not modeled in the calculator._

## Wrap up

Obviously this is a rather simplistic view of the cost comparison (as well as the _speed_ factor being unverified) between different options available in the market. Personally, I opted for Blacksmith for all my linux needs ~~while continue to host my own M4 mac mini at home as the macOS runner (since the electricity cost is still cheaper than any of the above options)~~ moved my macOS runs to use GetMac as I was moving countries and can't self-host reliably.

---

_Note: This was initially released on **Sept 2nd 2025** but has since gained a lot more traffic than I've expected so I decided to try my best in keeping this article upated. (This changelog section details dates whenever I make an edit. Or you could just lookup the commit history of this on GitHub through the "Source" linked at the bottom.)_

## Changelog

Dec 11th 2026
- Updated Depot (7-day trial, $0.006/min Linux overage, up to 3x faster)
- Updated Namespace (30-day trial, macOS now mostly M5 Max)
- Updated Ubicloud to Premium runners ($0.002/min, 2x faster, $2.50 monthly credit)
- Renamed puzl.cloud to RunJob
- Updated Actuated pricing ($150 first server, $125 each extra) and supported images
- Removed macOS from RunsOn (not supported)
- Updated Sengi free tier (3,000 monthly credits now cover Premium too, at 3x the rate)

Nov 29th 2026
- Added BuildPulse to linux runner

Nov 27th 2026
- Updated WarpBuild Windows pricing (2vCPU runner discontinued, now 4vCPU at $0.016/min) and speed to 3x

Nov 21st 2026
- Added CRACI to linux runner

Nov 15th 2026
- Added Bitrise (Build Hub) to linux and macOS runners
- Updated Tenki pricing (now billed per vCPU with a $100 one-time credit)
- Removed Shipfox (now an AI agent workflow platform rather than a GitHub Actions runner)
- Added Avrea to linux, macOS and windows runners
- Added Sengi to linux runner
- Added Codemany to BYOC
- Added Skipbox to linux runner

Apr 25th 2026
- New BYOC section
  - Re-added Sprinters.sh
  - Re-added RunsOn
  - Added Actuated
  - Added Cirun
- Integrate BYOC into the widget
- Added a Windows section under hosted runners

Apr 24th 2026
- Removed BuildJet ([service shutdown 😢](https://buildjet.com/for-github-actions/blog/we-are-shutting-down))
- Removed CarbonRunner ([service shutdown 😢](https://carbonrunner.io/))
- Removed Cirrus Runners ([service shutdown post OpenAI acquisition](https://cirruslabs.org/))
- Added Blacksmith to macOS runner ([newly added](https://www.blacksmith.sh/blog/how-we-shipped-mac-runners-in-3-weeks))
- Added GetMac to macOS runner
- Added Shipfox to linux runner
- Added Tenki to both linux and macOS runner
- Removed Sprinters.sh (will readd later to BYOC section)
- Removed RunsOn (will readd later to BYOC section)

---
