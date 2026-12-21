# Testing in the Age of GenAI

<!-- STATUS: first draft v2 (2026-12-17). Voice: style guide approved 2026-10-24 (QA Touch, ACCELQ, TestMu AI articles). -->

Have you ever asked an AI to write test cases and felt two things at the same time? First, amazement: fifty test cases in ten seconds. Then, a small worry: *if the machine can do this, what is left for me?*

You are not alone. I have had that same conversation with testers who were starting their careers, with manual testers who have been doing great work for years, and with managers who wanted to know if they still needed a QA team. My answer is always the same: the machine got very good at *typing* tests. Testing was never about typing.

Testing is about deciding what is worth checking, noticing what nobody else noticed, and telling the team, with evidence, how much they can trust what they are about to ship. Those are judgment calls. An AI can imitate judgment, but it cannot own it.

Let me tell you how my team started. In 2024 we began using Gemini, and of course we wanted it to be fully automatic from day one. We connected the Gemini API through Google AI Studio with Apps Script, so the work would run without anyone copying and pasting. Gemini already had Gems, saved instructions for a specific task, but there were no autonomous agents you could simply turn on. Looking back, that small script was our first contact with what we call an agent today.

It was not pretty. Gemini sometimes answered with 500 errors, so we added retries. Later we discovered we were not even on the full version of the API. Many stumbles. But every stumble taught us something, and the most important lesson was this: most of what we kept fixing was the *repetitive* part, the same instructions, the same steps, the same checks, again and again. Today that repetitive part has names. We package the know-how as skills, and we let agents run the steps. The judgment about what is good enough stayed with us then, and it stays with us now.

This chapter is the foundation for the rest of the book. Before any code, let's do two things together. First, we will agree on the words: what GenAI is, what an agent is, what a skill is, and why everybody suddenly says "agentic". Then we will take the seven principles of software testing, the ones every tester learns in their first certification course, and ask one simple question about each of them: *what does GenAI change, and what does it leave exactly where it was?*

## What you will learn

By the end of this chapter you will be able to:

- explain, in plain words, what GenAI, a model, a prompt, an agent, a tool, a skill and a multi-agent crew are;
- tell the difference between *using GenAI* and *working agentically*;
- apply the seven testing principles to a real requirement, and say what AI makes easier and what it makes more dangerous for each one;
- describe the rule this book follows: **AI drafts, code verifies, you sign off**;
- use a short checklist to judge any AI-generated testing work before you accept it.

You do not need to install anything for this chapter. GenQA Studio, the companion platform, arrives in Chapter 3. Here we only need a requirement, a pencil and a critical eye.

## Before we start: the words we will use

If you are new to AI, the vocabulary can feel like a wall. Every week there is a new term, and many people use them as if everybody already knew what they mean. Let's fix that now. We will build the ideas one on top of the other, from the simplest to the most complete, and I will use a testing example for each one.

### Artificial intelligence (AI)

*Artificial intelligence* is the broad name for software that does tasks we used to think needed a human mind: recognizing images, understanding language, making predictions. It is a very old field, and most of it has nothing to do with chat. Your bank's fraud detection is AI. Your phone grouping photos by face is AI.

### Generative AI (GenAI)

*Generative AI* is the part of AI that **creates new content**: text, code, images, audio. You give it an instruction, and it produces something that did not exist before.

For a tester, GenAI is what writes a draft of test cases from a user story, suggests test data, explains an error log or turns a manual test into automation code.

### Model, or LLM

The engine behind text-based GenAI is a *large language model*, or *LLM*. You will often see just "the model". Claude, GPT, Gemini, Llama and Qwen are families of models.

A model learned patterns from a huge amount of text and code. When you give it some text, it predicts what text should come next, one piece at a time. That simple mechanism is surprisingly powerful, and it also explains its biggest weakness: the model produces what is *likely*, not what is *verified*.

### Prompt

