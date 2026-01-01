# Coherence

This is an attempt to help understand what’s happening in real systems.

Over time, I kept running into the same situation.

Modern systems produce an enormous amount of data — logs, metrics, alerts, dashboards. Yet when something behaves unexpectedly, the question that comes up almost immediately is not about a particular metric or graph, but something much simpler:

**What is actually happening?**

Despite having more observability than ever, getting to a satisfying answer often feels cognitively hard. The data is there, but turning it into an understanding of *why* something happened takes effort.

## Background

When incidents happen or behavior looks off, people don’t usually reason in charts. They reason in narratives.

They try to reconstruct a story:
- What changed?
- What triggered it?
- How did the effects propagate?
- What still looks risky or broken?

Most tools do a very good job surfacing signals. But most of them stop at visualization. The act of explanation — connecting signals into a coherent account of what is happening — is left almost entirely to the human.

This project started as an attempt to explore what it would look like to treat that explanatory step as a first-class problem, rather than an implicit human responsibility.
