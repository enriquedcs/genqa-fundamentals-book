# Meet GenQA Studio

<!-- STATUS: first draft (2026-12-19). Voice: style/voice-guide.md. Screenshots taken with the mock model, genqa-studio branch studio-human-gate. -->

Have you ever been handed a new tool on your first day and told "it's easy, just play with it"? Some testers click everything at random. Others are afraid to touch anything. Both miss the point.

The best testers I have worked with do something in between. They explore with a purpose. They pick a goal, they walk through the tool like a tourist with a guidebook, they write down what surprises them, and in one hour they know more than people who have used it for a month.

That is exactly what we will do in this chapter. We will open GenQA Studio, the companion platform of this book, and take a guided tour with the mock model: no API key, no cost, no risk. By the end, you will have seen every idea from Chapters 1 and 2 on your screen, and you will have found at least one surprise. I promise there is one waiting for you.

## What you will learn

By the end of this chapter you will be able to:

- explore a new tool with a charter, the way an exploratory tester does;
- start GenQA Studio on your computer and know what the mock model is (and what it is not);
- run one agent from its module page and read everything its result card shows;
- run the whole crew step by step, and approve or reject the work at each gate;
- explain why a tool that always gives the same answer is great for learning and useless for real testing.

## The fundamental, done by a human

The fundamental behind this chapter is **exploratory testing with a charter**. A *charter* is a one-sentence mission for a time-boxed session. It keeps you focused without writing a script in advance. A popular template, from Elisabeth Hendrickson's book *Explore It!*, goes like this:

> Explore *(target)* with *(resources)* to discover *(information)*.

Here is ours for today:

> Explore **GenQA Studio** with **the login requirement and the mock model** to discover **how the crew works, what each screen tells me, and where I can still make a decision**.

During the session, an exploratory tester keeps short notes in four buckets. Prepare them now, on paper or in a text file:

| Bucket | What goes in it |
|---|---|
| **Observations** | What the tool does. "The module page shows how long the agent took." |
| **Questions** | What you do not understand yet. "Why does it say mock-1?" |
| **Surprises** | Anything that did not behave as you expected. These are the gold. |
| **Ideas** | Things you would try with more time, or improvements you would suggest. |

Time box: one hour, including setup. Let's go.

## Getting it running

The Studio runs on your own computer. If you have never used a terminal, do not worry: Appendix A walks you through every step, including how to install Node.js, the only thing you need before you start. If you are comfortable with a terminal, these are the commands:

```text
git clone https://github.com/enriquedcs/genqa-studio.git
cd genqa-studio
npm install
npm run dev
```

When the last command says it is ready, open `http://localhost:3000` in your browser.

You did not configure any AI model, and that is on purpose. By default the Studio uses the **mock model**: a fake model that always returns the same prepared answers about the login requirement. It costs nothing, it needs no internet connection to an AI provider, and it gives everybody reading this book exactly the same results, so we can talk about them together. You will connect a real model later in the book, when it matters.

T> The commands and versions in this book can change over the years. If a step does not work, check Appendix A and the README of the genqa-studio repository first; they are kept up to date.

## First stop: The home page

{width: "90%"}
![The home page of GenQA Studio: the crew of eight agents, one per stage of the testing lifecycle.](images/ch03-home.png)

The first screen is a map of the whole book. Under **The crew** you see eight numbered rows, one per agent, in the order of the testing lifecycle: Requirements Analyst, Static Tester, Test Architect, Test Planner, Test Designer, Automation Engineer, Peer Reviewer and Bug Reporter. Each row says which testing fundamental it covers, in small green letters (requirements analysis, static testing, test architecture and so on), and which chapter of this book teaches it. Those are the chapters of Parts 2 to 4.

Scroll down and you find three short columns: **AI drafts**, **Code verifies**, **You sign off**. Sound familiar? It is the rule of this book, printed on the front door.

At the top there are two buttons. **Open the Studio** runs the whole crew; **Try one module** runs a single agent. We start small.

**Note it.** Write one observation and one question in your notes before you move on.

## Second stop: One agent, one module

Click the **Static Tester** row. You already know this agent from Chapters 1 and 2, so it is the perfect place to start.