A *prompt* is the instruction you give to the model. "Write test cases for this login story" is a prompt. A good prompt says who the model should act as, what you want, what you do not want and in which format.

### Context

*Context* is everything the model can see when it answers: your prompt, the requirement you pasted, earlier messages, files, examples. The model knows nothing about your project beyond its context. If you do not tell it that your app only supports Chrome, it does not know.

Remember this one. In my experience, most bad AI output in testing is not a bad model. It is missing context. Less is more with prompts, but never with context.

### Hallucination

A *hallucination* is when the model states something false with full confidence: a field that does not exist in your form, an error message nobody wrote, an API endpoint you never built. It is not lying; it is producing a likely answer without a way to check it. This is why every AI output in this book is reviewed before anyone uses it.

### Assistant mode: GenAI as a helper

When you open a chat window, ask a question and copy the answer, you are using GenAI in *assistant mode* (some people call it *copilot mode*, as a general idea, not a specific product). The AI answers; **you** do everything else. You decide the next step, you run the tests, you copy the results back.

Most testers start here, and it is already useful. But the AI only talks. It does not act.

### Tool

A *tool* is something the AI is allowed to use to act in the world: read a file, call an API, open a browser, run a Playwright test, create a Jira ticket. Without tools, a model can only produce text. With tools, it can *do* things.

### Agent

An *agent* is a model plus tools plus a goal, working in a loop:

1. it looks at the goal and the current situation;
2. it decides the next step;
3. it uses a tool;
4. it looks at the result and decides again, until the goal is done or it needs help.

Here is the difference with assistant mode, in testing terms. In assistant mode, you ask "why did this test fail?" and you get an explanation. An agent with the right tools can open the test report, read the logs, rerun the test to see if it is flaky, compare with the last green build and then write the bug report for you to review.

If assistant mode is a very fast colleague who answers questions, an agent is that same colleague with a laptop and permission to use it.

### Agentic

*Agentic* is the adjective. A system is agentic when the AI takes steps on its own toward a goal instead of only answering. "Agentic testing" means testing work where agents plan and act, not only suggest.

People often mix up GenAI and agentic. Here is the simplest way I know to keep them apart:

| | GenAI (assistant mode) | Agentic |
|---|---|---|
| What the AI does | Produces content when asked | Plans and takes steps toward a goal |
| Who decides the next step | You, every time | The agent, inside the limits you set |
| Uses tools | No, or very few | Yes: files, browsers, APIs, test runners |
| Testing example | "Write test cases for this story" | "Review this story, design the tests, generate the code and report what failed" |
| Main risk | Wrong content that you copy | Wrong *actions* that happen fast |

The last row matters. An agent can make mistakes faster than a person, so the more autonomy we give it, the more important the checks and the human approvals become. We will come back to this in every chapter.

### Skill

A *skill* is a packaged set of instructions that teaches an agent how to do one specific task well. Think of the onboarding notes you would write for a new teammate: "this is how we write bug reports here, these are the fields, this is a good example, this is a bad one." Write it once, and the agent follows it every time that task appears.

Today there is an open format for this, called Agent Skills. It was created by Anthropic and released as an open standard: a skill is a folder with a `SKILL.md` file that holds a name, a description and the instructions, and it can also bring scripts, reference documents and templates. The agent reads only the names and descriptions at the start, and loads the full instructions when a task matches. That way it can have many skills available without filling its context.

Do not worry about the format yet. The idea is what matters: **a tool gives the agent a new ability; a skill gives it your know-how.** A browser tool lets an agent click through your app. A "how we test checkout" skill tells it which flows matter, which test data to use and what a good result looks like.

In GenQA Studio, each agent carries its own instructions in the same spirit: the Static Tester, for example, knows what a static review looks for and in which format to report it. In Chapter 2 we will look at what goes into those instructions, in plain words.

### Multi-agent system, crew and orchestrator

One agent that does everything tends to do everything a little bit badly. So we split the work, the same way a QA team does: one agent analyses requirements, another designs tests, another writes automation, another reviews. A group of agents working together is a *multi-agent system*; in this book I will call it the *crew*.

