# An 8% success rate. But whose failure was it?

In my previous post I shared that, while implementing job execution metrics in Jenkins — an environment with over 500 pipelines and 3,000+ executions per day — I found a success rate of 8%. And that after a continuous improvement effort, that number reached 90%.

The question that came right after, and that this article is about, was a different one:

**Is an 8% success rate a platform problem or a team problem?**

It sounds like a political question. It isn't. It's an engineering question — and the answer completely changes where you invest your effort.

## The problem with the aggregate number

A single success rate that sums up everything is an orphan metric. Nobody owns it. And a metric without an owner has two effects, both bad:

**1. The platform takes the blame for failures that aren't its own.**
A unit test broken by a bad commit lands in the same bucket as an agent that went unavailable. From the outside, both become "Jenkins is unstable." The platform answers for a problem it can't fix.

**2. The failures that *are* the platform's disappear into the statistic.**
When 8% is the number, nobody can see that a slice of it is queue time, a saturated worker, or an expired credential. The real problem hides behind the aggregate.

In other words: the aggregate number manages to both blame you for what isn't yours and hide what is.

## The question that separates the two metrics

The rule of thumb I started using is simple:

> **The platform owns "the pipeline worked as a service."
> The team owns "the code passed."**

If the pipeline ran, got an agent, pulled its dependencies, executed its steps and reached the end with a trustworthy verdict — the platform delivered. That verdict being "failed" because a test broke is the expected output of the service, not a defect in it.

If the pipeline never got an agent, sat 20 minutes in the queue, hit a network timeout or failed on an expired credential — there was nothing the team could do. That failure belongs to the platform.

## What this looks like as actual metrics

With that rule, the aggregate number splits into two dashboards with different owners.

**Platform metrics (owner: platform team)**

- Failure rate by infrastructure cause (agent, network, credentials, disk, provisioning timeout)
- Queue time until the job starts (p50 and p95 — the average lies)
- Agent availability and saturation
- Pipeline feedback time: how long until the developer knows the result
- Flakiness rate: same commit, different results

**Team metrics (owner: squad)**

- Build success rate for that team's own pipelines
- Time with a red main (how long until it's fixed after breaking)
- Execution frequency: a pipeline nobody runs isn't a healthy pipeline, it's a dead one
- Quality gate / test failures

The technical work behind all of this is classifying the cause of failure. Without categorizing the reason — infra, code, flaky, configuration — there's no possible ownership split. And that's where the real effort lives: parsing logs, standardizing exit codes, tagging jobs. Not glamorous, but it's what turns a number into a decision.

## The two anti-patterns I ran into

**Automatic retry as makeup.**
Adding retries everywhere makes the success rate climb without anything actually being fixed. Worse: it moves the cost of the problem from the team to the platform, which now pays in CPU, queue time and feedback delay for a bug that's still there. If you use retries, also measure the *first-attempt* success rate. That's the honest number.

**The platform saying "that's the team's problem" and stopping there.**
Here's the uncomfortable part: even when the failure is in the team's code, **visibility** is the platform's responsibility. If a squad has been failing for three weeks and doesn't know it, that's a platform failure. Splitting ownership isn't splitting blame — it's making it clear who can act on each number, and making sure whoever can act is actually seeing it.

## What changes once you split it

After separating the dashboards, the conversation stops being "Jenkins is bad" and becomes:

- "[XX%] of failures are infra — that's our queue of work"
- "[XX%] are code — and each squad sees its own on its own dashboard"
- "[XX%] are flaky — and that's the queue platform and teams attack together"

Three sentences, three owners, three backlogs. None of that existed while the number was a single one.

## And again: this is a career metric too

The previous article was about metrics as the raw material of your professional story. That point applies here with one extra layer:

**A metric you don't own doesn't become your story — it becomes your excuse.**

If you answer for a number you can't move, you don't have an achievement to tell, you have a justification to give. Clearly defining what's under your control is what later lets you say, with confidence: *this one, I moved.*

## Conclusion

Measuring was the first step. Finding out whose each failure was is the step that made the number actionable.

If you have an aggregate CI/CD health number today, try breaking it into two questions: how much of it can the platform fix on its own, and how much depends on the team? If you can't answer that, the problem isn't the environment — it's the metric.

So: at your company, who owns a pipeline failure?

---

#DevOps #SRE #PlatformEngineering #CI_CD #Career #Jenkins
