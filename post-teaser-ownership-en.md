Last week I wrote about the 8% success rate I found in our Jenkins — 500+ pipelines, 3,000+ executions per day.

The question that comes next is harder than the number itself:

**Is an 8% success rate a platform problem or a team problem?**

An aggregate success rate is an orphan metric. Nobody owns it. And it manages to do both wrong things at once:

→ The platform takes the blame for a test broken by a bad commit
→ And the failures that really are the platform's (queue time, saturated agents, expired credentials) disappear into the statistic

The rule of thumb I started using:

**The platform owns "the pipeline worked as a service." The team owns "the code passed."**

I wrote an article breaking this down: which metrics sit on each side, the failure-cause classification work that makes the split possible, the two anti-patterns I ran into (automatic retry as makeup is the worst one), and why a metric you don't own doesn't become your story — it becomes your excuse.

Article link in the comments 👇

So: at your company, who owns a pipeline failure?

#DevOps #SRE #PlatformEngineering #CI_CD #Career #Jenkins
