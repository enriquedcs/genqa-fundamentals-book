# How an AI Testing Agent Thinks

<!-- STATUS: first draft (2026-12-18). Voice: style/voice-guide.md -->

Have you ever handed a task to a new teammate and received something that answered a different question? You asked for a review of the login story, and you got a list of UI suggestions. You asked for test cases for the lock rule, and you got fifty cases for the happy path.

Most of the time the new teammate was not the problem. The brief was. They did not know who they were supposed to be in that moment, what "done" looked like, or what you already knew about the system.

An AI agent is the most literal new teammate you will ever have. It is fast, it never gets tired, and it knows a lot about testing in general. It knows nothing about *your* product unless you tell it, and it will answer exactly the question it understood, not the one you had in mind.

In this chapter, let's open the head of a testing agent and see how it works, step by step. You will meet your first piece of real code at the end, but only about fifteen lines of it, and we will read it together.

## What you will learn

By the end of this chapter you will be able to:

- name the five things every good brief has, for a person or for an agent;
- explain what an agent actually receives, and why it knows nothing beyond that;
- explain why the same question can get different answers, and how we keep them steady;
- describe what happens when an agent's answer is broken: validation, retries and failure;
- tell the difference between a check that stops the work and one that only warns you;
- read a real agent definition and point to its role, its instructions and its checks.

You still do not need to install anything. Keep the login requirement from Chapter 1 at hand; we use it again.

## The fundamental, done by a human

The skill behind this chapter is older than AI: **delegating a task well and reviewing the result**. Every QA lead does it every week. When it goes well, nobody notices. When it goes badly, you get the wrong work, late, and a frustrated teammate.

In my experience, a good brief answers five questions. Let's use a real one: you ask a new tester on your team to review the login requirement before refinement.

| The question | What you tell your new teammate |
|---|---|
| **1. Who are you in this task?** (role) | "Today you are the reviewer. You are testing the document, not the product." |
| **2. What exactly should you do?** (instructions) | "Look for vague words, missing cases, contradictions and anything we could not verify." |
| **3. What should you know first?** (context) | "This is our payroll system. Security reviews every login change. Last quarter the lock logic broke twice." |
| **4. How do you hand it back?** (format) | "A table: an ID, the sentence, the problem, and a suggestion to fix it." |
| **5. How will I check it?** (definition of done) | "Every finding points to a sentence. Every suggestion is something we could test. I will read it before it goes to the product owner." |

Look at the table again. Questions 1, 2 and 4 are the same every time you ask for a requirement review. Question 3 changes with every product. Question 5 is your promise to review the work, and it is the reason the new tester can work fast without being afraid of making mistakes.

Keep these five questions in mind. In a few minutes you will see that an agent receives exactly the same five things.

**Exercise 2.1 (paper).** Write your own five-line brief for a different task: "design test cases for the 'Remember me' rule". Do not look at the table while you write. Then compare: which question did you forget? Most people forget the context or the definition of done. I did too, for years.

## How an agent sees the world

Now let's look at the same task through the eyes of an agent. The figure follows one run of the Static Tester, from the moment it receives the login requirement to the moment you approve or reject its work.

{width: "95%"}
![The anatomy of one agent run: what goes in, what the model does, what code checks, and where you decide.](images/ch02-anatomy-of-an-agent-run.png)

Let's walk through the six steps in plain words. The numbers match the figure.

### Step 1: The brief goes in

The agent receives two pieces of text.

The first is the **system prompt**: the part that never changes for this agent. It holds the role and the instructions, questions 1, 2 and 4 of our brief. In GenQA Studio it always starts the same way: *"You are the Static Tester, a reviewer who finds defects in requirements before a single line of code exists."* Then come the instructions and the exact format of the answer.

The second is the **prompt** for this run: the material to work on. For the Static Tester, that is the requirement plus the work of the agent before it, the Requirements Analyst. If you gave project context, like "this is a payroll system", it travels here too. That is question 3.

And question 5, the definition of done? That one does not go to the model at all. It lives in code, and you will see why in step 5.

### Step 2: The model knows only what is in the box

This is the most important idea of the chapter, so let me say it twice. **The model sees only what you send in this run.** It does not remember yesterday's conversation. It did not read your Jira. It does not know that the lock logic broke twice last quarter, unless that sentence is in the context.

Think of a brilliant consultant who arrives every morning with no memory of the day before. Everything they need must be on the desk when they sit down. That is why, in this book, we keep saying that most bad AI output in testing is missing context, not a bad model.

