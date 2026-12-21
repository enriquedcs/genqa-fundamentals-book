# Static Testing: Finding Bugs Before Code

<!-- STATUS: first draft (2026-12-19). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. -->

Have you ever found a bug that made the whole room go quiet? Not a crash. Something worse: a feature that works exactly as specified, and the specification was wrong. Two weeks of development, a sprint of testing, and the problem was in one sentence that nobody questioned.

Here is the good news. Many of those bugs can be found with nothing more than a careful reading, before a single line of code exists. That is **static testing**, and it is the cheapest testing you will ever do. It is also where AI helps the most, as we said back in Chapter 1, principle 3.

In Chapter 4 we turned the login requirement into stories, criteria and risks. Now let's test those documents. We will review them like a senior tester does, meet the Static Tester properly, and see what its testability score really means.

## What you will learn

By the end of this chapter you will be able to:

- explain the difference between static and dynamic testing;
- name the four kinds of review, from a quick chat to a formal inspection;
- review a document with four lenses: **ambiguity, missing, contradiction and untestable**;
- write a finding that helps, with a concrete suggestion;
- read a testability score and know when not to trust it;
- review the *agent's* work statically too, not only the requirement.

## The fundamental, done by a human

### Static and dynamic testing

**Dynamic testing** runs the software: you click, you call the API, you execute a test. **Static testing** examines something *without running it*: a requirement, a user story, a design, a test plan, even code. You read, you compare, you ask.

Both find defects, but at very different moments. A defect found in a document is fixed by editing a sentence. The same defect found in production may need a hotfix, a data correction and an apology. That is why mature teams review requirements before refinement, not after the sprint.

### Four kinds of review

Static testing is usually done through **reviews**. The ISTQB syllabus describes four common types, from the lightest to the most formal:

| Review type | What it looks like | When it fits |
|---|---|---|
| **Informal review** | A colleague reads it and comments. No process, no records. | Most day-to-day stories. |
| **Walkthrough** | The author walks the team through the document. | Sharing understanding, onboarding, new features. |
| **Technical review** | Peers with expertise discuss and decide on technical points. | Designs, architecture, tricky rules. |
| **Inspection** | Formal: roles, checklists, metrics, a moderator. | Safety, money, regulation, high risk. |

You do not need an inspection for a login page in a recipe website. For the payroll system from Chapter 2, maybe you do. Choosing the right level of review is itself a context decision (Chapter 1, principle 6).

An AI review sits close to an **informal review**: fast, cheap and repeatable, with no meeting. That makes it a great first pass before any of the other three, never a replacement for them.

### The four lenses

When you review a document, read it four times, each time with a different question. I call them lenses:

{width: "80%"}
![Four lenses for a static review. Read the document once with each question in mind.](images/ch05-four-lenses.png)

1. **Ambiguity**: *could two people read this differently?* "Fast", "user-friendly", "appropriate", "etc.".
2. **Missing**: *what does it forget?* Errors, limits, permissions, empty states, what happens at the same time.
3. **Contradiction**: *can these two statements both be true?* Inside the document, or against another document.
4. **Untestable**: *what would I observe to prove this?* If the answer is "nothing", it is not a requirement yet.

### Let's review the login, by hand

Take the requirement and our work from Chapter 4. Put each lens on it.

**Ambiguity.** "Fast" and "user-friendly". We knew these. Mark them anyway; a review records what it finds, even when it is obvious.

**Missing.** We already wrote six open questions in Chapter 4. The review confirms them: counter reset, lock message, session without "Remember me", and so on. Missing items are the most common findings in any review, by far.

**Contradiction.** The login requirement has none inside it. But a good reviewer also reads *around* the document. Imagine your company has a security policy that says: *"Sessions expire after 8 hours of inactivity."* Now read the requirement again: *"If 'Remember me' is checked, the session lasts 30 days."* Both cannot be true. This is the kind of defect that hides between documents, and nobody owns it until a tester finds it.

**Untestable.** "The login should be fast and user-friendly" cannot be tested as written. Everything else can.

### Write findings that help

A finding is only useful if the author can act on it. Every finding should have:

- **where**: the sentence or story it refers to;
- **what**: the problem, in one sentence;
- **a suggestion**: a concrete way to make it testable.

Compare these two findings:

- *"The performance requirement is bad."*
- *"'The login should be fast' has no target. Suggestion: define a response time, for example under 1 second for 95% of logins in normal load."*

The first one starts a discussion. The second one starts a fix. Notice that the suggestion is an *example*, not a decision. The product owner still decides the real number.

### A testability score

Some teams like a single number: **how testable is this document?** A simple way to estimate it is to count the statements that are verifiable as written. Our four-sentence login has one sentence that is not testable at all, and three that are testable but incomplete. So, somewhere around the middle: testable enough to start, not enough to finish.

A score is a conversation starter, not a grade. Two reviewers will give slightly different numbers, and that is fine. What matters is that the number goes up after the fixes.

**Exercise 5.1 (paper).** Review the coupon requirement from Chapter 3 with the four lenses. Look closely at "a fixed amount in MXN" and "cannot make the order total lower than $0". Is "$" the same currency? Write each finding with where, what and a suggestion.

## The agent does it

Open GenQA Studio and click the **Static Tester** module. You met this screen in Chapter 3; now you know what to look for. Click **Run Static Tester**.

