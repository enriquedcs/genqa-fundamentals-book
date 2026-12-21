# Reviewing Tests Like Code

<!-- STATUS: first draft (2026-12-20). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. -->

Have you ever seen a test suite with hundreds of tests, all green, and a production bug that every one of them should have caught? I have, more than once. When the team looked closer, the tests were running, but many of them were not really *checking* anything. They clicked through the screens, asserted that a page existed, and passed. A green suite that cannot fail is worse than no suite, because it gives everybody confidence they did not earn.

Developers review each other's code before it is merged. Test code deserves the same review, maybe more, because a bad test does not crash; it lies quietly. With AI writing tests in seconds, review is no longer optional. It is the step where a person decides if the tests are evidence or decoration.

In this chapter, let's learn to review tests like code: what makes a check strong, how to find tests that cannot fail, how to spot flakiness before it happens, and how to rate what we find. Then we will see what the Peer Reviewer says about the crew's work, and whether it saw what we saw in Chapter 9.

## What you will learn

By the end of this chapter you will be able to:

- explain what a **test oracle** is, and tell a strong assertion from a weak one;
- ask the most important review question, *would this test fail if the feature broke?*, and answer it by **breaking the feature on purpose, on paper**;
- recognize the four common sources of **flakiness** before the test ever runs;
- rate review findings as **blocker, major or minor**, and decide the verdict;
- use a short checklist to review any test suite, human or AI;
- judge an AI reviewer, and know why the last review is always human.

## The fundamental, done by a human

### The oracle: how a test knows the answer

Every test needs a way to decide pass or fail. That is called the **test oracle**: the source of the expected result. In our login, the oracles are the requirement, the acceptance criteria from Chapter 4, and the answers from the product owner. When the oracle is wrong or invented, the test is wrong, no matter how well it is written. We saw that with every invented message in Chapters 8 and 9.

An **assertion** is where the oracle meets the code: the line that compares what happened with what should have happened. Assertions come in different strengths:

| Strength | Example for the lock | What it proves |
|---|---|---|
| **Weak** | An alert is visible | Something went wrong, or right. Hard to say. |
| **Better** | The alert contains "locked" | The account seems to be locked |
| **Strong** | The alert contains "locked" **and** a login with the correct password is rejected | The account is really locked |

The weak version passes for a wrong password message, a server error, or a cookie banner with the role "alert". The strong version checks the *behavior*, not only the *message*.

### Would this test fail if the feature broke?

This is the question that separates real tests from decoration. The best way to answer it is a small game called **breaking the feature on purpose**. Professional teams automate it as *mutation testing*; on paper it works just as well.

Imagine a few realistic bugs, one at a time, and ask which test would catch each:

| Imagined bug | Which test fails? |
|---|---|
| The lock happens on the 6th attempt instead of the 5th | TC-03 ✔ (after 5 failures, no "locked" message) |
| The lock never expires | **None** |
| A locked account accepts the correct password | **None** |
| The counter never resets after a successful login | **None** (and the rule is still an open question) |
| The wrong-password message changes to "Invalid credentials" | TC-02 ✔, but that is a test failure, not a product bug |

Look at the last row. A test that fails when the product is fine is also a problem: it teaches the team to ignore red. And look at the three **None** rows: three realistic bugs in a P1 risk, and nothing would catch them. No checklist or coverage number would have shown you that so clearly. Breaking the feature on paper did.

{width: "85%"}
![Break the feature on purpose: each imagined bug either makes a test fail, or slips through. The gaps are your review findings.](images/ch10-break-it-on-purpose.png)

### Four sources of flakiness

A **flaky test** passes and fails without any change in the product. It is poison: after a few false alarms, people stop trusting red. You can often spot flakiness by reading, before the test ever runs. Look for four things:

1. **Timing**: sleeps, or actions that start before the previous step finished (the TC-03 loop from Chapter 9).
2. **Shared data**: tests that use the same user or record and step on each other (the shared locked user).
3. **Order**: a test that only passes if another one ran first.
4. **Environment**: dates, time zones, random data, a third-party service that is sometimes slow.

### Rating findings and deciding the verdict

Not every finding is equal. A simple scale keeps reviews fair and fast:

- **Blocker**: must be fixed before merging. The test can lie (it passes when the feature is broken), it is flaky, it leaks a secret, or it tests something nobody asked for.
- **Major**: should be fixed now. An important gap, a weak assertion on a P1 risk.
- **Minor**: nice to have. Naming, small duplication, style.

The verdict follows the rule: **any blocker means "request changes"**. Otherwise, approve, and list the majors and minors so they are not lost.

### A review checklist for tests

Here is the checklist, eight questions you can apply to any suite, combining this chapter and Chapter 9:

1. **Oracle**: does every expected result come from the requirement, the criteria or the product owner, and not from imagination?
2. **Strength**: does each assertion check the behavior, not just that *something* appeared?
3. **Break it**: for each P1 risk, imagine two bugs. Does a test catch each one?
4. **Coverage of the plan**: is every case the plan marked as automatable really automated, and every rule of the risk tested?
5. **Flakiness**: timing, shared data, order, environment?
6. **Independence**: does every test create its own data?
7. **Maintainability**: clear names, Page Objects, no magic values, no secrets?
8. **Honesty**: does the suite say what it does not cover?

