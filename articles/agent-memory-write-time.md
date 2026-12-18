---
title: "Better Agent Memory Starts Before Retrieval"
authors: ["Bargav Jagatha", "Sudip Roy"]
organization: "Adaption"
date: "2026-08-13"
canonical_url: "https://adaptionlabs.ai/blog/agent-memory-write-time"
---

# Better Agent Memory Starts Before Retrieval

By [Bargav Jagatha](https://www.linkedin.com/in/bargav/) & [Sudip Roy](https://www.linkedin.com/in/sudip-roy-81a23b15/) · Aug 13, 2026 · 4min read

Source: https://adaptionlabs.ai/blog/agent-memory-write-time

> **Executive Summary:** Adaption's write-time agent memory system splits storage into **narrative** (causal context) and **atomic** (exact facts) memories with append-only updates. Across multi-session benchmarks, it outperformed full-history inference on LongMemEval (**90.6% vs. 60.6%**), beat Mem0 OSS across LongMemEval (**90.6 vs. 71.6**), LoCoMo (**88.2 vs. 82.2**), and BEAM (**61.3 vs. 39.7**), and processed **97% fewer tokens** on long conversations with **45% lower mean latency** and **67% lower p95 latency**.

A useful agent remembers across conversations, not just within them. What a user explained last week should still shape the answer it gives today, and that continuity is worth more the longer the relationship runs.

It is also where the cost hides. The simplest way to carry the past forward is to keep resending it, feeding prior turns and prior sessions back to the model so nothing is forgotten. But that history only grows. The tokens spent on a single turn come to track how long the agent has known the user rather than how hard the current question is. Latency and inference cost climb with the length of the relationship, so the users who engage the most, the ones a product most wants to keep, become the most expensive and the slowest to serve.

The tokens also buy less than they appear to. Most of what an agent has seen has nothing to do with the next question, so each turn asks the model to find a shrinking fraction of signal in a growing volume of text. Past a certain length, more context stops improving the answer. You continue paying for every token even as the marginal value of that context falls.

## Why agent memory fails at write time, not retrieval

**Summary:** Retrieval cannot recover information that was never extracted; the highest-leverage optimization in agent memory happens at write time—deciding what gets captured and how it is represented—rather than only improving search at inference time.

The standard response is memory. Distill what matters from each conversation so it carries forward without carrying every token forward. Retrieval is often treated as the central optimization problem: given a large collection of memories, how do you find the right ones at inference time?

We started from a different hypothesis. Perhaps retrieval isn't the primary bottleneck. The bottleneck is what gets written into memory in the first place.

Retrieval can only search memories that exist. If important information is never extracted, no retrieval strategy can recover it later. Conversely, if memory captures the right information up front, retrieval becomes a much simpler problem.

The highest-leverage optimization happens at write time, when information is extracted into memory rather than searched for.

## Narrative vs atomic memory: how to structure agent memory

**Summary:** Adaption writes memory in two complementary forms—**narrative memories** for causal context and reasoning, and **atomic memories** for exact verbatim facts—and uses append-only updates that mark superseded states so history is preserved without overwriting past context.

Not all knowledge should be stored the same way. Some of it is narrative. An account switched from monthly to annual billing after a new VP consolidated its vendors, and the value is in the reasoning, not the switch itself. Some of it is atomic. A renewal date of March 31, a contract worth $240,000, a hard requirement that customer data stay in the EU. Forcing both into a single representation always cost us something: rich summaries lost the precise figures, and bare facts lost the context that made them matter.

So we stopped choosing. Our memory system writes in two forms. Narrative memories preserve causal context, the reasoning behind a decision or a change. Atomic memories preserve exact facts, the kind that has to survive verbatim. Retrieval draws on whichever the question needs.

Memory also has to change without losing its past. Deleting or overwriting an old value discards the context that often explains a later decision, so we default to appending. When something genuinely evolves, a renewal date that slips, the primary contact on an account, a security requirement that tightens, we add the new state and mark what it superseded, so retrieval can favor what is true now while the earlier version stays on record.

We expected to need more structure than that, knowledge graphs included, and found we didn't. With the two representations in place, improving what we wrote mattered more than improving how we searched it.

## Agent memory benchmarks: LongMemEval, LoCoMo, and BEAM

**Summary:** Under identical answering models and harnesses, Adaption's memory system beat Mem0 OSS on LongMemEval (**90.6 vs. 71.6**), LoCoMo (**88.2 vs. 82.2**), and BEAM (**61.3 vs. 39.7**)—while lifting knowledge-update accuracy from **75.6% to 94.9%** and preference retention from **76.7% to 96.7%**, cutting tokens by **97%** on long conversations and **57%** on standard ones.

We evaluated on LongMemEval, LoCoMo, and BEAM, all multi-session benchmarks, against two baselines.

The first is full-history inference: put the whole conversation in the prompt and let the model find what matters. It is the brute-force alternative to memory, and it only runs while the history fits, so we use it as a reference on LongMemEval but not on long conversations like BEAM.

The second is our own evaluation of [Mem0 OSS](https://github.com/mem0ai/mem0), run under the same per-benchmark answering model and evaluation harness as our system. Extraction and judging use the same model throughout, with judge prompts matching Mem0’s. Holding these fixed makes the comparison more attributable to the memory system itself.

Even where it fits, full history is not the ceiling you might expect. On LongMemEval it scored 60.6% against our 90.6% with the same model, while we processed a fraction of the context. Having every fact in the prompt is not the same as using it, and a focused memory beat the whole conversation.

Across benchmarks, the answering model processed far less: 97% fewer tokens on long conversations, 57% fewer on standard ones, with mean latency down 45% and p95 down 67% on long conversations.

**Memory breaks the link between history length and answer cost**

![Agent memory benchmarks: LongMemEval, LoCoMo, and BEAM](https://cdn.sanity.io/images/5fn3so8t/production/6c34653e22a0b4e9058aed66f92b9373b0fab255-1920x1083.png)

*Cost of answering relative to full-history inference (=100), same answering model. Long conversations are ~ BEAM (100K) haystacks; standard conversations are LongMemEval (~5K)*

Against our Mem0 OSS baseline, the gains were in accuracy. On LongMemEval we scored 90.6 against 71.6, on LoCoMo 88.2 against 82.2, and on BEAM 61.3 against 39.7.

![Blog section illustration](https://cdn.sanity.io/images/5fn3so8t/production/d329229233e4a161068b36326e664c938cb212d9-1920x1083.png)

*Accuracy on three multi-session memory benchmarks: our system versus our own reproduction of Mem0 OSS, run under the same evaluation harness.*

The largest gains appeared in knowledge updates and preference retention, categories that depend heavily on what the system chooses to preserve and how it represents the current state. Knowledge-update accuracy improved from 75.6% to 94.9%, and preference retention from 76.7% to 96.7%.

These results pointed us toward a problem upstream of retrieval. The information had been shared, but it still needed to be represented precisely enough to remain useful sessions later.

## Memory should reduce context

**Summary:** Adaptive write-time memory removes the need for brute-force full-history inference—allowing agents to spend a small amount once to structure what matters so they get faster, cheaper, and more accurate over longer relationships.

Long context is a brute-force way to preserve experience. Adaptive memory offers a different trade-off: spend a small amount once to shape what was learned, then reuse it without repeatedly processing the full history.

Our results suggest that matching full-history performance does not require full-history inference. The largest gains came not from retrieving more, but from writing better representations of what mattered.

An agent should become more useful the longer it knows you, not slower and more expensive.
