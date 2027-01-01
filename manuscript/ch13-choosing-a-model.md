# Choosing a Model

<!-- STATUS: first draft (2026-12-24). Voice: style/voice-guide.md. Lines <= 66 chars in code blocks. -->

Which model should I use? It is probably the question you hear most when people talk about AI in testing, and maybe you have asked it yourself. You are not alone. Every week there is a new model, a new ranking, a new "best one", and the list changes faster than we can read it.

Here is the spoiler: there is no best model. There is the right model for a job, a budget and a set of rules. And the good news is that you already know how to find it, because choosing a model is... testing. You give every candidate the same exam, you grade them with the same checklist, and you pick the one that passes. Less is more: we do not need the most powerful model, we need the one whose drafts we can trust.

Until now our crew ran on the mock, the stunt double we met in Chapter 3. In this chapter, let's look at the real engines behind the crew: cloud models and local models. We will compare them on four questions, do the cost math once, and build a small exam so you can choose with evidence, not with rankings.

| What changes when you switch models | What stays the same |
|---|---|
| How good the first draft is | The checklist you judge it with |
| How much each run costs | The data you are allowed to send |
| How fast the answers come | Where the gates are, and who approves |
| How often the format fails | Agents propose; people decide |

## What you will learn

By the end of this chapter you will be able to:

- explain in simple words what a **token**, a **cloud model**, a **local model** and a **context window** are;
- compare the **mock**, a **cloud model** and a **local model** on quality, cost, privacy and speed;
- explain why the **same question can get different answers**, even from the same model;
- answer the **privacy** question first: what are you allowed to send?;
- estimate what a run of the crew **costs**, and know what makes the number grow;
- use the **cost controls** in GenQA Studio: the cache, a model per agent, and gates;
- build a small **exam** (an evaluation set) and choose the cheapest model that passes it;
- spot the traps in a model comparison, like a cached answer that looks free and fast.

## The fundamental, done by a human

### Five words before we compare

**Token.** *In one sentence:* a token is a small piece of text, often a piece of a word, and it is how a model reads and how most cloud providers charge.

*An everyday example:* a taxi meter. The meter does not care where you are going; it counts. Cloud models count tokens in (what you send) and tokens out (what they answer). A rough rule for English: about four characters per token. The mock uses exactly that rule to estimate its tokens, so the numbers you saw in Chapter 12 are estimates, not a bill.

**Cloud model.** *In one sentence:* a model that runs on someone else's computers; you send your text over the internet and pay for the tokens.

**Local model.** *In one sentence:* a model that runs on your own computer; nothing leaves your machine and each run is free, but your machine does all the work.

*An everyday example for both:* eating at a restaurant or cooking at home. At the restaurant (cloud) the kitchen is bigger than yours, the chef is better, and you pay for every plate. At home (local) it is free and private, but you need a good kitchen, and dinner may take longer and taste simpler.

**Context window.** *In one sentence:* the context window is how much text a model can read at once.

*An everyday example:* the size of your desk. A requirement, a context file, the instructions and the work of the agents before must all fit on the desk at the same time. When they do not fit, something falls off, and the model never sees it.

**Baseline.** *In one sentence:* a baseline is what you compare against.

*An everyday example:* your weight on the first day of a diet. Without it, "I lost weight" means nothing. In this chapter the mock is our baseline for the *flow* (format, steps, tokens), and your own review is the baseline for *quality*.

### Four questions to compare any engine

Here is the comparison in one table. Read it as a starting point, not as a law: models change, your machine changes, your rules change. The questions do not.

| Question | Mock | Cloud model | Local model |
|---|---|---|---|
| How good are the drafts? | Fixed sample; ignores your requirement | Usually the strongest | Often good on structured work, weaker on judgment |
| What does a run cost? | Nothing | You pay per token | Nothing per run; your hardware does the work |
| Where does your text go? | Nowhere | To the provider's servers | Stays on your machine |
| How fast is it? | Instant | Seconds | Depends on your machine |

And a fifth question that tables usually forget: **do you get the same answer twice?** The mock, always. A real model, usually something close, but not always. Why? Let's stop here for a moment, because this surprises almost everyone the first time.

### Why the same question gets different answers

**In one sentence:** a model does not look up an answer; it writes one, word by word, choosing each next word from several good options, so two runs can take different paths.

**An everyday example.** Ask a colleague to explain the login lockout rule on Monday, and again on Friday. Both times the explanation is right, but the words are not the same, the order changes, and maybe on Friday they forget one detail. Nobody thinks your colleague is broken. That is how people explain things. A model explains things in a similar way.

**How it works.** Remember Chapter 2: a model writes its answer one token at a time. For each next token it has a list of candidates, each with a probability. "The requirement does not say..." could continue with *"how fast"*, *"what response time"* or *"which target"*, all reasonable. Four things decide which path a run takes:

