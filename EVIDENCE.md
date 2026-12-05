# Why the rules are what they are

Two sources: one student's record across four midterms with this kind of agent, and the controlled research on learning and AI tutoring. Read this when the student questions a rule or wants to change the method. A rule with field evidence and research behind it should only change on new evidence.

## Field record: one student, Nov–Dec 2026

An electrical-engineering undergraduate prepared for four midterms over about three weeks with an agent acting as examiner. The data: 18 sessions, 372 of the student's messages, session logs, practice files and two post-mortems.

| Exam | Preparation | Result |
|---|---|---|
| Analog circuits (chained circuit problems, two-sided A4 sheet) | First passes squeezed into the last 6 days; mostly single-concept drills; a new formula sheet finished the morning of the exam | Very poor (about 10% estimated). One question never reached |
| Semiconductor physics (formulas printed on the paper) | One-night run of real past-exam questions and the professor's hinted question; a full solution on request, then a similar problem | Good; one 5-mark question missed |
| General-education course (34-page pamphlet) | Spaced flashcards covering every askable point, two passes | About full marks |
| Laser electronics (past papers available) | Past-paper problem families, closed-book | 62.5% |

What the record shows, and the rule each finding produced:

- **Unit and order-of-magnitude slips were the most common error.** They showed up in at least four practice sessions and in the exam itself: a capacitance written 100× too small, a length off by 10, a current off by 100, 1e4 typed for 1e14. In the circuits exam, a unit slip gave a current that put the source above the gate, and no check caught it. That bad value then broke two more parts. → unit line and sanity line.
- **Practice didn't match the exam.** Timed practice was one formula and one lecture at a time, but the exam chained 3–4 stages, so one early error cost a whole question. The student called the plug-in problems "too easy" twice, a day before scoring about 10% on the chained exam. → compound problems at exam level.
- **Knowing a formula is not finding it.** A formula the exam needed was on the student's own sheet, and they didn't find it under pressure. Reading from a new sheet "made me slow as hell". → organise the sheet by problem type, plus disguised problems and the first-move drill, so recognition gets trained on real problem statements.
- **Without a brief, the slides were noise.** "The slides are riddled with formulas and I can't pick apart what I need." "The textbook notes have a ton of formulas and I just can't see what I should learn." → the brief, pointing at exact equations.
- **Blank-page recall felt pointless for a problem course.** "I'm struggling with seeing the point of recall without any problems present." → blank-page recall is dropped. Problem subskills get their retrieval from problems, recall subskills from flashcards.
- **Two kinds of course needed two routines.** The memory course went to about full marks on spaced flashcards alone. The circuits course, drilled one formula at a time with hundreds of formula cards, collapsed on chained questions. In the student's words: memorising courses want spaced flashcards, problem courses want "a complex, compound problem, and going more elementary from that point". → recall and problem labels per subskill, each with its own routine.
- **Missing basics stalled compound problems.** On frequency response, the student's pretests came back blank ("I barely remember the Miller estimate… I don't know what a midband gain is"), and that lecture had to be taught from scratch before any compound problem could start. → the prerequisite gate at level 2.
- **Being overwhelmed was fixed by a worked example, then a similar problem.** "Where can I see a solved example so the gears start going?" "Solve this one for me, then I'll solve another 30 minutes later." → hint ladder, and a worked example for each new procedure.
- **Perfectionism cost breadth.** The first session spent about 25 turns on a low-weight lecture while seven others sat untouched. The student said so themselves ("this setup is going for a perfectionist route") and later pushed for breadth twice ("let's cover more instead of perfection"). → breadth-first, and "done for now" at 4 of 5.
- **The plan slipped about a week.** A two-week plan from mid-November never ran on time, and most lectures got their first pass in the final days. → the current track, and planning with real hours.
- **The student kept asking how ready they were.** "How much of the corpus have we covered, weighted?" came up three times. → the skill map with weights.
- **Exam language was a shock.** The student studied in English, and the paper was in Persian. Two technical terms ("linear" and "saturation" for the triode and saturation regions) caused a stall mid-exam. → the exam's language on the problem page, and both terms on the sheet.
- **Energy and state decided the output.** Focus dropped after about an hour of one-question turns. A sleep-deprived day produced "my horrendous efficiency". The circuits exam started with a stimulant and coffee on an empty stomach. → batching, the energy rule, and the exam-day protocol.
- **Tone.** "Stop with the motivating stuff." "No five-year-old explanations." → plain tone.
- **Homework written by agents built nothing**, and the student later asked for it to go through them first. → the student attempts homework before any agent writes it up.
- **Generated material, mixed results.** Agents wrote about 900 flashcards and 73 practice problems in one afternoon, and review agents still found errors to fix. The flashcards worked for the fact-heavy course and did not carry the chained-problem course. → match the material to the course, and review it before use.

