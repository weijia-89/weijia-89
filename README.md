# Wei Jia

Big nerd at heart that likes chasing rabbit holes. Recent ones include [how Mozilla used AI to harden Firefox](https://hacks.mozilla.org/2026/05/behind-the-scenes-hardening-firefox/) and [agonist-antagonist supersetting](https://pmc.ncbi.nlm.nih.gov/articles/PMC12011898/) for strength training.

## What I do at work

I'm a senior engineer working on quality platforms and developer tooling. This basically means coming up with some way to measure code quality in an impactful way that isn't just chasing coverage and other low-value KPIs. It's also shifting developer norms in this quickly changing and somewhat chaotic time!

Before that, I built tests that compare analytics dashboards with backend data. I also worked on AI tools that check claims against source documents.

## Things I've built in public

- I built [playwrighter](https://github.com/weijia-89/playwrighter) as a Playwright pattern library with a scorer that complains about fixed sleeps and brittle selectors. The score can't tell me whether the test catches the bug. I dogfooded it on a toy storefront in [northwind-qa](https://github.com/weijia-89/northwind-qa), where I keep the tests for known bugs as expected failures.
- [toebeans](https://github.com/weijia-89/toebeans) is my Android app for keeping track of pet meds. Reminders and dose history stay on the phone, and the app works without an account.
- I wanted to see what baby-tracking apps that call themselves private actually send over the network. [baby-app-audit](https://github.com/weijia-89/baby-app-audit) has the test harness and the evidence, app by app.
- I'm secretly very proud of [palamedes](https://github.com/weijia-89/palamedes). It does some of the tedious footwork of checking AI research, down to finding the exact sentence that supports a claim. I still read the papers myself. Twenty minutes in, I get suspicious when all the p-values land just under the significance threshold.
- [trainer](https://github.com/weijia-89/trainer.skill) carries the gym analogy over to coding agents. It has specialist skills for things like code review and debugging CI, plus tests that check whether the agent follows the advice.
- [oncology-rag-lab](https://github.com/weijia-89/oncology-rag-lab) is a little local RAG evaluation lab for synthetic oncology notes. I wrote edge cases for the messy stuff, like stale text copied from an old note. I use it to compare model versions. CI checks for regressions.
- I built [wcag-auditor](https://github.com/weijia-89/wcag-auditor) with Playwright and axe-core. I swapped out the local LLM for hand-written fix suggestions because I wanted to stop fighting hallucinations.

[LinkedIn](https://linkedin.com/in/wei-jia)