1. **Temperature.** With a higher temperature, the model picks less likely words more often; with a low one, it sticks to the most likely. GenQA Studio keeps it low, but low is not zero, so small choices still happen.
2. **One different word changes the rest.** The answer is built on itself: every new word depends on the words before it. If run 2 picks a different word in the first line, everything after it is written from a slightly different starting point. Like taking a different exit on the highway: same city, different road.
3. **Even "zero" is not a promise.** At the lowest temperature, the provider's computers still do millions of calculations in slightly different order, depending on how busy they are. Tiny rounding differences can tip a close choice the other way. Rare, but real.
4. **The model behind the name can change.** Some providers improve the model behind the same name from time to time. Same name, same prompt, a different answer next month. Many providers let you choose a fixed, dated version; when you can, use it for your exam.

And one more, on our side: **the question itself changes more often than we think.** A longer context file, a requirement with one sentence edited, the work of the agents before in a different order. For the model, that is a new question.

**What this means for a tester.** Different words are fine; **different facts** are not. Look at three runs of the Static Tester on the same requirement:

- Run 1: *"No response-time target is given."*
- Run 2: *"The requirement does not define how fast login must be."*
- Run 3: the finding is missing.

Runs 1 and 2 say the same thing with other words: that is consistent. Run 3 lost a finding: that is the problem we test for. So we compare **findings, not sentences**, against the answer key (your oracle from Chapter 10), and we run more than once. It is the same idea behind the checks in code from Chapter 2: what must never vary, code verifies; what may vary, a person judges.

**With AI.** Remember your colleague on Monday and Friday. You would not judge them on one explanation, and you should not judge a model on one run. Three runs, same requirement, cache off: if the facts hold, you can trust it more. If they move, you just learned something important before your team did. And in Chapter 14, when the product itself uses AI, you will use this same habit to test it.

### Privacy first: it decides before quality

**In one sentence:** before you ask "which model is best?", ask "what am I allowed to send?".

**An everyday example.** You would not read a confidential contract out loud in a coffee shop, even if the coffee is excellent. The quality of the coffee is not the point.

**How it works.** Three checks, in this order:

1. **Your company's AI policy.** Many companies say which tools are approved and what may be sent to them. Your security or legal team decides this, not you, and not me. If there is no policy, ask before you paste.
2. **What is in your text.** A requirement can be confidential: a feature that is not public yet, a client's name, a contract rule. A test can carry data. Look at what you are about to send.
3. **Never real people's data.** No customer emails, no production logs with personal data, no passwords, no keys. Use invented test data, the same rule as Chapter 9.

If the answer to the first check is "nothing leaves the company", the choice is already made: a local model, or a cloud service your company approved. Quality comes second.

**With AI.** Remember the coffee shop. A model is a great listener, and that is exactly the problem: it reads everything you send. The private workspace per project from Chapter 12 helps, the context file helps, but the question "may I send this?" is always yours.

### Cost: do the math once

**In one sentence:** the cost of a run is the tokens in times the price of a token in, plus the tokens out times the price of a token out.

**An everyday example.** The taxi again: the fare is the distance times the price per kilometer, plus the waiting time. Easy to estimate before you get in.

Let's do it with real numbers from our crew. The whole crew on the login requirement used about 5,700 tokens in and 2,850 tokens out (the mock's estimate, printed on the last line when you run the whole crew from the terminal). Now let's imagine a provider that charges $2 per million tokens in and $10 per million tokens out. These prices are invented to keep the math easy; real prices change often, so check your provider's page.

```text
in:   5,732 tokens x $2  / 1,000,000 = $0.011
out:  2,850 tokens x $10 / 1,000,000 = $0.029
                                total ~ $0.04
```

Four cents for the whole crew. Not bad, right? Now, what makes that number grow?

- **Retries.** When the format fails, the agent sends everything again (Chapter 2). Two retries can triple a stage.
- **Size.** A long requirement, a long context file and the work of the agents before all travel in every prompt.
- **Re-running everything.** Running the whole crew again to fix one stage pays for eight stages.
- **People times runs.** Four cents, twenty runs a day, a team of ten, every working day. Do the math for your team.

And the cost nobody puts in the table: **your time at the gates**. A cheap model that invents twice as much costs you twice the review. So the cheapest model is not always the one with the lowest price. It is the one whose drafts you can trust after one careful read.

### The cost controls you already have

GenQA Studio has three controls, and you have met them all:

- **The cache.** The same question to the same model is answered from memory, at no cost. Re-running a module you already ran is free, and the run card says `cached · 0 tokens`.
- **A model per agent.** Not every agent needs the strongest model.
- **Gates.** With *Step by step*, a rejection stops the crew. Every stage you do not run is a stage you do not pay for. Chapter 12's first gate is also the cheapest one in money.

