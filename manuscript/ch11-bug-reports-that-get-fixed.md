# Bug Reports That Get Fixed

<!-- STATUS: first draft (2026-12-21). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. Lines <= 66 chars in code blocks. -->

Have you ever written a bug report that came back with "cannot reproduce"? Or one that sat in the backlog for three sprints, because nobody understood how serious it was? And then there are the worst ones: the intermittent bugs. That slow response that appears one time in twenty, the timeout that only happens on Monday mornings, the error you *know* is there, but that disappears every time someone is watching. You found a real problem, and it still did not get fixed. In my experience, that is one of the most frustrating moments in a tester's week.

A bug report is not a complaint. It is a small product, written for a very specific reader: a busy developer who has five minutes and twenty other tickets. If that reader can understand the problem, reproduce it and judge its importance in those five minutes, the bug gets fixed. If not, it waits.

Now add AI to the picture. A red build used to mean a tester reading logs for an hour before writing a single line. Today an agent reads the error, the log and the trace in seconds and hands you a polished report: clear title, numbered steps, severity, priority, evidence. It looks exactly like the work of a senior tester. That is the good news, and also the danger, because a polished report is very easy to trust and very hard to question.

| What AI makes easier | What still needs you |
|---|---|
| Writing a clear report from a failure in seconds | Deciding if it is really a product bug |
| Pulling facts from long logs and traces | Checking every fact was really observed |
| Finding patterns across many failed runs | Confirming the pattern with the numbers |
| Grouping failures that are the same bug | Knowing if the expected result has a real source |

The skill moves again, as in every chapter: from *writing* the report to *judging* it before anyone else reads it.

This chapter closes Part 4 and the testing lifecycle. Our TC-03 test from Chapter 9 just failed in the pipeline. Let's learn to turn a failure into a report that gets fixed, by hand, and then meet the last agent of the crew, the Bug Reporter. Be ready: this failure is the end of a story that started in Chapter 4.

## What you will learn

By the end of this chapter you will be able to:

- explain what AI changes in bug reporting, and why a polished AI report still needs a person before it is filed;
- **classify a failure before reporting it**: product bug, test bug, environment problem or flaky test;
- report **intermittent bugs**, the ones that appear only sometimes, with a pattern instead of a single run;
- use AI to find patterns in many failed runs and to group duplicates, and check what it concludes;
- explain the difference between **severity** and **priority**, with examples;
- write each part of a good bug report: title, environment, steps, expected, actual, evidence;
- follow a bug through its **lifecycle**, from new to closed;
- judge an AI-written bug report, and notice when it reports something it never saw.

## The fundamental, done by a human

### First, ask: is it really a product bug?

**In one sentence:** before you write a bug report, find out *what* failed: the product, the test, the environment, or just bad luck.

**An everyday example.** Your car does not start. Before calling the mechanic, you check: is there fuel? Is it the right key? Did you leave the lights on all night? Most of the time, the engine is fine.

A red test has four possible causes:

| Cause | What it means | Login example |
|---|---|---|
| **Product bug** | The software does the wrong thing | The account never locks |
| **Test bug** | The test expects the wrong thing | The test waits for a text the design never had |
| **Environment** | Data, configuration or network failed | The test user was already locked from an earlier run |
| **Flaky test** | The test fails sometimes, for no product reason | Five clicks raced and one attempt was lost |

Only the first one is a bug against the product. And a small warning about words: a *product bug* is a bug in the product, wherever you find it, in staging or on your laptop. It is not the same as a *production bug*, which only says the bug appeared in production, with real users. Our TC-03 failed in staging: if it is a product bug, we caught it before it became a production bug. That is the whole point of testing. The others are bugs against **us**: our tests, our data, our environment. Reporting them as product bugs costs a developer time and costs you credibility. After two false alarms, people stop reading your reports.

So the rule is: **classify first, report second.** And when the evidence is not enough to be sure, say so, and choose the less severe explanation until you know more.

**With AI.** Remember the car that does not start: check the fuel before calling the mechanic. AI is fast at proposing a class, and it reads the error and the log better than most of us at 9 a.m. But agents tend to blame the product, because the failure *looks* like a product problem. Ask for the evidence behind the class, and look at the other three causes yourself before you accept "product bug".

Careful with one trap: **a flaky test is not the same as an intermittent bug.** A flaky test fails because the *test* is unstable. An intermittent bug fails because the *product* is unstable, only sometimes. Both look the same in a red build: a failure that does not always happen. The difference is where the problem lives, and the next section shows how to find out.

