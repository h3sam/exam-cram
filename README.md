# exam-prep

An agent skill that turns a coding agent (Claude Code, Codex, OpenCode, or any agent that reads `SKILL.md` and keeps files between sessions) into an **examiner** for university exams. You do the thinking, closed-book; the agent sets problems, finds your first wrong step, keeps the schedule and keeps score.

It is built for students who start late, cram, or lean on AI to do the work for them, and it is grounded in two things: the controlled research on learning and AI tutoring, and one engineering student's record across four midterms. Both are summarised in [EVIDENCE.md](EVIDENCE.md).

## What it does

- **Triage**: scope, the professor's signals, past papers, and the exam's rules decide what gets studied and how.
- **Two kinds of subskill**: *recall* (flashcards scheduled by Anki, measured by exam-style quizzes) and *problem* (compound problems at exam level, drilling only the stage that broke).
- **A skill map**: levels 0–5 per subskill, raised only after two checks, one of them unprompted on a later day. It answers "how ready am I?" with a number.
- **Modes**: lecture briefs, the problem loop, grilling, first-move drills, teaching from scratch, a hint ladder, timed mocks, and post-mortems that tag every lost mark.
- **Pace**: breadth-first, a current track for each new lecture within two days, and blocks of 20–45 minutes.

`docs/walkthrough.html` is an animated tour of one semester with the skill.

## Files

| File | For |
|---|---|
| `SKILL.md` | The loop the agent runs every session |
| `COURSE-SETUP.md` | Triage, skill map, calendar, formula sheet |
| `INGEST.md` | Turning past exams, homework and quizzes into a problem bank and weights |
| `DECKS.md` | What gets a flashcard, and how to build the deck |
| `POSTMORTEM.md` | After an exam or mock |
| `EVIDENCE.md` | Why each rule exists |
| `scripts/anki-deck` | TOML cards → Anki `.apkg`, with checks; needs `uv`, not Anki |

## Install

Copy this folder into your agent's skills folder (Claude Code: `~/.claude/skills/exam-prep/`). Start a session in the folder where you keep course notes and say, for example:

> quiz me on Physics 1. Midterm Oct 30, chapters 1–6, one handwritten A4 sheet allowed.

## Credits

The Socratic parts of grill mode are adapted from Jane Street's [`socratic-tutor`](https://github.com/janestreet/agent_skills) (MIT).
