# Automation Fundamentals with Playwright

<!-- STATUS: first draft (2026-12-20). Voice: style/voice-guide.md. Agent output: mock fixture for login.md. First chapter where code is the topic. -->

Have you ever spent a whole afternoon automating one test? Finding the right selector, fighting a button that was not ready, rewriting the same login steps for the tenth time. For years, *writing* the automation was the hard part, and the bottleneck of every testing team.

That changed. Today an AI agent writes the first version of a Playwright suite in seconds: Page Objects, fixtures, one test per case, all neatly organized. You will see it in this chapter. So the hard part moved. It is no longer writing the test. It is **reading it and deciding whether it really tests what it claims**. A suite that took a week to write by hand can now be produced before your coffee gets cold, and it can be wrong just as fast.

Let's be clear about what AI changes in automation and what it does not:

| What AI makes easier | What still needs you |
|---|---|
| Writing the first version of the code | Knowing if the assertions prove anything |
| Following patterns: Page Objects, fixtures, naming | Knowing if the expected texts and URLs are real |
| Explaining code you do not understand, line by line | Spotting flakiness: timing, shared data, order |
| Updating locators when the screen changes | Deciding if a "fixed" test is hiding a real bug |

This is the first chapter where code is the main topic. If you have never written test code, relax: you do not need to write it from scratch. You need to read it, the way you read a test case, and ask good questions. That is what we will practise.

Our tests use **Playwright**, a framework for testing web applications through a real browser, with **TypeScript**. The ideas apply to any tool: locators, waiting, assertions, independence and readability have been the heart of UI automation for many years, and they will outlive any framework, and any AI.

## What you will learn

By the end of this chapter you will be able to:

- explain what an AI automation agent does well, and where it usually fails: invented texts, shared data, weak assertions;
- decide what is worth automating and what should stay manual;
- read a Playwright test and name its parts: locator, action and assertion;
- explain why **user-facing locators** and **auto-waiting** make tests stable, and why "sleeps" make them fragile;
- recognize Page Objects and fixtures in real code;
- keep tests **independent**, and keep secrets out of the code;
- use AI to **explain** test code you do not understand, and check that the explanation matches the code;
- understand "self-healing" tests, and why a test that fixes itself can hide a real bug;
- read AI-generated test code with a five-question method, and find what it gets wrong.

## The fundamental, done by a human

### What to automate

Automate a test when it is **stable** (the behavior will not change every week), **repeatable** (same steps, same result), and **valuable** (it protects something that matters, and it will run many times). Our P1 cases from Chapter 7 are the first candidates.

Leave a test manual, at least for now, when it needs human eyes (*does this look right?*), when the feature is still changing every day, or when automating it costs more than running it by hand a few times. Remember the Test Designer's `automate` flag from Chapter 8: TC-04, the browser restart, stayed manual. That was a good decision.

### The anatomy of a test

Every automated UI test, in any tool, does the same three things: find something on the page, do something with it, and check the result.

{width: "90%"}
![The anatomy of a Playwright test: locators find elements, actions use them, assertions check the result.](images/ch09-anatomy-of-a-test.png)

Here is a small, complete test, written by hand, for the first rule of our lock. Read it slowly; the comments explain each line.

```typescript
import { test, expect } from "@playwright/test";

test("TC-02 wrong password shows an error", async ({ page }) => {
  await page.goto("/login");                                   // go to the page
  await page.getByLabel("Email").fill("ana@example.com");      // locator + action
  await page.getByLabel("Password").fill("wrong-password");    // locator + action
  await page.getByRole("button", { name: "Log in" }).click();  // locator + action
  await expect(page.getByRole("alert")).toBeVisible();         // assertion
});
```

Five steps, and you can read them out loud: *go to the login page, type the email, type a wrong password, click "Log in", expect an alert to be visible.* Good test code reads like the test case it came from.

### Locators: find things the way a user does

A **locator** tells the test how to find an element. There are two families:

- **User-facing locators** find elements the way a person does: by their role and name (*the button called "Log in"*), by their label (*the field labeled "Email"*), by their text. In Playwright: `getByRole`, `getByLabel`, `getByText`, and `getByTestId` when the team adds test IDs on purpose.
- **Structural locators** find elements by how the page is built: a CSS path like `div > form > div:nth-child(3) > button`, or an XPath. They break whenever a designer moves a box.

