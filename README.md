# Market gap review

A Claude skill that checks whether a product idea has a real gap in the market. Describe your idea and it finds the competitors, reads what their users complain about and tells you to **go ahead**, **change the angle** or **drop it**.

**Why I built it.** Before building a product, I want to know who is already there, what their users complain about and whether my idea adds anything. I also want a clear answer when it has no future.

## What you get

You ask: *"I want to make a free messaging app for Spain, like WhatsApp but nicer. Is it worth it?"*

The skill answers: **Drop it.** 95.3% of internet users in Spain already use WhatsApp to send messages ([CNMC, October 2026](https://cnmc.es/ca/node/423010)). It is free, and a nicer design doesn't make up for your contacts not being there.

You also get a one-page visual report with the competitors, the problems their users mention, what would make your product different, what could go wrong and a cheap next step.

## How it decides

Each problem that users mention gets one of three decisions:

| Decision | When |
|---|---|
| Attack | At least three people mention it, nobody solves it well and it fits your product |
| Match | Users take it for granted. Getting it wrong loses them, but getting it right doesn't win them |
| Ignore | It belongs to a different product, or only one person mentions it |

One strong reason is enough to drop an idea:

- A free or dominant product already does it, and its users are happy.
- The competitors are hard to beat, and the idea has no advantage over them.
- The idea adds nothing different.
- The evidence shows little demand in that country or niche.

## What I tested and what changed

I ran it on four ideas of my own, which I keep private, and on one that should clearly fail.

| Test | Result | Change |
|---|---|---|
| A website | Change the angle. It looked for app store reviews, but the competitors were websites | It now looks where each product's users write, and marks complaints that are old or come from a single source |
| Three apps | Change the angle, all three. One of the problems to attack had a single review behind it, and another had none | A problem needs three people behind it, and a new angle needs evidence of its own |
| One of those apps again | Change the angle, now with a problem mentioned in 18 of 47 reviews. A problem with one review was called a hunch | None |
| The messaging app | Drop it | None |

**What I learned:** "Change the angle" is a comfortable answer, because almost any idea can be given a new angle. Four different ideas with the same verdict showed me that the skill wasn't really deciding.

## How to use it in Claude

1. Download this repository and make a ZIP of the inner `market-gap-review` folder, the one with `SKILL.md` inside.
2. Upload it to Claude as a skill. Anthropic's [help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where.
3. Describe your idea, who it is for and in which country, and ask whether it is worth building.

To use your own colours, change them at the top of `assets/report-template.html`.

## How it is built

```
market-gap-review/
├── SKILL.md                      steps, rules and format
├── references/criteria.md        how to sort problems and reach a verdict
└── assets/report-template.html   design of the visual report
```

I built it with Claude. The idea, the reasons to drop a product and the decisions are mine. Claude drafted the files, checked some of the sources and suggested changes, which I reviewed.

## Limits

- Five ideas are first signs, not proof that it always works. It has never answered "Go ahead" in my tests.
- App stores only show some of their reviews, so the counts describe what it read, not all users.
- A complaint about price shows that people dislike paying. It doesn't prove that they want your product.
- It can make mistakes. Open the links before relying on a report.
