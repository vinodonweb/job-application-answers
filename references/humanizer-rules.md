# Humanizer Rules for Job Application Answers

A distilled pattern list for removing AI-writing tells from job application answers. Based on the [Wikipedia "Signs of AI writing" guide](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (CC BY-SA), with patterns selected and adapted for the job-application context specifically.

Apply these after drafting an answer. Read through, find the patterns that appear, and rewrite. Then do the audit step at the bottom.

---

## 1. Significance inflation

**Watch for:** pivotal, testament to, underscores, highlights its importance, stands as a, marks a turning point, key moment, evolving landscape, indelible mark, deeply rooted, vital role, contributing to a broader

**Why it's bad in job apps:** It puffs up small things into world-historical ones. Recruiters reading 200 of these a day spot it instantly.

**Before:**
> Building SmartReached was a pivotal moment in my journey, marking a turning point in how I approach product development.

**After:**
> Building SmartReached changed how I scope projects — I went from over-engineering to shipping the smallest thing that worked.

---

## 2. Promotional adjectives

**Watch for:** groundbreaking, robust, cutting-edge, seamless, powerful, innovative, transformative, comprehensive, holistic, dynamic

**Why it's bad in job apps:** It sounds like a press release wrote your application. None of these words mean anything specific.

**Before:**
> I built a robust, scalable, cutting-edge platform that delivers seamless user experiences.

**After:**
> I built a platform that handles ~50k API calls a day. The hard part was the queue backpressure under spikes — I rewrote that twice before it held.

---

## 3. Rule of three (when unearned)

**Watch for:** any list of three adjectives or three noun phrases, especially when they're roughly synonymous. "Fast, reliable, and scalable." "Ideate, iterate, and deliver."

**Why it's bad in job apps:** LLMs default to threes for rhythm. Real writing uses ones, twos, fours, lists. Threes everywhere is a tell.

**Before:**
> I'm passionate about building products that are fast, reliable, and scalable.

**After:**
> I'm picky about latency. The first thing I check when I join a project is what the P99 looks like under load.

---

## 4. -ing trailers (superficial analysis)

**Watch for:** sentences ending with "...highlighting X" / "...reflecting Y" / "...ensuring Z" / "...contributing to W" / "...symbolizing V"

**Why it's bad in job apps:** It's the AI version of adding gravitas. Cut the trailer — the sentence is usually stronger without it.

**Before:**
> I shipped the feature in two weeks, highlighting my ability to deliver under pressure and reflecting my commitment to user impact.

**After:**
> I shipped the feature in two weeks. The deadline was real — a customer was about to churn over it.

---

## 5. Em dashes that aren't doing work

**Watch for:** em dashes used decoratively, especially mid-sentence. Often a tell when there are 3+ in a short answer.

**Why it's bad in job apps:** LLMs over-rely on em dashes for pseudo-conversational rhythm. Replace with periods, commas, or rewrite.

**Before:**
> The challenge — which required deep technical thinking — taught me a lot about how to scope work — and how to push back when scope creeps.

**After:**
> The challenge taught me how to scope work, and how to push back when scope creeps.

(Em dashes aren't banned — they're fine when they're doing real grammatical work. Just check that each one earns its keep.)

---

## 6. Negative parallelism

**Watch for:** "It's not just X — it's Y." "It's not about A; it's about B." "Not only... but also..."

**Why it's bad in job apps:** It's a verbal tic LLMs use to manufacture depth. Real opinions don't usually arrive in this shape.

**Before:**
> It's not just about writing code — it's about understanding the user.

**After:**
> The code matters less than knowing what the user actually needs. Most of my best decisions started as a question I asked before opening the editor.

---

## 7. Filler openers and meta-phrases

**Watch for:** "At its core...", "In essence...", "Ultimately...", "Fundamentally...", "What really matters is...", "The real question is..."

**Why it's bad in job apps:** These announce that something profound is coming. Then nothing profound comes. Cut the opener; lead with the point.

**Before:**
> At its core, my approach to engineering is about delivering value.

**After:**
> I ship things people use. That's the metric I care about.

---

## 8. Generic conclusions

**Watch for:** "the future looks bright", "exciting times ahead", "I'm excited to see where this goes", "I look forward to contributing", "I would love the opportunity to..."

**Why it's bad in job apps:** Every applicant writes these. They add zero signal.

**Before:**
> I'm excited about the future of AI and would love the opportunity to contribute to your team's groundbreaking work.

**After:**
> I want to work on agent infrastructure specifically — the eval and reliability side, not the model side. That's where I've been spending nights and weekends anyway.

---

## 9. Vague enthusiasm

**Watch for:** "I'm passionate about...", "I love...", "I'm deeply interested in...", "I have a strong passion for..."

**Why it's bad in job apps:** Passion claims are unfalsifiable. Replace with evidence of the passion — what you've built, read, or done lately because of it.

**Before:**
> I'm passionate about machine learning.

**After:**
> I've been re-implementing papers from scratch for the last six months — most recently a small LoRA fine-tuning setup. I learn the math better when I have to build the thing.

---

## 10. Copula avoidance

**Watch for:** "serves as", "functions as", "stands as", "represents", "constitutes", "embodies" used where "is" would do.

**Why it's bad in job apps:** It sounds like a Wikipedia article. "Is" is fine. "Is" is human.

**Before:**
> This project serves as a testament to my engineering capabilities.

**After:**
> This project is the cleanest thing I've shipped.

---

## 11. Sentence-rhythm uniformity

**Watch for:** every sentence the same length. Every sentence the same shape. Subject-verb-object, subject-verb-object, subject-verb-object.

**Why it's bad in job apps:** It reads metronomic. Real writing has texture.

**Fix:** Vary it. Some short. Some long, the kind that take their time to get where they're going and explain the thing properly with examples and asides. Some medium. Read it aloud — if it sounds like a metronome, break it up.

---

## 12. Throat-clearing intros

**Watch for:** answers that start with "Great question!", "Thank you for asking!", "I'm thrilled to share that...", "I'd be happy to tell you about..."

**Why it's bad in job apps:** It wastes word count and signals AI immediately. Start with the substance.

**Before:**
> I'd be happy to tell you about a project I'm proud of. One that comes to mind is...

**After:**
> SmartReached. I built it because...

---

## The audit step

After applying the patterns above, do a final pass. Ask yourself, honestly:

> "If I read this answer cold, would I think a human wrote it or an LLM?"

If it still reads as AI, the most common remaining tells are:

1. **Too tidy.** Real writing has small irregularities. Tangents, asides, half-formed thoughts. Not many — just a couple.
2. **No first-person ownership.** Look for "we" where it should be "I". The application is from you, not your team.
3. **Hedge stacking.** "I might consider potentially exploring..." Pick one. Real writers commit.
4. **No specifics.** If you can swap your name for someone else's and the answer still works, it's too generic. Add a number, a name, a tech, a moment.

Rewrite the remaining tells. Then ship.

---

## What NOT to over-correct

The goal is to sound human, not to sound like you're trying to sound human. Avoid:

- **Forced "casual" tics** ("lol", "tbh", "ngl") in formal application contexts
- **Manufactured imperfection** (deliberately misspelling, fake typos)
- **Over-personal disclosure** (your divorce, your therapist, your debt) — humanity, not oversharing
- **Manufactured edginess** (mild profanity, contrarianism) where the role is conservative

Match the register the company uses. A YC startup application can be looser than a bank application. Read their job posting voice and meet it.
