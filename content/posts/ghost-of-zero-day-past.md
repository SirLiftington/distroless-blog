---
title: "The Ghost of Zero-Day Past: Why Santa Isn't the Only One Landing in December"
date: 2026-11-20T12:00:00Z
draft: false
author: "James"
tags: ["devsecops", "appsec", "vulnerabilities", "ai", "threat-intel", "incident-response"]
categories: ["Security Engineering"]
description: "Are LLMs fueling a surge in holiday zero-days, or is it just PagerDuty PTSD? A look at CVE volume, AI acceleration, and why December hurts so much."
---

Every December, right as you’re setting your Slack status to a little Christmas tree and thinking about mince pies, the universe hands you the same unwanted gift: a "drop everything, cancel your PTO" critical vulnerability.

If you’ve worked in DevSecOps or AppSec for more than a couple of years, you probably get a Pavlovian flinch whenever a Java library starts trending on social media in mid-December. Most of us still carry the collective scar tissue from **Log4Shell** landing right before Christmas in 2021. Lately, with LLM coding assistants and AI security tools baked into everyone’s workflows, it feels like the pace of critical bugs isn't just picking up—it's actively gunning for our holiday break.

![DevSecOps team at Christmas](/images/posts/ghost-of-zero-day-past/devsec-xmas.jpg)

On the train into work the other morning, I decided to sanity-check my own gut feeling. My hypothesis was straightforward: **Since mainstream LLM adoption, are we seeing way more CVEs and zero-days, and do they actually cluster around Thanksgiving and Christmas?**

**The short answer:** Your gut is spot-on about the volume and speed, and your PagerDuty PTSD is completely valid. The calendar story, though, is a bit more nuanced than *"hackers wait for Turkey and Carols."*

## 1. The CVE Firehose is Wide Open

If your morning coffee feels incomplete without triaging a wall of Dependabot PRs, you aren’t imagining things. The raw numbers have gone vertical.