### Intermittent bugs: the ones that hide

**In one sentence:** an intermittent bug is a real problem in the product that only appears sometimes, under conditions you do not control yet.

**An everyday example.** Your car makes a strange noise, but only on cold mornings, only after a few minutes of driving. You take it to the mechanic at noon, and of course, it is silent. The noise is real. You just have not found the conditions that wake it up.

Latency problems, timeouts, race conditions between two requests, a cache that expires at the wrong moment, a server that is slow only under load: these are the classic intermittent bugs. They are real, they hurt users, and they are the most likely to come back with "cannot reproduce".

The trick is to stop trying to reproduce them *once* and start **collecting a pattern**:

1. **Measure how often.** Run the test many times and count: *"fails 3 out of 20 runs"* is evidence; *"sometimes fails"* is an opinion.
2. **Write down the conditions of every failure.** Time of day, environment, load, browser, data, what ran just before. Look for what the failures have in common.
3. **Keep the facts from each failure.** Timestamps, request IDs, response times, traces and logs. A latency bug without timings is a rumor.
4. **Compare with the runs that passed.** If the failures happen when the response takes more than 3 seconds, and the passes when it takes less, you have just found the condition.
5. **Report the pattern, not one run.** *"Login times out in 3 of 20 runs, always when the auth service responds in more than 3 s; traces attached."* That report gets fixed.

And before calling it a product bug, rule out the test: is it a sleep, a shared user, a race in the test code (Chapter 9)? If the test is clean and the failures still follow a pattern, the product is the one with the problem.

**With AI.** Remember the car on cold mornings: the pattern hides in many runs, not in one. This is a great job for AI: give an agent the logs and timings of fifty runs and ask it to find what the failures have in common. Machines are patient with large piles of data in a way people are not. But check its conclusion against the numbers yourself, and remember: "cannot reproduce" does not mean "not a bug". It means "not reproduced yet".

### Severity and priority are not the same

**In one sentence:** severity is how much it hurts the user; priority is how soon the business wants it fixed.

**An everyday example.** In a car, broken brakes are severe: someone can get hurt. A broken radio is not severe. But if you are about to sell the car tomorrow and the radio is the first thing the buyer will test, the radio may be your top priority tonight.

- **Severity** describes the impact: *critical* (people are blocked or harmed, data is lost, security fails), *major* (an important function is broken), *minor* (a workaround exists), *trivial* (cosmetic).
- **Priority** describes the order of work: P1 (now), P2 (this cycle), P3 (when possible).

They usually go together, but not always. A typo in the company name on the home page: trivial severity, P1 priority. A crash in a report that one internal user opens once a year: major severity, P3 priority. The tester proposes severity, because it is about facts. The business decides priority, because it is about plans. A good report gives both, and explains them.

**With AI.** Remember the brakes and the radio. AI can propose a severity, and with the acceptance criteria and the risk map in its context it often gets it right. But two things to watch. First, agents tend to **inflate**: a failure on a login page "sounds" critical, so it becomes critical, before anyone knows if the product is even wrong. Second, AI cannot know the business plans behind **priority**: the release next week, the client demo, the contract. Use the AI's proposal as a starting point, read its reason, and let the people who own the plans decide priority.

### The anatomy of a report that gets fixed

**In one sentence:** a good report lets a busy developer understand, reproduce and judge the problem in five minutes.

**An everyday example.** A good recipe: the name of the dish, what you need before you start, the steps in order, and a photo of how it should look. If a step is missing, you end up with a different dish.

Here are the parts, in the order a developer reads them:

1. **Title.** What is wrong, where, when. *"[Login] Account is not locked after the 5th failed attempt"* tells the story. *"Login test failed"* does not: it describes the test, not the product.
2. **Environment.** Where it happened: environment, browser, build.
3. **Preconditions.** What must be true before step 1: the user, the data, the settings.
4. **Steps to reproduce.** Numbered actions a person can follow by hand, with the exact data.
5. **Expected result.** What should happen, quoted from the acceptance criteria. Not from memory, not from imagination.
6. **Actual result.** What happened instead. Facts only.
7. **Evidence.** Error messages, status codes, screenshots, traces. Things the reader can check.
8. **Severity, priority and classification**, with one line of reasoning.

Two more habits make a big difference. **One problem per report**, so each one can be fixed and closed on its own. And **neutral words**: describe the behavior, never the person. *"The lock is not applied"* is a fact; *"someone forgot the lock again"* is a fight.

