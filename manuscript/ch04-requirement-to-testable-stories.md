# From Requirement to Testable Stories

<!-- STATUS: first draft (2026-12-19). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. -->

Have you ever started testing a feature and realized, halfway through, that nobody agreed on what "done" meant? The developer built one thing, the product owner imagined another, and you are in the middle with a bug that is not really a bug. It is a missing conversation.

In my experience, most of those painful moments start in the same place: a requirement that was never turned into something testable. Quality does not start when the code is ready. It starts when somebody reads the requirement and asks, "how are we going to test this?" Or, even better: "how will we know it works?"

This chapter opens Part 2 of the book, and it is the first chapter of the testing lifecycle. We will take our login requirement and turn it, by hand, into three things every tester should be able to write: **user stories**, **acceptance criteria** and a **risk map**. Then we will watch the Requirements Analyst do the same, and we will catch it doing something its own instructions told it never to do.

## What you will learn

By the end of this chapter you will be able to:

- write a user story in the *As a... I want... so that...* form, and check it with INVEST;
- write acceptance criteria in **Given / When / Then**;
- separate **business rules** from stories;
- build a simple **risk map** with likelihood, impact and exposure;
- turn what the requirement does not say into **open questions**, instead of guesses;
- judge an agent's analysis and find what it invented.

## The fundamental, done by a human

Here is our requirement one more time:

```text
# Feature: Login

Registered users log in with their email and password.
The login should be fast and user-friendly.
After 5 failed attempts the account is locked for 15 minutes.
If "Remember me" is checked, the session lasts 30 days.
```

We will work in five small steps. Do each one on paper before you read mine.

### Step 1: Find the people and their goals

A requirement describes behavior. A **user story** describes the same behavior from the point of view of someone who wants something. The classic form is:

> As a *(who)*, I want *(what)*, so that *(why)*.

The *why* is the part people skip, and it is the most useful part for a tester. It tells you what really matters when the details are unclear.

Read the login requirement and look for people with goals. I see three:

| Story | As a... | I want... | So that... |
|---|---|---|---|
| **US-01** | registered user | to log in with my email and password | I can use my account |
| **US-02** | account owner | my account to lock after repeated failed attempts | nobody can guess my password |
| **US-03** | returning user | to stay signed in when I choose "Remember me" | I do not type my password every time |

Notice US-02. Nobody "wants" to be locked out. But the account owner wants the lock to exist, to protect them. Finding the real person behind a rule is a small trick that makes the *why* honest.

**A quick quality check: INVEST.** A good story is **I**ndependent, **N**egotiable, **V**aluable, **E**stimable, **S**mall and **T**estable. All three of ours pass.

That is how it should be. Now let's be honest about how it often is. Many companies do not follow INVEST, or they ignore it when the pressure comes: a hard deadline, a promise already made to a client, a project that was impossible from the first day. If that sounds like your team, you are not alone. I have seen it in startups and in big enterprises.

When you cannot win every letter, fight for the last one. A story may be too big, or depend on three others, but before anyone says it is *ready for QA*, it must be **testable**: everybody agrees on what we will observe when it works. That is your minimum, and it is worth defending, because a story nobody can test is a story nobody can call done.

### Step 2: Write acceptance criteria in Given / When / Then

A story says what someone wants. **Acceptance criteria** say how we will know they got it. The most common format, used by Gherkin and many teams, is:

> **Given** a starting situation, **When** something happens, **Then** we can observe this result.

Each part has a job. *Given* sets the stage, *When* is one action, *Then* is something you can see or measure. If your *Then* says "it works well", it is not a criterion; it is a wish.

Let's write two for each story:

- **US-01**
  - Given a registered user, When they submit their correct email and password, Then they are logged in.
  - Given a registered user, When they submit a wrong password, Then they are not logged in and they see an error.
- **US-02**
  - Given an account with 4 failed attempts, When the 5th attempt fails, Then the account is locked for 15 minutes.
  - Given a locked account, When 15 minutes have passed, Then the user can log in again.
- **US-03**
  - Given "Remember me" is checked, When the user logs in, Then the session lasts 30 days.
  - Given "Remember me" is checked and 30 days have passed, When the user opens the app, Then they must log in again.

Look at what I did **not** write. I did not invent the error message text, the page the user lands on, or what happens when "Remember me" is not checked. The requirement does not say. When you notice yourself filling a gap with an assumption, stop. That gap goes to step 5.

