# Course setup

Use this for a new course, a changed scope, new exam evidence, or past exams, homework and quizzes the student shares. Done when `README.md` has every triage field, with unknowns listed rather than guessed, and `review.md` has a skill map and a calendar covering every lecture in scope.

## Triage

Write it in the course `README.md`, dated. Redo it when scope or evidence changes.

- **Scope**: the lectures or chapters each exam covers, and who said so.
- **Evidence**, strongest first: this professor's past papers, their hints and sample questions, quizzes and homework, worked examples on the slides, class time per topic. Weight topics by it.
- **Chain**: which lectures build on which. Trunk lectures, the ones later problems start from, get the most time.
- **Rules**: formula sheet and its size, formulas printed on the paper, calculator, open or closed book, whether AI is allowed, the exam's language, length and marks. With a sheet, applying a formula is the skill, not memorising it.
- **Unknowns**, each with who could answer it. Ask about one per session. Ask older students for past papers early.

## Past papers, homework and quizzes

1. Name each item by kind, year and professor. A key is a solution, never a statement. Read scans as images, since text extraction scrambles formulas and right-to-left scripts.
2. List every question in `bank/index.md` with its source, marks, subskills, label, format and the number of stages it chains.
3. Reweight subskills by their share of marks, recent papers counting most. Set labels by question format, add subskills the map lacks, and note the exam's shape in the triage.
4. Put each question in its own file in `bank/`, in the exam's language. Solutions go in `bank/solutions/`, checked with code and kept closed until attempted.
5. Hold back the most recent full paper for the mock.
6. Tell the student in a few lines what the papers weight, what a typical question looks like, what changed on the map and which paper is held back.

## Skill map

In `review.md`. Split the scope into 6 to 12 subskills, each a question type rather than a chapter title.

```
Course: Analog circuits final                   readiness 48%
P  bias + region check         w3  L4  last 12-04  next 12-11
P  small-signal, single stage  w3  L3  last 12-04  next 12-07
P  diff pair, CM/DM            w3  L2  last 12-02  next 12-06
P  poles, Miller               w3  L2  last 11-29  next 12-06
P  zero-value time constants   w2  L0  last -      next 12-08
R  device regions, terms       w1  L3  last 12-03  next 12-10
```

P is problem and R is recall. Propose labels from the exam's format and let the student confirm. With no evidence, a subskill whose homework asks for numbers is P. The first grill fills in the levels. A P subskill at level 0 or 1 that later subskills depend on is a gate.

Also in `review.md`:

- **Items**, one row per specific gap: item, lecture, tier, tag, last seen, result, next. Core items get chased until they stick, supporting items get re-tested once or twice, trivia gets asked once.
- **Calendar**: a first-pass slot for every lecture, longer ones for trunk lectures, room for the current track, and the last week kept for mixed timed problems and mocks. Plan with the student's real hours, because plans tend to slip by a week.
- **Tally** of K, U, C, R and S tags per session, and the **Anki streak**, one line per day.

## Formula sheet

Only when the exam allows one. Draft it in `formula-sheet.md`, organised by problem type, with each formula's conditions beside it and the exam's terms, in both languages if the student studies in another. The student writes it once from memory, then checks it against the sources. A formula that a session needed and the sheet lacked goes on the same day. Without a sheet, formulas the paper won't print become cards.

Before the student uses anything generated, whether problems, a sheet or a deck, have a second agent check it against the sources and recompute every number.
