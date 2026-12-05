# exam-cram

[فارسی](README.fa.md)

An agent skill that makes your coding agent quiz you for exams instead of doing the work for you.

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

Things you have to remember become Anki cards. Things you have to solve get practised as whole exam-style problems, and you drill only the step that broke. The agent keeps a skill map of the course, so "how ready am I?" gets a number instead of a feeling. Give it past papers and it weights topics by what the professor actually asks.

[docs/EVIDENCE.md](docs/EVIDENCE.md) explains why each rule exists. [docs/walkthrough.html](docs/walkthrough.html) shows one made-up semester with the skill.

## Install

```bash
git clone https://github.com/h3sam/exam-cram ~/.claude/skills/exam-cram
```

That's the folder for Claude Code. Other agents such as Codex, OpenCode and Pi need it wherever they read skills from, or run `npx skills add h3sam/exam-cram` to have that done for you.

Then open the agent in the folder with your course notes and tell it about an exam:

> quiz me on Physics 1. Midterm Oct 30, chapters 1–6, one handwritten A4 sheet allowed.

The skill keeps its state in files across weeks, so it needs an agent that can read and write a folder. A plain chat window won't do.

## It won't write your homework

An answer the agent wrote counts as zero practice. In a [2025 study](https://www.pnas.org/doi/10.1073/pnas.2422633122), high-school students who practised with answer-giving AI scored 17% lower once it was taken away, while a hints-only tutor caused no drop. This skill gives hints.

## License

MIT. Grill mode borrows from Jane Street's [`socratic-tutor`](https://github.com/janestreet/agent_skills).