Prefer the first family, always. A nice side effect: if a test cannot find the "Email" field by its label, a screen reader cannot either. User-facing locators quietly test accessibility for free.

### Waiting: never sleep

Web pages are not instant. Requests take time, buttons appear later, messages fade in. Old automation dealt with this by **sleeping**: wait 3 seconds, then click. It is the most common cause of slow and flaky suites. Too short, and the test fails on a slow day. Too long, and the suite takes forever.

Playwright does two things instead:

- **Auto-waiting**: before an action like `click()`, it waits until the element is visible, enabled and stable.
- **Web-first assertions**: `await expect(...).toBeVisible()` keeps checking until the condition is true or a timeout passes.

So the rule is simple: **no sleeps, ever.** If a test needs to wait for something, it should wait for *that thing*: a message, a URL, a response. Not for a number of seconds.

There is one trap, and it will be important in a minute. Auto-waiting waits for the element to be ready for the *action*. It does not wait for the *server* to finish what the previous click started.

### Page Objects and fixtures, in real code

In Chapter 6 we met the **Page Object**: one class per screen that knows where its fields are. Here is the idea in code, simplified:

```typescript
export class LoginPage {
  constructor(readonly page: Page) {}
  email    = () => this.page.getByLabel("Email");
  password = () => this.page.getByLabel("Password");
  submit   = () => this.page.getByRole("button", { name: "Log in" });

  async login(email: string, password: string) {
    await this.email().fill(email);
    await this.password().fill(password);
    await this.submit().click();
  }
}
```

Now a test can say `await loginPage.login(user, password)`, and if the button is renamed, you change one line in one file. A **fixture** is the piece that hands a ready `loginPage` to every test that asks for it, so tests do not repeat setup.

### Independent tests and safe secrets

Two habits separate suites that last from suites that rot:

- **Every test stands alone.** It creates the data it needs, ideally through the API (Chapter 6), and does not depend on another test running first. Tests that share a user, or rely on order, pass alone and fail together.
- **No secrets in the code.** Real passwords and keys come from **environment variables**, settings that live outside the code, like `process.env.TEST_USER_PASSWORD`. Code is shared, copied and pasted into tickets; secrets must not travel with it.

### Let AI explain the code to you

If you come from manual testing, here is one of the best uses of AI you will find: **ask it to explain code you do not understand.** Paste a test and ask, *"explain this line by line, in simple words, as if I were new to programming."* In seconds you get a patient tutor that never gets tired of your questions.

One rule: **check the explanation against the code.** A model can explain what the code *should* do instead of what it *does*. If it says *"this test checks that the account is locked"*, find the exact line that checks it. If you cannot find it, the explanation is describing a wish, not the code. That habit alone will make you a better reviewer than many people who write code every day.

### Tests that fix themselves

Some tools, many of them with AI, offer **self-healing tests**: when a locator stops working because the screen changed, the tool finds the element another way and updates the test automatically. The button was called "Log in", now it is called "Sign in"; the test heals and stays green.

That sounds perfect, and sometimes it is: it saves hours of maintenance after a harmless redesign. But think like a tester for a second. What if the rename was **not** intended? What if the button now says "Sign up", and users are creating new accounts when they wanted to log in? The test healed itself around a real bug and reported green.

The rule is simple: **a healed test is a change that a person must review**, like any other change to the code. Healing can propose; you decide. Sound familiar?

### Five questions to read any test

When you read test code, especially code you did not write, ask these five questions in order:

1. **What does it claim to test?** Read the title and find the test case.
2. **Does every step match the case?** Same data, same actions, same order.
3. **Would it fail if the feature broke?** Look at the assertions. This is the most important question; Chapter 10 is built around it.
4. **Could it fail when the feature works?** Timing, shared data, order, environment: the sources of flakiness.
5. **Can somebody else maintain it?** Clear names, Page Objects, no magic values, no secrets.