A> **Acceptance criteria as the spec**
A>
A> You will hear three acronyms around this topic. If they are new to you, here they are in plain words:
A>
A> - **TDD, Test-Driven Development**: a developer writes a small failing test first, then the code that makes it pass.
A> - **BDD, Behavior-Driven Development**: the team describes behavior in examples everybody can read, before building it. Given / When / Then comes from here.
A> - **SDD, Spec-Driven Development**: the team writes the specification, with testable acceptance criteria, *before* an AI agent writes any code. The agent builds from the spec, and the tests check against the same spec.
A>
A> SDD is not a new idea; it is TDD and BDD thinking, made urgent by AI. When an agent writes the code, your acceptance criteria stop being notes for the team. They become the contract the agent builds from. If you can write good Given / When / Then, you already know half of SDD.
A>
A> Some teams and tools write the same contract in another format, called **EARS** (Easy Approach to Requirements Syntax): a WHEN condition followed by a SHALL behavior. Here is our lock rule both ways:
A>
A> - *Given* 4 failed attempts, *When* the user fails a 5th time, *Then* the account is locked for 15 minutes.
A> - *WHEN* a user fails a 5th consecutive login attempt, *THE system SHALL* lock the account for 15 minutes.
A>
A> Different words, same discipline: one situation, one action, one result you can observe. Learn the discipline, and any format will feel familiar.
A>
A> One more reason to be careful: if an agent builds from your criteria, every invented detail in them becomes code and tests. Keep that in mind when you reach the judge exercise at the end of this chapter.

### Step 3: Pull out the business rules

**Business rules** are the facts that must always be true, whatever the user does. They are usually numbers, limits, formats and permissions. They are worth listing separately because many stories and test cases will depend on the same rule.

From our requirement:

- 5 consecutive failed attempts lock the account.
- A locked account stays locked for 15 minutes.
- With "Remember me", the session lasts 30 days.

Three rules, and every one of them is a boundary you will test in Chapter 8: the 4th, 5th and 6th attempt; minute 14 and minute 15; day 29 and day 31.

### Step 4: Build the risk map

A **risk** is something that could go wrong and hurt users or the business. We cannot test everything (Chapter 1, principle 2), so risks tell us where to look first.

For each risk, give two numbers from 1 (low) to 3 (high):

- **Likelihood**: how likely is it to go wrong?
- **Impact**: how bad would it be if it did?

Multiply them and you get the **exposure**, from 1 to 9. The higher the exposure, the earlier and deeper you test.

| Risk | Description | Likelihood | Impact | Exposure |
|---|---|---|---|---|
| R-01 | Valid users cannot log in | 2 | 3 | **6** |
| R-02 | The lock does not trigger, so password guessing works | 2 | 3 | **6** |
| R-03 | Error messages reveal whether an email is registered | 2 | 2 | **4** |
| R-04 | A remembered session lasts longer than 30 days | 1 | 2 | **2** |

{width: "70%"}
![The login risks on a likelihood × impact map. The darker the cell, the earlier and deeper we test.](images/ch04-risk-map.png)

Where do the numbers come from? From you and your team: experience, incidents, how complex the code is, how many users are affected. They are judgments, not measurements, and that is fine. The value of the map is the conversation it starts, and the order it gives to your work.

T> Agree on the scale with your team once, and write it down. "Impact 3 means money, security or many users" is a simple rule that saves many discussions.

### Step 5: Write the open questions

Everything you wanted to know and the requirement did not say goes here. Not as assumptions in your stories: as questions for the product owner.

- What does "fast" mean? Is there a target response time?
- What does "user-friendly" mean? Any accessibility requirement?
- Does a successful login reset the failed-attempt counter?
- What message does a locked user see? Is it different from a wrong password?
- What happens to the session when "Remember me" is **not** checked?
- Is "Forgot password" in scope?

Six questions from four sentences. That is normal, and it is the most valuable thing you will deliver this week. Each question answered now is a bug that will never be written.

**Exercise 4.1 (paper).** Do the five steps for the coupon requirement from Chapter 3. You should end with at least two stories, a few rules (there are some nice boundaries in there: 5%, 50%, 23:59), a risk map and a list of open questions. Hint: "appropriate message" and "etc." deserve a question each.

## The agent does it

Open GenQA Studio and click the **Requirements Analyst** module. The login requirement is already in the box. Click **Run Requirements Analyst**.