**A model per agent, in one sentence:** give each agent the cheapest model that does its job well.

*An everyday example:* a hospital does not send the senior surgeon to take your temperature. It also does not send the student to operate.

Which agents need judgment? Look back at the book. The invented sentence was born in the **Requirements Analyst**, the **Static Tester** missed it, the **Peer Reviewer** approved it, and the **Bug Reporter** built a report on invented text. Those are the agents where a weak model hurts most. Agents that fill a structure from approved inputs may do well with a cheaper model. *May.* Do not assume it; test it. That is the next section.

### Testing the model: build a small exam

**In one sentence:** to choose a model, give every candidate the same exam and grade them with the same rubric.

**An everyday example.** A driving test: same route, same examiner, same checklist, for every candidate. Nobody gets their license because they drive a nicer car.

**How it works.**

1. **Pick three to five requirements you know well.** One clean, one vague, one with a contradiction, like the 8-hour session rule from Chapter 5. Use your own, not the login example; the mock was built on that one.
2. **Write the answer key.** For each requirement, list the findings a good reviewer must find, and the things nobody should invent. This is your **oracle** (Chapter 10).
3. **Turn the cache off and run each candidate three times.** One run tells you nothing about consistency.
4. **Fill a scorecard** for every run.
5. **Choose the cheapest model that passes your bar**, agent by agent.

Here is the scorecard:

| What to count | Why it matters | A good sign |
|---|---|---|
| Findings from the answer key | Did it see what matters? | Most of them, every run |
| Inventions | The invented sentence, again | Zero, or flagged as questions |
| Format retries | Cost, time, reliability | Rare |
| Tokens and time | What a run really costs | Fits your budget |
| Same result three times? | Can you trust one run? | Same findings, different words |

{width: "85%"}
![Choose the cheapest model that passes your bar, not the strongest one. The candidates are illustrative.](images/ch13-cheapest-that-passes.png)

**With AI.** Remember the driving test. When you have many runs to grade, you can ask a strong model to grade them against your answer key; people call this a model **as a judge**. It saves time, but the judge is also a model, with the same weaknesses. Grade a few runs yourself and compare. If you and the judge disagree, trust the examiner you can ask questions to: you.

## The agent does it

Let's run the same module with three engines and fill a comparison card. We will use the terminal from Chapter 12, because its first line tells us exactly which engine ran.

### 1. The baseline: the mock

```text
npm run pipeline -- login.md --stop-after static-tester
```

```text
Provider: mock

▶ Requirements Analyst... done in 2 ms
▶ Static Tester... done in 0 ms

Pipeline completed. Artifacts in out
Tokens: 646 in → 689 out
```

Two agents, about 650 tokens in and 690 out, instant, and the same every time. That is our baseline for the flow.

### 2. A cloud model and a local model

Now the same command with a real engine. Three settings, in `.env.local` or in front of the command:

```text
GENQA_PROVIDER=<provider> \
GENQA_MODEL=<model name> \
GENQA_CACHE=off \
npm run pipeline -- my-requirement.md \
  --stop-after static-tester
```

- `GENQA_PROVIDER` chooses the engine: a cloud provider or a local runner. Appendix A lists the ones GenQA Studio supports and the key each one needs.
- `GENQA_MODEL` chooses the model inside that provider.
- `GENQA_CACHE=off` makes every run really ask the model. Without it, your second run would come from memory, and look free and instant.

The first line confirms what ran:

```text
Provider: <provider> · model: <model name> · cache: off
```

Run each engine three times, on each requirement of your exam, and fill a card like this one. The first two rows are real: the mock, and my own run with a small local model on the login requirement. The last rows are yours. Write them in your notebook, not in the book, so you can compare your numbers with mine and run the exam again when a new model appears.

| Engine | Tokens in → out | Format retries | Same result 3 times? |
|---|---|---|---|
| Mock | 646 → 689 | 0 | Always |
| Local, small model (mine) | ~1,200 → ~1,300 | 0 | No |
| Cloud: your model | ________ | ____ | ____ |
| Local: your model | ________ | ____ | ____ |

Then put the findings of each run next to your answer key, and count findings and inventions. That part has no command. It is your job, and the most important column.

I ran this exam myself, on my own laptop, a MacBook Air with 24 GB of memory, with a small local model built for code (about seven billion parameters). Each run took between one and one and a half minutes, about 1,200 tokens in and 1,300 out, and cost nothing. Then I read the three reports. The model never flagged "fast" or "user-friendly" on its own; code did. Two runs gave me stories with a single acceptance criterion, and again it was code, not the model, that warned me. Two runs invented a "2 seconds" target that the requirement never mentions. Two suggested telling users that an email is not registered, exactly the leak we discussed as R-03 in Chapter 11. One even proposed changing the lockout rule, a decision that belongs to the business, not to a reviewer. And no two runs found the same things. Was it useless? No. It was free, it stayed on my machine, and the code checks caught what the model missed. But I would not let it review a requirement without a person at the gate.