**Exercise 2.2 (paper).** Imagine the Static Tester reviews our login requirement twice:

- **Run A**, with the context: *"A free recipe website. Users log in to save favorite recipes."*
- **Run B**, with the context: *"An internal payroll system. Login changes need a security review. The lock logic had two production incidents this year."*

Write down three findings you would expect in Run B that you would *not* expect in Run A. Then write one finding you would expect in both. You just predicted how context changes an agent's work, and you did it without running anything.

### Why the same question gets different answers

If you ask a model the same question twice, you may get two different answers. That surprises many testers, because we are used to software that behaves the same way every time. Isn't that what we test for?

Remember from Chapter 1: a model writes its answer one piece at a time, choosing what is *likely* to come next. Most of the time there are several good options, and a little randomness decides between them. A setting called **temperature** controls how much randomness is allowed: high temperature, more creative and more varied; low temperature, more focused and more repeatable.

For testing work we want steady, not creative, so GenQA Studio keeps the temperature low. Low is not zero, though. Even a steady model can phrase a finding differently, order the list differently, or, on a bad day, miss something it found yesterday. That is why we never trust a single answer just because it looks good, and why some checks are done by code instead (step 5).

W> Do not treat one AI run as the truth. If an agent's answer will drive an important decision, run it again, or better, make sure code checks the parts that matter.

### Step 3: The answer comes back as a form, and code checks it

When you ask a person for feedback, they can write a free-form email. When you ask an agent in GenQA Studio, it must answer in a fixed structure, a format called **JSON**: a list of fields with names, like a form with labeled boxes. For the Static Tester, each finding must have an ID, a type (ambiguity, missing, contradiction or untestable), the sentence it refers to, the problem and a suggestion.

Why a form? Because code can read a form. Code cannot reliably read a letter. A structured answer lets the Studio show findings in a table, count them, connect them to the next agent and, most importantly, **check them automatically**.

#### If the form is broken, the agent gets one more try

First, code checks that the answer is a valid form: every box present, every type one of the allowed values, the score between 0 and 100. Models sometimes get this wrong: a missing field, a type called "vague" when only four types are allowed.

When that happens, the Studio does something nice. It does not just fail. It sends the request again, **together with the exact list of problems**, something like: *"Your previous answer was rejected by validation: findings[2].type must be one of ambiguity, missing, contradiction, untestable. Answer again with the corrected JSON only."* The model gets a second chance, with precise feedback, like a teammate who receives your review comments instead of a "no".

If the second attempt is also broken, the agent stops and reports that it failed. It does not try forever, and it does not invent a half answer. A clear failure is better than a hidden one.

### Step 4: Code adds what code does best

Once the form is valid, some agents let code add findings that a model might skip. You saw this in Chapter 1: the Static Tester's code always flags vague words like "fast" and "user-friendly", even if the model forgot to. A model is great at reading between the lines. Code is great at never forgetting a rule. We use both.

### Step 5: Checks, the definition of done in code

Now comes question 5 of our brief, the definition of done, written as **checks**: small rules that code runs on the result. The model cannot argue with them or talk its way around them. Each check passes or fails, and each one has a severity:

- an **error** means "this work is not acceptable as it is". For the Static Tester: *every user story must have acceptance criteria*. If a story has none, you cannot test it, and the review is incomplete.
- a **warning** means "this looks suspicious, a person should look". For the Static Tester: *a testability score above 90 with more than three findings*. A requirement with many problems should not get an almost perfect score. Maybe the score is wrong, maybe the findings are weak. Code cannot decide which, but it can raise its hand.

### Step 6: You decide

Finally, the work reaches you: the findings, the checks, how many attempts it took, which model answered. After every stage, the Studio stops at a **gate** and asks: do you approve this? If you do, the next agent starts with this work as its input. If you do not, the pipeline stops there.

That is the whole loop: the brief goes in, the model drafts, code validates and checks, and a person decides. AI drafts, code verifies, you sign off.

## Read the agent (short code)

Time for your first piece of real code. Do not worry if you have never read TypeScript. We will go line by line, and you only need to *recognize* things, not write them.

Below is the Static Tester from GenQA Studio, trimmed and simplified so it fits on one page. The full file is in `packages/core/src/agents/static-tester.ts`, and we will look at it in Chapter 5.