The result card shows a **testability score of 62** and four findings:

| ID | Type | Where | Issue |
|---|---|---|---|
| ST-01 | untestable | "The login should be fast" | No response-time target is given. |
| ST-02 | missing | Lockout rule | Not defined whether a successful login resets the counter. |
| ST-03 | missing | US-02 | No message defined for a locked user. |
| ST-C01 `code` | ambiguity | "user-friendly" | The term has no measurable meaning. |

Three findings from the model, one from code. The model caught "fast" but forgot "user-friendly"; code never forgets a word on its list, so it added ST-C01. That is the pattern from Chapter 1, now on a real result card.

The two checks pass: every story has acceptance criteria, and the score is consistent with the number of findings (a score of 62 with four findings makes sense; 95 with four would not).

## Read the agent (short code)

You read the Static Tester's brief in Chapter 2. Now let's read the part that makes it special: the step where code adds what the model missed. Trimmed and simplified:

```typescript
finalize(review, input) {
  const alreadyFound = review.findings.map(
    (f) => f.reference + " " + f.issue,
  );
  const extra = findVagueTerms(input.requirement)
    .filter((term) => !alreadyFound.join(" ").includes(term))
    .map((term) => ({
      type: "ambiguity",
      reference: `"${term}"`,
      issue: `The term "${term}" has no measurable meaning.`,
      source: "code",
    }));
  return { ...review, findings: [...review.findings, ...extra] };
}
```

In plain words:

1. Collect what the model already found.
2. Look for every vague word from the list in the requirement.
3. Keep only the words the model did **not** mention, so there are no duplicates.
4. Turn each one into a finding, marked `source: "code"`.
5. Return the model's findings plus the new ones.

Five steps. No AI, no randomness, the same result every time. This is "code verifies" at its simplest, and it is the kind of small rule your own team can add. If your stories are full of "ASAP" and "TBD", those words belong on the list too.

## Judge the agent

Use the four lenses on the Static Tester's own result. Its instructions say it reviews **the requirement and its analysis**: the user stories from Chapter 4. Before you read on, answer:

1. Which of our hand-made findings did the agent miss?
2. Did it review the analysis, or only the requirement?
3. Look at ST-03's suggestion. Anything that worries you?
4. Do you trust the score of 62?

**Discussion.**

1. **It missed some "missing" items.** Nothing about the session when "Remember me" is not checked, and nothing about "Forgot password". It also could not find the contradiction with the security policy, and that one is not its fault: nobody gave it the policy. Context again (Chapter 2).
2. **It did not really review the analysis.** In Chapter 4 we found four inventions in the Requirements Analyst's work: the dashboard, the exact error message, the session ending when the browser closes, and the email format rule. A static review of the analysis should catch behavior that is *not* in the requirement. The Static Tester flagged none of them. If you approved the analysis without fixing it, those inventions are now travelling down the pipeline, and you will meet one of them again in the next chapter.
3. **ST-03 suggests an exact message**: *"Your account is locked for 15 minutes."* It is written as an example, and that is fine. But watch what happens to suggestions in real teams: somebody copies it into the story, and an AI suggestion becomes the specification without anyone deciding it. A suggestion is a question with a proposed answer. The product owner still answers it.
4. **62 is reasonable, and it does not matter much.** Our own estimate was "somewhere in the middle". The value is not the number; it is that it should go up after the product owner answers the questions. Run the review again after the fixes and compare.

**Your decision at the gate:** approve, and add three findings yourself: the session without "Remember me", the inventions in the analysis, and the contradiction with the security policy. The agent gave you a fast, solid first pass. The review that only a person who knows the company could do is still yours.

W> A static review by AI reads only what it receives. Policies, previous incidents and other teams' documents are invisible to it unless you add them as context. Contradictions *between* documents are where human reviewers are still unbeatable.

## Under the hood (optional)

The full Static Tester lives in `packages/core/src/agents/static-tester.ts`, about 110 lines. Besides `finalize`, it has:

- the **list of vague words**, at the top of the file, ready for you to extend;
- the **parse** step, which checks that every finding has one of the four allowed types;
- the two **checks**: `stories-have-criteria` (error) and `score-matches-findings` (warning, when the score is above 90 with more than three findings).

If your team wants the agent to read the security policy, you do not change the agent: you pass the policy as **context** with the requirement. Both the Requirements Analyst and the Static Tester read it, and the Static Tester's instructions ask it to check the requirement against that context. From the terminal, the pipeline accepts a context file; Chapter 12 shows how.

## Summary

- **Static testing** examines documents and code without running them. It is the cheapest place to find a defect.
- Reviews go from **informal** to **walkthrough**, **technical review** and **inspection**. Pick the level by risk. An AI review is a fast informal first pass.
- Review with **four lenses**: ambiguity, missing, contradiction, untestable. Contradictions often hide *between* documents.
- A good finding has **where, what and a suggestion**. A suggestion is an example, not a decision.
- A **testability score** starts a conversation; watch it go up after the fixes.
- The Static Tester is fast and steady, and code guarantees the vague words. It does not see what is outside its context, and it may not catch what the previous agent invented. That is your part of the review.

In the next chapter, let's move from *what* to test to *where* to test it. We will design the test architecture for our login, draw the test pyramid, and see what the Test Architect does with the work we approved, including the parts we should not have.
