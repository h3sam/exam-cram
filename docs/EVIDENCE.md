# Evidence

The rules come from two places: one engineering student's record of four midterms prepared with an agent as examiner, and the research on learning and AI tutoring. One student is an anecdote. Where the record and the research agree, the rule is strong. Where only the record supports it, treat it as a default the next student can override.

## The field record

Four exams, about three weeks, 18 study sessions.

| Exam | Preparation | Result |
|---|---|---|
| Analog circuits, chained problems, one A4 sheet | First passes crammed into the last 6 days, single-concept drills | About 10% |
| Semiconductor physics, formulas printed | Real past-exam questions and the professor's hinted question | Good, one question missed |
| General-education course, 34-page pamphlet | Spaced flashcards on every askable point | About full marks |
| Laser electronics, past papers available | Past-paper problem families, closed-book | 62.5% |

What it showed, and the rule each finding produced:

- Unit and power-of-ten slips were the most common error, and one in the circuits exam broke two later parts. → unit line and sanity line.
- Practice was one formula at a time while the exam chained 3 or 4 stages. The student called the practice "too easy" the day before scoring 10%. → compound problems at exam level.
- A formula the exam needed was on the student's own sheet and they didn't find it. → sheet organised by problem type, disguised problems, first-move drill.
- The memory course reached full marks on flashcards alone, while hundreds of formula cards didn't carry the circuits exam. → recall and problem subskills, each with its own routine.
- Blank pretests on frequency response meant compound problems couldn't start. → the prerequisite gate.
- About 25 turns went to one low-weight lecture while seven sat untouched. → breadth-first.
- The student was overwhelmed until shown a worked example, then a similar problem. → worked example first, hint ladder.
- The paper was in Persian, the studying in English, and two terms caused a stall. → the exam's language on the problem page.
- Focus dropped after an hour of one-question turns, and the circuits exam started on coffee and no breakfast. → batching and the exam-day message.

## Research

| Rule | Evidence |
|---|---|
| Closed-book problems over rereading | Retrieval practice g = 0.50 across 222 classroom studies (Yang et al. 2021). Rereading wins at 5 minutes and loses at a week (Roediger & Karpicke 2006) |
| Re-tests at day 2 to 3, day 7, and before the exam | Best gap is 20 to 40% of the time to the test (Cepeda et al. 2008) |
| Mixed problems from day 7 | Interleaved maths homework scored 61% vs 38% a month later (Rohrer et al. 2020) |
| Worked example before a new procedure | Expertise reversal (Kalyuga et al. 2003); worked examples g = 0.48 (Barbieri et al. 2023) |
| Whole compound problems, part-practice only where they break | The 4C/ID model of complex learning (van Merriënboer et al. 2002) |
| Flashcards on a scheduler | Successive relearning d = 1.52 to 4.19 (Rawson et al. 2018) |
| Cold pretest | Prequestions g = 0.54 to 0.66 for the material asked about (St Hilaire et al. 2024) |
| Feedback names the first wrong step | Explanatory feedback 0.49 vs 0.05 for right/wrong only (Van der Kleij et al. 2015) |
| Hints, and the student goes first | Answer-giving AI lowered exam scores by 17%; a hints-only tutor didn't (Bastani et al. 2025, PNAS) |
| Student flags suspect steps first | AI feedback reduced self-checking (Fan et al. 2025) |
| Code checks every generated answer | 32% of ChatGPT hints failed quality checks (Pardos & Bhandari 2024) |
| Sleep over all-nighters | Sleep loss before learning g = 0.62 worse memory (Newbury et al. 2021) |
| One step per turn when teaching | Step-based tutors d = 0.76, near human tutors at 0.79 (VanLehn 2011) |

Grill mode's Socratic moves come from Jane Street's [`socratic-tutor`](https://github.com/janestreet/agent_skills), MIT licensed.
