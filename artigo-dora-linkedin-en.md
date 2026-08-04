# DORA in the real world: the four numbers never saw my 8%

Every manager quotes DORA. Few teams actually measure DORA. And almost nobody talks about what happens when you really do measure it, in an environment that isn't the one from the original research.

In the previous posts of this series I shared that I found an 8% success rate in our Jenkins jobs — 500+ pipelines, 3,000+ executions per day — and then wrote about whose failure it is, splitting platform metrics from team metrics.

Here's the part that bothered me: **a pipeline failing 92% of the time may not show up in any of the four DORA numbers.**

It's worth understanding why, because it changes how you use the framework.

## A quick recap of the four

- **Deployment frequency** — how often you ship to production
- **Lead time for changes** — from commit to code running in production
- **Change failure rate** — how many production changes cause degradation
- **Time to restore** — how long until you recover after a failed deployment

Solid framework. The framework isn't the problem. The problem is what it was designed to observe: **the flow of change into production**. Not the health of the machine that carries the change there.

## Why a broken CI stays invisible

**1. Lead time only measures the survivors**

This is the nastiest one. The common way to instrument lead time looks at the deployment that happened and traces back to the commit. In other words: it measures the run that succeeded.

The 9 previous attempts that failed on an unavailable agent, a timeout or a flaky test aren't in the count. The time the developer spent waiting in queue, reading logs and hitting "rebuild" evaporates from the metric. It's survivorship bias: you measure the happy path and conclude the path is happy.

Result: beautiful lead time, exhausted developer.

**2. Change failure rate only counts failures after the deploy**

Change failure rate measures changes that reached production and caused a problem. A pipeline that fails *before* the deploy, by definition, doesn't count. Conceptually that's even correct — the gate did its job. But it means a CI platform falling apart doesn't move that number one millimeter.

You can have an excellent change failure rate precisely because almost nothing manages to get through.

**3. Deployment frequency can move in the wrong direction**

When shipping hurts, teams react rationally: they ship less often, in bigger batches. Frequency drops — but it drops *slowly*, and the explanation becomes "the team is overloaded," not "CI is broken." The symptom shows up far from the cause, and weeks later.

**4. Time to restore only exposes CI at the worst possible moment**

If your rollback depends on the same pipeline that's unstable, platform instability becomes recovery time. Here CI finally shows up in the numbers — during the incident. Too late to be a diagnosis.

## The practical takeaway: DORA is an outcome, not a diagnosis

The four numbers are **lagging indicators**. They tell you the delivery system is good or bad, with a delay, and without pointing at where.

The platform metrics from the previous post are **leading indicators** of those same four:

| Symptom in DORA | Cause that shows up earlier in the platform |
|---|---|
| Lead time climbing | Queue time (p95), agent saturation |
| Deployment frequency dropping | First-attempt success rate |
| Slow recovery | Rollback pipeline execution time |
| Team complaining with no number to back it | Flakiness rate |

DORA answers *how we're doing*. Platform metrics answer *why* and *what to do Monday morning*. Using only the first group gives you a scoreboard without a plan.

## Three mistakes I've seen in practice

**Turning DORA into a team target.**
DORA was born as research to diagnose delivery capability — not as a scoreboard to rank squads. The second "deployment frequency" becomes an OKR, empty deploys appear to make the number. The metric goes up, capability doesn't change. Goodhart collecting his usual toll.

**Comparing against the "elite" benchmark with no context.**
The report's bands come from a huge, heterogeneous population. Comparing a team in a regulated domain, with change windows and formal approvals, against the global median produces frustration, not direction. Compare against yourself three months ago.

**Using averages instead of percentiles.**
An average lead time of 2 hours with a p95 of 3 days describes two different realities, and it's the second one the developer lives in. Always p50 and p95.

## And who owns this?

Here the point from the previous article comes back: **none of the four DORA numbers has a single owner.**

No platform engineer moves deployment frequency alone. No squad moves lead time alone if the CI queue is 20 minutes deep. These are system metrics, and a system doesn't have an owner — it has a chain.

What you can do is honest and enough: the platform owns the leading indicators it controls, teams own theirs, and DORA stays as the shared dashboard that says whether the whole thing is improving. Holding one person accountable for a system-level number is the recipe for a gamed metric.

## Conclusion

DORA is still the best shared vocabulary we have for discussing delivery performance with people who aren't in the terminal. It just isn't a diagnosis.

If you look at your four numbers and they're green while developers complain about CI, the developers are right. Trust them and go measure the layer below.

So — do you actually measure DORA at your company, or just quote it?

---

#DevOps #SRE #PlatformEngineering #DORA #CI_CD #Career
