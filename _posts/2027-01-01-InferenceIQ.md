---
title: "Which AI model is good enough- Why I am building InferenceIQ"
date: 2027-01-01
author: Ujwal Iyer
categories: [AI Projects, Product Management, Learning by Building]
tags: [LLM Evaluation, Ollama, .NET, SQLite, RAG, Local AI, Product Management]
description: "A plain-language introduction to InferenceIQ: the problem, its seven features, why I made each choice, the open-source tools behind it and what you can take away."
mermaid: true
---

Say your company builds an assistant that answers employee questions like *"I am booking a hotel in London at USD 260 a night. Is that allowed?"*

Behind it sits an AI model and somebody has to pick which one. A bigger model is usually smarter, but also slower and more expensive. Most of the time the choice is made by trying a few questions, liking the answers and moving on.

Then the bill arrives, and nobody can answer a simple question: **could a smaller, cheaper model have done this job?**

InferenceIQ is what I am building as a learning tool to answer above questions with evidence. It asks different models the same questions, checks every answer, and keeps a record of what it cost. This post explains the idea from scratch: what it does, why I built it this way, which open-source tools it uses and what you can take from it even if you never run it.

---

## 1. A few words you need first

| Word | What it means here |
|---|---|
| **Model** | The AI that reads text and writes a reply (an LLM, or large language model) |
| **1B, 3B, 4B** | Model size, in billions of parameters. Bigger usually means smarter and slower |
| **Inference** | One use of a model: you send text, it replies |
| **Token** | A small piece of text, often a word or part of one. Cost and speed are counted in tokens |
| **Prompt** | The instructions and question you send to the model |
| **RAG** | First search your documents, then hand the relevant paragraphs to the model along with the question |
| **Evaluation ("eval")** | A test for AI: fixed questions with known correct answers |
| **Grader** | The piece of code that marks an answer pass or fail |
| **Ollama** | A free tool that runs AI models on your own computer |

---

## 2. Why this matters

If you ship an AI feature, you will be asked:

- Is the cheaper model good enough?
- We edited the prompt- did something break?
- That answer was wrong. But why was it wrong- Did it search the wrong document, did the model make a mistake, or did the system fail, if yes then where?

Good tools already exist for parts of this. Some route your requests to models (LiteLLM, Portkey). Some record and score answers (Langfuse, Promptfoo). I wanted to learn the full loop by building it:

```mermaid
flowchart LR
  A[Decide what<br/>good enough means] --> B[Ask every model<br/>the same questions] --> C[Mark the answers] --> D[Compare quality,<br/>speed and cost] --> E[Approve or reject<br/>the change]
```

---

## 3. What InferenceIQ is

In one sentence: **it tells you which AI setup to use for each job, and shows the proof.**

**A "setup" is more than the model.** It is the model plus its settings, its prompt and where it runs. Change any one of these and the answers can change, so each combination is tested as its own candidate. The tool calls it a *configuration*.

**"Best" depends on the job.** Sorting a help-desk request and deciding whether an expense is allowed are different jobs. Each gets its own minimum standard:

| Question | How it is judged |
|---|---|
| Is it right often enough? | Share of answers that pass, against a pass mark |
| Is it fast enough? | A time limit per answer |
| What does it cost? | Cost per **correct** answer |
| May the data leave the building? | Recorded per job. Not enforced yet, because everything so far runs on my laptop |

Cost per correct answer matters because a wrong answer is not a bargain. In my simulation, the smallest model cost about half as much per question as the biggest one, but passed so rarely that each **correct** answer cost about 60% more.

**Who would use it?** I had these people in mind: a product manager who has to justify a model choice, an engineer who has to show a change broke nothing, and whoever watches the AI bill. I have not interviewed any of them, so that is an assumption.

**What it is not:** a chatbot, a new AI model, a replacement for the tools above, or a finished product. It is a learning and portfolio project.

---

## 4. My setup

Everything runs on an ordinary Windows laptop: about 15 GB of memory and no graphics card (GPU). Three free models run through Ollama: a 1B and a 3B Llama, and a 4B Qwen.

I spent no money on AI services. The "cost" you will see is a **simulated** estimate of running the laptop, and is labelled that way.

The laptop is slow. Testing 90 questions on three models took about three hours.

---

## 5. How the system is put together

There are two pieces, kept deliberately apart:

- **The assistant**, the app being tested. It answers policy questions for a made-up company.
- **InferenceIQ**, the tester. It knows nothing about hotels or leave, so it works for any app.

```mermaid
flowchart LR
  Q([Test question]) --> A[Assistant<br/>finds the policy paragraphs]
  A --> I[InferenceIQ<br/>calls the model, times it]
  I --> M[Model in Ollama]
  M --> I
  I --> G[Graders<br/>pass or fail, with a reason]
  G --> DB[(Database)]
  I --> DB
  DB --> R[Reports and<br/>release decisions]
```

