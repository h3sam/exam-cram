# exam-cram

An agent skill that makes your coding agent quiz you for exams instead of doing the work for you. You solve problems closed-book. The agent finds your first wrong step, decides what you practise next, and tracks how ready you are with a number.

```text
you:    quiz me on Physics 1, midterm Thursday

agent:  A 2 kg block starts from rest at the top of a frictionless 30° ramp,
        5 m long. At the bottom it slides onto a floor with μ = 0.25.
        How far along the floor does it go before it stops?
        Unit line first, then work it.

you:    v² = 2·g·L = 2·9.8·5 → v = 9.9 m/s
        d = v²/(2μg) = 98/4.9 = 20 m

agent:  Wrong. First wrong step is line 1: the drop height is L·sin30° = 2.5 m,
        not the ramp length. Tag R, you know energy conservation but didn't
        see the ramp hides the height. Line 2 carries it (C).
        No sanity line: 20 m off a 2.5 m drop should have looked big.
        Two quick drills on heights from inclines, then a new chained problem.
```

That's the whole idea. The rest of the skill is bookkeeping so it keeps working over weeks.

## Why I built it

I'm an electrical engineering student, and in one midterm season I prepared for four exams with an agent as a study partner. One went to about full marks. One went to about 10%.

The 10% was analog circuits. I started a week late. I practised one formula at a time, and the problems felt easy. The exam chained three or four steps per question, so one early slip killed the whole question. A units slip gave me a current that put a transistor's source above its gate, nothing in my process caught it, and the bad value broke two more parts. A formula I needed was on my own cheat sheet and I didn't find it under pressure.

The full mark was a memorisation course, done with spaced flashcards.

So the skill treats those as two different jobs. Things you have to remember go into Anki. Things you have to solve get practised as whole exam-style problems, and you only drill the step that broke. [EVIDENCE.md](EVIDENCE.md) has the full record, every rule it produced, and the learning research each rule leans on.

## How it works

On first use the agent asks about the course: what's in scope, what the exam allows on the desk, and what the professor has hinted at. If you have past papers, homework or quizzes, give it those. It files them into a problem bank and keeps the most recent paper unseen for a mock.

From that it builds a skill map. Every subskill gets a weight, a level from 0 to 5, and a label: recall or problem. The exam's format decides the label. A level only goes up after two checks, and one of them has to come on a later day without warning. When you ask "how ready am I?", the answer is the weighted map, not a feeling.

Each session starts with what you have that day. You tell it the time and energy, and it offers 20 to 45 minute blocks: Anki reviews, the newest lecture, whatever is due, and the weakest high-weight subskill. You pick one.

Problem practice runs as a loop. You get one worked example the first time you meet a procedure. After that you attempt a fresh chained problem, drill the stage that broke two or three times, then try a new chained problem. If a problem leans on something you've never learned, the agent stops and teaches that first.

Every lost mark gets a tag: didn't know it, units or arithmetic, carried error, didn't recognise the method, or stuck. Next session goes after whichever tag is winning. After the real exam, a post-mortem does the same with the paper.

`docs/walkthrough.html` is a scrolling tour of one made-up semester with the skill, if you'd rather see it than read it.

## What it won't do

- It won't write your homework. An answer an agent wrote counts as zero practice, and a [2025 PNAS study](https://www.pnas.org/doi/10.1073/pnas.2422633122) found that high-school students who practised with answer-giving AI scored 17% lower once it was taken away. A hints-only tutor avoided the drop.
- It won't work in a plain chat window. It keeps state in files across weeks, so it needs an agent that can read and write a folder: Claude Code, Codex, OpenCode, Pi and the like.
- It won't need Anki to be running. The deck builder writes an `.apkg` file you import yourself.
- It won't make a late start safe, whatever the name says. It works best started the week lectures start.

## Install

Clone it into your agent's skills folder. For Claude Code that's:

```bash
git clone https://github.com/h3sam/exam-cram ~/.claude/skills/exam-cram
```

For another agent, put the folder wherever it reads skills from, or let the [skills CLI](https://skills.sh) find the spot:

```bash
npx skills add h3sam/exam-cram
```

Then open the agent in the folder where you keep your course notes and tell it about an exam:

> quiz me on Physics 1. Midterm Oct 30, chapters 1–6, one handwritten A4 sheet allowed.

The deck builder needs [uv](https://docs.astral.sh/uv/). It fetches its own dependencies on first run.

## Files

| File | What's in it |
|---|---|
| `SKILL.md` | The loop the agent runs every session |
| `COURSE-SETUP.md` | Triage, the skill map, the calendar, the formula sheet |
| `INGEST.md` | Turning past exams, homework and quizzes into a problem bank |
| `DECKS.md` | What deserves a flashcard and how to write one |
| `POSTMORTEM.md` | What to do with an exam or mock once it's marked |
| `EVIDENCE.md` | Why each rule exists |
| `scripts/anki-deck` | Builds an Anki deck from TOML cards and refuses broken ones |

## Credits

Grill mode borrows its Socratic moves, narrowing questions and pushing back on right answers, from Jane Street's [`socratic-tutor`](https://github.com/janestreet/agent_skills), MIT licensed.

MIT licence. See [LICENSE](LICENSE).
