# Running the Whole Crew

<!-- STATUS: first draft (2026-12-21). Voice: style/voice-guide.md. Lines <= 66 chars in code blocks. -->

Have you ever watched a busy restaurant kitchen through the window? Each cook has a station: one grills, one prepares the salads, one does the sauces. Plates move from station to station, fast. And at the end there is a counter, called **the pass**, where the head chef looks at every plate before it goes to a customer. A plate with a mistake never leaves the kitchen. It goes back.

That is our crew. Eight agents, each one at its station, passing work to the next. And you are the chef at the pass.

In Parts 2 to 4 we met each agent alone, one chapter at a time. Now let's run them all together. We will see the three ways to run the crew, decide where the gates belong in a real team, and look back at the journey of one hallucination, which is the best argument I know for why the pass exists.

## What you will learn

By the end of this chapter you will be able to:

- explain **orchestration** in simple words: stages, handoffs and gates;
- run the whole crew in three ways: from the **Studio**, from the **terminal** and from **code**;
- give the crew **project context** so its work fits your product;
- map each agent to a moment in your team's work: refinement, planning, pull requests, CI;
- decide **which gates must be human** and which can be automatic, and why;
- recognize the two ways gates fail: nobody reads them, or there are too many.

## The fundamental, done by a human

### Orchestration

**In one sentence:** orchestration is deciding who works when, passing each one's work to the next, and checking it at the right moments.

**An everyday example.** The restaurant kitchen. The head chef does not cook every dish. They decide the order, make sure each station gets what it needs, and check the plates at the pass.

Three words carry the whole idea:

- **Stage**: one step of the work, done by one agent (or one person). Our crew has eight.
- **Handoff**: the moment one stage gives its work to the next. In GenQA Studio, every handoff is a structured artifact: stories, a review, an architecture, a plan, cases, code, a review, a bug report.
- **Gate**: the check at a handoff. Code checks what it can; a person decides.

### The crew in your team's week

Teams already have moments where this work happens. The crew does not replace those moments; it prepares the material for them.

| Team moment | Agents | Who approves |
|---|---|---|
| Backlog refinement | Requirements Analyst, Static Tester | Tester with the product owner |
| Sprint planning | Test Architect, Test Planner | Test lead with the team |
| During the sprint | Test Designer, Automation Engineer | Tester |
| Pull request | Peer Reviewer | A person who did not write it |
| A red CI build | Bug Reporter | Tester, before anything is filed |

Read the right-hand column again. Every row has a person. The crew changes *how fast* the material arrives at each moment, not *who decides* in it.

### The journey of one hallucination

In Chapter 1 we gave it a name: a hallucination. Here it is, one invented sentence, and the journey it took through the crew.

Before we choose where the gates go, let's look back at something we followed through the whole book. In Chapter 4 the Requirements Analyst added a business rule that nobody wrote: *"Email must be a valid address format."* Here is what happened to that one sentence:

{width: "95%"}
![The journey of one hallucination through the crew. One line to fix at the first gate; a test, code and a review to undo at the end.](images/ch12-journey-of-an-invention.png)

1. **Requirements Analyst** (Chapter 4): invented the rule.
2. **Static Tester** (Chapter 5): did not catch it.
3. **Test Architect** (Chapter 6): made it "email validation" in the unit layer.
4. **Test Planner** (Chapter 7): planned around it silently.
5. **Test Designer** (Chapter 8): turned it into TC-05, with an invented message.
6. **Automation Engineer** (Chapter 9): turned TC-05 into code.
7. **Peer Reviewer** (Chapter 10): approved it.

At step 1, fixing it costs one deleted line. At step 7, it costs a test case, a test, a review, and maybe a bug report and a morning of a developer's time. The same principle we learned in Chapter 1, *early testing saves time and money*, applies inside the crew. **The first gate is the cheapest place to stop a mistake.**

So here is the first rule of gates: never skip the early ones. They look boring, the work looks fine, and that is exactly where an invention is cheapest to remove.

### Which gates must be human?

Not every gate needs the same attention. A simple way to decide:

- **Always human**: the first gate (the analysis), any gate on a **P1** feature, and the bug report before it is filed. These are where mistakes are cheapest to stop, most expensive to miss, or visible to other teams.
- **Can be automatic, with sampling**: low-risk stages on low-risk features, when every code check passes. *Sampling* means a person still reads, say, one run in five, so the automatic gate stays honest.

Two ways gates fail, both very human:

- **Rubber-stamping**: clicking "approve" without reading. After the tenth green run, it is tempting. A gate that is never rejected is not a gate; it is a delay.
- **Gate fatigue**: so many gates, on so many tiny things, that people stop paying attention to all of them. Fewer gates, on the moments that matter, work better than a gate on everything.

**Exercise 12.1 (paper).** Your team: one product owner, two developers, one tester. You run the crew on two features this sprint: the login lock (P1) and a change to the footer text (P3). For each of the eight stages, write *human* or *automatic*, for each feature. Then count your human gates. Could the tester do all of them this sprint?

## The agent does it

There are three ways to run the crew. Same agents, same gates, different places.

### 1. From the Studio

You already know this one from Chapter 3. On the **Studio** page, with **Step by step** checked, the crew stops after every agent and waits for **Approve and continue** or **Reject and stop**. Under the Run button, a line shows the tokens spent so far and how many answers came from the cache. It is the best way to learn, to demo, and to work on one feature with your team looking at the same screen.

### 2. From the terminal

For daily work, the terminal is faster. One command runs the whole crew:

```text
npm run pipeline -- login.md --gate
```

With `--gate`, it stops after every agent and asks you:

