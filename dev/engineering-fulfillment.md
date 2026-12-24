---
title: Engineering Fulfillment
date: 2026-12-16
weight: 1
description: Reflections on how to get fulfillment from engineering work in the age of AI.
tags: [engineering, ai]
---

# Engineering Fulfillment

I get the most fulfillment from activities where I can bring order to something.
It can be as ordinary as doing the dishes or yard work, or as involved as
writing a proposal or RFC.

As a software engineer, I bring order at every level. I organize my work with
lists and Kanban boards, structure problems through software, and bring
structure to the organization through systems.

At its core, software engineering is about building and maintaining software in
service of shipping. Building is easy to see. People outside the field grasp it
quickly. Maintenance is harder to appreciate, and engineers who have been burned
by neglected systems sometimes overcorrect toward maintenance. In my experience,
the development process works best when the team understands how building and
maintenance depend on each other and how both serve shipping.

To build and maintain well, I need to understand the problem, the organization,
and the business. That understanding shapes what I decide to build and how I
expect it to be maintained. Not all projects require the same level of
maintenance. The right balance is a function of the problem, the organization,
and the business.

"Maintain" covers a lot of ground. At its simplest, it means running software
and keeping it up. At a deeper level, it means drawing boundaries between
systems so they can be understood and extended. Bad software solves the problem
but is too rigid to change. Good software anticipates where it will need to
grow. Great software can stretch to solve problems nobody imagined when it was
built.

To maintain code, I have to understand how it works. I break that understanding
into four layers:

1. **Parsing:** knowing the syntax and how the file structure fits together.
2. **Predicting:** knowing how the logic will behave with different inputs.
3. **Operating:** knowing how to change, extend, or debug the code without
   breaking it.
4. **Justifying:** knowing why it was written this way and what tradeoffs it
   reflects.

When I write code, I move through these layers constantly. It's rarely linear. I
change my mind, reorganize, refactor. Every decision, from where a piece of
logic lives to which function calls which, is another pass through parsing,
predicting, operating, and justifying.

Each keystroke brings order to something, and that's deeply fulfilling.

And the Clankers stole it.

## Harnessing Agency

OK, the Clankers didn't steal it. I lost it, but I'm determined to get it back.

The value of writing code lay in the decisions I made while in contact with the
problem, and a harness removes those decisions. When I write, the solution is
partly a way of thinking. Each attempt, dead end, and awkward edge case changes
my model of the problem. The code is a side effect of that exploration as much
as its output. When I moved to a harness, I got the output without the
exploration. The process of building my understanding was removed.

Specifically, I lose:

1. **Contact with the problem space.** When I give a prompt and get a PR back, I
   get an answer without the nuance I would have discovered. That nuance is what
   lets me predict and justify the code.
2. **Ownership through decisions.** I feel engaged when I'm choosing or
   rejecting ideas, not when I'm reviewing them. By default, the model hides its
   reasoning and makes decisions on its own. That limits my ability to justify
   the code.
3. **Wisdom and context.** The model doesn't understand the business rules,
   organizational realities, or historical constraints. I do. There's no natural
   way to give it that context. Instead of asking me questions, it fills gaps
   with its own assumptions, which makes the changes hard to justify.

What I need is a workflow that returns these without my typing the code. The
code can still come from a harness. The decisions, tradeoffs, and context can't.
They need to pass through me again. That's the problem I'm trying to solve.

## Friction as a Service

I don't have this figured out yet. I have a diagnosis and a direction. The
thinking I lost happened between the prompt and the output, and the agent
removed it by making every step frictionless. So the fix is to put friction
back, deliberately, where the thinking used to happen. I didn't steal it back
from the Clankers. I handed it over, and friction is how I take it back.

Agents are very good at high-friction chores: tickets, branches, typing code,
PRs, descriptions, review, merging, deploying. Each of those used to cost time,
and each carried some thinking with it. Removing the cost also removed the
thinking. I'd skim the ticket, parse the code and tests, and lean on Copilot, an
automated reviewer, for feedback. When a comment was half-understood, I'd ask
the agent whether it was valid. It usually was, so it would fix it. I could
still parse the result, but I was lost on predicting, operating, and justifying.
I had become a broker between agents.

I'm working on friction in two forms.

**Process friction** is the chores. I've taken back tickets, branches, commits,
and PR descriptions. I rarely read the artifacts, so their value isn't in the
output. It's in the checkpoint. If I can't write a commit message or a plain
problem/solution description, I don't understand the change. That's my signal.
These are anchors for now. Ideally I won't need them.

**Cognitive friction** is built into the workflow itself, and it's where my
[Universal Agent Harness Preferences](https://gist.github.com/photodialectic/c13c521fe4236e22b484d12a78a3ace4)
file comes in. I use this as the [AGENTS.md](https://agents.md) file or to
supplement an existing one. The goal is to put decisions back in my hands:

- **Contact:** Before changing anything, the agent restates the problem from the
  code and notes where it differs from my description. I check that restatement
  against my own model of the problem.
- **Ownership:** Design decisions (interfaces, where logic lives, error
  handling) come with options and a recommendation, and the agent waits for my
  choice. Trivial changes don't need a decision, so they go through without
  friction.
- **Context:** Ambiguity becomes a question with a stated default, not a silent
  assumption.
- **Volume:** Work comes in small increments, and the agent waits for my
  confirmation before the next one. I'm never handed a wall of changes to review
  at once.
- **Readability:** The code style rules favor quick parsing. For me, code is the
  clearest place to understand a change, so I've optimized for that.

Friction has a cost, though. If the checkpoints get heavy enough, I'll route
around them and end up back in the frictionless workflow. The trivial-change
carve-out, the Design/trivial split, and the skip rules are my attempt to keep
friction where the thinking is and out of the way elsewhere. Whether that
balance holds is what I'm still finding out.

This is my version of the solution, not a template. The friction points that
bring you back into the work will probably be different, and I think that's the
point.
