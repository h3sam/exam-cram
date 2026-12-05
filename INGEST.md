# Ingest: past exams, homework and quizzes

Reached from `SKILL.md` when the student shares course papers to study from: past exams, sample questions, quizzes, homework sets, or keys. Done when every question in the material is recorded with its fields, the skill map's weights and labels reflect it, and every statement is filed in `bank/`.

1. **Sort the material.** Name each item by kind (past exam, sample, quiz, homework), year and professor. A paper set by the current professor is the strongest evidence. A key or solution file is a solution, never a statement. Read scanned pages as images. Text extraction scrambles formulas and right-to-left scripts.
2. **Split into questions.** For each question, record these in a table in `bank/index.md`:
   - source and number;
   - marks;
   - the subskills it uses;
   - its label (recall or problem);
   - its format (computation, derivation, sketch, multiple choice, short answer, essay);
   - its stages, the number of steps it chains (for example "bias → region → gain → pole" is 4).
3. **Update the triage and the map.**
   - Reweight each subskill by the share of marks it drew across the papers, recent papers counting most.
   - Label each subskill by the format its questions took.
   - Add any subskill the papers ask about that the map lacks.
   - Record what you learned about the exam's shape in the triage: length, marks per question, how many stages a typical question chains, the language, which formulas were printed.
4. **File the statements.** One file per question in `bank/`, in the exam's language, with the given values as printed. Solutions go in `bank/solutions/`, and every agent keeps them closed until the student has attempted the question. Where a homework key exists, check it with code and note any error you find beside the solution.
5. **Keep one paper unseen.** Mark the most recent full past exam as the mock paper in `bank/index.md`. Use none of its questions in practice until the mock.
6. **Report** to the student in a few lines:
   - what the papers weight;
   - the typical question shape;
   - which subskills changed weight or label;
   - which paper is held back for the mock.
