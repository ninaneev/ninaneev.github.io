---
slug: decision-ledger-how-to
channel: blog
date: 2026-12-22
pillar: workflow
title: How to set up the Decision Ledger in 10 minutes
cover: https://vaknochyqubfawnirqjz.supabase.co/storage/v1/object/public/post-images/posts/242/189-52ab243aae1844c2aab668baa12d954b.gif
cover_alt: Animated card titled Set up your Decision Ledger. Five steps appear. Install the skill and one CLAUDE.md block. Seed your last 5 decisions. Ask why. Ask what was dropped, with the reopen condition. Revisit, the trail stays. Free and open source.
---

slug: decision-ledger-how-to
summary: Install the free Decision Ledger, seed it with your last 5 decisions, and ask it the 5 questions that make it pay off every week.

Your AI remembers what you said. It forgets what you said no to.

That is why it keeps suggesting the idea you ruled out last month, worded a little differently, as if it were new. The Decision Ledger is a free, open source skill that keeps the other half of the memory. Every decision, every option that lost, why it lost, and the condition under which you would look at it again.

This guide gets you from zero to a working ledger in about 10 minutes.

## 1. Install it

You need Claude Code, or a Project in Claude.ai or ChatGPT.

**In Claude Code**

1. Get the files with the free download at [ninaneev.github.io/free.html](https://ninaneev.github.io/free.html) or from the repo at [github.com/ninaneev/decision-ledger](https://github.com/ninaneev/decision-ledger).
2. Copy the skill into your skills folder. Run this from the folder where you downloaded it.

macOS or Linux

```bash
mkdir -p ~/.claude/skills/decision-ledger && cp skills/decision-ledger/SKILL.md ~/.claude/skills/decision-ledger/
```

Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force $HOME\.claude\skills\decision-ledger; Copy-Item skills\decision-ledger\SKILL.md $HOME\.claude\skills\decision-ledger\
```

3. Copy the `ledger/` folder into your project folder.
4. Open the `CLAUDE.md` in your project folder (create an empty one if you have none) and paste the block from `setup/CLAUDE-snippet.md`.

Step 4 is the one people skip, and it is the one that makes it work. The block imports your decision index into every session, so the AI sees what you discarded before it suggests anything. An instruction like "check my decisions first" gets skipped when a question looks simple. An import cannot be skipped.

**In Claude.ai or ChatGPT**

1. Create a Project.
2. Upload `ledger/DECISIONS.md` as project knowledge.
3. Paste the instructions from `setup/claude-ai-and-chatgpt.md`.

The AI cannot write files there, so when you make a decision it hands you a ready row and a ready record to paste in. Batching them once a week is enough.

## 2. Seed your last 5 decisions

An empty ledger protects nothing, so the first thing to do is fill it.

In Claude Code, open a terminal in your project folder, start Claude there and type

```
/decision-ledger seed
```

In Claude.ai or ChatGPT, paste the seed prompt from `setup/claude-ai-and-chatgpt.md`.

It interviews you one question at a time about the last three months. Offer and pricing, customers, marketing channels, tools, and one personal decision. For each one it asks what you chose, why, what else was on the table, why each option lost, and what would make you reconsider.

A few things make the seed worth it.

- **Pick decisions you keep relitigating.** The pricing call you defend every few weeks is worth more than the logo colour.
- **Give the real reason, even a small one.** "Free users never upgraded last time" beats "it felt wrong". If you give no reason, it writes `reason not given` and never invents one.
- **Make the reopen condition testable.** "If a team of 5 asks for it" can be checked. "If things change" cannot.
- **Use real dates.** If you only remember the month, it uses the first day and marks it `(approx)`.

When it finishes you have one small markdown file per decision and one row per decision in `ledger/DECISIONS.md`.

## 3. The 5 everyday questions

After the seed you mostly talk the way you already do. When you say "let's go with B" or "drop that", it confirms in one line and logs it. These five questions get the most out of it.

**1. "Why did we pick this?"**
Ask it about any choice. It answers with the date and the reason in your own words, and cites the record. If nothing is logged, it says so instead of guessing.

**2. "Did we already try this?"**
Ask before you spend a week on an idea that feels new. It searches the discarded options and tells you when, why, and the reopen condition.

**3. "What did we discard about pricing?"**
Swap pricing for any area, like channels, tools or hiring. Ask it before a planning session, so the old reasons are on the table before the new ideas.

**4. "Has the reopen condition been met?"**
When something changed, ask whether a dropped option has earned a second look. If the condition is met, it proposes a revisit instead of quietly reversing the decision.

**5. "What's due for a revisit?"**
Once a week. It lists the decisions whose revisit date has passed. When you change your mind, the old decision stays, marked superseded and linked to the new one, so you can see how your thinking moved.

## What a record looks like

This example comes from the repo. It follows a made up coaching app, so the numbers are invented to show the format.

```markdown
# Charge a flat €29 a month, no free tier

Date: 2026-03-02
Status: superseded
Area: pricing
Revisit: 2026-06-01 or when we pass 50 customers

## Decision
One plan, €29 a month, cancel any time. No free tier.

## Discarded
- Per seat pricing: scared off solo buyers in calls.
  Reopen only if: a team of 5 or more asks for it.
- Free tier: support load with no revenue, free users never upgraded.
  Reopen only if: paid signups stall below 5 a month for 2 months.

Superseded by: 2026-04-20-price-39.md
```

The three example records in the repo follow the same made up app as it sets a price, raises it seven weeks later and pauses Instagram. Read them in order to see how a decision changes without losing its history.

## Your data stays yours

Your ledger is plain markdown in your own folder. There is no account, no server and no database. You can read it, edit it, put it in git or delete it at any time.

## Get it

- Free download at [ninaneev.github.io/free.html](https://ninaneev.github.io/free.html)
- Source and setup files at [github.com/ninaneev/decision-ledger](https://github.com/ninaneev/decision-ledger)

If it saves you one repeated argument, a star on GitHub helps other people find it.