### 3. A model per agent

When your exam says an agent does well with a cheaper model, give it one:

```text
GENQA_PROVIDER=<provider>
GENQA_MODEL=<strong model>
GENQA_MODEL_TEST_PLANNER=<cheaper model>
GENQA_MODEL_TEST_DESIGNER=<cheaper model>
```

The pattern is `GENQA_MODEL_` plus the agent's id in capital letters, with `_` instead of `-`. Every agent without its own line uses `GENQA_MODEL`. All of them use the same provider. The planner and designer here are only an example: your exam decides, not this page.

## Judge the agent

This time the agent is not the crew; it is a comparison. A teammate ran one and sent you these six conclusions. For each one, decide: *accept*, *rewrite* or *reject*, and say why. Try before you read the discussion.

1. "Model B found 14 issues in the requirement and Model A only 6. B is better."
2. "The second run of Model A was instant and cost 0 tokens. It is fast and free!"
3. "We ran each model once, on the login requirement from the book."
4. "The local model failed the format twice before it passed, but the final findings were fine, so it is as good as the cloud one."
5. "To make the test realistic, we pasted last month's production logs, customer emails included."
6. "Model C was the best in our exam, so we will use it for every agent."

**Discussion.**

1. **Reject.** More is not better. Check the 14 against the answer key: how many are real, how many are the same finding with other words (Chapter 1, *non-redundant*), and how many are inventions (*traceable*)? Six real findings beat fourteen with four inventions.
2. **Reject.** That was the cache: the run card said `cached · 0 tokens`. The model did not answer at all. Compare with `GENQA_CACHE=off`.
3. **Rewrite.** One run says nothing about consistency, and the login requirement is the one the mock was built on. Run three times, on your own requirements.
4. **Rewrite.** The final findings may be fine, and the checks did their job (Chapter 2). But two retries cost time on every run and tokens on a cloud model. Report them in the scorecard; they are part of the result.
5. **Reject, and stop the exam.** Real customer data never goes into a prompt, whatever the model. Use invented data, and tell your team what happened.
6. **Rewrite.** The best model for the hardest agent is not automatically the right one for all of them. Use the exam to find the cheapest model that passes for each agent; keep the strong one where judgment matters.

T> Keep your exam. Every time a new model appears, run the exam before you switch. Twenty minutes of testing beats a month of reading rankings.

## Under the hood (optional)

The cost controls live in `packages/core/src/llm/efficient.ts`, and agents never know they exist. That is the point: you change the engine, not the crew.

The **model router** gives each agent its own model, if you set one. Here it is, simplified:

```ts
export class ModelRouter implements LLMProvider {
  constructor(
    private readonly inner: LLMProvider,
    private readonly models: Record<string, string>,
  ) {}
  complete(req: CompletionRequest) {
    // the agent's own model, if you set one
    const model = req.model ?? this.models[req.agentId];
    return this.inner.complete(
      model ? { ...req, model } : req,
    );
  }
}
```

The **cache** builds a key from everything that changes the answer: the provider, the model, the instructions, the prompt, the format and the temperature. Change any of them and it is a new question, so the model is asked again. Simplified:

```ts
const key = hash([provider, model, system,
  prompt, format, temperature].join("|"));
const hit = store.get(key);
if (hit) return { ...hit, usage: zero, cached: true };
```

Both wrap any provider. That is why the mock is never cached (its answers are already free) and why `GENQA_CACHE=off` turns the cache off without touching anything else.

## Summary

- There is no best model, only the right one for a job, a budget and a set of rules. **Choosing a model is testing.**
- **Tokens** are how models read and how cloud providers charge. **Cloud** models are usually stronger and paid per token; **local** models are free per run and private, but depend on your machine. The **context window** is the size of the desk.
- The same question can get **different answers**: the model writes word by word, one different word changes the rest, even the lowest temperature is not a promise, and the model behind a name can change. Compare **findings, not sentences**, and run more than once.
- Answer the **privacy** question first. Never real customer data, never secrets, and follow your company's policy.
- **Do the cost math once:** tokens in times price in, plus tokens out times price out. Retries, size, re-runs and people make it grow. The biggest cost is your review time.
- Use the **cost controls**: the cache, a model per agent, and gates that stop the crew early.
- Build a small **exam**: three to five requirements, an answer key, cache off, three runs each, one scorecard. Choose the **cheapest model that passes your bar**, agent by agent.

In the last chapter, let's step back from the crew and look at you. What does a tester need to keep, what should a tester grow, and where can all of this take us?
