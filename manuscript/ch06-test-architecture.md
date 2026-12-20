# Test Architecture and the Test Pyramid

<!-- STATUS: first draft (2026-12-19). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. -->

Have you ever inherited a test suite that took two hours to run, failed every other night for no clear reason, and that nobody trusted anymore? Every test went through the browser. Login, then click, then check, for every small rule. When it broke, the team re-ran it until it was green, and moved on.

That suite was not badly written. It was badly *placed*. Each check lived in the most expensive layer it could, so the whole suite became slow and fragile. That is a test architecture problem, and it is one of the most common problems I see in teams that start automating.

In Part 2 we decided *what* to test. Part 3 starts with *where*. In this chapter, let's design the test architecture for our login by hand, draw its test pyramid, and then see what the Test Architect proposes, including one detail that comes straight from a decision we did not make.

## What you will learn

By the end of this chapter you will be able to:

- explain the test pyramid and why its shape matters;
- name the common test layers and what each one is good at catching;
- place each check at the **lowest layer that can catch the defect**;
- describe the main automation patterns in plain words: Page Object, fixtures, test data builders and API seeding;
- outline a test data strategy, environments and CI stages;
- judge an AI-proposed architecture, and trace an error back to where it was born.

## The fundamental, done by a human

### The layers

Think of your application as a building. You can test a single brick, a wall, the plumbing between floors, or walk through the whole building as a visitor. Each view catches different problems at a different cost.

| Layer | What it tests | Speed | Example in our login |
|---|---|---|---|
| **Unit** | One small piece of logic, alone | Milliseconds | The lock counter reaches 5 and locks |
| **Component** | A piece of the UI or a service, isolated | Fast | The login form shows an error state |
| **API** | The system through its interface, without a browser | Fast | Wrong password returns an error status |
| **Contract** | That two services agree on their messages | Fast | The login response has the fields the front end expects |
| **End-to-end (e2e)** | A real user journey in a real browser | Slow | A user logs in and sees their account |
| **Visual** | That screens look right | Medium | The login page did not change by accident |
| **Performance** | Speed and capacity under load | Slow | "Fast", once we have a number |
| **Security** | Resistance to attacks | Varies | Guessing passwords is blocked |

Do not memorize the table. Remember the idea: each layer is a different lens, at a different price.

### The pyramid

The **test pyramid** says: put most of your tests at the bottom, where they are fast, stable and cheap, and only a few at the top, where they are slow and fragile but closest to the user.

{width: "80%"}
![The test pyramid for our login: most checks at the bottom, a few critical journeys at the top.](images/ch06-test-pyramid.png)

The rule that makes the pyramid work fits in one sentence:

> **Test each behavior at the lowest layer that can catch the defect.**

The lock counter is pure logic. A unit test can check the 4th, 5th and 6th attempt in milliseconds, a thousand times a day. Testing the same rule through the browser means typing a password five times per test, waiting for pages, and hoping nothing else breaks in the middle. Same defect, a hundred times the cost.

The upside-down version, many e2e tests and few unit tests, has a name in our industry: the **ice-cream cone**. It is the suite from the opening of this chapter.

T> Some teams draw other shapes, like a trophy with a bigger middle of integration tests. The shape can change with the product. The rule above does not.

### Where each login check lives

Let's apply the rule to our stories and risks from Chapter 4:

| Check | Lowest layer that can catch it | Why |
|---|---|---|
| 5th failed attempt locks the account | Unit | Pure counting logic |
| Lock lasts exactly 15 minutes | Unit | Time logic; we can fake the clock |
| Wrong password returns an error | API | No browser needed to see the response |
| A locked account cannot log in | API | Same, faster and more stable than the UI |
| "Remember me" session lasts 30 days | API (cookie lifetime) | We check the cookie, not wait 30 days |
| A user logs in and sees their account | E2E | Only a browser proves the full journey |
| A locked user sees the lock message | E2E | What the user sees is the point |
| Password guessing is blocked | Security | Needs attack-style probes |
| Login is "fast" | Performance | After the product owner gives a number |

Two e2e tests for the whole feature. Everything else lives lower. That is a healthy pyramid.

### Patterns, in plain words

When you automate, a few **patterns** keep the suite readable for years. You will see them in Chapter 9; here are the ideas:

- **Page Object**: one file per screen that knows where its buttons and fields are. Tests say *"log in as this user"*, not *"click the third button"*. When the screen changes, you fix one file, not fifty tests.
- **Fixtures**: ready-made setup that every test can ask for, like a logged-in user or a clean browser. Tests stay short and focused.
- **Test data builders**: small helpers that create valid test data with unique values, so tests never fight over the same user.
- **API seeding**: create the data a test needs through the API, not by clicking through the UI. Faster, and it does not fail because some other screen changed.

### Data, environments and CI

Three more decisions complete the architecture:

- **Test data strategy.** Where does each test get its user from? The healthy answer: every test creates its own, with a unique email, and cleans up after itself. Shared accounts are the number one cause of tests that pass alone and fail together.
- **Environments.** Where do the tests run? Typically on the developer's machine, in a shared staging environment, and a very small, read-only smoke set in production.
- **CI stages.** In what order does the pipeline run them? **Fastest first.** Lint and unit tests in seconds, API tests next, a few e2e tests on every pull request, and the full suite at night. If a cheap check fails, nobody waits for the expensive ones.

**Exercise 6.1 (paper).** Take the coupon requirement and place each of these checks at its lowest layer: *a 50% coupon on a 100 MXN order gives 50 MXN*; *an expired coupon is rejected*; *the discount never makes the total negative*; *the customer sees the discount on the checkout page*; *a coupon cannot be applied twice to the same order*. How many e2e tests did you end up with?

