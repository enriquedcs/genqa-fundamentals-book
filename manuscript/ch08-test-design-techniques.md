# Test Design Techniques

<!-- STATUS: first draft (2026-12-20). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. -->

Have you ever looked at a list of test cases and thought, "why these, and not others?" Fifty cases, all different, and none of them tests the moment the account locks. It happens more than we like to admit, and the problem is rarely laziness. It is that the cases were *written*, not *designed*.

Test design techniques are the difference. They are simple, decades-old methods that answer one question: *with a limited number of tests, which ones find the most defects?* They are in every testing certification, and they are still the most underrated skill in our profession. With AI producing test cases by the hundred, they matter more than ever, because they are how you tell fifty good cases from fifty copies of the same one.

This is the last chapter of Part 3, and the most hands-on so far. Let's design the tests for our lock rule with five techniques, build a traceability matrix, and then judge the Test Designer's work. This is where all the threads from Chapters 4, 6 and 7 come together, including one we have been following since Chapter 4.

## What you will learn

By the end of this chapter you will be able to:

- explain each technique in one simple sentence, with an everyday example;
- use **equivalence partitioning** to pick one test per group of inputs that behave the same;
- use **boundary value analysis** to test the edges, where most defects live;
- use a **decision table** when several conditions combine;
- use **state transition testing** when behavior depends on history;
- know when **use cases** and **error guessing** help;
- build a **traceability matrix** and spot what is not covered;
- judge AI-designed test cases: right technique, right values, right coverage.

## The fundamental, done by a human

We will focus on the most interesting part of our login: the lock rule. *"After 5 failed attempts the account is locked for 15 minutes."* One sentence, and enough design work for a whole chapter.

Before we start, here are all the techniques in one sentence each. If you only remember this table, you already have the most important part of the chapter:

| Technique | In one sentence |
|---|---|
| **Equivalence partitioning** | Group the inputs that behave the same, and test one from each group. |
| **Boundary value analysis** | Test the edges of each group, because that is where bugs hide. |
| **Decision table** | When several conditions mix, write the combinations that change the result. |
| **State transition** | When the result depends on what happened before, test every move from one state to another. |
| **Use case** | Follow a real user's journey from start to end. |
| **Error guessing** | Use experience to test what usually breaks. |
| **Traceability matrix** | Check that every story and risk has a test, so gaps become visible. |

Now let's take them one by one.

### Equivalence partitioning

**In one sentence:** group the inputs that behave the same, and test one value from each group instead of testing them all.

**An everyday example.** When you cook soup, you do not taste every spoonful. One spoon tells you how the whole pot tastes. But if you cook two pots, you taste each one. A *group* is a pot; one test is one spoon.

**How it works:**

1. Find the groups: values that the system should treat the same way.
2. Pick one value from each group.
3. Write one test per group.

**Applied to login.** Look at the number of failed attempts. Any number from 0 to 4 should behave the same: the account stays open. Any number from 5 up should behave the same: the account is locked. Two groups, so two tests:

| Group | Values | Expected behavior |
|---|---|---|
| Below the limit | 0 to 4 | A failed attempt shows the error; the account stays open |
| At or above the limit | 5 or more | The account is locked |

The same idea works for the credentials. Four groups: correct email and password; registered email with a wrong password; unregistered email; empty fields. Four tests, instead of a hundred random passwords.

**With AI.** Remember the soup: one spoon per pot. When an AI gives you ten cases with ten different wrong passwords, they are ten spoons from the same pot. Keep one and delete nine. With AI, this technique is less about writing tests and more about **deleting the ones that repeat**.

### Boundary value analysis

**In one sentence:** test the edges of each group, because that is where bugs hide.

**An everyday example.** A store says it is "open until 9 p.m." What happens at 8:59, at 9:00 and at 9:01? That is exactly where the confusion lives: is 9:00 still open? Software has the same problem with every limit.

**How it works:**

1. Find each limit in the requirement: a number, a time, a size.
2. Test **just below** the limit, **at** the limit, and **just above** it.

A developer types `>` instead of `>=`, and the lock happens on the 6th attempt instead of the 5th. A test in the middle of the group would never notice. A test at the edge would.

**Applied to login:**

| Limit | Just below | At | Just above |
|---|---|---|---|
| Failed attempts that lock | 4th attempt: still open | 5th attempt: locked | 6th attempt: still locked |
| Lock duration | 14 min 59 s: still locked | 15 min: open again | 15 min 1 s: open |
| "Remember me" session | Day 29: still signed in | Day 30: signed in, last day | Day 31: must log in again |

