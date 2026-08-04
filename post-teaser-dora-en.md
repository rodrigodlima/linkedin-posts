Every manager quotes DORA. Few teams measure DORA.

And almost nobody talks about what I found when I actually did:

**a pipeline failing 92% of the time may not show up in any of the four DORA numbers.**

The nastiest reason is lead time. The common instrumentation looks at the deployment that happened and traces back to the commit — meaning it measures the run that succeeded.

The 9 previous attempts that failed on an unavailable agent, a timeout or a flaky test never enter the count. Queue time, logs read, "rebuild" hit three times: all of it evaporates from the metric.

Survivorship bias. Beautiful lead time, exhausted developer.

And it doesn't stop there:

→ Change failure rate only counts failures AFTER the deploy. A pipeline broken before that doesn't move the number
→ You can have an excellent change failure rate precisely because almost nothing gets through

I wrote an article breaking down all four numbers one by one, why DORA is an outcome and not a diagnosis, which platform metrics work as leading indicators for each, and the three mistakes I've seen in practice (turning DORA into a team target is the most expensive one).

Article link in the comments 👇

If your four numbers are green and developers complain about CI, the developers are right.

#DevOps #SRE #PlatformEngineering #DORA #CI_CD #Career
