# Test Design Techniques

<!-- STATUS: first draft (2026-12-20). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. -->

Have you ever looked at a list of test cases and thought, "why these, and not others?" Fifty cases, all different, and none of them tests the moment the account locks. It happens more than we like to admit, and the problem is rarely laziness. It is that the cases were *written*, not *designed*.

Test design techniques are the difference. They are simple, decades-old methods that answer one question: *with a limited number of tests, which ones find the most defects?* They are in every testing certification, and they are still the most underrated skill in our profession. With AI producing test cases by the hundred, they matter more than ever, because they are how you tell fifty good cases from fifty copies of the same one.

This is the last chapter of Part 3, and the most hands-on so far. Let's design the tests for our lock rule with five techniques, build a traceability matrix, and then judge the Test Designer's work. This is where all the threads from Chapters 4, 6 and 7 come together, including one we have been following since Chapter 4.

## What you will learn

By the end of this chapter you will be able to:

- use **equivalence partitioning** to pick one test per group of inputs that behave the same;
- use **boundary value analysis** to test the edges, where most defects live;
- use a **decision table** when several conditions combine;
- use **state transition testing** when behavior depends on history;
- know when **use cases** and **error guessing** help;
- build a **traceability matrix** and spot what is not covered;
- judge AI-designed test cases: right technique, right values, right coverage.

## The fundamental, done by a human

We will focus on the most interesting part of our login: the lock rule. *"After 5 failed attempts the account is locked for 15 minutes."* One sentence, and enough design work for a whole chapter.

### Equivalence partitioning

Inputs that the system treats the same way form an **equivalence partition**, or class. If one value in the class works, the others very likely work too, so one test per class is enough.

For the **number of consecutive failed attempts** before the next try:

| Partition | Values | Expected behavior |
|---|---|---|
| Below the limit | 0 to 4 | A failed attempt shows the error; the account stays open |
| At or above the limit | 5 or more | The account is locked |

For the **credentials**: correct email and password; registered email with a wrong password; unregistered email; empty fields. Four classes, four tests, instead of testing a hundred random passwords.

The power of this technique is in the deleting. When an AI gives you ten cases with ten different wrong passwords, equivalence partitioning tells you nine of them are the same test.

### Boundary value analysis

Defects love the edges. A developer writes `>` instead of `>=`, and the lock happens on the 6th attempt instead of the 5th. **Boundary value analysis** tests the values right at the edges of each partition.

For the lock rule, the classic three-value version tests *just below, at, and just above* each boundary:

| Boundary | Below | At | Above |
|---|---|---|---|
| Failed attempts that lock | 4th attempt: still open | 5th attempt: locked | 6th attempt: still locked |
| Lock duration | 14 min 59 s: still locked | 15 min: open again | 15 min 1 s: open |
| "Remember me" session | Day 29: still signed in | Day 30: signed in, last day | Day 31: must log in again |

Look at the lock duration row. Is the account open at exactly 15:00, or only after it? The requirement does not say. Boundaries are where requirements are vaguest, so boundary analysis keeps producing questions for the product owner. And testing it does not mean waiting fifteen minutes. In Chapter 6 we placed this check at a layer where the clock can be controlled. Good architecture makes good design possible.

### Decision tables

When several conditions combine, it is easy to miss a combination. A **decision table** lists every combination and the expected result.

For a login attempt, three conditions matter: is the password correct? is the account locked? is this the 5th consecutive failure?

| Rule | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Password correct? | Yes | No | No | Yes or No |
| Account locked? | No | No | No | **Yes** |
| 5th consecutive failure? | – | No | Yes | – |
| **Result** | Logged in | Error, stays open | Error, **account locks** | **Rejected: locked**, even with the right password |

Rule 4 is the one teams forget: *a locked account with the correct password must still be rejected.* If a developer checks the password before checking the lock, the lock is useless. A decision table puts that case right in front of you.

### State transition testing

Some behavior depends on **history**: what happened before. The account is not just "valid" or "invalid"; it moves between **states**. **State transition testing** draws the states and the events that move between them, then tests each transition.