Someone has to decide who works when and pass each one's work to the next. That coordinator is the *orchestrator*. It can be a program or another agent. In GenQA Studio it is a program, because coordination is something code does reliably.

### Human in the loop

*Human in the loop* means a person reviews and approves the agents' work at defined points, called *gates*, before anything continues. It is the most important idea in this book. Agents propose; people decide.

### GenQA

Finally, the word on the cover. *GenQA* is how I call the use of generative AI and agents across the whole quality process, not only to write tests: from reviewing a requirement before any code exists to writing a bug report that gets fixed. It is not a product or a tool. It is a way of working where AI does the heavy reading and writing, and testers keep the judgment.

{width: "90%"}
![From a model to a crew: each step adds something, and every step still ends with a human decision.](images/ch01-model-to-crew.png)

The figure puts all of these words in one picture. A model alone produces text. In assistant mode, you talk to it and you do the work. Give it tools, a goal and a loop and it becomes an agent; give that agent skills and it works the way your team works. Put several specialized agents together under an orchestrator and you have a crew. At every level, a person decides what is accepted.

## Why fundamentals matter more now, not less

Now that we share the vocabulary, let's go back to the worry from the beginning of the chapter.

When a tool gets better at producing output, the value moves to the person who can tell good output from bad. Calculators did not make accountants obsolete; they made it obvious which accountants understood the numbers.

GenAI does the same to testing. A model will happily produce:

- test cases that look complete but never touch the riskiest part of the feature;
- automated tests that pass because they assert nothing meaningful;
- bug reports that sound confident and describe the wrong root cause.

None of these failures is visible if you do not know what a good test looks like. That is why this is a *fundamentals* book. Every chapter teaches a testing skill the way a senior tester practises it, shows you an agent doing the same work, and then asks you to judge the agent. The agent is the assistant. You are still the tester.

{width: "85%"}
![The working rule of this book: the agent drafts, code checks what can be checked, and a human approves what remains.](images/ch01-drafts-verifies-signs-off.png)

This loop appears in every chapter. An agent drafts an artifact: user stories, a test plan, test cases, code or a bug report. Deterministic code then checks everything that can be checked without opinion: is the output well formed, does every story have acceptance criteria, does every test case trace back to a requirement? Only then does the work reach you, and you decide if it is good enough. If you reject it, the pipeline stops; nothing moves forward without your decision.

## Our running example

We will use one small requirement through the whole chapter. It comes from `examples/requirements/login.md` in the GenQA Studio repository, and you will meet it again later in the book.

```text
# Feature: Login

Registered users log in with their email and password.
The login should be fast and user-friendly.
After 5 failed attempts the account is locked for 15 minutes.
If "Remember me" is checked, the session lasts 30 days.
```

Four sentences. It looks almost too simple to test, right? Read it again slowly before you continue, and write down every question you would ask the product owner. Keep your list. At the end of the chapter we will compare it with an AI's list, and I promise it will be interesting.

## The fundamental, done by a human

The seven principles below come from the ISTQB Foundation syllabus. They have been stable for years because they describe how software and people behave, not how a particular tool works. For each one you will find what the principle says, how a tester applies it to our login, and what GenAI changes.

### Principle 1: Testing shows the presence of defects, not their absence

A test that fails proves there is a problem. A test that passes proves only that this one check, with this data, in this environment, did not find one. As Edsger Dijkstra put it decades ago, testing can show the presence of bugs, never their absence.

**Applied to login.** Your suite may confirm that a valid user logs in and that a wrong password shows an error. That says nothing about an email with uppercase letters, two browser tabs logging in at the same time, or the lock ending while the user is typing.

**What GenAI changes.** Agents produce tests in volume, and volume feels like safety. "212 generated tests, 212 passed" sounds great in a release meeting. The principle has not moved at all: those 212 tests show only what they checked. Your job is to keep the conversation on *what was checked*, not on *how many*.