**With AI.** Remember the recipe with the photo of the dish. AI writes beautiful recipes: every field filled, every step numbered, neutral words every time. That is exactly the risk. A model fills every field even when it does not know the answer, so a missing fact becomes an invented one. Before you trust an AI report, check two fields with extra care: the **expected result** (where does it come from? quote the story) and the **actual result** (was every sentence really observed in the evidence?). You will see why in a few minutes.

### The bug lifecycle

**In one sentence:** a bug moves through states, from the moment you report it until someone confirms it is gone.

**An everyday example.** A package delivery: ordered, shipped, out for delivery, delivered. And sometimes: returned, lost, or delivered to the wrong address.

{width: "85%"}
![The bug lifecycle. The tester opens the loop and the tester closes it.](images/ch11-bug-lifecycle.png)

The usual path is **New → Triaged → In progress → Fixed → Verified → Closed**. A bug can also be **Rejected** (it is not a bug), marked as **Duplicate**, or **Deferred** to a later release. And if the verification fails, it goes back to **Reopened**.

Notice who is at both ends. The tester **opens** the bug, and the tester **verifies** the fix and closes it. That last step matters: a bug is not fixed when a developer says so; it is fixed when a test, run by someone else, proves it.

**With AI.** Remember the package delivery. AI helps along the way: it can spot that a new failure is a **duplicate** of an open bug, summarize a long discussion for the triage meeting, or suggest which tests to re-run after a fix. What it should not do is move a bug to *Verified* or *Closed* on its own. "Delivered" means someone opened the door and saw the package. A bug is closed when a real test run, reviewed by a person, shows it is gone.

**Exercise 11.1 (paper).** The coupon feature from Chapter 3: a customer applies a 50% coupon to a 100 MXN order and the total shows -50 MXN. Write the full report: title, environment, preconditions, steps, expected (quote the rule!), actual, evidence, severity, priority and classification.

## The agent does it

Our TC-03 test failed in the pipeline. Here is what the test runner left behind:

```text
TC-03 fifth failed attempt locks the account
Error: expect(locator).toContainText(expected)
Expected substring: "locked for 15 minutes"
Received string:    "Email or password is incorrect"
POST /auth/login responded HTTP 401
attachments: trace.zip, screenshot-tc03.png
staging · chromium 131 · build 2026.12.08-rc1
```

Open GenQA Studio and click the **Bug Reporter** module. The failure is already loaded. Click **Run Bug Reporter**.

