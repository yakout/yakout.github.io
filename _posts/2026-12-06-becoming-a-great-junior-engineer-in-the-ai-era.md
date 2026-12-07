---
title: "How to Become a Great Junior Engineer When AI Writes Better Code Than You"
excerpt: "<span style='background-color: #000; color: #fff; padding: 0.25em 0.5em; box-decoration-break: clone; -webkit-box-decoration-break: clone;'>AI now handles most of the starter tickets juniors used to learn on. Here is how I think new engineers should build real fundamentals anyway, without ignoring modern tools.</span>"
last_modified_at: 2026-12-06T02:06:00-05:00
categories:
  - Career
  - Engineering
tags:
  - AI
  - Mentoring
  - Learning
---

If you're a CS student or early in your engineering career right now, I get why the whole industry feels weird and stressful.

A few years ago, the path was pretty straightforward. You joined a team, picked up small starter tickets, built basic CRUD endpoints, fixed minor UI bugs, and wrote simple tests. None of that work was exciting, of course, but it gave you a safe way to learn. While you were writing basic code, you were quietly picking up how the codebase worked, what seniors cared about in code reviews, and how things broke in production.

Now an AI coding agent can finish that whole starter backlog in ten minutes.

When students or junior engineers ask me how to deal with this, I usually see two opposite reactions. Some try to avoid AI completely because they feel like using it is cheating. Others go all-in and let agents write everything so they can ship fast and look productive right away. Honestly, I think both approaches will hold you back.

In [Shameless AI](/ai/shameless-ai/), I wrote that none of us really have the option to ignore AI tools anymore. Then in [Moving Fast and Slow](/ai/engineering/moving-fast-and-slow/), I talked about why learners still need to stay in the slow lane on purpose so they don't lose the chance to build real skills. Here is what I think that looks like in practice if you're trying to become a strong engineer right now.

<span style="background-color: #000; color: #fff; padding: 0.25em 0.5em; box-decoration-break: clone; -webkit-box-decoration-break: clone;">AI took away the easy starter tasks we used to learn on, so you have to build your fundamentals on purpose now.</span>

### Looking Productive Too Early Is a Trap

When you're starting out today, it's surprisingly easy to look productive before you actually understand what you're building.

With modern agents, a fresh grad can spin up a full-stack app, wire up auth, set up a database schema, and open a clean PR on day one. On the surface, everything looks great.

The problem shows up the second someone digs one layer deeper. When a teammate asks *why* you picked that locking strategy, *what* happens if two requests hit the endpoint at the same time, or *why* memory keeps growing under load, you're stuck.

Being a strong engineer was never really about memorizing syntax. It's about having real mental models in your head: knowing how systems behave under pressure, spotting bad designs early, and debugging when things don't match the happy path. If you let AI skip all the struggle that builds those mental models, you'll hit a ceiling the moment the problems get genuinely hard.

{% include junior-learning-curves-diagram.html %}

### What Actually Lasts

Frameworks come and go, and writing syntax is mostly solved now. If I were starting out today, I'd put most of my slow, focused learning time into four things that don't go out of date.

#### 1. Systems Fundamentals

Operating systems, networking, databases, and concurrency. These barely change over decades, and almost every nasty production bug lives somewhere in this layer.

You don't need to read ten textbooks cover to cover. Just get into the habit of looking one layer under the tools you use every day. If you spend half your day in the terminal, learn how [TTY and PTY actually work under the hood](/blog/terminal-under-the-hood/). If you're using Postgres, understand indexes, transactions, and locks. If your service sits behind a load balancer, understand TCP, TLS, timeouts, and retries.

#### 2. Reading Code You Didn't Write

Since agents can generate thousands of lines of code in minutes, being able to read unfamiliar code accurately matters way more than typing fast.

Pick an open-source project or a service at work, clone it, and trace a single request from entry point to storage **without** asking an LLM to explain the repo first. Sketch the flow on paper. See where state lives, how errors get handled, and where the edge cases are. Do that enough times and jumping into a new codebase stops feeling overwhelming.

#### 3. Debugging Without Jumping Straight to Chat

There's really no shortcut to getting good at debugging. You build that instinct by staring at a broken system, guessing what's wrong, checking it, being wrong a few times, and narrowing it down until it clicks.

Next time a test fails or a container crashes, give yourself ten minutes before pasting the error into an AI chat. Read the stack trace carefully. Check the logs. Verify your inputs and environment variables. Even if you still ask AI at minute eleven, those ten minutes of friction are what actually stick in your memory.

#### 4. Writing Clear Specs and Explaining Trade-Offs

Good engineering happens before you write the code. Practice writing short, clear notes explaining what problem you're solving, what constraints matter, what happens when things fail, and why you picked one option over another.

That helps you in two ways: you'll do much better in design reviews, and you'll also be much better at directing AI agents instead of getting a messy, hallucinated result back.

### Using AI to Learn Instead of Letting It Think for You

Staying in the slow lane doesn't mean pretending AI doesn't exist. Used well, it's honestly one of the best learning tools you could ask for. The trick is making it challenge you instead of letting it do all the thinking:

* **Try first, ask second:** Sketch your own design or debugging theory before you prompt anything. Then ask the model to poke holes in it and point out edge cases you missed.
* **Ask "why", not just "fix this":** Don't settle for a working snippet. Ask why the bug happened, what other ways exist to fix it, and what trade-offs each one brings.
* **Make sure you can explain every diff:** If an agent writes non-trivial code for you, don't merge it until you can close the screen and walk through every branch and failure path in your own words.
* **Do some no-AI projects on purpose:** Build small things from scratch with autocomplete turned off: a basic HTTP server, a tiny key-value store, a simple job queue. Nobody needs to use it in production; you're building it so your brain actually understands how the pieces work.

### It's Not Too Late to Start

It's easy to look around right now and feel like you got into software engineering at the worst possible time. To be honest, I don't think that's true if you approach it the right way.

A lot of experienced engineers still have habits from an older world and take time to adjust to working with agents. At the same time, a lot of newer people are leaning so hard on vibe coding that they never learn what's happening underneath.

If you're someone who takes the time to understand how systems actually work **and** knows how to use AI tools well, you're going to stand out pretty fast.

Don't rush past the slow part while you're learning. Stay curious, sit with hard bugs, dig under the hood, and use AI to make yourself a sharper engineer, not a passive one.