```text
Provider: mock · human gate after every agent

▶ Requirements Analyst... done in 1 ms
   Approve the requirements-analyst work and continue? [y/N] y
▶ Static Tester... done in 1 ms
   Approve the static-tester work and continue? [y/N] y
▶ Test Architect... done in 0 ms
   Approve the test-architect work and continue? [y/N] n
   Rejected. The crew stops here; review artifacts.json
   and run again.

Pipeline stopped. Artifacts in out
Tokens: 1166 in → 986 out
```

Notice the default answer is **N**. Pressing Enter without reading does not approve anything. A small design choice against rubber-stamping.

Other options you will use:

- `--context context.md`: the project context (see below).
- `--failures failures.json`: failed CI runs, for the Bug Reporter.
- `--stack "Next.js, Node.js"`: the tech stack, for the Test Architect.
- `--stop-after test-designer`: run only up to one agent.
- `--out ./out`: where to write the results.

The results are three things: `report.md`, a readable report to share with the team; `artifacts.json`, every artifact in structured form; and a `playwright/` folder with the generated test code.

### 3. From code

Teams that want the crew inside their own tools, a CI job or an internal portal, call it from code. This is where you see that a gate is just a question the crew asks before each handoff:

```typescript
const crew = new Orchestrator(createProvider(), {
  approve: async (agentId, run) => {
    // automatic gate: continue only if no error check failed
    return run.checks.every(
      (c) => c.passed || c.severity === "warning",
    );
  },
});

const result = await crew.run({ requirement, context });
```

In plain words: *run the crew; after each agent, approve automatically if no error-level check failed.* That is the "automatic gate" from the section above. To make it human, replace the rule with a question to a person: a button, a message, a review in your tool. To make it risk-based, approve automatically only for low-risk features. The crew does not care how you decide. It only needs a yes or a no.

### Giving the crew context

Every chapter showed that context is the difference between generic work and work that fits your product. Write it once, in plain words, in a file:

```text
# Context: Payroll portal

- Internal users only, about 2,000 employees.
- Security reviews every change to login.
- Policy: sessions expire after 8 hours of inactivity.
- Incidents: the lock logic failed twice this year.
- Supported: latest Chrome and Edge. No mobile app.
```

Pass it with `--context context.md` (or in the Studio's One-page plan). The Requirements Analyst, the Static Tester and the Test Planner read it. Now the Static Tester can find the contradiction between the 30-day "Remember me" and the 8-hour policy (Chapter 5), and the Planner knows the lock deserves extra depth (Chapter 7).

### Using it at work

Two practical habits for real projects:

- **One private workspace per project.** Keep each project's requirements, context files and results in its own private repository, with GenQA Studio as a dependency. GenQA Studio includes a template for this. Your client's or employer's documents never mix with anybody else's.
- **Confidential data stays local.** For sensitive projects, use a model that runs on your own machine (Chapter 13). Nothing leaves the computer.

## Judge the agent

This time, judge the **crew**, not one agent. Run it from the terminal with `--gate`, on the login requirement, and use everything you learned:

1. At the first gate, what do you reject or fix before saying yes?
2. Which gates would you make automatic for this feature? Careful: the lock is P1.
3. The run finished with all checks green except two warnings. Is the crew's work ready for the team?
4. What context file would you write for your own product?

**Discussion.**

1. **Fix the analysis before anything else**: remove the dashboard, the exact error message, the browser-close rule and the email format rule, and turn them into open questions (Chapter 4). One minute here saves every problem we found in Chapters 6 to 11.
2. **None.** This feature carries a P1 risk, so every gate is human. Automatic gates make sense on the footer text, not on the lock.
3. **No.** Green checks mean the *shape* is right. Every chapter showed problems of *meaning* that no check could see: inventions, weak tests, a race condition, a reviewer that approved too easily, a bug report against correct behavior. The crew's work is an excellent **draft**, delivered in seconds. The team receives it after the person at the pass has read it.
4. **Your answer is the most valuable thing in this exercise.** Users, policies, incidents, supported platforms, what "fast" means for you. An hour writing a good context file improves every run for months.

T> Measure your gates. If a gate has not rejected anything in a month, either the work is great, or nobody is reading. Pick one run and review it slowly to find out which.

## Under the hood (optional)

The crew is coordinated by `packages/core/src/orchestrator.ts`, about two hundred lines, and it is worth reading once:

- **`STAGES`** lists the eight agents in order. The order *is* the testing lifecycle.
- **`step()`** runs one agent, emits an event, and then calls `approve`. If the answer is no, the crew stops and reports `stopped`.
- **`previous`** holds the artifacts a person already approved, so a stage is never run, or paid for, twice.
- **Events** (`stage-started`, `stage-completed`, `gate-rejected`...) are what the Studio streams to the screen and the terminal prints. Your own tools can listen to them too.

The terminal command lives in `packages/core/scripts/run-pipeline.ts`. The `--gate` option is about fifteen lines: it asks the question, reads your answer, and returns yes or no to `approve`.

## Summary

- **Orchestration** is deciding who works when, passing the work along, and checking it: **stages**, **handoffs** and **gates**.
- The crew fits the moments your team already has: refinement, planning, the sprint, pull requests, red builds. Each moment keeps a person who decides.
- **The first gate is the cheapest.** One invented sentence travelled through seven agents; at the first gate it was one line to delete.
- Gates can be **human** or **automatic with sampling**. P1 features, the first gate and bug reports stay human. Watch for **rubber-stamping** and **gate fatigue**.
- Run the crew from the **Studio** (learning, demos), the **terminal** with `--gate` (daily work) or **code** with an `approve` rule (your own tools).
- A **context file** written once makes every run fit your product.

In the next chapter, let's choose the engine behind the crew. We will compare the mock, cloud models and local models on cost, privacy and quality, and learn how to measure which one is good enough for your work.
