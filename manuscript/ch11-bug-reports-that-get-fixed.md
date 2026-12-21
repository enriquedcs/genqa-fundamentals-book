# Bug Reports That Get Fixed

<!-- STATUS: first draft (2026-12-21). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. Lines <= 66 chars in code blocks. -->

Have you ever written a bug report that came back with "cannot reproduce"? Or one that sat in the backlog for three sprints, because nobody understood how serious it was? You found a real problem, and it still did not get fixed. In my experience, that is one of the most frustrating moments in a tester's week.

A bug report is not a complaint. It is a small product, written for a very specific reader: a busy developer who has five minutes and twenty other tickets. If that reader can understand the problem, reproduce it and judge its importance in those five minutes, the bug gets fixed. If not, it waits.

This chapter closes Part 4 and the testing lifecycle. Our TC-03 test from Chapter 9 just failed in the pipeline. Let's learn to turn a failure into a report that gets fixed, by hand, and then meet the last agent of the crew, the Bug Reporter. Be ready: this failure is the end of a story that started in Chapter 4.

## What you will learn

By the end of this chapter you will be able to:

- **classify a failure before reporting it**: product bug, test bug, environment problem or flaky test;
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
| **Flaky** | It fails sometimes, for no product reason | Five clicks raced and one attempt was lost |

Only the first one is a bug against the product. The others are bugs against **us**: our tests, our data, our environment. Reporting them as product bugs costs a developer time and costs you credibility. After two false alarms, people stop reading your reports.

So the rule is: **classify first, report second.** And when the evidence is not enough to be sure, say so, and choose the less severe explanation until you know more.

### Severity and priority are not the same

**In one sentence:** severity is how much it hurts the user; priority is how soon the business wants it fixed.

**An everyday example.** In a car, broken brakes are severe: someone can get hurt. A broken radio is not severe. But if you are about to sell the car tomorrow and the radio is the first thing the buyer will test, the radio may be your top priority tonight.

- **Severity** describes the impact: *critical* (people are blocked or harmed, data is lost, security fails), *major* (an important function is broken), *minor* (a workaround exists), *trivial* (cosmetic).
- **Priority** describes the order of work: P1 (now), P2 (this cycle), P3 (when possible).

They usually go together, but not always. A typo in the company name on the home page: trivial severity, P1 priority. A crash in a report that one internal user opens once a year: major severity, P3 priority. The tester proposes severity, because it is about facts. The business decides priority, because it is about plans. A good report gives both, and explains them.

### The anatomy of a report that gets fixed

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

### The bug lifecycle

**In one sentence:** a bug moves through states, from the moment you report it until someone confirms it is gone.

**An everyday example.** A package delivery: ordered, shipped, out for delivery, delivered. And sometimes: returned, lost, or delivered to the wrong address.

{width: "85%"}
![The bug lifecycle. The tester opens the loop and the tester closes it.](images/ch11-bug-lifecycle.png)

The usual path is **New → Triaged → In progress → Fixed → Verified → Closed**. A bug can also be **Rejected** (it is not a bug), marked as **Duplicate**, or **Deferred** to a later release. And if the verification fails, it goes back to **Reopened**.

Notice who is at both ends. The tester **opens** the bug, and the tester **verifies** the fix and closes it. That last step matters: a bug is not fixed when a developer says so; it is fixed when a test, run by someone else, proves it.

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

- **Classify before you report**: product bug, test bug, environment or flaky. Only the first is a bug against the product.
- **Severity** is the harm to users; **priority** is the order of work. The tester proposes severity; the business decides priority.
- A report that gets fixed has a clear **title**, **environment**, **preconditions**, numbered **steps**, an **expected** result from a real source, an **actual** result with facts only, and **evidence**.
- The **bug lifecycle** goes from New to Closed, and the tester verifies the fix.
- The Bug Reporter writes a polished report fast, and code adds real evidence from the log. But it can turn an invented expectation into a "critical" bug, and fill gaps with events that never happened.
- The invented rule from Chapter 4 completed its journey here. Every gate was a chance to stop it.

That completes the testing lifecycle, from a four-sentence requirement to a bug report. In Part 5, let's step back and look at the crew as a whole. In the next chapter, we will run all eight agents together, from the Studio, the terminal and code, and decide where the human gates belong in a real team.