**Exercise 10.1 (paper).** Play "break it on purpose" with the coupon feature. Imagine three bugs: the 50% limit is not enforced; an expired coupon works until midnight UTC instead of Mexico City time; the discount makes the total negative. For each one, write the test that would catch it, with the exact assertion.

## The agent does it

Open GenQA Studio and click the **Peer Reviewer** module. It reviews the test cases and the automation, like a pull request. Click **Run Peer Reviewer**.

{width: "90%"}
![The Peer Reviewer's result: a verdict, a summary and findings with severity and a proposed fix.](images/ch10-module.png)

Its review:

- **Verdict: approve.**
- **Summary**: *"Good coverage of the P1 risks with traceable cases. Two gaps should be closed before release."*
- **Finding 1, major**, on TC-03: the automated test checks the 5th attempt but not that the 4th attempt leaves the account unlocked. Fix: assert the error after the 4th attempt too.
- **Finding 2, minor**, on the suite: no case checks that the lock expires after 15 minutes. Fix: add an API-level test that moves the clock or uses a short lock duration in staging.

One check, green: the verdict is consistent with the findings, because there are no blockers.

## Read the agent (short code)

The Peer Reviewer has one rule that code enforces no matter what the model says. Simplified:

```typescript
finalize(review, input) {
  const findings = [
    ...review.findings,
    ...codeReviewFindings(input),
  ];
  const hasBlocker = findings.some(
    (f) => f.severity === "blocker",
  );
  const verdict = hasBlocker ? "request-changes" : review.verdict;
  return { ...review, findings, verdict };
}
```

In plain words: *add the findings that code can detect, and if any finding is a blocker, the verdict is "request changes", whatever the model wrote.* The model can be convinced, or confused, into approving. Code cannot.

What can code detect by itself? Two things: expected results that use vague words like *"works"*, *"correctly"* or *"as expected"*, which are not observable, and every failed check of the Playwright linter from Chapter 9, which becomes a blocker. In this run, both found nothing; the suite has good habits. You already know that good habits were not the problem.

## Judge the agent

Compare the Peer Reviewer's findings with what you found in Chapter 9 and with your "break it on purpose" table.

1. Is the severity of Finding 2 right?
2. Which of our Chapter 9 findings did it miss?
3. Is "approve" the right verdict?
4. Who reviews the reviewer?

**Discussion.**

1. **Finding 2 is not minor.** The lock expiry is half of the rule for a **P1** risk, and our table shows that *"the lock never expires"* slips through every test. By our own scale, that is at least **major**; many teams would call it a blocker for a security feature. A reviewer that finds the right problem and gives it the wrong weight still lets it through, because people read the verdict, not the fine print.
2. **It missed most of what mattered.** The race in the TC-03 loop. The shared locked user. TC-05, the invented rule, now automated. The invented texts in three assertions. The silent password fallback. The locked account that accepts the right password. Its Finding 1 is good; it is just not enough.
3. **No. Request changes.** By the checklist: the flaky loop is a blocker (timing), the shared user is a blocker (data), TC-05 is a blocker (it tests something nobody asked for), and the P1 gaps are majors at least. The model approved; code had no blocker to overrule it, because these are problems of *meaning*, and code only sees *habits*.
4. **You do.** An AI reviewing an AI is useful: it is a second pass, it is fast, and it found a real issue. But it reads the same artifacts, with the same blind spots, as the agents before it. It did not question the invented rule, because nothing upstream questioned it either. The final review needs someone **independent** of the work, with the context the agents do not have. That is the person at the gate.

T> When an AI review says "approve", read it as "no problems found by this reviewer". That is useful information. It is not a guarantee.

## Under the hood (optional)

The Peer Reviewer lives in `packages/core/src/agents/peer-reviewer.ts`. The function `codeReviewFindings` is short and worth reading:

- it flags **duplicate case titles** as minor;
- it flags **expected results with vague words** (*works, correct, correctly, properly, as expected, fine*) as major, because they cannot be observed;
- it turns every **failed linter check** in the generated code into a finding: errors become **blockers**, warnings become minor.

If your team has its own review rules, this is the place to add them: for example, *every P1 risk needs a negative test*, or *no hard-coded URLs*. Each rule you add is one less thing a human has to remember, and one more thing the model cannot talk its way around.

## Summary

- Test code deserves **review like any code**. A bad test does not crash; it lies quietly.
- The **oracle** decides pass or fail. An invented oracle makes a wrong test, however well written.
- **Strong assertions** check behavior, not just that something appeared.
- The key question: **would this test fail if the feature broke?** Answer it by **breaking the feature on purpose**, on paper.
- **Flakiness** comes from timing, shared data, order and environment. You can often see it by reading.
- Rate findings **blocker, major or minor**; any blocker means **request changes**.
- The Peer Reviewer found a real issue, under-rated another, missed the rest, and approved. Code guarantees that blockers it can see always win; problems of meaning need an **independent human review**.

In the next chapter, let's handle what happens when tests fail for real. We will learn to write bug reports that get fixed, triage severity and priority, and meet the last agent of the crew, the Bug Reporter.
