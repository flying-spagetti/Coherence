# COHERENCE

This is an attempt to understand what’s happening in real systems by turning signals into narrative explanations.

Over time, I kept running into the same situation.

Modern systems produce an enormous amount of data — logs, metrics, alerts, dashboards. Yet when something behaves unexpectedly, the question that comes up almost immediately is not about a particular metric or graph, but something much simpler:

**What is actually happening?**

Despite having more observability than ever, getting to a satisfying answer often feels cognitively hard. The data is there, but turning it into an understanding of **why** something happened takes effort and sustained attention.


## Background

When incidents happen or behavior looks off, people don’t usually reason in charts. They reason in narratives.

They try to reconstruct a story:
- What changed?
- What triggered it?
- How did the effects propagate?
- What still looks risky or broken?

Most tools do a very good job surfacing signals. But most of them stop at visualization. The act of explanation — connecting signals into a coherent account of what is happening — is left almost entirely to the human.

This project started as an attempt to explore what it would look like to treat that explanatory step as a first-class problem, rather than an implicit human responsibility.

## Example

Consider the same set of observed signals from a system.
The example below shows how the same set of signals can lead to different, equally plausible explanations depending on the lens used to interpret them.

**Observed signals:**
- A deploy occurred at 14:30
- Request latency increased at 14:32
- Error rates rose shortly after
- Retry volume increased
- Infrastructure metrics remained within normal bounds

On their own, these signals are ambiguous. What they *mean* depends on how the system is being reasoned about.

**Viewed through one lens (application-level):**
> Shortly after a deploy, request latency increased and errors followed. This suggests a change in application behavior that degraded request handling. Rolling back or inspecting the recent change may reduce impact.

**Viewed through another lens (system-level):**
> Increased latency triggered retries, which amplified downstream load. Although infrastructure capacity was not exhausted, retry amplification created intermittent failures. Adjusting retry behavior may stabilize the system.

**Viewed through yet another lens (model-serving / AI systems):**
> The deploy altered request characteristics, increasing per-request processing time. This reduced effective throughput, causing queues to build and retries to spike. The issue may relate to batching behavior or model warmup rather than infrastructure limits.

Each explanation uses the same signals. The difference lies in the questions being asked.

For now, coherence focuses on a single explanatory lens: understanding unexpected request behavior in service-based systems. Other perspectives exist, but this project intentionally starts narrow.