It is one .NET application with a SQLite database (a database in a single file). No servers to set up.

Here is what got recorded when the 3B model answered one question:

| Step | Input tokens | Output tokens | Time |
|---|---|---|---|
| Search the documents | 13 | - | 0.2 s |
| Write the answer | 484 | 42 | 31.3 s |

About 20 of those 31 seconds went on *reading* the prompt, before the model wrote anything.

---

## 6. The seven features

Think of hiring someone to answer staff questions. You would set them a test, mark it, compare candidates, check who you can afford, and plan for sick days. InferenceIQ does the same for AI models.

| # | Feature | The everyday version |
|---|---|---|
| 1 | Measure and test | Set an exam and keep every answer sheet |
| 2 | Deeper evaluation | Compare two candidates fairly |
| 3 | Dashboard | The report card |
| 4 | Routing simulation | Who should get which question? |
| 5 | Release gate | Should the new hire replace the current one? |
| 6 | Failure drills | The fire drill |
| 7 | Replay demo | Show your work to others |


### 6.1 Measure and test

**The problem.** You ask a model a question and an answer appears. Was it right? How long did it take? What did it cost? By tomorrow you will not remember.

**What it does.** Every time a model is called, the tool writes down:

- which model was used, with which settings;
- how much text went in and came out, counted in *tokens* (pieces of words);
- where the time went: waking the model up, reading the question, writing the answer;
- any error, and an estimated cost.

Then it marks the answer pass or fail.

**Example.** The record in section 5 shows one answer taking 31 seconds, about 20 of them spent just reading. Without the record, I would only have known that it felt slow.

Two safety touches. A *dry run* tells me how big a test will be before anything runs, like a quote before the work starts. And if a long test is interrupted, it carries on where it stopped.

**Why it matters.** Every other feature reads these records. If something was not measured, it is left blank. A blank says "I don't know"; a zero would be a lie.

### 6.2 Deeper evaluation

**The problem.** Model A passes 10 questions and model B passes 9. Is A better, or was it luck?

**What it does.** Both models get exactly the same questions, and the tool looks at where they **differ**. It then says how big the gap is and how sure it can be. With too few questions, it says so and refuses to pick a winner.

It also helps find *where* a wrong answer came from. The assistant works in two steps:

1. **Search:** find the right paragraphs in the company policies.
2. **Answer:** the model reads them and replies.

To tell which step failed, the tool can skip the search and hand the model the correct paragraphs (I call this *frozen context*). It is an open-book exam with the book already open at the right page.

**Example.** If the model is still wrong with the right page in front of it, a better search will not help.

**Why it matters.** The two problems have completely different fixes, and guessing wrong wastes days.

### 6.3 Dashboard

**The problem.** Hundreds of saved records are not something a person wants to read one by one.

**What it does.** It is a web page on my own computer showing each test run:

- a score for each model on each kind of question;
- a line around each score showing the range the true score could be in;
- time and estimated cost;
- the questions each model got wrong, and which check they failed.

It only reads the data. Nothing can be changed from it.

**Why the lines matter.** "92%" sounds precise. If it comes from 11 right out of 12, the true figure could be anywhere from about 65% to 99%. A long line on a chart shows that at a glance.

### 6.4 Routing simulation

**The problem.** A clinic sends simple cases to a nurse and hard ones to a specialist. Could we send easy questions to a small, cheap model and hard ones to a big one? Choosing a model for each question is called *routing*.

**What it does.** It does not build that system. It asks "what would have happened if we had?" using answers already saved, so no model runs again. It tries several rules, such as:

- always use the smallest model;
- always use the biggest;
- use the cheapest one that did well enough in practice.

It also shows a perfect chooser who knows in advance which model will get each question right. Nobody can do that, but it tells you the most you could ever gain.

**To keep it fair,** a rule is chosen using *practice questions* and judged on separate *exam questions* it has never seen.

**Example.** The realistic rule matched "always use the biggest" (83% correct) and was only about 10% cheaper in simulated cost. Not worth building yet.

### 6.5 Release gate

**The problem.** A cheaper model looks promising. Someone wants to switch on Friday afternoon.

**What it does.** It compares the model in use (the *champion*) with the newcomer (the *challenger*) and gives one of three answers:

| Answer | Meaning |
|---|---|
| **Pass** | It meets the pass mark, and at worst it is only slightly behind |
| **Fail** | It is clearly worse, or below the pass mark |
| **Inconclusive** | There is not enough evidence either way |

"Slightly behind" means no more than 5 points out of 100. Inconclusive does not switch anything; I would have to overrule it and write down why. Every decision goes into a logbook that can be added to but not edited, and I can go back to the previous champion.

**Why it matters.** "We could not tell" is very different from "it is fine". This gate still has a flaw, which the next post shows.

### 6.6 Failure drills

**The problem.** Models, like any software, sometimes stop answering. You do not want to discover your backup plan is broken on that day.