Look at the lock duration row. Is the account open at exactly 15:00, or only after it? The requirement does not say, just like the store at 9:00. Limits are where requirements are vaguest, so this technique keeps producing questions for the product owner. And testing it does not mean waiting fifteen minutes: in Chapter 6 we placed this check where the clock can be controlled.

**With AI.** Remember the store: 8:59, 9:00, 9:01. AI often tests *one* side of a limit and calls it a boundary test. Count the values: for every limit, you want below, at and above. If one is missing, the edge is not really tested.

### Decision tables

**In one sentence:** when several conditions mix, write in a table the combinations that change the result, and join the ones that give the same result.

**An everyday example.** A vending machine asks two questions: did you put in enough money? Is the product in stock? If the product is sold out, it does not matter how much money you put in: you get a "sold out" message. So instead of four combinations, you only need three columns: enough money and in stock (you get the product), not enough money and in stock (it asks for more), and sold out (no matter the money). Fewer columns, and none of the important ones forgotten.

**How it works:**

1. List the conditions (the yes/no questions).
2. Write the combinations as columns. When one condition does not change the result, write a dash (–) and join those combinations into one column.
3. For each column, write the expected result.
4. Look for the column nobody thought about.

**Applied to login.** Three questions matter for a login attempt: is the password correct? Is the account locked? Is this the 5th failure in a row?

| Rule | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Password correct? | Yes | No | No | Yes or No |
| Account locked? | No | No | No | **Yes** |
| 5th failure in a row? | – | No | Yes | – |
| **Result** | Logged in | Error, stays open | Error, **account locks** | **Rejected: locked**, even with the right password |

Rule 4 is the one teams forget: *a locked account with the correct password must still be rejected.* If a developer checks the password before checking the lock, the lock is useless. The table puts that case right in front of you.

**Do you really write every combination?** No. Three yes/no questions give 8 combinations; ten questions would give 1,024. Nobody writes that. Look at our table: it has four columns, not eight, because of the dashes. When the account is locked, it does not matter if the password is right or wrong: the result is the same, so one column covers both. That is the trick: **join the combinations that give the same result, and keep separate only the ones that change it.**

When even that is too many, for example a form with ten options, teams use **pairwise testing**: a smaller set of tests where every *pair* of values appears at least once. Many bugs come from two conditions meeting, not ten, so pairs catch most of them with far fewer tests. And risk still decides: the combinations that touch a P1 risk always get their own column.

**With AI.** Remember the vending machine: "sold out" wins, whatever the money. Asking an AI for the decision table is a great use of it, because it is fast at listing combinations. But it tends to list the usual, happy ones, or every combination without joining any. Ask it to join the columns that give the same result, then look for your "rule 4": the combination that seems strange, and is exactly where the bug is.

### State transition testing

**In one sentence:** when the result depends on what happened before, draw the states and test every move from one to another.

**An everyday example.** Your phone. The same button does different things depending on whether the phone is **locked** or **unlocked**. And after several wrong PINs, it locks you out for a while. What happens next depends on the *state*, not only on what you press.

**How it works:**

1. Name the states (for example, Active and Locked).
2. Draw an arrow for every event that moves from one state to another.
3. Write one test per arrow.