W> A green dashboard full of generated tests is evidence about those tests, not about the product. Always ask which risks the tests actually cover.

### Principle 2: Exhaustive testing is impossible

Even a single input field has more possible values than you could ever try. Testers deal with this by choosing: we use techniques such as equivalence partitioning and boundary value analysis (Chapter 8), and we put the effort where the risk is highest (Chapter 7).

**Applied to login.** You cannot try every email and password. You can pick representative classes (valid, unregistered, malformed, empty) and the boundaries that matter: the 4th, 5th and 6th failed attempt; the minute before and after the lock ends; day 29 and day 31 of a remembered session.

**What GenAI changes.** Generating tests became almost free, so it is tempting to believe we can now get close to exhaustive. We cannot. A model can list many cases, but the space is still infinite, and many generated cases fall into the same class and test the same thing twice. Cheap generation makes *selection* more important, not less. A good tester now spends less time writing cases and more time deleting the ones that add nothing. Less is more.

### Principle 3: Early testing saves time and money

A defect found in a requirement costs a conversation. The same defect found in production costs a hotfix, an incident review and sometimes a customer. That is why testing starts before there is any code, with reviews of requirements and designs. This is *static testing*, the subject of Chapter 5.

**Applied to login.** Look at the second sentence: *"The login should be fast and user-friendly."* How fast? Measured where? User-friendly for whom? As written, nobody can test it. If nobody asks, the developer will decide what "fast" means, the tester will assume something else, and the disagreement will appear only after the feature is built.

**What GenAI changes.** This is where AI helps the most, and the reason the GenQA crew starts with requirements, not with code. Reading carefully, looking for vague words, missing error cases and contradictions, is slow work for a person and fast work for a model. An agent can review every story in a backlog before refinement. What does not change: someone still has to take the questions to the product owner and get real answers. An agent can find the gap; only the team can decide how to close it.

### Principle 4: Defects cluster together

Most defects live in a few places: the modules that are complex, recently changed, poorly understood or touched by many people. Experienced testers use this to aim their effort.

**Applied to login.** The interesting behaviour is not "a valid user logs in". It is the lock counter and the session lifetime: state that changes over time, that must survive restarts and that involves security. That is where defects will cluster, and that is where most of your test design should go.

**What GenAI changes.** A model does not know your system's history. It does not know that the session service was rewritten last quarter, or that the same area broke twice this year. Unless you put that in its context, it spreads its attention evenly, exactly what this principle tells us not to do. Knowing where the bugs live is your knowledge, and it is one of the most valuable things you bring to the team.

### Principle 5: Tests wear out

If you run the same tests again and again, they eventually stop finding new defects. The software adapts to them, the way pests adapt to the same pesticide; that is why this principle is also called the *pesticide paradox*. Tests need to be reviewed, updated and extended.

**Applied to login.** A suite that always uses the same user, the same browser and the same happy path will stay green while new bugs appear in the corners it never visits: a password manager filling the form, a user who changed their email, a locked account asking for a password reset.

**What GenAI changes.** Here the agent can really help, because varying data and proposing new scenarios is something models do well. There is also a new risk: if the agent generates tests from the same prompt every time, it can produce the same blind spots every time, just with different variable names. Variety in wording is not variety in coverage. Reviewing generated tests (Chapter 10) is how you notice the difference.

### Principle 6: Testing is context dependent

A banking app, a video game and a pacemaker are not tested the same way. The right depth, techniques, documentation and risk tolerance depend on the product, the users, the regulations and the team.

**Applied to login.** For a recipe website, a 15-minute lock might be worth a few tests. For a payroll system, the same lock is a security control, and you will want to verify logging, auditing and what an administrator can see. Same sentence, different testing.

**What GenAI changes.** Models default to the *average* context of everything they learned from. Without guidance, every login gets the same generic treatment. Your role is to supply the context: the domain, the regulations, the users, the risk appetite. You will see in the coming chapters that an agent's work gets much better when the requirement comes with good context, and much worse without it.

