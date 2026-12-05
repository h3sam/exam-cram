# Decks

Reached from `SKILL.md` when building or extending the flashcard deck for a course's recall subskills. Done when every askable point in the recall scope has a card, a second agent has checked the deck against the sources, and `scripts/anki-deck` builds it without errors.

## What gets a card

A card holds one **askable point**: something an exam question could ask for directly.

- Definitions, classifications and lists.
- Who said or wrote what.
- Which verse or quote makes which point.
- Which scenario falls in which category.
- The conditions and traps of a procedure: which region, which approximation, which sign.
- Formulas the exam neither prints nor allows on a sheet.

Formulas the sheet or the paper already gives, derivations, and introduction or essay passages get no card. A procedure is practised as a problem, so it gets no card either. In a problem course, expect a small deck: tens of cards, not hundreds. In one student's record, about 500 formula cards did not carry a chained-problem exam, while a deck covering every askable point carried a memory course to about full marks.

## Writing cards

- **One point per card.** A list of up to about 5 becomes cloze deletions in one note, one deletion per item. A longer list is split by subgroup.
- **The exam's wording and language.** When the student studies in one language and sits the exam in another, put the exam's term on the front and both terms on the back.
- **The front asks, the back answers.** The front must not contain the answer, and it should read as a question the student could meet.
- **Tier every card.** `core` for points an exam is likely to ask, `supporting` for the rest, `trivia` for notation and wording. New cards appear core first.
- **Cite the source** on each card: slide, page, or pamphlet section.

## Format and build

Cards live in `anki/*.toml`. One file holds the `[deck]` table, and any file can hold `[[card]]` tables; one file per lecture or batch works well. The full field list is in the script's header (`scripts/anki-deck --help`).

```toml
[deck]
name = "Physics 1"
rtl = false

[[card]]
kind = "basic"
tier = "core"
lecture = "L05"
front = "On a ramp at angle θ, the normal force on a block is?"
back = "N = mg·cos θ (not mg)"
source = "Lecture 5, slide 12"

[[card]]
kind = "cloze"
tier = "supporting"
text = "Newton's laws: 1st {{c1::inertia}}, 2nd {{c2::F = ma}}, 3rd {{c3::action–reaction}}"
```

Check the deck, then build it. The script runs through `uv`, which installs `genanki` on first use. No Anki install is needed.

```
scripts/anki-deck study/physics-1/anki --check
scripts/anki-deck study/physics-1/anki
```

The `.apkg` lands in the deck folder. The student imports it in desktop Anki or AnkiDroid, or uploads it at ankiweb.net. Each note's id comes from its front, so after editing cards the student re-imports the whole deck: changed answers update in place and review history is kept.

When generating a large deck, split the source between agents by lecture, then have one more agent review every core card against the sources, recomputing every number, before the build.