{width: "90%"}
![The Bug Reporter's result: classification, severity and priority, steps, expected and actual results, and evidence.](images/ch11-module.png)

The report reads like the work of a senior tester:

- **Title:** *[Login] Account is not locked after the 5th failed attempt*
- **Classification:** product bug · **Severity:** critical · **Priority:** P1
- **Environment:** staging, Chromium 131, build 2026.12.08-rc1
- **Preconditions:** user locked@example.com exists with 0 failed attempts
- **Steps:** open /login; log in with locked@example.com and a wrong password five times; observe the message
- **Expected:** *US-02: after the 5th failed attempt the account is locked for 15 minutes and the alert says so.*
- **Actual:** *The 5th attempt shows the generic error again and a 6th attempt is still accepted by the server (HTTP 401, not 423).*
- **Evidence:** trace.zip, plus HTTP status 401 and the screenshot, both added by code
- **Suspected area:** auth service, failed-attempt counter

And four checks, all green: the title is under 100 characters, it describes the problem and not the test, expected and actual differ, and there is evidence.

## Read the agent (short code)

The Bug Reporter has one piece of code you will like: it reads the error and the log and pulls out the **facts**, so they are in the report even if the model forgets them. Simplified:

```typescript
function extractEvidence(failure) {
  const text = failure.error + "\n" + failure.log;
  const evidence = new Set<string>();
  // status codes like 401 or 500
  for (const m of text.matchAll(/\b([45]\d{2})\b/g))
    evidence.add(`HTTP status ${m[1]}`);
  // timeouts and JavaScript errors
  for (const m of text.matchAll(/Timeout \d+ms exceeded/g))
    evidence.add(m[0]);
  // attachments: traces, screenshots, videos
  for (const m of text.matchAll(/trace\.zip|screenshot\S*\.png/g))
    evidence.add(`Attachment: ${m[0]}`);
  return [...evidence];
}
```

In plain words: *find status codes, timeouts and attachments in the text, and add each one to the evidence.* The model wrote only "trace.zip"; code added "HTTP status 401" and the screenshot. Facts from the log, not from the model's memory.

## Judge the agent

This is the last judge exercise of the lifecycle, and the most important. Read the report as if you were the developer who receives it at 9 a.m. Before you read on, answer:

1. Look at the failure again. What did the test *expect*, and where did that text come from?
2. Find a fact in the report that is **not** in the failure output.
3. Is "product bug" the only possible classification? Use the four causes.
4. Here is a twist: could the product be behaving *correctly*?
5. Send, fix or hold?

**Discussion.**

1. **The test expected a text that nobody specified.** *"locked for 15 minutes"* was invented by the Test Designer in Chapter 8, hard-coded by the Automation Engineer in Chapter 9, and now it is the *expected result* of a critical bug. The report even quotes US-02 to support it, but US-02's criteria say the account is locked, not what the alert says. The oracle of this bug is an invention.
2. **"A 6th attempt is still accepted by the server" never happened.** The test made five attempts, not six. And "not 423" assumes a status code that the requirement never mentions. The model filled the actual result with a likely story. The actual result must contain only what the evidence shows.
3. **No, and the agent's own rules say so.** Its instructions say: *if the evidence is not enough to be sure, prefer the less severe class.* Look at the four causes. **Test bug**: the expected text was invented. **Flaky**: the five-click loop from Chapter 9 can lose an attempt. **Environment**: the shared locked@example.com user may not have been reset; the precondition "0 failed attempts" is an assumption, and the agent's own note in Chapter 9 said a reset hook was missing. **Product bug**: possible, but not proven.
4. **Maybe the product is right.** Remember risk R-03 from Chapter 4: *error messages must not reveal whether an email is registered.* A login that shows the same generic error for a locked account is a common, deliberate security choice: it does not tell an attacker that the account exists and is now locked. If that is the design, the product is perfect, and this "critical bug" would send a developer to break a security control. The only way to know: try to log in with the **correct** password after the 5th failure. If it is rejected, the lock works.
5. **Hold it.** Do not send this report. Rerun the test with a fresh user and a wait after each attempt, check the trace, and try the correct password on the locked account. Then write the report, or close the test bug. Ten minutes of investigation can save a team a day and a security hole.

Look at what happened across Part 2, 3 and 4. A rule invented in Chapter 4 became an architecture decision, a test case, a test, and now a critical bug report against a product that may be working correctly. Eight agents, eight gates, and the story only ends well if a person stops it. **This is why the gate exists.** Not because the agents are bad: they did fast, structured, impressive work. Because they trust each other's work, exactly as written, and only a person asks "where did this come from?".

W> Before you send any bug report, human or AI: check that the expected result comes from a real source, and that the actual result contains only what the evidence shows. A confident report built on an invented oracle is worse than no report.

## Under the hood (optional)

The Bug Reporter lives in `packages/core/src/agents/bug-reporter.ts`. Its instructions carry this chapter's rules: classify first, prefer the less severe class when unsure, a title that describes the problem, numbered steps with data, expected from the acceptance criteria, evidence with facts only, severity for impact and priority for urgency.

Its four checks verify the shape: title length, no "test failed" in the title, expected different from actual, and some evidence. They cannot verify that the expected result has a real source, or that the actual result was really observed. Those two checks are yours, and they are the ones that matter.

In the Studio, the Bug Reporter only runs when a failed run is provided: on the Studio page, check *Include a failed CI run*. From the terminal, pass `--failures failures.json` with the failures from your CI.

## Summary

- AI writes polished reports and reads long logs in seconds. The skill moves from **writing** the report to **judging** it before it is filed.
- **Classify before you report**: product bug, test bug, environment or flaky test. Only the first is a bug against the product.
- **Intermittent bugs** are real: collect a **pattern** (how often, under which conditions, with timings and traces) instead of one run. "Cannot reproduce" means "not reproduced yet".
- **Severity** is the harm to users; **priority** is the order of work. The tester proposes severity; the business decides priority.
- A report that gets fixed has a clear **title**, **environment**, **preconditions**, numbered **steps**, an **expected** result from a real source, an **actual** result with facts only, and **evidence**.
- The **bug lifecycle** goes from New to Closed, and the tester verifies the fix.
- The Bug Reporter writes a polished report fast, and code adds real evidence from the log. But it can turn an invented expectation into a "critical" bug, and fill gaps with events that never happened.
- The invented rule from Chapter 4 completed its journey here. Every gate was a chance to stop it.

That completes the testing lifecycle, from a four-sentence requirement to a bug report. In Part 5, let's step back and look at the crew as a whole. In the next chapter, we will run all eight agents together, from the Studio, the terminal and code, and decide where the human gates belong in a real team.