{width: "85%"}
![The account's states. Every arrow is a test, and the dashed one is a question for the product owner.](images/ch08-account-states.png)

**Applied to login.** Our account works just like the phone. It has two states, **Active** and **Locked**, and the failed-attempt counter lives inside Active:

- Active + failed attempt (counter below 4) → Active, counter + 1
- Active + 5th failed attempt → **Locked**
- Locked + any attempt → Locked (rejected)
- Locked + 15 minutes pass → **Active**, counter back to 0
- Active + successful login → Active, counter **reset?** This is the open question from Chapter 5. The diagram shows it dashed, because nobody has decided yet.

Every arrow is a test. And the dashed arrow is a gift: drawing the states revealed, once again, a question the requirement never answered.

**With AI.** Remember the phone: one test per arrow. AI may label a case "state transition" when it checks only one move. Count the arrows in your diagram and count the tests. If there are five arrows and one test, it is not state transition testing yet.

### Use case testing

**In one sentence:** follow a real user's journey from start to end, including the moments when things go wrong.

**An everyday example.** Testing a car by driving a whole trip, from home to the office, and not only checking the brakes in the garage. On the way you meet traffic, a closed street, a detour: the alternative paths.

**How it works:**

1. Write the main journey, step by step.
2. Add the alternative paths: errors, cancellations, detours.
3. Test the journey as one story.

**Applied to login.** Ana logs in, types the wrong password five times, gets locked, waits, and logs in again. One story that crosses several rules. This is the natural technique for end-to-end tests.

**With AI.** Remember the whole trip. AI is good at writing journeys, and also at inventing places on the map that do not exist, like the "dashboard" from Chapter 4. Check every step of the journey against the requirement.

### Error guessing

**In one sentence:** use experience to test the things that usually break.

**An everyday example.** A mechanic who listens to an engine for ten seconds and says "check the belt". No formula, just years of seeing the same problems.

**How it works:**

1. Ask: *what has broken in features like this before?*
2. Make a list of those situations.
3. Test them.

**Applied to login.** A password copied with a space at the end. Two browser tabs logging in at the same time. Uppercase letters in the email. The user pressing "Log in" twice very fast.

**With AI.** Remember the mechanic. AI has read about thousands of common bugs, so it can suggest a good general list, and that is a real help. But it has not seen *your* engine: the incidents of your team and the history of your system (Chapter 1, principle 4). Take its list, then add yours.

### The traceability matrix

**In one sentence:** a table that checks that every story and every risk has at least one test, so the gaps become visible.

**An everyday example.** A guest list at a party. Every name on the list, and next to it, whether that person arrived. An empty line means somebody is missing.

**How it works:**

1. List every story and every risk.
2. Next to each one, write the tests that cover it.
3. Look for empty lines, and for important lines with only one thin test.

**Applied to login:**

| Story / Risk | Covered by |
|---|---|
| US-01 Log in | Credential groups, decision table rules 1 and 2 |
| US-02 Lock | Boundaries 4/5/6, lock duration, decision table rules 3 and 4, state transitions |
| US-03 Remember me | Boundaries day 29/30/31 |
| R-02 Lock does not trigger (P1) | Everything in US-02 |

**With AI.** Remember the guest list. Code can build this table for you, and GenQA Studio does. But a name with a check mark only means *someone* came; it does not mean it was the right person. A test that *points* to a risk is not always a test that *tests* it. You will see this in a few minutes.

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

1. **TC-03 tests two of the three boundary values.** Remember the store: 8:59, 9:00, 9:01. It fails 4 times (still open) and then a 5th (locked). It never tries a **6th** attempt. A lock that works on the 5th attempt and accidentally unlocks on the 6th would pass this test. It is labeled "boundary-value" and it is a good start; it is not yet a boundary value test.
2. **The lock duration is not tested at all.** Fifteen minutes, the second half of the rule, has no case: not 14:59, not 15:00. Neither is rule 4 of our decision table, the locked account with the correct password. R-02 is a **P1** risk, and the code check says it is covered, because one case points to it. Covered is not the same as tested well. This is exactly the exit criterion we added in Chapter 7.
3. **TC-04 tests the opposite of R-04.** Remember the phone: one test per arrow. The risk is that a session lasts **longer** than 30 days. TC-04 checks that the session survives a browser restart. Useful, but it never checks day 31. The traceability line says R-04; the test does not test it. Also, a "state transition" case with one transition is a stretch of the name.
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
- **Equivalence partitioning** (the soup): one test per group of inputs that behave the same. With AI, its power is deleting duplicates.
- **Boundary value analysis** (the store open until 9): test just below, at and just above each limit.
- **Decision tables** (the vending machine): the combinations that change the result, with a dash for the conditions that do not matter. For many conditions, **pairwise testing**. Always include the one nobody thought about.
- **State transition testing** (the phone lock): one test per move between states. Drawing the states often reveals open questions.
- **Use cases** (the whole trip) follow journeys; **error guessing** (the mechanic) uses experience.
- A **traceability matrix** (the guest list) makes gaps visible. Code can check that links exist; only you can check that a test really tests what it links to.
- An invented rule from Chapter 4 survived four agents and became a test case. Every gate was a chance to stop it.

That closes Part 3. We know what to test, where, in what order, and with which cases. In Part 4, let's turn those cases into automated tests. In the next chapter we will read the Playwright code the Automation Engineer generated, and you will see what happens when TC-05 becomes code.
