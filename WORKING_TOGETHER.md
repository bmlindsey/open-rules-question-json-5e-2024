# How the three formats work together

Three open formats cover different parts of fifth edition (2024) play. Each one works alone. Together, they let a question use a real character and point to the exact place where a rule is printed.

| Format | One file holds | It answers |
| --- | --- | --- |
| [Open Character JSON](https://github.com/bmlindsey/open-character-json-5e-2024) (OCJSON) | One character | How was this character built, what can they do, and with what numbers? |
| [Open Rules Reference JSON](https://github.com/bmlindsey/open-rules-reference-json-5e-2024) (ORRJSON) | An index of rules, called a corpus | Where is this rule or option printed? |
| [Open Rules Question JSON](https://github.com/bmlindsey/open-rules-question-json-5e-2024) (ORQJSON) | One question | What is the situation, what happens, and why? It is written for teaching the rules. |

None of them contains the text of the rules. You still need the books to read them.

## How they connect

```text
              ORQJSON question
             /                \
   takes numbers from      cites places in
           /                    \
   OCJSON character - - - - ORRJSON corpus
                same ids
```

- **Question to character.** A question can take a number straight from a character file, such as a Strength modifier.
- **Question to corpus.** A question can point to a rule in the corpus, and to one of the places where it is printed.
- **Character and corpus.** Neither file links to the other. They use the same ids, so an app can look up anything on a character sheet in the corpus.

Links go one way. Characters and corpora know nothing about questions, so you can add or change questions without touching them.

## Shared ids

Every spell, feat, rule or item has one id, and it is the same in both OCJSON and ORRJSON:

```text
5e-2024:spell/shield
```

The part before the colon is the prefix. It says whose rules they are, not where they are printed. Everything in the 2024 core rules has the prefix `5e-2024`, whichever book it is in. To see where a rule is printed, look at its citations. Homebrew and other publishers use prefixes of their own.

| To learn | See |
| --- | --- |
| How to build an id | OCJSON specification, section 3 |
| Which prefix and kind to use | ORRJSON specification, section 3 |

Questions use these ids when they point to a rule in a corpus. In the facts of a scenario, they use plain words instead, such as `prone`.

A character may own something that has no id, such as a homebrew item or a spell's material component. It then has only a name. An id that is missing from a corpus is not an error either, because a corpus does not have to cover everything.

## An example

[The stuck gate](https://github.com/bmlindsey/open-rules-question-json-5e-2024/blob/main/examples/stuck-gate.json) is a question about a character named Oda. She rolls an 11 on a DC 16 Strength (Athletics) check.

**1. The question names the character:**

```json
{
  "id": "oda",
  "name": "Oda Stonehand",
  "kind": "character",
  "record": { "collection": "characters", "id": "6c1de0a4-52a5-4c0e-9a55-0d4c1c1a7e01" }
}
```

**2. It takes her Strength modifier from her character file.** `pointer` is the path to the number in that file:

```json
{
  "label": "Strength modifier",
  "value": 3,
  "source": {
    "type": "record",
    "participant": "oda",
    "pointer": "/statistics/abilities/strength/modifier/value",
    "basis": "baseline"
  }
}
```

**3. It points to the rule in the corpus.** `ref` names the rule, and `citationId` names one of its printed places:

```json
{
  "id": "check",
  "role": "governing",
  "book": "phb-2024",
  "chapter": "Playing the Game",
  "heading": "Ability Checks",
  "page": 10,
  "ref": { "collection": "rules", "id": "5e-2024:rule/ability-check" },
  "citationId": "phb-play"
}
```

The question repeats the number and the page, so a person can read it without opening the other files. The checker confirms that they match.

## The bindings file

`characters` and `rules` above are only names. A **bindings file** says which files they stand for. It also records the exact version of each file and a checksum, which is a code that changes whenever the file does.

Only questions need a bindings file. The ORQJSON specification describes it in section 11.

## When something changes

| If you change | Then |
| --- | --- |
| A character | Update its checksum in the bindings. Look again at every question that uses the character |
| A page or heading in a corpus | Update the corpus version and checksum in the bindings. Correct the same place in every question that cites it, and raise the question's `revision` |
| An id | Change it in the corpus, the characters, the questions and any other list that uses it, all at once. Record the change in the changelog, or list the old id in `formerIds` |
| A question | Raise its `revision`. Nothing else needs to change |

Ids and formats may still change before version 1.0.0.

## Checking everything

Each project has its own checker, `scripts/validate.py`. Check your files in this order:

1. The characters, with the OCJSON checker.
2. The corpus, with the ORRJSON checker.
3. The questions, with the ORQJSON checker and your bindings file.

For example, in a copy of the ORQJSON project:

```sh
python scripts/validate.py --require-resolved --bindings examples/bindings.json examples/stuck-gate.json
```

With `--require-resolved`, a question fails if any of its links cannot be checked.

The checkers find broken links and numbers that do not match. They cannot tell whether a ruling is right or a page number is correct. Only a person with the book can.

Each project also runs an automatic check that the three formats still fit together. You can run it yourself with `scripts/compatibility.py` in the ORQJSON project.

## Which ones do you need?

| You want to | Use |
| --- | --- |
| Save or share a character | OCJSON |
| Look up where rules are printed | ORRJSON |
| Write a question that needs no character sheet | ORQJSON |
| Write a question about a particular character | ORQJSON and OCJSON |
| Show page numbers on a character sheet | OCJSON and ORRJSON |
| Build a full question bank with characters and checked citations | All three |

A list of topics to teach does not belong in any of these formats. Keep it with your question bank, and link it to the ids in the corpus.
