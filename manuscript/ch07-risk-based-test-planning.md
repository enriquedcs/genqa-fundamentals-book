# Risk-Based Test Planning

<!-- STATUS: first draft (2026-12-20). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. -->

Have you ever been asked "how long will testing take?" and felt that any answer would be wrong? Too short, and you will be blamed when bugs escape. Too long, and you are the reason the release is late. Most testers answer with a number and a prayer.

There is a better answer, and it is a question back: *"What are we most afraid of?"* When you know the risks, you know what to test first, how deep to go, and when you can stop. That is a **risk-based test plan**, and it turns "how long will it take?" into a conversation about decisions, not guesses.

Let me be honest about plans. Many testers think of a test plan as a forty-page document that nobody reads. That plan deserves its bad reputation. The plan in this chapter fits on one page, and every line in it is a decision somebody needs. Let's write one for our login by hand, then see what the Test Planner proposes.

## What you will learn

By the end of this chapter you will be able to:

- write a one-page test plan: objective, scope, approach, priorities, entry and exit criteria, deliverables and roles;
- turn the risk map from Chapter 4 into priorities P1, P2 and P3;
- use priorities to decide **what to test first and how deep**;
- write **entry criteria** that protect testing from starting too early;
- write **exit criteria** you can measure, so "done" is not an opinion;
- judge an AI-drafted plan, and spot decisions it made that were not its to make.

## The fundamental, done by a human

### What a test plan is for

A test plan answers five questions for the team:

1. **Why** are we testing? The objective.
2. **What** is in and out? The scope.
3. **How** will we test? The approach, following our architecture from Chapter 6.
4. **In what order, and how deep?** The priorities, from the risks.
5. **When do we start and when do we stop?** Entry and exit criteria.

Plus two practical ones: what we will deliver, and who does what. The international standard for test documentation, ISO/IEC/IEEE 29119-3, describes much more. For most teams, these seven sections are enough, and a plan that people actually read beats a complete plan that nobody opens.

### From risks to priorities

Remember our risk map from Chapter 4. Each risk had a likelihood and an impact from 1 to 3, and their product, the **exposure**, from 1 to 9. Now we turn exposure into **priority**:

| Exposure | Priority | What it means |
|---|---|---|
| 6 to 9 | **P1** | Test first, test deepest, never skip |
| 3 or 4 | **P2** | Test after P1, with solid coverage |
| 1 or 2 | **P3** | Test if time allows, lighter coverage |

{width: "85%"}
![Risk drives the plan: exposure becomes priority, and priority decides the order and the depth of testing.](images/ch07-risk-drives-the-plan.png)

For our login:

| Risk | Exposure | Priority | Why |
|---|---|---|---|
| R-01 Valid users cannot log in | 6 | P1 | Every user depends on it |
| R-02 The lock does not trigger | 6 | P1 | A security incident if it fails |
| R-03 Errors reveal registered emails | 4 | P2 | A privacy problem, less likely with generic messages |
| R-04 Session lasts longer than 30 days | 2 | P3 | Limited impact |

The table is a default, not a law. You can move a risk up or down, as long as you write one sentence explaining why. *"R-03 is P1 for us because we had a privacy incident last year"* is a perfectly good reason, and it is exactly the kind of context an agent does not know.

### Priority decides order and depth

Priority answers two different questions, and teams often forget the second one:

- **Order**: P1 cases run first, in every cycle. If the build breaks at noon, you already know about the risks that matter most.
- **Depth**: P1 gets every technique from Chapter 8: boundaries, decision tables, negative cases, security probes. P3 may get one positive case and a quick exploratory session.

When time is short, and it always is, you do not cut testing evenly. You cut from the bottom: P3 first, then P2. P1 is not negotiable. That single rule, agreed in the plan *before* the pressure arrives, will save you many uncomfortable meetings.

### Entry criteria: when can testing start?

**Entry criteria** are the conditions that must be true before testing begins. They protect you from testing something that is not ready, which wastes everybody's time.

