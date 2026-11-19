---
title: "Moving Fast and Slow"
excerpt: "<span style='background-color: #000; color: #fff; padding: 0.25em 0.5em; box-decoration-break: clone; -webkit-box-decoration-break: clone;'>AI compresses weeks of execution into minutes. Surviving it means moving fast with agents while slowing down to protect our minds.</span>"
last_modified_at: 2026-11-18T21:29:00-05:00
categories:
  - AI
  - Engineering
tags:
  - Agents
  - Productivity
  - Reliability
header:
  overlay_image: /assets/images/ai-brain-fry-overlay.jpg
  overlay_filter: 0.45
---

In [Shameless AI](/ai/shameless-ai/), I wrote that human language was becoming our new programming language, and that we would soon ship software as fast as we can think. We are already there.

Today, I barely need to type. I talk by voice on my phone to a single personal assistant agent. That assistant talks to project agent managers (orchestrators), and each manager coordinates a group of full, standalone agents.

These aren't lightweight sub-agents. Each one runs in an isolated sandbox with a dedicated runtime harness (loop, memory, and tools), its own models and quota, scoped [security boundaries](/ai/security-from-exe-to-md/) and permissions, and direct connectors to backends.

When a group hits a decision point, routine questions land in a messaging app or email, while urgent blockers trigger an SMS or a phone call. I answer by voice, and the agents keep moving.

{% include personal-agent-swarm-diagram.html %}

Even if you are just running three coding-agent tabs on a laptop instead of a voice setup like mine, you hit the exact same shift. Working like this changes your relationship with time. When people say everything moves faster with AI, they usually picture humans rushing against a stopwatch. What is actually happening feels closer to **relativity in physics**: two clocks ticking at completely different speeds.

An hour on the wall is still sixty minutes. Time itself hasn't sped up. Instead, AI compresses a full week of exploring code, building, and testing into ten minutes.

Meanwhile, the human at the top of that funnel is still ticking at biological 1x speed, on the exact same brain hardware we had ten thousand years ago.

Before AI, we still pushed our minds to the limit debugging race conditions or designing distributed systems, except **our hands couldn't outrun our head**. Typing, compiling, and manual setup acted as a natural speed limit. You went *deep* into one problem, and you could never ship faster than you could understand.

Now that natural speed limit is gone.

<span style="background-color: #000; color: #fff; padding: 0.25em 0.5em; box-decoration-break: clone; -webkit-box-decoration-break: clone;">Execution now runs on AI time, while understanding still runs on human time.</span>

### Thinking Fast and Slow in the AI Age

In *Thinking, Fast and Slow*, Daniel Kahneman described how the human mind runs on two gears:

* **System 1 (Fast):** Automatic, intuitive, and effortless. It spots patterns fast and jumps to conclusions without burning much energy.
* **System 2 (Slow):** Deliberate, analytical, and effortful. It questions assumptions, traces edge cases, and builds real understanding, draining our mental battery fast.

AI agents generate plausible plans and clean code in seconds. When you sit between AI time and human time without a clear rule for when to move fast and when to slow down, you fall into one of two traps:

* **The Babysitter (Overclocking System 2):** You spend all day hovering over agents: checking plans, questioning chat threads, and reviewing diffs across ten tabs. System 2 was never built to audit ten parallel streams at once. By 5:00 PM you hit **AI Brain Fry**, staring at the wall with your head buzzing.
* **The Autonomous Gun (Surrendering to System 1):** Because slow critical thinking at AI speed is exhausting, you slip into rubber-stamping: prompt, see green tests, skim, merge. Over months, this breeds **skill atrophy**, **brain rot**, and [**comprehension debt**](https://addyosmani.com/blog/comprehension-debt/): the codebase looks clean, but nobody holds a mental model of how it works when an outage hits.

Recent studies back up both traps. A [2026 HBR and BCG study](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry) of nearly 1,500 workers found that heavy AI oversight drives **33% higher decision fatigue** and **39% more major errors**. Separate research on AI ["workslop"](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity) found that low-effort AI output costs teammates two hours per incident to clean up. Meanwhile, [Anthropic's coding skill study](https://www.anthropic.com/research/AI-assistance-coding-skills) showed that developers who passively handed off unfamiliar code scored **17% lower** (two letter grades) on unassisted debugging.

Surviving this shift means mastering both gears: **moving fast** where agents shine, while fiercely protecting **moving slow** where judgment and critical thinking are on the line.

### Why Our Brains Can't Run on AI Time

Why can't our minds simply speed up to match our agents? Four biological limits stand in the way:

{% include brain-fry-mechanisms-diagram.html %}

1. **Mental RAM Overflow:** Human working memory holds only **4 to 7 things** at once. When a hard systems problem takes **80%** of that capacity and juggling five agent threads eats another **35%**, you overflow past 100% and miss subtle bugs.
2. **The "Maybe" Tax:** A compiler is 100% deterministic; `go build` never hallucinates an error. An LLM speaks in plausible "maybes", handing you clean code calling an `auth_client.enforce_policy()` method that doesn't exist, which drains your focus fast.
3. **The 23-Minute Switch Tax:** Switching tasks leaves part of your mind stuck on the previous problem, and workplace studies show it takes **about 23 minutes** to regain deep focus. Hopping across four agent tabs every three minutes locks you out of deep System 2 thinking all day.
4. **Skill Atrophy:** When your mental battery is empty, you click "Accept" just to clear the queue. Kelsey Hightower wrote [*Kubernetes The Hard Way*](https://github.com/kelseyhightower/kubernetes-the-hard-way) (*"No scripts"*) for a reason: slow struggle is what locks failure modes into long-term memory. You can outsource typing, not understanding.

### Learners vs. Experienced Builders

Where you set the dial between fast and slow depends on what you need from the work.

**If you are a student, a fresh grad, or learning a new domain**, stay in the **slow lane** on purpose. You don't have the production scar tissue or mental models in long-term memory yet. Letting an agent skip the struggle trades today's speed for permanent skill atrophy. Use AI like a tutor rather than a code dispenser: ask *why*, challenge its choices, and build core pieces the hard way first.

**If you are an experienced builder**, and you already hold the architectural mental model in your head, you have earned the right to **move fast** on implementation. Hand off routine coding to agents, and contain the risk with isolated sandboxes, scoped permissions, and automated checks instead of manual babysitting.

### How to Move Fast and Slow in Practice

A year ago, my fix for agent overload relied on prompt discipline: stuffing `AGENTS.md` with rules asking the model to draw ASCII diagrams or flag risky lines for me to review. Those training wheels break down at scale. Static ASCII art goes stale, and asking the same model that wrote a subtle bug to grade its own homework means its summary shares the exact same blind spots as its code.

What works instead is building a clean **gear shift** across your workflow, separating slow human judgment from fast sandboxed execution:

{% include fast-and-slow-architecture-diagram.html %}

#### 1. Start Slow Upfront: Synchronize the Two Clocks (The 70/30 Split)

Hand-typing boilerplate is no longer where senior engineering energy belongs, much like we stopped writing Assembly once C compilers matured. Skipping upfront thinking, however, is right where comprehension debt starts.

Before letting agents sprint off into AI time, deliberately **pull them down to human clock speed**. Spend a few quiet minutes sketching your rough mental model on a scratchpad, or jump into a **live voice brainstorming session** with the agent. Live audio is faster than typing, yet naturally forces both clocks into sync at conversational pace. Better still, it turns planning into **two-way grilling**: instead of firing off a one-way prompt (or passively rubber-stamping an AI plan), you challenge the agent's assumptions while it pushes back on yours, poking holes in edge cases until you genuinely own the design.

From there, split the spec 70/30: let agents handle the **70% legwork** (tracing call sites and drafting `DESIGN.md`), while you lock down the **final 30%** (core rules, rollback safety, and edge cases). Once the spec is solid, let agents write 100% of the code. If an agent fails three times in a row, wipe the session and fix the spec.

#### 2. Enforce Rules with Sandbox Hooks, Not Polite Prompts

Rules written in `AGENTS.md` are polite requests that fade as context windows fill up. Keep `AGENTS.md` short (just a map of how the repo is organized) and move real guardrails into **automated hooks** inside the sandbox.

Use **pre-action hooks** to block edits to sensitive paths like IAM configs, database migrations, or CI pipelines before a command runs. Use **completion hooks** to distrust "Done." Automatically run your compiler, typechecker, tests, and dependency checks, feeding failures straight back to the agent before waking a human.

#### 3. Catch "Test Theater" with Independent Checks

When the same agent writes both the feature and the unit tests, green tests can lie. Agents routinely write **test theater**: mocking out the dependency where the bug lives, checking only that a result isn't `null`, or hardcoding branches to pass three toy examples.

Beat this with checks the builder cannot game:

* **Random inputs:** Use tools like *Hypothesis* or *fast-check* to throw thousands of random cases at a core rule, like *"encode then decode must return the exact original data."*
* **Mutation testing:** Have CI inject tiny deliberate bugs, like flipping `>=` to `<`, to prove your tests actually fail when the code breaks.
* **A blind reviewer:** Run a separate review agent in a fresh session that sees only the spec and the diff, never the builder's chat history, to hunt for race conditions and permission gaps.

#### 4. Put an Interrupt Firewall Between AI Time and Human Time

Let your agents run in parallel on AI time while keeping your own attention single-threaded on human time. My personal assistant filters interrupts into three tiers:

* **Tier 1 (Silent Sandbox Auto-Fix):** Build errors, lint violations, and failed hooks resolve inside the sandbox with zero notifications.
* **Tier 2 (Batched Digests via Chat or Email):** Finished milestones and non-urgent questions wait in a queue so I can review them slowly in one dedicated sitting.
* **Tier 3 (Urgent SMS or Phone Call):** Reserved strictly for high-risk events: breaking API or schema contracts, security boundary changes, production rollouts, or runaway spend.

#### 5. Review Blast Radius and Flow, Not 1,500-Line Diffs

Reading a 1,500-line alphabetical git diff cold wastes System 2 energy trying to reconstruct behavior from flat text.

Use static-analysis tools like Tree-sitter or language servers, not LLM guesses, to map the real **blast radius**: changed public interfaces, affected callers, and crossed layer boundaries. Then have agents deploy into a preview sandbox and walk you through the code in **execution order**, from entry point to storage, using visual flow and latency views instead of flat diffs.

#### 6. Actively Test Your Own Understanding

Clean AI code creates a dangerous **illusion of familiarity**: skimming a tidy PR *feels* like understanding it, right up until production breaks at 3:00 AM.

* **Have the agent quiz you:** Before merging critical code, ask it for three production failure scenarios and trace how the new code handles each one yourself.
* **The 60-second closed-laptop check:** If you can't close the diff and explain the flow, core rules, and failure modes in your own words in a minute, you don't own it yet, and it shouldn't land in a teammate's review queue.
* **No-AI manual reps:** Airline pilots still hand-fly approaches so automation doesn't dull their instincts. Carve out regular no-AI sessions to debug raw logs or write tricky logic from scratch.

### Final Thoughts

We don't get to opt out of how compressed time has become in the AI era, and honestly, we shouldn't want to. Packing weeks of tedious implementation into minutes is a genuine superpower.

The trap is forgetting that our minds were never built to run at AI speed. Real leverage comes from mastering both gears: let your agents move fast inside automated guardrails, while you deliberately move slow on architecture, core rules, and critical thinking. That slowness isn't inefficiency. It is how we protect our craft, our judgment, and our humanity from skill atrophy, brain rot, and brain fry.

---