## The agent does it

Open GenQA Studio and click the **Test Architect** module. Notice the **Tech stack** field on the Studio page; on the module page, the agent builds on the Requirements Analyst's work. Click **Run Test Architect**.

{width: "90%"}
![The Test Architect's result: the layers with their share of the suite, the tools and the patterns.](images/ch06-module.png)

The result card proposes:

| Layer | Share | Purpose |
|---|---|---|
| Unit | 45% | Lockout counter, email validation and session expiry rules |
| API | 30% | POST /auth/login status codes, lockout and cookie flags |
| E2E | 20% | Critical user journeys in the browser |
| Security | 5% | Brute force and user enumeration probes |

Below it come the **patterns** (Page Object Model, fixtures, API seeding, test data builders with unique emails), a **test data** strategy, three **environments** (local, staging nightly, production smoke read-only), the **CI stages** fastest first, and a **folder structure**.

It looks very close to what we did by hand. Now look at its four checks:

- **Shares add up to 100%** (error). 45 + 30 + 20 + 5 = 100. ✔
- **E2E at or below 30%** (warning). 20%. ✔
- **Unit, component and API at 50% or more** (warning). 75%. ✔
- **Playwright is part of the tooling** (error). ✔

All green. A real pyramid, the right patterns, a sensible data strategy. Ready to approve?

## Read the agent (short code)

Here is how code checks the shape of the pyramid. Simplified from `test-architect.ts`:

```typescript
const total = sum(layers);                         // all shares
const e2e = sum(layers named "e2e");
const base = sum(layers named "unit", "component" or "api");

check("shares-add-up", total === 100);                 // error
check("pyramid-e2e",   e2e <= 30,   "warning");
check("pyramid-base",  base >= 50,  "warning");
```

(I wrote `sum(...)` in plain words; the real file uses a couple of lines of TypeScript for each one.)

Read it as your team's policy, written down: *the numbers must add up, the top must stay small, the base must stay big*. The 30% and 50% are not laws of nature. They are a reasonable default, and a team can change them in one line. What matters is that the policy is checked on every run, so nobody has to remember it.

## Judge the agent

Go back to the Test Architect's table and read every **purpose** with the traceability lens from Chapter 1. Then answer:

1. Find one item that comes from a decision nobody made.
2. Find one item that names something that may not exist.
3. What is missing, given our open questions?
4. Read the test data strategy with the contradiction lens from Chapter 5. Anything?
5. Approve or reject?

**Discussion.**

1. **"Email validation"** in the unit layer. Where did that come from? Not from the requirement. It came from the business rule the Requirements Analyst **invented** in Chapter 4: *"Email must be a valid address format."* If you approved that analysis without fixing it, the invention became an architecture decision, and in the next chapters it will become test cases and code. This is how errors travel through a crew: every agent trusts the work it received. **That is exactly why the gate exists after every stage.** Fixing it in Chapter 4 cost one line; fixing it after the code exists costs much more. Sound familiar? It is principle 3 again, now inside the pipeline.
2. **"POST /auth/login"**. A very likely name for a login endpoint, and maybe the real one. But nobody told the agent. An architecture that names endpoints, tables or screens that nobody confirmed is a guess dressed as a decision. Mark it as an assumption to verify with the developers.
3. **Performance is missing.** We have an open question about "fast". Until the product owner answers, there is no performance layer, and that is acceptable, as long as the architecture says so. A good addition: *"Performance: pending a response-time target (open question)."*
4. **A small contradiction.** The test data strategy says *"no shared mutable accounts"*, and in the same sentence it proposes *"a dedicated locked@example.com user"* that is reset by an API call. A single locked user shared by every test that needs one is exactly a shared mutable account. Two lock tests running in parallel will step on each other. Better: every lock test creates its own user and locks it. The four lenses work on any document, including an agent's.
5. **Approve with changes.** The structure is excellent: the pyramid, the patterns, the data strategy and the CI order are what a senior architect would propose. Remove "email validation" (or confirm it with the product owner), mark the endpoint as an assumption, add the pending performance layer, fix the locked user, and approve.

W> Agents trust the work they receive, exactly as written. An invented detail approved at one gate becomes a "fact" for every agent after it. The earlier you catch it, the cheaper it is.

## Under the hood (optional)

The Test Architect lives in `packages/core/src/agents/test-architect.ts`, under 100 lines. Two parts are worth a look:

- **The list of allowed layers** at the top: unit, component, api, contract, e2e, visual, performance, security. If the model answers with a layer that is not on the list, validation rejects it and the agent gets its second try (Chapter 2).
- **The instructions** fix two decisions for the whole book: the pyramid as the default shape, and Playwright with TypeScript for UI automation. Your team may choose differently; you would change the instructions, not the code around them.

On the Studio page, the **Tech stack** field travels to this agent as context. Try it with a real model in Chapter 13: the proposed tools change with the stack, and the pyramid rule does not.

## Summary

- A **test architecture** decides where each kind of test lives, which tools and patterns it uses, where it runs and in which order.
- The **test pyramid**: many fast tests at the bottom, few slow tests at the top. The rule: **test each behavior at the lowest layer that can catch the defect**. The upside-down version is the **ice-cream cone**.
- **Patterns** keep suites alive for years: Page Object, fixtures, test data builders, API seeding.
- **Test data**: every test creates its own. **CI**: fastest first.
- Code checks the **shape** of the pyramid on every run. It cannot check where each idea came from.
- Errors **travel**: an invented rule approved in Chapter 4 became an architecture decision here. Every gate is a chance to stop it.

In the next chapter, let's decide what to test first, and how much, with the risks we mapped in Chapter 4. We will write a risk-based test plan, with entry and exit criteria, and see how the Test Planner orders the work.
