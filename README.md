# Job Application Answers — A Claude Skill

> Built by a fellow job seeker. Because the system is broken, and pretending it isn't doesn't help anyone.

---

## Why this exists

I've been applying for jobs.

The market is rough. You spend an hour on a single application — reading the job description carefully, thinking through what to say, trying to sound like yourself — and most of the time you never hear back. Not even a rejection.

Here's what I noticed: companies are using AI to filter applications before a human ever reads them. ATS systems rank your resume automatically. Screening answers get scored. You can be rejected by software before anyone on the hiring team knows you existed.

And at the same time, those same companies put a note at the bottom of their application saying: *"Please do not use AI tools to complete this application."*

So the situation is this: they screen with AI, and tell you not to use it. The playing field isn't level. It never was.

This skill exists for that exact situation. It helps you write application answers that:

- Are grounded in things **you have actually done** — no fabrication, no generic filler
- **Don't read as AI-written** — a dedicated humanizer pass strips the tells that detectors and recruiters both spot instantly
- Mirror the keywords an ATS is looking for, so your answer actually gets seen
- Sound like you, not like a press release

It doesn't write fiction. It helps you say true things about yourself in a way that gets read.

---

## What it handles

Paste in any of these and it'll draft a strong answer:

- *"Why are you interested in this role?"*
- *"Tell us about a project you're most proud of."*
- *"Describe a time you disagreed with a teammate on a technical decision."*
- *"Why do you want to work here?"*
- *"Where do you see yourself in 5 years?"*
- *"What motivates you?"*
- *"What's your biggest failure?"*
- *"Why should we hire you?"*
- Cover letter opening paragraphs
- Any free-form short-answer field on Greenhouse, Lever, Ashby, or Workable

It researches the company if you name one, so "Why us?" answers reference something real — not generic mission praise that would work for any of their competitors.

---

## Installation

### Method 1 — Create a Claude.ai Project (recommended)

This is the cleanest setup. A dedicated project keeps the skill always-on for job hunting sessions, remembers your background across conversations, and stays organized in one place.

**Step 1** — Go to [claude.ai](https://claude.ai) and sign in.

**Step 2** — Click **Projects** in the left sidebar.

**Step 3** — Click **Create project** and name it something like *Job Applications* or *Career*.

**Step 4** — Open the project, then click **Add content** → **Upload files**.

**Step 5** — Upload these two files from this repo:
- `SKILL.md`
- `references/humanizer-rules.md`

**Step 6** — Done. Open a new chat inside the project and paste any application question. Claude will pick up the skill automatically.

> **Tip:** The more you use Claude inside this project, the more it learns your background — past roles, projects you've built, stories that come up. Future applications get faster because it already knows the material.

---

### Method 2 — Download as ZIP and add to Claude.ai Skills

Use this if you want the skill available across all your Claude.ai chats without needing a dedicated project.

**Step 1** — Download this repository as a ZIP file.
On GitHub: click the green **Code** button → **Download ZIP**.

**Step 2** — Unzip it. You'll have a folder called `job-application-answers/`.

**Step 3** — Go to [claude.ai](https://claude.ai) and sign in.

**Step 4** — Click your profile avatar (bottom-left) → **Settings**.

**Step 5** — Go to the **Skills** tab and click **Add skill**.

**Step 6** — Select the unzipped `job-application-answers/` folder, or upload `SKILL.md` directly.

**Step 7** — Save. The skill is now available in any Claude.ai conversation.

To use it: paste an application question. Or if Claude doesn't pick it up automatically, say: *"Use the job-application-answers skill to help me with this."*

---

## How it works under the hood

When you paste a question, the skill:

1. **Reads your background** from Claude's memory — projects you've built, roles you've held, decisions you've made. If memory is thin, it searches your past conversations, then asks you one narrow question to fill the gap.
2. **Researches the company** if you name one — looks for recent product launches, engineering blog posts, tech stack signals — so "Why us?" names something real.
3. **Extracts keywords from the job description** if you paste it, and makes sure they appear naturally in the answer. One mention each — enough for ATS, not enough to look stuffed.
4. **Drafts the answer** anchored to a specific thing you built, shipped, or solved. No "I am passionate about scalable systems."
5. **Runs a humanizer pass** before showing you anything — strips significance inflation, promotional adjectives, rule-of-three phrasing, em-dash overuse, and the other tells that flag an answer as AI-written.
6. **Offers to save key stories to memory** so the next application doesn't need to re-explain the same project from scratch.

---

## What it won't do

**Fabricate.** If you ask it to claim something that contradicts your background, it pushes back and offers a true framing that's still strong.

**Undersell you.** If you describe your contribution as smaller than it actually was, it flags that too. You made the call — own it.

**Invent visa, compensation, or availability answers.** Those are facts only you can provide.

---

## Files in this repo

| File | What it is |
|------|------------|
| `SKILL.md` | The main skill — all logic, steps, and question-type patterns |
| `references/humanizer-rules.md` | The full humanizer pattern list with before/after examples |
| `evals/evals.json` | Test cases covering the main skill paths |

---

## Credits

The humanizer pass is adapted from the [Wikipedia "Signs of AI writing" guide](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (CC BY-SA), maintained by WikiProject AI Cleanup — patterns selected and rewritten specifically for job application contexts.

---

## Contributing

This started as a personal tool and it'll get better with more people's experience behind it.

If you've used it and something felt off — an answer that came out wrong, a question type it didn't handle well, a humanizer rule that's missing — open an issue and describe what happened. Real examples help more than general feedback.

If you have an idea or want to take a swing at something, open a PR. No formal process. Just explain what you changed and why.

[Open an issue →](../../issues/new)
[Open a pull request →](../../pulls)

---

## License

MIT. Use it, fork it, make it better. If you're also out here applying, good luck.
