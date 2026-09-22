# aura-brain

**An advice organ for a small crew — the LLM decides; aura-brain helps it decide deeper and wider.**

This wiki is the working documentation. The [README](https://github.com/myfjin/aura-brain)
is the story; these pages are the how-to.

---

## Start here

- **[Connecting your own data](Connecting-your-own-data)** — the data contract. Brain is
  useless without a corpus to learn moves from and a ledger to close them against. This page
  says exactly which files it reads, which environment variables it honours, and how to
  bootstrap them from *your* data. **Read this first.**
- **[How a Pi agent uses aura-brain](How-a-Pi-agent-uses-aura-brain)** — the operating
  procedure for an agent consumer: consult at decision points, read the top-3 set (never
  rank-1), grade the "feel" yourself, log every consult.
- **[CONTRIBUTING](https://github.com/myfjin/aura-brain/blob/main/CONTRIBUTING.md)** —
  the rules, each with the afternoon that paid for it.
- **[RESEARCH.md](https://github.com/myfjin/aura-brain/blob/main/RESEARCH.md)** — the open
  questions we cannot answer alone.
- **[docs/case-studies](https://github.com/myfjin/aura-brain/tree/main/docs/case-studies)** —
  the rules as stories.

## What Brain does, in one line

`fire → advise → outcome → grade → close`. Something happens (a fire). Brain surfaces past
advice that looks apt. The human or machine acts, or doesn't. Later, something reveals whether
the advice was right, and Brain records that against its own history. **The advice is what we
ship; trust is earned, not asserted.**

## Two audiences

| you are | you want | go to |
|---|---|---|
| an agent (LLM consumer) | to receive and grade advice | [How a Pi agent uses aura-brain](How-a-Pi-agent-uses-aura-brain) |
| an operator | to run Brain on your own corpus | [Connecting your own data](Connecting-your-own-data) |
| a contributor | to change the code | [CONTRIBUTING](https://github.com/myfjin/aura-brain/blob/main/CONTRIBUTING.md) |

## Sharing rule

We publish **code**, not the personal record. The corpus, the dialogue, the ledgers and the
per-caller move spaces are *data* — they are what makes Brain work, and they are ours. A
deployment brings its own. That is why [Connecting your own data](Connecting-your-own-data)
is the first page here, not an appendix.

🖖