According to [CVE Program metrics](https://www.cve.org/About/Metrics), annual published CVEs climbed from **20,161 in 2021** to **48,244 in 2025**. In 2026, we blew past **72,812** before Q4 even kicked off.

```
Annual Published CVEs (CVE Program Metrics)
2021 | ███████░░░░░░░░░░░░░░░░░░  20,161
2022 | █████████░░░░░░░░░░░░░░░░  25,059
2023 | ██████████░░░░░░░░░░░░░░░  28,961
2024 | ██████████████░░░░░░░░░░░  40,077
2025 | █████████████████░░░░░░░░  48,244
2026 | █████████████████████████  72,812+ (Q1–Q3 alone!)

```

Before we assume software engineering is suddenly broken beyond repair, there's an important catch: **more CVEs does not mean the internet is proportionally more on fire.**

A huge chunk of this jump comes down to reporting mechanics—more automated CNAs (CVE Numbering Authorities), broader assignment rules (like the Linux kernel assigning CVEs to almost every upstream bug fix), and an army of researchers running automated scanners. [Brandefense’s 2026 analysis](https://brandefense.io/blog/cve-statistics-2026-why-vulnerability-volume-is-surging) points out that CISA’s Known Exploited Vulnerabilities (KEV) catalog has grown *much* slower than raw CVE totals.

In plain English: the noise is getting louder, even if the actual number of world-ending bugs isn't scaling 1:1.

## 2. Do Zero-Days Actually Spike at Christmas?

Here is where my original hypothesis hit a wall. When you look at monthly publication trends—like [CRACI’s CVE publication data](https://craci.com/resources/CVE-publication-trends)—disclosures don’t magically spike during Thanksgiving or Christmas week. The biggest surges usually land earlier in the year, often around late summer and early autumn right after Black Hat and DEF CON.

What *is* real, however, is the **December Pressure Cooker**.

Enterprise vendors love clearing their backlogs before year-end code freezes. Microsoft’s December 2025 Patch Tuesday, for instance, included an actively exploited Windows Cloud Files zero-day ([CVE-2025-62221](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-62221)) that landed on CISA’s KEV list the very same day ([Krebs on Security](https://krebsonsecurity.com/2025/12/microsoft-patch-tuesday-december-2025-edition/), [BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2025-patch-tuesday-fixes-3-zero-days-57-flaws/)). When a nasty fix lands in mid-December, the remediation window is brutally short before half the engineering org vanishes until January.

## 3. Survivorship Bias and Attacker Math

So if the bug pipeline isn't seasonal, why do we all feel like December is cursed?


*Image idea / prompt: Clean editorial spot illustration of a desk calendar where March through November are calm grey, and December has a glowing red coffee stain and warning icon.*

First, we’re falling right into **survivorship bias** (mixed with a healthy dose of availability heuristic). Think about the vulnerabilities that actually live rent-free in your head. You don't remember the 45 medium-severity CVEs you quietly patched on a rainy Tuesday in March—you merged the PR, grabbed lunch, and moved on.

You *do* remember spending December 11th, 2021, frantically hunting down buried `log4j-core` JAR files inside legacy containers while your family decorated the tree ([CVE-2021-44228](https://www.cve.org/CVERecord?id=CVE-2021-44228) / [CISA Advisory AA21-356A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-356a)). Only the painful, holiday-ruining bugs survive in our long-term memory, tricking us into thinking they happen every winter.

Second, threat actors read calendars too. They don't need a special "Christmas zero-day" to ruin your week; they just sit on an existing exploit until defenders are running on a skeleton crew.

![Skeleton IT Dept.](/images/posts/ghost-of-zero-day-past/skeleton-crew.jpg)


| The Holiday Defender Gap | What the Data Shows | 
| ----- | ----- | 
| **52% of ransomware attacks** | Occur over a weekend or holiday ([Semperis, 2025](https://www.semperis.com/ransomware-holiday-risk-report/)) | 
| **78% of organizations** | Cut SOC staffing by 50% or more during holidays ([Semperis, 2025](https://www.semperis.com/ransomware-holiday-risk-report/)) | 
| **-7 days mean time-to-exploit** | Active exploitation now frequently begins *before* a patch drops ([Mandiant, 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)) | 

[Cybereason’s research](https://www.cybereason.com/blog/holiday-weekend-ransomware-attacks-continue-to-hit-companies-hard) found the exact same pattern: holiday attacks consistently take longer to spot, triage, and contain. Attackers aren't waiting for Santa; they're waiting for your out-of-office auto-reply.

## 4. Where LLMs Actually Fit In

So where does AI come into play? LLMs aren't scheduling zero-days for Christmas Eve, but they have completely changed the **speed and scale** of the vulnerability lifecycle:

* **Faster Bug Hunting:** [Google Threat Intelligence Group (2026)](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era) saw monthly vulnerability disclosures roughly double between January and August 2026, noting that AI is actively changing how researchers and attackers uncover flaws (a trend echoed in [FIRST’s 2026 Mid-Year Forecast](https://www.first.org/newsroom/releases/20260615)).

* **Blink-and-You-Miss-It Weaponization:** Even more worrying than discovery is how fast bugs get weaponized. LLMs make reverse-engineering and *patch diffing*—comparing a vendor's security update against old code to build a working exploit—drastically faster. [VulnCheck’s State of Exploitation 2026](https://www.vulncheck.com/blog/state-of-exploitation-2026) found nearly **29% of 2025 KEVs** were exploited on or before the day the CVE was published.

AI hasn't created a holiday curse; it has shrunk the window between *"patch released"* and *"mass exploitation"* from weeks down to hours.

## What to Do Before Your Train Pulls In

My original hypothesis was half-right in spirit. We really are dealing with a massive surge in vulnerability volume and exploit speed, and AI is right in the middle of it.

The "holiday curse," though, comes down to year-end vendor patch dumps, code freezes, thin on-call rotations, and survivorship bias from a few brutal December fires. If you want to keep your upcoming break intact, a few boring habits go a long way:

1. **Watch out for the "Code Freeze" Trap:** Freezing feature deployments in December is smart, *unless* it accidentally blocks emergency dependency bumps and base-image rebuilds. Make sure your break-glass CI/CD pipelines stay unfrozen.

2. **Filter the Noise with Reachability:** With 70,000+ CVEs a year, chasing every theoretical scanner alert will burn your team out before Thanksgiving. Lean on EPSS (Exploit Prediction Scoring System), CISA KEV filtering, and reachability analysis so you only page people for bugs that are actually callable in production.

3. **Test Your Skeleton Crew Access:** Don't wait until December 22nd to find out who has production registry permissions when your lead platform engineer is off-grid in a cabin.

Stay safe out there, keep your SBOMs clean, and may your December PagerDuty rotation be gloriously boring.

### Sources & Further Reading

* [CVE Program Metrics](https://www.cve.org/About/Metrics)

* [Brandefense: CVE Statistics 2026 — Why Vulnerability Volume is Surging](https://brandefense.io/blog/cve-statistics-2026-why-vulnerability-volume-is-surging)

* [CRACI: CVE Publication Trends](https://craci.com/resources/CVE-publication-trends)

* [Microsoft MSRC: CVE-2025-62221](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-62221) & [Krebs on Security Coverage](https://krebsonsecurity.com/2025/12/microsoft-patch-tuesday-december-2025-edition/)

* [Semperis: 2025 Ransomware Holiday Risk Report](https://www.semperis.com/ransomware-holiday-risk-report/)

* [Cybereason: Holiday & Weekend Ransomware Attacks](https://www.cybereason.com/blog/holiday-weekend-ransomware-attacks-continue-to-hit-companies-hard)

* [Google Threat Intelligence Group: Vulnerability Trends in the AI Era (2026)](https://cloud.google.com/blog/topics/threat-intelligence/vulnerability-discovery-and-exploitation-trends-in-the-ai-era)

* [FIRST: 2026 Mid-Year Vulnerability Forecast](https://www.first.org/newsroom/releases/20260615)

* [Google Cloud / Mandiant: M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)

* [VulnCheck: State of Exploitation 2026](https://www.vulncheck.com/blog/state-of-exploitation-2026)