### Principle 7: Absence-of-errors is a fallacy

Software can pass every test and still fail its users, because it does the wrong thing correctly. Verifying that the system matches the specification is only half the work. The other half is asking if the specification describes what users actually need.

**Applied to login.** Suppose every test passes: five failed attempts lock the account for exactly 15 minutes. Then support discovers that someone is locking out real customers on purpose by typing wrong passwords against their emails. The feature works as specified and still hurts users.

**What GenAI changes.** An agent that generates tests from the requirement will, by design, test the requirement. It rarely steps back to ask if the requirement is a good idea. That question needs someone who understands the business and the users. AI makes it faster to verify that we built the thing right; it does not tell us if we built the right thing. We build applications and services for humans, and a human has to ask that question.

### The principles at a glance

| Principle | What GenAI makes easier | What still needs you |
|---|---|---|
| 1. Defects, not their absence | Producing many tests quickly | Explaining what those tests do and do not cover |
| 2. Exhaustive testing is impossible | Listing many candidate cases | Choosing the few that matter; deleting duplicates |
| 3. Early testing | Reviewing every requirement for gaps | Getting real answers from the product owner |
| 4. Defects cluster | Analysing code and logs at scale | Knowing the system's history and weak spots |
| 5. Tests wear out | Varying data and scenarios | Checking that variety means new coverage |
| 6. Context dependent | Applying known patterns to a domain | Supplying the context and the risk appetite |
| 7. Absence-of-errors fallacy | Verifying the build matches the spec | Asking if the spec serves the users |

Read the right-hand column again. Every item is a judgment. That column is the job description of a tester in the age of GenAI. Not bad, right?

## The agent does it

You will open GenQA Studio in Chapter 3. For now, let's look at how one of its eight agents, the Static Tester, works on principle 3 with our login requirement, because it shows the "AI drafts, code verifies" idea in a very small space.

The Static Tester asks the model to review the requirement for four kinds of problems: ambiguity, missing cases, contradictions and untestable statements. The model is good at the subtle ones. For example, it can notice that the requirement never says what a locked user sees, or whether the counter resets after a successful login.

But some checks do not need a model at all. Think about words that make a requirement impossible to verify. A simple program can find them every time, with no cost and no surprises, the same way your text editor finds a word with Ctrl+F. GenQA Studio keeps a short list of these vague words next to the Static Tester:

> *fast, quickly, user-friendly, easy, intuitive, appropriate, adequate, as needed, etc., and so on, some, several, secure, robust, flexible, normally, usually*

Read the list again and think about your last sprint. How many of these words were in your stories? I bet more than one.

After the model answers, the agent adds a finding for every vague term in the requirement that the model did not already mention. With our login, code will always flag **"fast"** and **"user-friendly"**, even on a day when the model forgets to. Each code finding comes with a concrete suggestion, such as replacing the word with a number, a limit or an observable result, and it is labeled as found by code, so you can tell it apart from what the model found.

That is the whole philosophy of the book in miniature:

1. **The model drafts** the findings that need language understanding.
2. **Code verifies** what can be checked deterministically and fills the gaps.
3. **You sign off**: you read both, discard what is wrong and take the rest to your team.

You will study the Static Tester in depth in Chapter 5, and you will see the same pattern in every other agent: an AI that does the heavy reading and writing, surrounded by code that refuses malformed or incomplete work, followed by a human gate.

T> In GenQA Studio, every agent declares its own checks, and the orchestrator calls a human gate after every stage. If the work is not approved, the pipeline stops there. We will see how the checks work in Chapter 2 and how the gates work in Chapter 12.

## Judge the agent

Every chapter ends with the same kind of exercise: you judge an AI's work before you accept it. Here is the checklist we will use in the whole book. Copy it somewhere you can see it; it works for any AI-generated testing work, from any tool.

**The GenQA review checklist**