{width: "85%"}
![The account's states. Every arrow is a test, and the dashed one is a question for the product owner.](images/ch08-account-states.png)

Our account has two main states, **Active** and **Locked**, and the failed-attempt counter lives inside Active:

- Active + failed attempt (counter < 4) → Active, counter + 1
- Active + 5th failed attempt → **Locked**
- Locked + any attempt → Locked (rejected)
- Locked + 15 minutes pass → **Active**, counter back to 0
- Active + successful login → Active, counter **reset?** This one is the open question from Chapter 5. The diagram shows it dashed, because nobody has decided yet.

Every arrow is a test. And the dashed arrow is a gift: drawing the states revealed, once again, a question the requirement never answered.

### Use cases and error guessing

Two more techniques complete the classic toolbox:

- **Use case testing** follows a user's whole journey, step by step, including alternative paths: log in, fail, get locked, wait, log in again. It is the natural technique for e2e tests.
- **Error guessing** uses experience: *what usually breaks here?* Copying a password with a trailing space. Two tabs logging in at the same time. Uppercase letters in the email. No formula, just the memory of past bugs. This is where experienced testers shine, and where you should be generous with exploratory time.

### The traceability matrix

Finally, connect everything. A **traceability matrix** shows, for each story and risk, which test cases cover it. Its job is to make gaps visible:

| Story / Risk | Covered by |
|---|---|
| US-01 Log in | EP credential classes, decision table rules 1 and 2 |
| US-02 Lock | BVA attempts 4/5/6, BVA lock duration, decision table rules 3 and 4, state transitions |
| US-03 Remember me | BVA day 29/30/31 |
| R-02 Lock does not trigger (P1) | Everything in US-02 |

If a row is empty, something is not tested. If a P1 risk has only one thin case, the matrix shows that too, and Chapter 7 told us what to do about it.

**Exercise 8.1 (paper).** For the coupon feature, write the boundary values for *"a percentage discount from 5% to 50%"* and the decision table for *apply a coupon* with three conditions: is the coupon valid? is it expired? are there items on sale in the order? Which rule surprised you?

## The agent does it

Open GenQA Studio and click the **Test Designer** module. It builds on the analysis and the plan. Click **Run Test Designer**.

{width: "90%"}
![The Test Designer's result: test cases with their technique, priority and traceability.](images/ch08-module.png)

It proposes five test cases:

| ID | Title | Technique | Priority | Covers |
|---|---|---|---|---|
| TC-01 | Valid credentials open the dashboard | use case | P1 | US-01, R-01 |
| TC-02 | Wrong password shows a generic error | equivalence partitioning | P2 | US-01, R-03 |
| TC-03 | Fifth failed attempt locks the account | boundary value | P1 | US-02, R-02 |
| TC-04 | Remember me keeps the session after the browser restarts | state transition | P3 | US-03, R-04 |
| TC-05 | Invalid email format is rejected before submit | equivalence partitioning | P2 | US-01, R-01 |

Each case has preconditions, steps with expected results, test data, and a flag saying whether to automate it. Below the cases, the Studio draws the **traceability matrix**, the same table we built by hand:

{width: "85%"}
![The Studio's traceability matrix for the Test Designer's cases. No empty rows, but look at how many cases each P1 risk has.](images/ch08-matrix.png)

No empty rows: every story and every risk has at least one case. Look closer, though. R-02, a P1 risk, is covered by exactly **one** case.

And the checks, six of them, all green:

- Test case IDs are unique (error). ✔
- Every reference points to an existing story or risk (error). ✔
- Every user story has at least one test case (error). ✔
- Every high-exposure risk is covered (error). ✔
- The suite includes negative tests (warning). ✔
- The suite uses at least two techniques (warning). ✔

Six green checks. Four techniques. Full traceability. Before you approve, keep reading.

## Read the agent (short code)

Here is the traceability check, simplified (half code, half plain words). It is the most valuable check in the whole crew:

```typescript
const knownStories = ids of the stories in the analysis;
const knownRisks   = ids of the risks in the analysis;

const badRefs = cases.filter((tc) =>
  tc.storyRefs.some((id) => !knownStories.has(id)) ||
  tc.riskRefs.some((id)  => !knownRisks.has(id)));

check("traceability", badRefs.length === 0);
```

In plain words: *every story and risk a test case claims to cover must really exist.* If the model invents a "US-07" or mixes up "R-05", this check stops it.

Now notice what it **cannot** do. It checks that the IDs exist. It does not check that the case really tests what the story or risk is about. A case can point to R-02 and test only half of the lock rule, and the check stays green. Keep that in mind for the next section.

## Judge the agent

This is the most important judge exercise of Part 3. Use everything from this chapter. Before you read on, answer:

1. Apply boundary value analysis to TC-03. What is missing?
2. Is anything in the lock rule not tested at all?
3. Look at TC-04. Does it test risk R-04?
4. Follow TC-05 back to its origin.
5. Which steps expect values that nobody specified?
6. Approve or reject?

**Discussion.**

1. **TC-03 tests two of the three boundary values.** It fails 4 times (still open) and then a 5th (locked). It never tries a **6th** attempt. A lock that works on the 5th attempt and accidentally unlocks on the 6th would pass this test. It is labeled "boundary-value" and it is a good start; it is not yet a boundary value test.
2. **The lock duration is not tested at all.** Fifteen minutes, the second half of the rule, has no case: not 14:59, not 15:00. Neither is rule 4 of our decision table, the locked account with the correct password. R-02 is a **P1** risk, and the code check says it is covered, because one case points to it. Covered is not the same as tested well. This is exactly the exit criterion we added in Chapter 7.
3. **TC-04 tests the opposite of R-04.** The risk is that a session lasts **longer** than 30 days. TC-04 checks that the session survives a browser restart. Useful, but it never checks day 31. The traceability line says R-04; the test does not test it. Also, a "state transition" case with one transition is a stretch of the name.
4. **TC-05 is the invention from Chapter 4, fully grown.** *"Invalid email format is rejected before submit"*, with the message *"Enter a valid email"*. Follow it back: the Requirements Analyst invented the rule *"Email must be a valid address format"* (Chapter 4). The Static Tester did not catch it (Chapter 5). The Test Architect turned it into "email validation" in the unit layer (Chapter 6). And now it is a P2 test case with an invented message, ready to be automated in the next chapter. **Four agents, four gates, one invented sentence.** If the developers never built email validation, this test fails, someone files a bug, and a team spends a morning on behavior nobody asked for.
5. **Invented expected values everywhere.** The `/dashboard` URL and the "Dashboard" heading (TC-01), the message *"Email or password is incorrect"* (TC-02), *"Enter a valid email"* (TC-05). An expected result is a promise about the product. Only the product owner, the design or the running application can make it.
6. **Reject, with precise feedback**, or fix it yourself before approving. Delete TC-05 or send its rule to the product owner. Add the 6th attempt to TC-03. Add cases for the lock duration (14:59 and 15:00) and for a locked account with the correct password. Change TC-04 to check day 31. Replace invented messages with "the error from the design" until someone confirms the text. Then approve.

W> Code can check that every test points to a real story and risk. Only you can check that the test actually tests it. "Covered" is a word about links; "tested" is a word about evidence.

## Under the hood (optional)

The Test Designer lives in `packages/core/src/agents/test-designer.ts`. Worth a look:

- **The list of techniques** the agent may use: equivalence partitioning, boundary value, decision table, state transition, use case and error guessing. If it names another technique, validation rejects the answer and it gets its second try.
- **The six checks** you saw, including **high-exposure risks are covered**, which recalculates exposure from the analysis, the same way the Test Planner's check does.
- **The traceability matrix** the Studio draws under the cases lives in `apps/web/components/Traceability.tsx`. For each story and risk, it lists the cases that point to it and flags the empty rows. You built the same table by hand in this chapter; in code it is about twenty lines.

## Summary

- Test cases should be **designed**, not just written. Techniques choose the few tests that find the most defects.
- **Equivalence partitioning**: one test per class of inputs that behave the same. Its power is deleting duplicates.
- **Boundary value analysis**: test below, at and above each edge. Defects love the edges.
- **Decision tables** reveal forgotten combinations, like a locked account with the right password.
- **State transition testing** follows history, and drawing the states often reveals open questions.
- **Use cases** follow journeys; **error guessing** uses experience.
- A **traceability matrix** makes gaps visible. Code can check that links exist; only you can check that a test really tests what it links to.
- An invented rule from Chapter 4 survived four agents and became a test case. Every gate was a chance to stop it.

That closes Part 3. We know what to test, where, in what order, and with which cases. In Part 4, let's turn those cases into automated tests. In the next chapter we will read the Playwright code the Automation Engineer generated, and you will see what happens when TC-05 becomes code.
