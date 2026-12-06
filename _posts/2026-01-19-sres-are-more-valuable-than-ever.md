---
title: "Opinion: SREs are more valuable than ever"
excerpt: "<span style='background-color: #000; color: #fff; padding: 0.25em 0.5em; box-decoration-break: clone; -webkit-box-decoration-break: clone;'>AI isn't replacing SREs. Moving from deterministic code to probabilistic systems just makes reliability engineering a lot harder, and a lot more valuable.</span>"
last_modified_at: 2026-01-19T10:00:00-05:00
categories:
  - Career
  - SRE
tags:
  - AI
  - Reliability
  - Infrastructure
header:
  overlay_image: /assets/images/sre-valuable-overlay.jpg
---

Lately I keep seeing the same take everywhere in tech: that AI will soon write, deploy, and fix its own code, so we won't really need SREs or operations engineers anymore.

To be honest, from what I see when people actually try to run LLMs and AI agents in production, the opposite is happening. AI didn't make reliability engineering obsolete. If anything, it made what we mean by "reliability" a lot harder.

For most of my career, we've dealt with **deterministic** systems. A service either returns `200 OK` or throws an error. With AI, we are moving into **probabilistic** systems, where a service can be completely "up", returning `200 OK` with low latency, and still be failing because it's hallucinating or giving useless answers.

That shift actually makes Site Reliability Engineers (SREs) more valuable than ever. Here is how I look at it.

## 1. Silent Failures

In traditional backend systems, failures are usually loud and obvious. A database lock, a segfault, a network partition: something clearly breaks, dashboards turn red, you get paged, and you go debug it.

With AI models, you get **silent degradation**, where all your usual infrastructure signals still look green:

* **Model drift:** User inputs change over time (for example, people start asking about a new framework the model wasn't trained on). Accuracy drops while latency and status codes look completely normal.
* **Non-determinism:** You can send the exact same prompt 100 times, get 99 solid answers, and hit a bad hallucination on the 100th.
* **Looping agents:** An autonomous agent gets stuck in a reasoning loop, burning through API credits without ever returning a real answer to the user.

Defining and monitoring Service Level Objectives (SLOs) for this kind of probabilistic behavior is a real SRE problem. Uptime and latency are still necessary, of course, but now we also have to treat things like **response quality** and **relevance** as production signals we actually measure and alert on.

## 2. Inference Is Now on the Hot Path

For years, heavy compute workloads mostly ran offline as batch jobs sitting in a queue. LLM inference flips that around and puts huge, GPU-hungry compute right in the middle of a live user request.

That brings a very different set of infrastructure problems:

* **GPU scarcity:** You can't just auto-scale H100s the way you spin up small CPU instances. You have to build proper queue management, fallback routing (for instance, routing traffic to smaller models when load spikes), and semantic caching so you don't hit the model for every repeated question.
* **Quantization trade-offs:** Teams now have to make practical trade-offs between precision (`FP16` vs. `INT8`), latency, and throughput depending on what the system actually needs.

Keeping latency under control while managing scarce, expensive hardware is classic SRE work, just with much tighter margins.

## 3. Cost Is Now a Reliability Metric

In the normal cloud world, cost was usually a lagging indicator. You built the system, ran it, and checked the bill at the end of the month.

With LLMs and agents, cost becomes a **real-time operational constraint**. A runaway agent loop or a sudden spike in token usage can burn through a budget in minutes. At that point, a bug in a prompt or an agent loop acts a lot like a Denial of Service (DoS) attack, except it's hitting your own bill.

This is where SRE thinking helps by putting real cost guardrails straight into code:

* Rate limiting based on token usage and cost, not just request count.
* Putting circuit breakers in place to throttle or cut off model calls if the burn rate crosses a threshold.
* Designing RAG (Retrieval-Augmented Generation) pipelines carefully so you aren't stuffing unnecessary tokens into every context window.

## 4. Debugging a Black Box

When a regular microservice fails, you have logs, metrics, and a stack trace. When an AI agent fails, the "stack trace" is a messy chain of natural language prompts, tool calls, and vector database retrievals.

That is why **LLM observability** matters so much right now. You need a way to trace a request end to end: from the vector DB lookup, into the prompt template, through model inference, and back to the user. On top of that, you have to figure out how to strip PII out of those logs without throwing away the context you actually need to understand why the model gave a bad answer or refused to respond.

## 5. Already Trained for a World Where AI Writes the Code

For a long time, SREs were often seen as "weak at coding." Turns out, that is actually where their biggest advantage comes from.

Sure, SREs might not spend most of their time writing code and building product features (and honestly, that isn't even always true). Instead, they spend their careers having to jump into someone else's codebase, read and understand it quickly, debug large-scale systems they didn't write, and handle incidents when things break.

That is exactly what we need in the AI age. When most of the code is written by AI, engineers are forced to shift their focus away from writing every line by hand and toward system engineering and reliability. SREs have been trained to work like this for years, so this new AI reality is honestly their best fit.

## Final Thoughts

Software isn't getting simpler because of AI. In a lot of ways, it's getting much harder to run. We are letting AI write more of our code while also putting probabilistic, resource-heavy models right on the critical path of production systems.

Someone still has to read and debug that code under pressure, make sure these systems stay up, respond fast enough for real users (say, under 500ms when latency matters), stay within budget, and actually give useful answers.

Good prompts matter, of course, but prompts alone won't keep a production system standing. That's why I think SREs are going to be more valuable than ever.