{width: "90%"}
![A module page after a run: the list of modules on the left, the Run button, and the result card with the agent's work.](images/ch03-module.png)

The page has three parts:

1. **On the left**, the list of all modules, so you can jump between agents.
2. **At the top**, the requirement. Our login requirement is already there, ready to use.
3. **The Run Static Tester button.** Click it.

After a moment a **result card** appears. Read it slowly, top to bottom, because every chapter from now on will ask you to judge one of these:

- **The header** shows the agent's name and, on the right, which model answered, how long it took and how many tokens went in and out, for example `mock-1 · 51 ms · 582 → 174 tokens`. Tokens are how models read and how cloud models charge; Chapter 13 explains why that number matters. If the agent needed a second attempt (Chapter 2, step 3), it says so here too.
- **The work itself.** For the Static Tester: a testability meter (62 out of 100) and a table of findings with an ID, a type, where the problem is, the issue and a suggestion.
- **A small `code` tag** next to some finding IDs. That is the finding that code added, not the model: the vague word "user-friendly". You predicted this in Chapter 1. Now you see it.
- **Code checks**, at the bottom: how many passed, and a mark next to each one. A ✖ is an error, a ⚠ is a warning, exactly as in Chapter 2.
- **JSON**, a folded section. Open it if you are curious: it is the structured "form" the agent returned. You do not need to read it; it is there so nothing is hidden from you.

There is one more fold, **Artifacts this agent built on**. Open it. The Static Tester did not work alone: it used the user stories from the Requirements Analyst, which ran first. Remember the prompt in Chapter 2? Here it is, in real life.

**Note it.** How many findings did the model write, and how many did code add?

## Third stop: The whole crew, step by step

Click **Studio** in the top menu. This is the main stage.

On the left you have the requirement. On the right, a **Tech stack** field (the Test Architect will use it), and two checkboxes:

- **Include a failed CI run for the Bug Reporter**: gives the last agent a failed test to report. Leave it checked.
- **Step by step: stop after each agent for my approval**: this is the human gate. It is checked by default, and for good reason.

Click **Run pipeline**.

{width: "90%"}
![Step by step: the Requirements Analyst and the Static Tester have finished, and the crew waits for your decision.](images/ch03-gate.png)

The Requirements Analyst runs, and then the crew **stops**. A panel appears: **Your decision.** Below it you see the agent's work and its code checks. On the left, a timeline shows every agent: a check mark when it has finished, nothing while it is waiting, and an X if it was rejected.

You have two buttons:

- **Approve and continue**: the work becomes the input of the next agent, and the next agent starts.
- **Reject and stop**: the crew stops here. Nothing after this agent runs.

Approve the Requirements Analyst. The Static Tester runs and the crew stops again, as in the figure. Approve it too.

Now the Test Architect runs. Read its work, and this time, click **Reject and stop**. Look at the timeline: the Test Architect is marked as rejected, and every agent after it is still waiting. The status line says that you stopped the crew at the gate.

That is the most important click in this book. Not because rejecting is good, but because **the decision was yours**. Nothing moved forward without you.

Click **Run pipeline** again and approve every stage until the end, so you can see the Automation Engineer's Playwright code and the Bug Reporter's report. Do not try to understand them yet; we have whole chapters for those.

T> If you uncheck **Step by step**, the crew runs from start to end without stopping, and you review everything afterwards. That is useful for demos and when you only want to look. For real work, keep the gate.

## Last stop: The surprise

Here is the surprise I promised. Go back to the **Static Tester** module. Delete the login requirement and paste the second example from the repository, the coupon feature:

```text
# Feature: Coupon at checkout

Customers can apply one coupon code per order at checkout.
Coupons give a percentage discount (5% to 50%)
or a fixed amount in MXN.
A coupon expires at 23:59 on its end date (America/Mexico_City).
The discount cannot make the order total lower than $0.
Invalid or expired coupons show an appropriate message.
Coupons cannot be combined with items already on sale, etc.
```

Click **Run Static Tester**.

Did you see it? The findings still talk about **login**: response time, the lockout counter, the locked-user message. The agent reviewed a coupon feature and reported problems of a login feature.

Before you read on, write it in your **Surprises** bucket, and try to explain it with what you learned in Chapter 2.

Here is the explanation. The mock model is not a model at all. It does not read your requirement; it always returns the same prepared answer about login. That is why everybody reading this book sees the same results, and why the Studio's own automated tests are stable. It is a **test double**, the same idea as a stub or a fake in your test suites: perfect for learning the tool and for testing the Studio itself, useless for testing your product.

But look carefully at the coupon run, because not everything was fake. Find the findings with the `code` tag. Code flagged **"appropriate"** and **"etc"**, two vague words that really are in the coupon requirement. The model part was a recording; the code part was real. That is "code verifies" again, working even when the AI is not.

W> Whenever you see impressive AI output in a demo, ask the question you just learned: is this a real model reading my input, or a prepared answer? A good tester asks it about every tool, not only this one.

## The agent does it

Let's put the tour together, the way the rest of the book will work. Run the whole crew one more time, step by step, and at each gate do three things before you click:

1. **Read the work**, not only the checks.
2. **Read the checks**, and for any ⚠ or ✖, find the part of the work it refers to.
3. **Decide**, and say in one sentence why. Out loud is fine. Your cat will not judge you.

You will notice that some stages are easy to approve and others make you hesitate. That hesitation is a skill. In Parts 2 to 4, one chapter per agent, we will turn it into knowledge: what a good test plan looks like, what a good test case looks like, what good test code looks like, so your decision at each gate is fast and sure.

## Judge the agent

This time you are not judging an agent's findings. You are judging your own exploratory session. Look at your four buckets and answer:

1. **Did you meet your charter?** Can you explain how the crew works, what each part of the result card tells you, and where you make a decision?
2. **What was your biggest surprise?** If it was the mock answering about login, good. If you found something else, even better. Write it down; it may be a real bug. If it is, the genqa-studio repository on GitHub welcomes issues.
3. **Which questions are still open?** Keep them. Most of them are answered in the next chapters, and it feels great to cross them out.
4. **One idea.** If you could change one thing in the Studio, what would it be?

Now compare your notes with mine:

- **Observations**: the order of the crew follows the testing lifecycle; every result card shows the model, time and attempts; the gate stops after every agent.
- **Questions**: what does the Test Architect do with the tech stack? Why is the testability score 62?
- **Surprises**: the mock answers about login whatever I paste, but code still flags the real vague words.
- **Ideas**: a field to write *why* I rejected a stage, so the next run can learn from it.

If your notes look like this, you are not a beginner with this tool anymore.

## Under the hood (optional)

Curious about what happens when you click a Run button? Each module page sends your requirement to the Studio's own small server, at an address that ends with the agent's name:

```text
POST /api/agents/static-tester
{ "requirement": "Feature: Login ..." }
```

The server runs the agent, and every agent it builds on, and sends back the result cards. The Studio page, step by step, does something similar at `/api/pipeline`: it asks for one stage at a time and sends along the work you already approved, so earlier agents are not run again.

And which model answers is decided by one setting, `GENQA_PROVIDER`. When it is not set, the value is `mock`. Chapter 13 shows the other options.

You do not need any of this to use the Studio. It is here so you know there is no magic, only small, readable pieces.

## Summary

- **Exploratory testing with a charter** is a fast, focused way to learn any new tool: a one-line mission, a time box, and notes in four buckets.
- GenQA Studio runs on your computer. By default it uses the **mock model**, which needs no key and gives everybody the same results.
- A **module page** runs one agent. Its **result card** shows the model, time and attempts, the work, the `code`-tagged findings, the code checks and the raw JSON.
- The **Studio page** runs the whole crew. In **step-by-step** mode it stops at a **gate** after each agent: **Approve and continue** or **Reject and stop**.
- The mock is a **test double**: it ignores your requirement and returns a prepared answer. Code checks still run for real.

In the next chapter, let's start the testing lifecycle where quality really begins: in the requirement. We will turn the login requirement into user stories, acceptance criteria and a risk map by hand, then watch the Requirements Analyst do it, and find out what it invented.