**Exercise 9.1 (paper).** Read the hand-written TC-02 above with the five questions. One of them reveals a weakness. Which one? Hint: an alert is visible. Which alert, and what does it say?

## The agent does it

Open GenQA Studio and click the **Automation Engineer** module. It builds on the architecture and the test cases. Click **Run Automation Engineer**.

{width: "90%"}
![The Automation Engineer's result: the generated files, the automated case IDs, notes for a human, and the code checks.](images/ch09-module.png)

It generates three files, following the architecture from Chapter 6:

- `pages/login.page.ts`: the Page Object, with user-facing locators for email, password, "Remember me", the "Log in" button and the alert.
- `fixtures/test.ts`: a fixture that gives every test a ready `loginPage`.
- `tests/login.spec.ts`: one test per automated case, **TC-01, TC-02, TC-03 and TC-05**, each with its ID in the title.

It also leaves **notes for a human**: *"TC-03 needs an API hook to reset locked@example.com before each run"* and *"TC-04 stays manual: it needs a real browser restart."* An agent that says what it could not finish is an agent you can work with.

Here is the generated TC-03:

```typescript
test("TC-03 fifth failed attempt locks the account", async ({ loginPage }) => {
  await loginPage.goto();
  for (let attempt = 1; attempt <= 5; attempt++) {
    await loginPage.login("locked@example.com", "wrong-password");
  }
  await expect(loginPage.error).toContainText("locked for 15 minutes");
});
```

And the code checks, all green: every automatable case is covered, every case ID appears in a test title, files stay inside the project, and, for each file, no hard waits, no `test.only` left behind, no XPath, no hard-coded secrets, assertions present and user-facing locators used.

## Read the agent (short code)

Those last checks come from a small **linter**: code that reads code and looks for known bad habits. Simplified from `automation-engineer.ts`:

```typescript
check("no-hard-waits",    !/waitForTimeout\(|setTimeout\(/.test(code));
check("no-only",          !/test\.only\(/.test(code));
check("no-xpath",         !/xpath=/.test(code),        "warning");
check("no-secrets",       !/password\s*[:=]\s*"[^"]{12,}"/i.test(code));
check("has-assertions",    /expect\(/.test(code));
check("user-facing",       /getBy(Role|Label|Text|TestId)\(/.test(code), "warning");
```

Each line is a rule from this chapter, written so a machine can check it every time: *no sleeps, no forgotten `test.only` that silently skips the rest of the suite, no XPath, no secrets, at least one assertion, user-facing locators.*

Now the honest part. Look at the `has-assertions` rule: it passes if the word `expect(` appears anywhere. It cannot tell a strong assertion from a weak one. Code can check the *habits*; it cannot check the *meaning*. That is your job, and the next section shows why.

## Sidebar: the same test with Screenplay

In Chapter 6 we met the **Screenplay** pattern: tests as stories of actors, tasks and questions. GenQA Studio generates Page Objects, but here is how TC-03 could read in Screenplay style. The exact syntax depends on the library a team uses; this is the shape:

```typescript
const ana = Actor.named("Ana").whoCan(BrowseTheWeb.with(page));

await ana.attemptsTo(
  FailToLogIn.times(5),
);
await ana.attemptsTo(
  Ensure.that(TheLoginMessage.text(), includes("locked")),
);
```

Read it out loud: *Ana, who can browse the web, attempts to fail to log in five times, then ensures the login message says "locked".* No buttons, no fields; those live inside the `FailToLogIn` task. If tomorrow we move this check to the API level, as the honeycomb suggests, we give Ana the ability to call the API instead, and the story stays the same.

Same test, two organizations. For a beginner and a small suite, the Page Object version is easier. For a large suite that mixes API and UI, Screenplay pays back its extra structure. Choose once, as a team, and stay consistent.

## Judge the agent

Use the five questions on the generated spec. Take your time; this is real code you could be asked to approve tomorrow.

1. TC-03: question 4. Could it fail when the feature works?
2. TC-03: where does `locked@example.com` come from, and what happens when two runs use it?
3. TC-05: questions 1 and 3. What does it claim, and does the assertion prove it?
4. TC-01 and TC-02: which expected values were never specified?
5. TC-01 reads the password from `process.env`. What happens if the variable is not set?
6. Approve?

**Discussion.**

1. **TC-03 can be flaky.** Look at the loop: login, login, login, five times in a row. Each `login()` fills the fields and clicks, and auto-waiting makes sure the button is clickable. But nothing waits for the *server* to answer each attempt before the next one starts. On a fast machine the five requests may arrive one by one; on a slow staging server, two may overlap, or a click may land while the page is still processing the previous one. The test passes on Monday and fails on Tuesday, and nobody changed anything. The fix is to wait for each answer before the next attempt (for example, wait for the login response), or better, as the honeycomb in Chapter 6 suggested, move this check to the **API level**, where five requests are five clear calls.
2. **The shared locked user from Chapter 6 is back.** The test uses one fixed account, and the agent's own note admits it must be reset before each run. Run two pipelines in parallel, or retry a failed run, and the account starts with attempts already counted. Each run should create its own user. A problem we spotted in the architecture is now a problem in the code: same lesson as the invented rule, different symptom.
3. **TC-05 is the invention, now executable.** It claims that an invalid email is *"rejected before submit"*, and the test case even says *"no request is sent"*. The assertion only checks that the text *"Enter a valid email"* is visible. It does not check that no request was sent. So the code proves less than the case claims, and the case itself tests a rule nobody asked for (Chapters 4 to 8). Delete it, or send the rule to the product owner first.
4. **Invented expected values, now hard-coded.** The `/dashboard` URL and the "Dashboard" heading in TC-01, the text *"Email or password is incorrect"* in TC-02, *"locked for 15 minutes"* in TC-03. When the real application says something slightly different, these tests fail, and someone files a bug against a product that is fine. Confirm the texts with the design, or use the design's real copy.
5. **A silent fallback.** `process.env.TEST_USER_PASSWORD ?? ""` means: if the password is not configured, use an empty one. The test will not explain what is wrong; it will just fail to log in, and someone will lose time thinking the login is broken. Better to fail fast with a clear message: *"TEST_USER_PASSWORD is not set."*
6. **Request changes.** The structure is good, and the habits are right: Page Object, fixture, user-facing locators, IDs in titles, no sleeps, honest notes. That is exactly why reviewing it is fast. The problems are in the *meaning*: a race in TC-03, shared data, an invented test, invented texts, a silent fallback. Every one of them passed the linter.

W> A linter checks habits, not meaning. Generated test code that passes every quality gate can still test the wrong thing, test it weakly, or fail for reasons that have nothing to do with the product.

## Under the hood (optional)

The Automation Engineer lives in `packages/core/src/agents/automation-engineer.ts`. Its instructions are the rules of this chapter: Page Objects in `pages/`, specs in `tests/`, fixtures in `fixtures/`, user-facing locators, no sleeps, one test per case with the ID in the title, secrets from environment variables, and a list of what a human must finish.

The generated files run against a real application, not against the Studio. The Studio checks that the code is well formed and follows the habits; to run it, you copy the files into a project that has Playwright installed and point it at your application. Appendix A shows the steps.

## Summary

- Automate what is **stable, repeatable and valuable**. Keep human-judgment checks manual.
- Every test **finds** (locators), **does** (actions) and **checks** (assertions).
- Prefer **user-facing locators**; they survive redesigns and quietly test accessibility.
- **Never sleep.** Wait for the thing you need. Auto-waiting covers the element, not the server.
- **Page Objects** and **fixtures** keep tests short and changes local. **Screenplay** is an alternative for large suites.
- Tests must be **independent**, and **secrets** live in environment variables.
- AI makes **writing** automation cheap; **reading and judging** it is the skill now.
- Ask AI to **explain** code you do not understand, then find each claim in the code.
- A **self-healing** test is a change to review, not a fix to trust: it can heal around a real bug.
- Read any test with **five questions**; the third one, *would it fail if the feature broke?*, matters most.
- The generated suite had good habits and passed every check, and still contained a race condition, shared data, an invented test and invented texts.

In the next chapter, let's go deeper into that third question. We will review the crew's tests the way we review code in a pull request, learn what makes an assertion strong, and see whether the Peer Reviewer catches what we caught here.