1. **Traceable.** Can every item (story, case, test, finding) be traced back to the requirement or the context? Anything that cannot is either an invention or a question to ask.
2. **Correct.** Is each statement true for *this* system, not for systems in general? Look especially for invented fields, messages and rules.
3. **Risk-focused.** Does most of the effort go where defects are likely to cluster (principle 4), or is it spread evenly?
4. **Non-redundant.** Are several items really the same check with different words (principles 2 and 5)?
5. **Verifiable.** Does every expected result describe something you can observe and measure?
6. **Honest about limits.** Does the output say what it did *not* cover, or does it imply completeness (principle 1)?
7. **Fit for context.** Is the depth right for this product and these users (principle 6)?
8. **Right problem.** Did anything in the output question whether the requirement itself serves the users (principle 7)? If not, that question is yours.

**Exercise.** Below are findings an AI assistant might return for the login requirement. Some are excellent, some are padding, and one is wrong. Use the checklist to sort them into *accept*, *rewrite* and *reject* before you read the discussion. No peeking. Just kidding, but try.

```text
F1  "fast" is not measurable. Suggest: login response under 2
    seconds at the 95th percentile on the production network.
F2  "user-friendly" is not measurable. Suggest: define
    accessibility and usability criteria, e.g. WCAG 2.2 AA for
    the login form.
F3  The requirement does not say whether the failed-attempt
    counter resets after a successful login.
F4  The requirement does not say what message a locked user
    sees, or whether it differs from a wrong-password message.
F5  Users must be able to log in with their phone number.
F6  The requirement does not say what happens to a "Remember me"
    session when the user changes their password.
F7  Test that the login button is blue.
F8  Locking by email lets an attacker lock out any customer
    whose email they know. Confirm with security whether this is
    acceptable.
F9  Test login with a valid email and password.
F10 Test login with a valid email and password in Chrome.
```

**Discussion.**

- **Accept: F1, F3, F4, F6.** They are traceable, verifiable and aimed at the risky parts: the vague sentence, the lock counter and the session lifetime. F1's number is only a proposal; the product owner decides the real target.
- **Accept and escalate: F8.** The most valuable item in the list, because it questions the requirement itself (principle 7). It is not a test case; it is a conversation with security and product.
- **Rewrite: F2.** Right problem, but "define criteria" pushes the work to someone else. A good rewrite names one or two observable checks, such as logging in with the keyboard only, and error text that a screen reader announces.
- **Merge: F9 and F10.** They are the same check (principle 2). Keep one happy-path case and move the browser question to the test plan, where supported browsers are decided once for the whole feature.
- **Reject: F5.** Nothing in the requirement mentions phone numbers. This is a hallucination, the most common failure of generative models, and the reason checklist item 1 comes first.
- **Reject: F7.** It traces to nothing and verifies nothing that matters to users or risk.

Now take out the list of questions you wrote at the beginning. How many of the accepted findings did you already have? Which ones did you have that are not here? Those are the places where your own thinking beat the machine. Notice them. That is the tester you are becoming.

## Summary

- **GenAI** creates content when you ask; an **agent** is a model with tools and a goal, working in a loop; a **skill** packages your know-how so an agent does a task your way; a **crew** is several agents coordinated by an **orchestrator**, with a **human in the loop** at every gate.
- GenAI makes producing testing work cheap. Deciding what to test, judging quality and understanding users did not get cheap; they became the core of the job.
- The seven testing principles still hold. AI changes how fast we act on them, not what they say.
- The biggest gains are early (reviewing requirements) and in variety (new data and scenarios). The biggest risks are false confidence from volume and generic work without context.
- The rule of this book: **AI drafts, code verifies, you sign off.**
- The GenQA review checklist gives you eight questions for any AI-generated testing work. You will use it in every chapter.

In the next chapter, let's look inside the head of a testing agent, still without code: what it receives, how context changes its answers, why code checks its work and where you come in. Then, in Chapter 3, we will open GenQA Studio and try it ourselves.

Happy Bug Hunting!