One student is an anecdote, not a trial. Where the record and the research agree, the rule is strong. Where only the record supports a rule, treat it as a default the next student can override.

## Research

Citations stay brief; the effect sizes are from the meta-analyses named.

| Rule | Evidence |
|---|---|
| Closed-book problems and recall over rereading | Retrieval practice g = 0.50 in 222 classroom studies (Yang et al. 2021, *Psych. Bull.*). Rereading wins at 5 minutes and loses at 1 week while raising confidence (Roediger & Karpicke 2006) |
| Spaced re-tests at about day 2–3, about day 7, and before the exam | Best gap is 20–40% of the time to a test one week out, shorter for longer horizons (Cepeda et al. 2008). Successive relearning d = 1.52–4.19 (Rawson et al. 2018) |
| Mixed problems from day 7 on | Interleaved math homework 61% vs 38% a month later, d = 0.83 (Rohrer et al. 2020) |
| A worked example before problems on a new procedure | Expertise reversal (Kalyuga et al. 2003). Example-then-problem beat problems alone on circuit troubleshooting (van Gog et al. 2011). Worked examples g = 0.48 (Barbieri et al. 2023) |
| Whole compound problems first, with part-practice only for the stage that keeps failing | The 4C/ID model of complex learning builds training on whole, realistic tasks, and adds part-task practice only for the routine sub-skills inside them (van Merriënboer, Clark & de Croock 2002, *ETR&D*; van Merriënboer & Kirschner, *Ten Steps to Complex Learning*) |
| Flashcards scheduled by an algorithm for recall subskills | Successive relearning and spacing above; FSRS, a scheduler you can turn on in Anki's deck options, fits each card's interval to the student's own review history |
| The cold pretest before reading | Prequestions g = 0.54–0.66 for the material asked about, about 0 for other material (St Hilaire et al. 2024; King-Shepard et al. 2025), so the pretest must be exam-shaped |
| Feedback names the first wrong step | Explanatory feedback 0.49 vs 0.05 for right/wrong (Van der Kleij et al. 2015) |
| The hint ladder, and the student going first | Answer-giving AI raised practice scores and lowered exam scores by 17%; a hints-only tutor avoided the harm (Bastani et al. 2025, *PNAS*). Gains held for students who asked AI to explain rather than to produce (Contractor & Reyes 2026; Lehmann et al. 2025) |
| The student marks suspected errors before feedback | AI feedback reduced self-evaluation, "metacognitive laziness" (Fan et al. 2025) |
| Levels rise only on delayed, unprompted checks | Students misjudge "it makes sense"; rereading and answer-giving AI both raised confidence without learning (Roediger & Karpicke 2006; Bastani et al. 2025) |
| Checking generated answers with code | 32% of ChatGPT hints failed quality checks before mitigation (Pardos & Bhandari 2024) |
| Sleep over all-nighters | Sleep loss before learning g = 0.62 worse memory, after learning g = 0.28 (Newbury et al. 2021) |
| One step per turn in Teach | Step-based tutors d = 0.76, close to human tutors at 0.79 (VanLehn 2011) |

The Socratic pieces of grill mode (narrowing questions, pushing back on right answers, the two-check level rule) are adapted from Jane Street's `socratic-tutor` skill (github.com/janestreet/agent_skills, MIT).
