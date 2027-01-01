# Preface

<!-- STATUS: first draft (2026-12-31). Voice: style/voice-guide.md. Closes with "Happy Reading!" (Enrique's choice for the Preface). -->

Where do I start? That is the question I kept hearing after I published *Agentic QA*. Readers told me, with the same honest comment again and again, that the book was a bit advanced for them, and that there was nothing before it for people who are still learning. Testers who had never written an automated test. Students. Manual testers who saw AI arriving at their team and did not know where to stand. Developers who wanted to understand what a good tester actually does.

You are not alone if you are one of them. This book is my answer to that comment. It is the step before.

## What this book is

*GenQA Fundamentals* teaches the essentials of software testing, and shows you how AI agents can do each part of the work, and where they go wrong. GenQA is the name I use for this way of working: generative AI and quality assurance, together, with people in charge.

I wanted it to be two things at the same time: **a foundation and a lighthouse.** A foundation, because it covers the ideas that have made testing work for decades: requirements, static reviews, test architecture, risk, test design, automation, reviews and bug reports. A lighthouse, because it shows where we came from, what we know today, and what we can achieve with AI, without losing sight of the rocks.

And I wanted it to be easy to follow. Every term is explained the first time it appears, as if we were both newbies. Every idea comes first in plain words, with an everyday example, and only then in a tool or in code. Less is more.

## Who this book is for

- **Testers starting out**, or moving from manual testing to working with AI.
- **Students** who want a practical view of testing, beyond the theory.
- **Developers, product people and leads** who want to understand what good testing looks like, and how to judge what an AI produces.

You do not need to be a programmer. From Chapter 2 there are short pieces of code, explained line by line, and Chapter 9 is the first one where code is the topic. If code is not your thing yet, you can skip the optional "Under the hood" sections and still get the whole book.

## How each chapter works

Almost every chapter follows the same three steps:

1. **The fundamental, done by a human.** We learn the testing skill first, by hand, with our running example: a login page.
2. **The agent does it.** We watch an agent in GenQA Studio do the same work in seconds.
3. **Judge the agent.** We review what the agent produced, with a checklist, and find what it got wrong. This is the most important step of every chapter.

Why this order? Because you cannot judge work you do not understand. Agents propose; people decide. This book is here to make sure you can decide well.

## GenQA Studio, the companion platform

Along the book you will use **GenQA Studio**, an open-source platform with a crew of eight testing agents, one for each stage of the testing lifecycle. You can run it on your computer for free: it starts with a built-in *mock* model, so you do not need an API key or an account to follow any chapter. When you are ready, you can connect a cloud model or a local one; Chapter 13 helps you choose.

The code is at **github.com/enriquedcs/genqa-studio**. Appendix A walks you through the setup, step by step, even if you have never used a terminal.

## How the book is organized

- **Part 1, Foundations** (Chapters 1 to 3): what testing is in the age of GenAI, how a testing agent thinks, and a tour of GenQA Studio.
- **Part 2, Quality Starts in the Requirement** (Chapters 4 and 5): testable user stories and static testing.
- **Part 3, Designing the Testing** (Chapters 6 to 8): test architecture, risk-based planning and test design techniques.
- **Part 4, Automation and Feedback** (Chapters 9 to 11): automation with Playwright, reviewing tests like code, and bug reports that get fixed.
- **Part 5, The Studio in Your Team** (Chapters 12 to 14): running the whole crew, choosing a model, and the tester you become.

At the end you will find the references, with the classics of testing, a glossary, a setup guide and a library of prompts.

You can read the book from start to finish, and I recommend it the first time: the chapters build on each other, and one invented sentence travels through the whole crew. Later, use it as a reference you come back to.

## A note about the future

AI changes fast. New models appear every few months, and some of the tools you use today will have new names next year. That is why this book does not depend on any specific model or product. The fundamentals do not expire, and the habit of judging what an agent gives you will be useful with every model that comes next.

If this book is your first step, *Agentic QA* is a good next one, when you are ready to build and run your own crew of agents.

Let's start.

Happy Reading!