```typescript
export const staticTester = {
  id: "static-tester",
  name: "Static Tester",
  role:
    "a reviewer who finds defects in requirements " +
    "before a single line of code exists",
  instructions: `Perform a static review of the requirement
    and its analysis. You are testing the document, not the
    product. Look for: ambiguity, missing cases, contradictions,
    untestable statements. For every finding give a concrete
    suggestion that would make it testable.`,

  check(review, input) {
    return [
      check("stories-have-criteria", everyStoryHasCriteria),
      check("score-matches-findings", scoreMatchesFindings,
            "warning"),
    ];
  },
};
```

Let's read it like a brief:

- **`id` and `name`**: how the Studio refers to this agent, and how it introduces it to the model: *"You are the Static Tester..."*.
- **`role`**: question 1 of our brief. One sentence that sets the point of view. Notice "before a single line of code exists": the role itself reminds the model that this is static testing.
- **`instructions`**: question 2. What to look for and what a good finding includes. In the real file, the instructions also describe the exact answer format, which is question 4.
- **`check`**: question 5, the definition of done. Two rules. `everyStoryHasCriteria` and `scoreMatchesFindings` are each a yes-or-no answer that code calculates from the review; in the real file you can see exactly how. The first one has no severity written, so it is an **error** by default. The second one says `"warning"` at the end, so it only raises its hand.
- **Where is the context?** Not here. Context belongs to each run, not to the agent. The same Static Tester reviews a recipe website today and a payroll system tomorrow; only the prompt changes.

That is it. You just read an AI agent. It is not magic and it is not a black box: it is a brief, written down, plus rules that code enforces. If you can write a good brief for a teammate, you can understand, and later improve, a testing agent.

T> Notice what is *not* in the agent: no model name. The same definition runs with the mock model, a cloud model or a model on your own machine. Choosing a model is a separate decision, and Chapter 13 is all about it.

## Judge the agent

Here is a summary of what the Studio shows you after a Static Tester run on the login requirement, with the payroll context. Your job is to decide at the gate: approve or reject? Use the GenQA review checklist from Chapter 1.

```text
Static Tester · login.md · context: payroll system
Attempts: 2
  (attempt 1 rejected: findings[3].type "vague" is not allowed)
Testability score: 94

Findings
ST-01  ambiguity  "fast"           No measurable target.
ST-02  missing    lock rule        Does a successful login
                                   reset the counter?
ST-03  missing    lock message     What does a locked user see?
ST-04  ambiguity  "user-friendly"  No usability or
                                   accessibility criteria.
ST-05  missing    admin unlock     Can an administrator
                                   unlock an account?

Checks
✔ error    stories-have-criteria
           Every story has acceptance criteria
⚠ warning  score-matches-findings
           Score above 90 with more than 3 findings
```

Answer these four questions before you read the discussion:

1. Should the second attempt worry you?
2. What does the warning tell you, and is it right?
3. With a payroll context, what is missing from the findings?
4. Approve, or reject?

**Discussion.**

1. **Attempt 2 is not a red flag.** The first answer used a type that does not exist, code caught it and the model fixed it with precise feedback. That is the system working. It would worry me only if it happened on almost every run; then the instructions need work.
2. **The warning is right.** Five real problems, two of them about the lock rule, and a testability score of 94? Those two numbers do not agree. The findings look solid, so the score is the weak part. You would not ship this score to the product owner.
3. **The context is underused.** For a payroll system with security reviews and lock incidents, I would expect something about attackers locking real users out, and about auditing lock events. The Chapter 1 checklist item 7, *fit for context*, catches this.
4. **Reject, with feedback**, or approve and add the missing findings yourself before the work moves on. Both are valid; what is not valid is approving because the checks are mostly green. Checks tell you what code could verify. They do not tell you what the agent did not think about. That part is still yours.

## Summary

- A good brief answers five questions: **role, instructions, context, format and definition of done**. An agent receives exactly those five things.
- The **system prompt** carries the role, instructions and format; the **prompt** carries the work and the context; the **definition of done** lives in code, as checks.
- **The model knows only what is in the box.** Context is the difference between generic work and work that fits your product.
- The same question can get different answers. GenQA Studio keeps the **temperature** low for steady work, and lets code verify what must not vary.
- Answers come back as a **structured form**. If the form is broken, the agent gets **one more try with the exact problems listed**, and then fails clearly.
- **Checks** are rules the model cannot talk around: **errors** block the work, **warnings** ask a person to look.
- At every **gate**, you decide. Green checks are not the same as good work.

In the next chapter, let's finally open GenQA Studio, start it with the mock model (no API key, no cost) and run the login requirement through the first two agents from the browser. You will see every step of this chapter on the screen.