For our login:

- The product owner answered the static findings from Chapter 5: "fast", "user-friendly", counter reset, lock message.
- The login build is deployed in staging, with test users that tests can create.

Notice the first one. **Open questions from static testing become entry criteria.** That is how Chapter 5 and this chapter connect: if nobody knows what the lock message should say, testing the lock message today is a waste. Answer first, test second.

### Exit criteria: when can testing stop?

Testing is never *finished*; there is always one more case. It *stops* when we agree we have enough evidence. **Exit criteria** say how much evidence is enough, and they must be **measurable**. Compare:

- *"Testing is complete when the quality is good."* Not measurable. Everybody will interpret it differently on release day.
- *"100% of P1 cases pass. At least 95% of all cases pass. 0 open critical or major defects."* Measurable. On release day, you look at the numbers.

One more thing about exit criteria: they are a **recommendation, not the decision**. If one P1 case fails because of a minor label, the team may still decide to release. That is fine, as long as a person decides it, knowingly, and writes it down.

### Deliverables and roles

**Deliverables** are what testing produces: test cases, automated suite, review report, bug reports, a short summary at the end. **Roles** say who does what. In a team with AI agents, one role is essential: the **person who approves the agents' work**. Write it in the plan, with a name. If everybody approves, nobody approves.

**Exercise 7.1 (paper).** Write a one-page plan for the coupon feature. Use your risk map from Exercise 4.1. Pay special attention to two things: which open question from your static review (Exercise 5.1) becomes an entry criterion, and write three exit criteria with a number in each.

## The agent does it

Open GenQA Studio and click the **Test Planner** module. It builds on the analysis, the static review and the architecture. Click **Run Test Planner**.