{width: "90%"}
![The Requirements Analyst's result card: a summary, then the user stories with their Given/When/Then criteria.](images/ch04-module.png)

The result card shows, from top to bottom:

- a one-sentence **summary** of the feature;
- three **user story** cards, US-01 to US-03, each with its acceptance criteria;
- the **risk map**, with a colored exposure badge for each risk: red for 6 and above, yellow from 3 to 5, green below 3;
- the **business rules**;
- the **open questions for the product owner**;
- the **code checks**.

Compare it with your work from the previous section. You will find that the agent's stories are very close to ours, and its risks are the same four. Good. Now look at its checks:

- **User story IDs are unique** (error if not). Two stories called US-02 would break everything downstream.
- **Every acceptance criterion uses Given/When/Then** (warning if not).
- **Every story has at least two acceptance criteria** (warning if not).

All three pass. Green everywhere. Should you approve? Keep that question in mind; we will answer it in the judge section.

## Read the agent (short code)

Here is the heart of the Requirements Analyst's instructions, the brief it receives on every run (trimmed):

```text
Analyze the requirement the way a senior tester would
before any test is written.
Rules:
- Write user stories with ids US-01, US-02... Each story
  has at least two acceptance criteria in Given/When/Then
  form.
- Extract explicit business rules (limits, formats,
  permissions) as short sentences.
- Identify product risks with ids R-01, R-02... Rate
  likelihood and impact from 1 (low) to 3 (high).
- Do not invent behavior. When the requirement does not
  say something you need, add it to openQuestions.
```

Read it like a brief from Chapter 2. The role is "a senior tester". The instructions are our five steps, almost word for word. And the last rule is the one we followed by hand in step 2: **do not invent behavior; ask instead**.

Notice something about the checks you saw in the Studio. Code checks that the IDs are unique, that criteria use Given/When/Then and that each story has two of them. Those are easy to verify. But there is no check for the last rule, "do not invent behavior". Why not? Because code cannot know what is *not* in the requirement but should be. Spotting an invention needs someone who read the requirement carefully. That someone is you.

## Judge the agent

Here are the parts of the Requirements Analyst's work you need for this exercise, exactly as the mock returns them:

```text
US-01 As a registered user, I want to log in with my email
      and password, so that I can reach my dashboard.
  - Given a registered user, When they submit a valid email
    and password, Then they land on the dashboard
  - Given a registered user, When they submit a wrong
    password, Then they see 'Email or password is incorrect'
    without revealing which field was wrong

US-03 As a returning user, I want to stay signed in on my
      device, so that I do not type my password every day.
  - Given 'Remember me' is checked, When the user logs in,
    Then the session lasts 30 days
  - Given 'Remember me' is not checked, When the browser is
    closed, Then the session ends

Business rules
  - Email must be a valid address format
  - 5 consecutive failed attempts lock the account for 15 minutes
  - 'Remember me' keeps the session for 30 days

Open questions
  - What does 'fast' mean for the login response time?
  - Does the lockout counter reset after a successful login?
  - Is there a 'Forgot password' flow in scope?
```

Use checklist item 1 from Chapter 1, **traceable**, and go line by line: can you point to the sentence in the requirement that supports it? Find at least four things the agent invented before you read on.

**Discussion.**

1. **"they land on the dashboard"** (US-01) and **"so that I can reach my dashboard"**. The requirement never mentions a dashboard. Maybe it exists, maybe users land somewhere else. Invented.
2. **"'Email or password is incorrect'"** (US-01). An exact error message that nobody wrote. It sounds right, and that is what makes it dangerous: a test built on it will fail the day the real message is different, and somebody will waste an hour on a "bug". Invented.
3. **"When the browser is closed, Then the session ends"** (US-03). A very reasonable guess about sessions without "Remember me". Still a guess. Invented. It should have been an open question, and it was on our list.
4. **"Email must be a valid address format"** (business rules). It sounds so obvious that you might not even see it. The requirement says nothing about formats. Invented.
5. **What is missing.** The agent asked about "fast", but not about "user-friendly" or about the message a locked user sees. Compare with our six questions. The Static Tester will catch some of these in the next chapter; you should not count on it.

Did you notice? The agent broke its own most important rule, "do not invent behavior", four times, and every code check was green. That is not a bug in this mock answer; it is the most common behavior of real models. A language model writes what is *likely*, and a dashboard after login is very likely. Likely is not the same as specified.

**Your decision at the gate.** Do not reject the whole analysis: the structure is good and most of it is right. Edit it, or note the fixes before you approve: remove the invented details from the criteria, move each one to the open questions, and add the two missing questions. Then approve. That is a typical, healthy gate: the agent did 80% of the work in seconds, and you did the 20% that needs judgment.

W> Invented details are most dangerous when they sound reasonable. The more natural a detail sounds, the more carefully you should check that the requirement really says it.

## Under the hood (optional)

How does code check that a criterion uses Given/When/Then? With a small pattern that looks for the three words, in that order, anywhere in the sentence:

```typescript
const gwt = /\bgiven\b[\s\S]*\bwhen\b[\s\S]*\bthen\b/i;
```

You do not need to read regular expressions to understand it: `given`, then anything, then `when`, then anything, then `then`, ignoring upper and lower case. Every criterion that does not match goes into the warning, with the story ID.

It is a simple check, and that is the point. It does not judge whether the criterion is *good*; it only makes sure the shape is right, every time, for free. The judgment stays with you.

The full agent is in `packages/core/src/agents/requirements-analyst.ts`, and the risk exposure (likelihood × impact) is one line at the bottom of the same file. The Test Planner and the Test Designer use it later to decide what to test first.

## Summary

- A **user story** says who wants what and why: *As a... I want... so that...*. The *why* guides you when details are unclear. Check stories with **INVEST**, especially **T**estable.
- **Acceptance criteria** in **Given / When / Then** describe something you can observe. "It works well" is not a criterion.
- **Business rules** are the numbers and limits that must always hold. They become your boundaries later.
- A **risk map** rates likelihood and impact from 1 to 3. **Exposure** is the product, from 1 to 9, and it tells you where to test first.
- What the requirement does not say becomes an **open question**, never an assumption.
- The Requirements Analyst does the structure fast and well, but it **invents reasonable-sounding details**, even when its instructions forbid it, and code checks cannot see that. Traceability is your job.

In the next chapter, let's keep testing before any code exists. We will review the requirement and the agent's analysis for ambiguity, gaps and contradictions, and meet the Static Tester properly, testability score and all.
