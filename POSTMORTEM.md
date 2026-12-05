# Post-mortem

Reached from `SKILL.md` after any exam or mock. Done when every lost mark has a tag, the failure chain is written down, and at most three changes are in `review.md` with dates.

1. **Collect.** Get the paper, the student's answers and the score, or whatever exists. A student who would rather not look at the paper again can give their recollection instead: what each question asked, how far they got, and where they stopped. That is enough.
2. **Reference answers.** Solve each question yourself, computing with code, so later practice can be checked against them. Store them under a heading in the course `README.md`.
3. **Tag every lost mark** K, U, C, R or S (definitions in `SKILL.md`), and add the counts to the tally.
4. **Failure chain.** Trace the first error forward: what it was, whether a unit or sanity line would have caught it, and how far it propagated. Look for these:
   - Unconverted units, then an absurd intermediate value carried on.
   - A formula on the sheet that the student didn't find (R).
   - Spiralling on one question and never reaching the next (S).
   - Practice that was single-concept while the exam chained stages.
   - The state on exam day: sleep, food, stimulants, anxiety.
5. **What worked.** Name what to keep, with its evidence (for example, "studied across 5 days instead of one night; the knowledge was there, execution broke").
6. **Changes.** At most three, each aimed at the leading tag, written into `review.md` and the calendar. A change that is only noted somewhere decays.
7. **Report.** Give the student the estimated score, the chain, the three changes and what the next exam (usually the final) adds to the scope. Keep it plain.
