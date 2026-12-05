# Course setup

Reached from `SKILL.md` when a course is new, or when its exam scope or exam evidence changes. Done when `README.md` has every triage field (unknowns listed, not guessed), and `review.md` has a skill map and a calendar that covers every lecture in scope.

## Triage, in `README.md`

Date it. Redo it whenever scope or evidence arrives.

- **Scope**: which lectures, chapters or textbook sections each exam covers, with the source (syllabus, the professor in class, a posted notice).
- **Evidence**, strongest first:
  - past papers by this professor;
  - sample questions and hints the professor gave ("one question is very like slide 27");
  - quizzes, homework, and the worked examples on the slides;
  - questions printed on slides;
  - how much class time each topic got.

  Weight topics by this evidence. With no past papers, the professor's signals are the weighting.
- **Chain**: which lectures build on which. **Trunk** lectures, the ones most later problems start from, get the most days. Side branches get a fast pass.
- **Rules**:
  - Formula sheet allowed, and how big.
  - Formulas printed on the paper.
  - Calculator model.
  - Open or closed book, and whether AI tools are allowed.
  - Exam language.
  - Length and marks.

  These decide what gets memorised. With a sheet, a formula is something to look up, and applying it is the skill to train.
- **Unknowns**: what's missing, and who could answer it (the professor, a TA, older students, the class group). Ask about one per session until the list is empty. Ask for past papers from older students early, weeks before the exam.

## Skill map, in `review.md`

Split the scope into 6–12 subskills, each one a question type rather than a chapter title. For each subskill, record:

- its label: **P** for problem, **R** for recall;
- its weight, from the triage;
- its level, 0 to 5;
- the date it was last checked;
- the next check.

```
Course: Analog circuits final           weighted readiness: 41%
---------------------------------------------------------------------
P  bias + region check        w3  [████████░░] 4  last 12-04  next 12-11
P  small-signal, single stage w3  [██████░░░░] 3  last 12-04  next 12-07
P  diff pair, CM/DM, mismatch w3  [████░░░░░░] 2  last 12-02  next 12-06
P  poles, Miller, f_-3dB      w3  [████░░░░░░] 2  last 11-29  next 12-06
P  ZVTC / SCTC                w2  [░░░░░░░░░░] 0  last -      next 12-08
R  device regions, terms, traps w1 [██████░░░░] 3  last 12-03  next 12-10
```

**Labels.** The agent proposes a label for each subskill from the exam's format and the student confirms it. A past paper can change a label later. Without evidence, a subskill whose homework asks for numbers is P.

**Weighted readiness** is the sum of weight × level, divided by 5 × the total weight.

**Diagnostic.** The first grill on a course is the diagnostic, and it fills the map. Any P subskill that lands at level 0–1 while later subskills lean on it is a **gate**: it gets Teach and elementary problems until it reaches level 2, before compound work that needs it.

Problem subskills get their next-check dates from `review.md`. Recall subskills get theirs from the weekly recall quiz, while Anki schedules the cards themselves.

## Items, calendar and tally, also in `review.md`

- **Items**: one row per specific gap. Columns: item, lecture, tier, tag (K/U/C/R/S), last seen, result, next. Tiers:
  - **core** (procedures, conditions, which value goes where): chase until it sticks;
  - **supporting**: re-test once or twice;
  - **trivia** (notation, definition wording): ask once.
- **Calendar**: a first-pass slot for every lecture in scope, longer slots for trunk lectures, the current track kept free, and the last week before the exam kept for mixed timed problems and mocks. Plan with the student's real hours. Past students' plans assumed more time than they had and slipped about a week.
- **Tally**: a running count of the K/U/C/R/S tags, one line per session or exam. Read it at session start.
- **Anki streak**: one line per day, saying whether the day's reviews were done.

## Formula sheet, when allowed

Keep the draft in `formula-sheet.md`. The student hand-writes or prints the real sheet from it. A sheet only helps if the student can find things on it under pressure:

- Organise it by problem type, with the conditions for each formula beside it (which region, which approximation). Use small tables where formulas come in families.
- Use the exam's terms. When the student studies in one language and sits the exam in another, put both terms side by side.
- The student writes the sheet once from memory, then checks it against the sources and fills the gaps. That single pass is retrieval practice; copying it from the slides is not.
- When a session uses a formula that is missing from the sheet, add it the same day.
- The first-move drill (`SKILL.md`) trains finding the right part of the sheet, because the student names the method before solving.

Without a sheet, the formulas the exam won't print become cards in the deck ([DECKS.md](DECKS.md)).

Have a second agent review anything generated (problems, sheets, decks) against the sources, recomputing every number, before the student uses it.
