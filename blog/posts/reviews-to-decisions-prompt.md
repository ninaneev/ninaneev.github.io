---
slug: reviews-to-decisions-prompt
channel: blog
date: 2026-12-21
pillar: workflow
title: Free: a Claude prompt that turns a pile of reviews into three decisions
cover: https://vaknochyqubfawnirqjz.supabase.co/storage/v1/object/public/post-images/posts/219/89-5a1d67b127eb46cfaaae18361261bbb1.gif
cover_alt: Free Claude prompt structure that turns reviews into decisions: one cause per review, rank by repeat, show the review ids, say not sure instead of guessing, name the limits. Closing line: then open three ids yourself.
---

slug: reviews-to-decisions-prompt
summary: A copy and paste prompt for Claude that turns customer reviews into three evidence backed decisions, with the checks built in so it cannot invent things quietly.

Most teams read reviews like a mood board. Good week, bad week, move on. Reviews are better used as evidence, and Claude is very good at the reading part, as long as you force it to show its work.

This is the prompt I use. Free, copy it.

## The prompt

```
You are helping me turn customer reviews into decisions.

Below are reviews from the last two quarters. Each has an id and a date.

Rules:
1. Tag every review with ONE cause: onboarding, pricing, support,
   reliability, missing feature, or other.
2. Rank causes by how often they repeat, not by how angry they are.
3. For the top 3 causes, write:
   - one plain sentence of what customers are saying
   - the ids of at least three reviews that say it
   - one decision someone could make about it
4. Never quote anything that is not in a review. If you are not sure,
   say "not sure" instead of guessing.
5. End with: what these reviews cannot tell me.

Reviews:
[paste here]
```

## How to check the answer

The prompt makes Claude show the review ids. Use them.

1. Open three of the ids for each cause and read them yourself.
2. Run the prompt a second time. If the top three change, read more before deciding.
3. Give each decision one owner and a date.

## Why it works

The two rules that matter most are "one cause per review" and "show the ids". The first stops the summary from blurring everything together. The second makes every claim checkable, which is the difference between an answer you can forward and one you have to defend.

If you run it on your own reviews, tell me what came out on top. You might be surprised which complaint wins.
