---
title: "Moving Fast and Slow"
excerpt: "<span style='background-color: #000; color: #fff; padding: 0.25em 0.5em;'>AI compresses weeks of execution into minutes. Surviving it means moving fast with agents while slowing down to protect our minds.</span>"
last_modified_at: 2026-11-12T14:35:00-05:00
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

In an earlier post, [Shameless AI](/ai/shameless-ai/), I wrote that human language was becoming our new high-level programming language, and that we would soon ship software as fast as we can think and run models. We are already there.

In my own workflow today, I don't even need to type. I talk by voice on my phone to a single personal assistant agent. That personal agent talks to agent managers (orchestrators), and each manager coordinates a group of full, standalone agents for a project. These aren't lightweight sub-agents; each one runs in its own isolated sandbox with its own deployed runtime harness (loop, memory, and tools), its own models and quota system, its own [security boundaries](/ai/security-from-exe-to-md/) and permissions, and its own connectors to backends and tooling. When a group hits a decision point, its manager bubbles the question up to my personal assistant. Routine questions land in a messaging app or email, while urgent blockers trigger an SMS or a direct phone call. I answer by voice, and the agents keep moving.

{% include personal-agent-swarm-diagram.html %}

Working like this changes your relationship with time. When people say everything moves faster in the AI age, they usually picture humans rushing against a stopwatch. What is actually happening feels closer to living across **two relativistic reference frames** ticking at completely different speeds. An hour on the clock is still sixty minutes; time itself hasn't sped up. Instead, inside the silicon frame, a week of codebase exploration, coding, and testing gets compressed into ten minutes.

Meanwhile, the human sitting at the top of that funnel is still ticking at biological 1x speed, on the exact same hardware we had ten thousand years ago.

Before AI, we still pushed our brains to the limit debugging race conditions or designing distributed systems, except **our hands couldn't outrun our head**. Typing, compiling, and manual setup acted as a natural speed limit that kept both clocks locked together. We hit our limit going *deep* into one problem, and we could never ship faster than we could understand.

Now that natural speed limit is gone.

<span style="background-color: #000; color: #fff; padding: 0.25em 0.5em;">Execution now runs on silicon time, while comprehension still runs on human time.</span>

### Thinking Fast and Slow in the AI Age

In *Thinking, Fast and Slow*, Daniel Kahneman described how the human mind runs on two distinct gears:

* **System 1 (Fast):** Automatic, intuitive, effortless, and reactive. It pattern-matches instantly and jumps to conclusions without burning much mental energy.
* **System 2 (Slow):** Deliberate, analytical, effortful, and critical. It is the gear we use to question assumptions, trace failure modes, and build real understanding, and it drains our mental battery fast.

AI agents act like an externalized System 1 on steroids, generating plausible plans and clean code in seconds. When you sit between silicon time and human time without a clear rule for when to move fast and when to slow down, you fall into one of two traps:

* **The Babysitter (Forcing System 2 to Run at Silicon Speed):** Even without reading every line of code by hand, you spend all day hovering over agents: reviewing plans and diffs, questioning assumptions across chat threads, and running manual checks. Human System 2 was never built to audit ten parallel streams of compressed output all day. By 5:00 PM you hit **AI Brain Fry**, staring at the wall with your head buzzing like an overclocked CPU.
* **The Autonomous Gun (Surrendering to System 1):** Because slow critical thinking at silicon speed is exhausting, you slip into System 1 rubber-stamping: prompt, see green tests, skim, merge. Over months, this breeds **skill atrophy**, **brain rot**, and massive [**comprehension debt**](https://addyosmani.com/blog/comprehension-debt/): the codebase looks clean, but nobody holds a mental model of how the system works anymore. You pay that bill at 2:00 AM when production breaks and nobody on call can debug it.

Recent research backs up both traps. A [2026 HBR and BCG study](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry) of nearly 1,500 workers found that heavy AI oversight drives **33% higher decision fatigue**, **39% more major errors**, and a sharp jump in burnout. Separate research on AI ["workslop"](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity) found that low-effort AI output costs teammates an average of two hours per incident to clean up. On the flip side, [Anthropic's study on coding skill formation](https://www.anthropic.com/research/AI-assistance-coding-skills) showed that developers who passively delegated unfamiliar code to AI scored **17% lower** (roughly two letter grades) on unassisted debugging and comprehension.

Adapting to this shift means mastering both gears at once: **moving fast** where silicon shines, while fiercely protecting **moving slow** where critical thinking and human judgment are on the line.

### Four Biological Walls Silicon Can't Compress

{% include brain-fry-mechanisms-diagram.html %}

Why can't our brains simply speed up to match our agents? Four biological limits stand in the way:

1. **Mental RAM Overflow (115% Capacity):** Human working memory holds only **4 to 7 chunks** at once. When a distributed systems problem takes **80%** of that capacity and juggling five agent threads and noisy diffs eats another **35%**, you overflow past 100%. Subtle bugs slip past your eyes and retention drops to zero.
2. **The Probabilistic Tax ("Maybes" vs. "Absolutes"):** A compiler is 100% deterministic; you never wonder if `go build` hallucinated an error. An LLM speaks in plausible "maybes", handing you clean code calling an `auth_client.enforce_policy()` method that doesn't exist. Judging plausible "maybes" all day drains your mental battery far faster than fixing deterministic compiler errors.
3. **The 23-Minute Switch Tax (Attention Residue):** When you switch from Task A to Task B, part of your mind stays stuck on Task A (**attention residue**), and workplace studies show it takes **roughly 23 minutes** to regain deep focus after an interruption. Watching four agent spinners and hopping tabs every three minutes locks you out of deep System 2 thinking all day.
4. **Mastery & Comprehension Decay:** When your System 2 battery is empty, you default to clicking "Accept" just to clear the queue. Think about why Kelsey Hightower wrote [*Kubernetes The Hard Way*](https://github.com/kelseyhightower/kubernetes-the-hard-way) (*"No scripts"*): slow struggle is what encodes failure modes into long-term memory. You can outsource your typing, and even routine execution, but you can't outsource your understanding.

### Learners vs. Builders: Setting Your Speed Limit

Where you set the dial between fast and slow depends on what you need from the work:

* **Students, Fresh Grads, and Anyone Learning a New Domain:** Stay in the **slow lane** on purpose. You don't have the production scar tissue or mental models in long-term memory yet. Letting an agent compress away the struggle while you are still learning trades short-term output for permanent skill atrophy. Use AI as a tutor rather than a code dispenser: question every choice, ask *why*, and build core pieces the hard way first.
* **Experienced Builders:** Once you hold the architectural mental model (or your goal is shipping fast), you have earned the right to **move fast** on implementation. Delegate routine coding to agents, and contain the risk with isolated sandboxes, scoped permissions, and automated checks instead of manual babysitting.

### How to Move Fast and Slow in Practice

My own early workarounds for agentic overload relied heavily on prompt discipline: stuffing instruction files (like `AGENTS.md` or `CLAUDE.md`) with rules asking the model to draw ASCII architecture diagrams or flag risky lines for me to review. Those were decent training wheels a year ago, but they break down at scale. Static ASCII art is brittle, and asking the same probabilistic model that wrote a subtle bug to grade its own homework means its summary shares the exact same blind spots as its code.

Scaling agentic speed without frying your brain or rotting your skills comes down to engineering a clean **gear shift** across the lifecycle, from planning to merge:

{% include fast-and-slow-architecture-diagram.html %}

#### 1. Start Slow Upfront: Hypothesis First (The 70/30 Split)

Manual coding is no longer where senior engineering energy belongs; hand-typing boilerplate today is like writing Assembly because a C compiler flag was wrong. Skipping upfront thinking, however, is right where comprehension debt starts.

* **Sketch Your Hypothesis First:** Spend ten quiet minutes mapping the core state flow, failure modes, and hard rules on a scratchpad *before* opening a prompt. Forming your own rough model first wakes up System 2 instead of anchoring your brain to the model's first plausible guess.
* **70% Fast Prep, 30% Slow Spec Ownership:** Let agents handle the **70% legwork** (tracing call sites, surfacing prior art, drafting `DESIGN.md`), then spend your slowest, sharpest focus locking down the **final 30%**: the rules that must never break, rollback safety, and edge cases. Once the spec is tight, let agents write 100% of the code. If an agent fails three times in a row, wipe the confused session and fix the ambiguity in the spec.

#### 2. Enforce Rules with Automated Hooks, Not Polite Prompts

Rules written in `AGENTS.md` are polite suggestions that decay as context windows fill up. Keep `AGENTS.md` short (focused on how the codebase is organized) and move real guardrails into **automated lifecycle hooks** inside the sandbox:

* **Pre-Action Hooks:** Small scripts that run *before* an agent edits a file or runs a command, blocking touches to sensitive paths (IAM permissions, database migrations, CI pipelines) outside its scope.
* **Completion Hooks:** Never take an agent's word when it says "Done." Intercept the finish signal to automatically run your compiler, typechecker, tests, and dependency-boundary checks, piping any errors straight back to the agent to fix before waking up a human.

#### 3. Catch "Test Theater" with Independent Verification

When the same agent writes both the feature and the unit tests in one sitting, green tests can lie. Agents routinely write **test theater**: mocking out the dependency where the bug lives, checking only that a result isn't `null`, or hardcoding branches to satisfy three example test cases.

* **Property-Based Testing (Randomized Inputs):** Define a rule that must always hold (such as *"encoding and decoding any payload returns the exact original data"*) and let tools like *Hypothesis* or *fast-check* throw thousands of random inputs at the code. An agent can fake three examples, not 5,000 random ones.
* **Mutation Testing (Testing the Tests):** Have CI inject tiny, deliberate bugs into changed code (like flipping `>=` to `<`) and re-run the suite. If the tests still pass while the code is broken, the PR is rejected automatically before human review.
* **Blind Critic Agents:** Before escalating a PR, run a separate review agent in a **fresh, empty context window** (seeing *only* the spec and the diff, never the builder agent's chat history) tasked strictly with hunting for race conditions, permission gaps, and spec drift.

#### 4. Put an Interrupt Firewall Between Silicon Time and Human Time

Let your agents run in parallel on silicon time while keeping your own attention single-threaded on human time. My personal assistant agent filters interrupts across three tiers (shown in the bottom bar above):

* **Tier 1 (Silent Sandbox Auto-Fix):** Build errors, lint violations, and failed hooks resolve inside the isolated sandbox with zero notifications.
* **Tier 2 (Batched Digests via Messaging App or Email):** Completed milestones and non-urgent product questions queue into async digests so I can review them slowly in one dedicated sitting.
* **Tier 3 (Hard Escalation via SMS or Phone Call):** Reserved strictly for high-blast-radius events: breaking API or schema contracts, security boundary changes, production rollouts, or runaway API spend.

#### 5. Review Blast Radius and Guided Walkthroughs, Not 1,500-Line Diffs

When a milestone *is* ready for human eyes, reading a 1,500-line alphabetical git diff cold wastes System 2 energy reconstructing behavior from flat text.

* **Automated Call & Dependency Graphs:** Use static-analysis tools (like Tree-sitter or language servers) rather than LLM guesswork to map the real **blast radius**: shifted public interfaces, affected callers three folders away, and crossed layer boundaries.
* **Preview Sandboxes & Visual Walkthroughs:** Have agents deploy changes into an isolated preview environment and walk through the change in **execution order** (from entry point to business logic to storage or network call), using interactive visual views to inspect sequence flows, schema impacts, and latency changes in seconds.

#### 6. Use Active Comprehension Checks to Prevent Skill Atrophy

Clean AI code creates a dangerous System 1 **illusion of familiarity**: skimming a tidy solution *feels* like understanding it, right up until production breaks at 3:00 AM.

* **Have the Agent Quiz You:** Before merging critical-path changes, flip the prompt and make an agent test *your* mental model (*"Give me three production scenarios where this retry flow could deadlock or drop data, and make me trace how the new code handles each one"*).
* **The 60-Second Closed-Laptop Check:** Never flood teammates with uncurated AI code. If you cannot close the diff and explain the data flow, core rules, and failure modes in 60 seconds in your own words, you don't own the change yet.
* **Deliberate Manual Reps:** Airline pilots still hand-fly approaches so cockpit automation doesn't erode their stick-and-rudder instincts. Carve out periodic **no-AI sessions** (debugging incidents from raw logs, building a core algorithm from scratch, or writing tricky failure tests by hand) so your foundational instincts stay sharp.

### Final Thoughts

We don't get to opt out of how compressed time has become in the AI era, and honestly, we shouldn't want to. Packing weeks of tedious implementation into minutes is a genuine superpower.

The trap is forgetting that our own minds were never built to tick at silicon speed. Real engineering leverage comes from mastering both gears at once: letting your agents move as fast as inference allows inside automated guardrails, while deliberately moving slow on architecture, core rules, and critical thinking. That slowness isn't inefficiency; it is how we protect our craft, our judgment, and our humanity from skill atrophy, brain rot, and brain fry.

---