**What it does.** It breaks a model **on purpose**, like a fire drill, and watches three defences:

- **Retry:** try again, in case it was a hiccup.
- **Fallback:** ask a backup model instead.
- **Circuit breaker:** after repeated failures, stop calling the broken model for a while. It works like a fuse that trips, then is tested again later.

**Example.** I made the first model fail every time. The first three questions tried it twice each, then used the backup. The breaker then tripped, and the next four went straight to the backup. All seven were answered.

The tool can also estimate how an unreliable model would change which choice is best. Drills are clearly labelled so they are not mistaken for real results.

### 6.7 Replay demo

**The problem.** My results live on my laptop. To check them, you would need the project, the models and hours of computing.

**What it does.** It packs saved results into a folder of web pages. Anyone could open it and browse the scores without running any AI. It is a recording of the match, not a new match, and the page says so.

Before packing, it leaves out what the models wrote (unless I ask for it), and refuses to continue if it spots something that looks like a password. I have not published it online yet.

**Why it matters.** "Trust me, it worked" is weak. "Here are the records" is better.

All seven work on my laptop with models running locally. I have not tested any paid cloud model.

---

## 7. Why I made these choices

| What I did | Why |
|---|---|
| Built it, although tools exist | I wanted to understand the whole loop, and to have a project that shows that understanding |
| The tester makes every model call itself, with no gateway in between | If another layer quietly retries or switches models, the timings and costs are wrong |
| Plain code marks the answers, not another AI | Same answer, same mark, every time, and I can read the rule that failed it |
| Used a made-up company | No real company data, and I control what the correct answer is |
| Kept the assistant and the tester apart | So the measuring tool cannot be tuned to the thing it measures |
| Ran everything locally | No bills while learning, and a check on whether local models are good enough |
| Used one application and a single-file database | No servers to run, on a laptop with little spare memory |
| Versioned every configuration | So any result can be traced to exactly what produced it |
| Wrote pass marks before running | So I could not move them to suit a favourite model |
| Labelled every result `Mock`, `LiveLocal`, `LiveCloud` or `Replay` | So a fake test result can never pass as a real one |

The trade-off of building it myself: I had to write retry, backup and circuit-breaker code that a ready-made gateway would have given me.

---

## 8. What it is built with

| Tool | What I use it for |
|---|---|
| **.NET 10 and C#** | The whole tester, the assistant and the command line |
| **Microsoft.Extensions.AI** | One common way to talk to models |
| **OllamaSharp** | Connecting .NET to Ollama |
| **Ollama** | Running the models on my laptop |
| **Llama 3.2 (1B, 3B), Qwen 3.5 (4B)** | The models being tested (free to download, each under its own licence) |
| **nomic-embed-text** | Turns text into numbers so the assistant can search the policies |
| **SQLite** | Storing every call, answer, mark and decision |
| **OpenTelemetry** | A standard way to trace each request, without recording what was said |
| **System.CommandLine, YamlDotNet** | The commands, and reading the policy files' headers |
| **React, TypeScript, Vite** | The dashboard |
| **xUnit** | Automated tests |
| **GitHub Spec Kit** | Writing specs before code |

Claude Code, which I used to write much of it, is a commercial tool and not open source.

---

## 9. How I built it: spec first, then code

I used **Claude Code** with **GitHub Spec Kit** for spec-driven development. Each of the seven features above was built this way, with its own spec.

```mermaid
flowchart LR
  C[Rules for<br/>the project] --> S[Spec<br/>what and why] --> P[Plan<br/>how] --> T[Task list] --> I[Code] --> V[Proof it works]
```

The project rules , Spec Kit calls this a "constitution" include:
- Never invent a result or a number.
- A feature is not done until its tests have run.
- Never weaken a test to make it pass without writing down why.
- Never spend money on AI calls without explicit permission.

---

## 10. What you can take away

You do not need my code to use these.

1. **Write down "good enough" before you test.** A score means little without a pass mark chosen in advance.
2. **Count cost per correct answer**, not cost per call. The cheapest call can be the most expensive result.
3. **Read the wrong answers before switching models.** The fix may be one sentence in the prompt. The next post shows one.
4. **Treat a change to a prompt, model or setting as a release.** Test it first and keep a way back.
5. **Ask "how many questions, and what range?"** for any score or green tick.
6. **Allow "we cannot tell" as a result.** Forcing a yes or no invents certainty.
7. **Use ordinary code where it can do the job**, such as checking a number. It is cheaper and repeatable.
8. **Estimate the best case before building something clever.** If perfect routing saves little, skip the router.
9. **Save the answers, not just the scores.** You can then fix a marking mistake without running the models again.
10. **When an AI writes your code, write the requirements yourself** and ask for proof that they were met.

---

## What's next

How the 3 small local models get tested, and how the three models performed, and an analysis of wrong answers.
