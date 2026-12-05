# Decks

Done when every askable point in the recall scope has a card, a second agent has checked the cards against the sources, and the script builds the deck without errors.

## What gets a card

One askable point per card, meaning something an exam could ask for directly: a definition, a list, who said what, which case falls in which category, the conditions and traps of a procedure, or a formula the exam neither prints nor allows on a sheet.

Formulas the sheet gives, derivations and procedures get no card. Procedures are practised as problems. A problem course ends up with tens of cards, not hundreds.

- A list of up to about 5 items is one cloze note with one deletion per item.
- The front asks and the back answers. The front never contains the answer.
- Use the exam's wording. If the student studies in another language, put both terms on the back.
- Tier each card `core`, `supporting` or `trivia`. Core cards are shown first.
- Cite the slide or page.

## Format

Cards live in `anki/*.toml`. One file holds the `[deck]` table, and any file can hold `[[card]]` tables. `scripts/anki-deck --help` lists every field.

```toml
[deck]
name = "Physics 1"

[[card]]
kind = "basic"
tier = "core"
lecture = "L05"
front = "On a ramp at angle θ, the normal force on a block is?"
back = "N = mg·cos θ"
source = "Lecture 5, slide 12"

[[card]]
kind = "cloze"
tier = "supporting"
text = "Newton's laws: 1st {{c1::inertia}}, 2nd {{c2::F = ma}}, 3rd {{c3::action and reaction}}"
```

## Build

```
python3 scripts/anki-deck study/physics-1/anki --check
python3 scripts/anki-deck study/physics-1/anki
```

The script needs only Python 3.11 or newer. It writes an `.apkg` into the deck folder, which the student opens in Anki or AnkiDroid. Note ids come from the front, so importing an edited deck again updates the cards in place and keeps their review history.

For a large deck, split the lectures between agents, then have one more agent check every core card against the sources before the build.