{width: "90%"}
![The Test Planner's result: objective, scope, risk priorities, and entry and exit criteria.](images/ch07-module.png)

The plan it drafts is short and clear:

- **Objective**: give the team evidence that login is correct, secure against brute force, and does not leak account existence.
- **In scope**: email and password login, lockout, "Remember me", error messages. **Out of scope**: "Forgot password", social login, and load testing *"(target not defined yet)"*.
- **Risk priorities**: R-01 P1, R-02 P1, R-03 P2, R-04 P3, each with a sentence of rationale.
- **Entry criteria**: *"Static findings ST-01 to ST-03 answered by the product owner"*, and staging deployed with seeded users.
- **Exit criteria**: 100% of P1 cases pass, at least 95% of all cases pass, 0 open critical or major defects.
- **Roles**: a human test lead who approves each artifact and the release decision, the agents, and the developers.

Its four checks:

- **Every risk has a priority** (error). ✔
- **High-exposure risks are P1** (warning). R-01 and R-02. ✔
- **Exit criteria are measurable** (warning): code looks for a number in each one. ✔
- **A human role approves the work** (error). ✔

Honestly, this is a better plan than many I have seen written by people. And yet, there are three things in it you should not approve as they are.

## Read the agent (short code)

The most interesting check is the simplest one. How does code decide that an exit criterion is measurable?

```typescript
const measurable = exitCriteria.filter((e) => /\d/.test(e));
```

In plain words: *an exit criterion counts as measurable if it contains at least one digit.* "100% of P1 cases pass" has digits. "Quality is good" does not.

Is that a perfect test of measurability? No. "Version 2 looks good" has a digit and measures nothing. But it catches the most common problem, criteria with no number at all, for free, on every run. That is the spirit of every check in this book: a cheap rule that catches the obvious, so your attention goes to what is not obvious.

## Judge the agent

Read the plan with two questions in mind: *did it miss anything we know?* and *did it decide anything that was not its decision?*

1. Compare the entry criteria with the Static Tester's findings from Chapter 5.
2. Look at the scope. Which item was an open question, not a decision?
3. Read the exit criteria again. Is anything about the *risks* missing?
4. Approve or reject?

**Discussion.**

1. **The entry criteria lost a finding.** They say *"ST-01 to ST-03"*. But the Static Tester produced four findings: the fourth one, **ST-C01**, "user-friendly", was added by code. The planner simply did not see it as part of the list. A small gap, but it means "user-friendly" could reach testing still undefined. And remember the three findings *you* added in Chapter 5 at the gate; they belong here too.
2. **"Forgot password" is out of scope.** In Chapter 4, *"Is there a 'Forgot password' flow in scope?"* was an **open question** for the product owner. The planner answered it, quietly, by putting it in the out-of-scope list. Maybe the answer is right. But scope is a business decision, and an agent just made it. When an open question disappears from one artifact and shows up as a decision in the next one, stop and ask who decided. And here is the part I want you to remember: the Test Planner's instructions *say* not to decide open questions. Like the Requirements Analyst in Chapter 4, it broke its own rule, and no code check noticed. Instructions guide an agent; they do not guarantee anything. That is what the gate is for.
3. **Nothing says every P1 risk was tested.** "100% of P1 *cases* pass" sounds strong, but if there is only one weak case for R-02, it can pass while the lock rule is barely tested. A stronger criterion: *"Every P1 risk is covered by at least one passing case for each of its rules."* You will see in Chapter 8 why this matters a lot for our lock.
4. **Approve with changes.** The structure, the priorities and the roles are good. Add ST-C01 and your own findings to the entry criteria, move "Forgot password" back to an open question until the product owner answers, and add the risk-coverage exit criterion. Then approve.

### Take it to your team

Once the plan is approved, you usually need it as a document: for the release meeting, for the client, for an audit. GenQA Studio has a page for exactly that, **One-page plan**. You give it the base that only you know: the project, the release, the testing dates, who approves, **what you will test**, and any notes or assumptions. The "what we will test" notes go to the Test Planner as context, so the draft follows your scope instead of guessing it.

The crew drafts the plan, the page shows it as one page, and the export button stays locked until you tick *"I reviewed this plan with my team and approve it for export"*. Then you choose the format: Word, PDF or Markdown. Every open question and every static finding is listed at the bottom, the code-added ones included, so nothing gets lost on the way to the document.

{width: "90%"}
![The One-page plan page: the base only you know, then a draft you review before exporting.](images/ch07-plan-form.png)

T> The load testing line is a good example of honesty: *"target not defined yet"*. The agent did not invent a number; it said why something is out. That is the behavior you want to praise and keep in your own plans.

## Under the hood (optional)

The Test Planner lives in `packages/core/src/agents/test-planner.ts`. Its instructions carry the rules from this chapter almost word for word: every risk gets a priority; exposure 6–9 is P1, 3–4 is P2, 1–2 is P3 unless justified; open static findings go to the entry criteria; exit criteria are measurable; the roles include the human who approves; it follows the test lead's notes on what will be tested; and it must not decide open questions, only list them as pending.

The **high-exposure risks are P1** check recalculates the exposure from the analysis itself, likelihood times impact, instead of trusting the number the agent wrote. When two artifacts can disagree, code goes back to the source.

## Summary

- A **risk-based test plan** fits on one page: objective, scope, approach, priorities, entry and exit criteria, deliverables and roles.
- **Exposure becomes priority**: 6–9 is P1, 3–4 is P2, 1–2 is P3, unless you write why not. (Likelihood × impact can never be 5, 7 or 8.)
- Priority decides **order** (P1 first) and **depth** (P1 gets every technique). When time is short, cut from the bottom.
- **Entry criteria** protect testing from starting too early. Open questions from static testing belong there.
- **Exit criteria** must be measurable, and they recommend; a person decides.
- The Test Planner drafts a good plan quickly. Watch for **findings that get lost between agents**, and for **open questions that quietly become decisions**.

In the next chapter, let's design the test cases. We will use the classic techniques, equivalence partitioning, boundary values, decision tables and state transitions, on our lock rule, and then look closely at what the Test Designer produced. Prepare yourself: the email rule we keep talking about is about to become a test.
