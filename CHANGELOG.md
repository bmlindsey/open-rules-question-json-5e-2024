# Changelog

## 0.1.0 (draft)

The first version of the format, for fifth edition (2024). It includes:

- a [guide to the format](SPECIFICATION.md)
- a [guide to using it with the two related formats](WORKING_TOGETHER.md)
- schemas for questions, and for the bindings files that say where other files are
- a checker that finds missing parts, math mistakes and broken links
- ten example questions

With this version, a question can:

- describe a situation, ask an open question and explain the answer step by step
- say where each rule is printed: book, chapter, heading, entry and pages
- list the people, places, distances, conditions and dice involved
- show the math behind an answer
- use numbers from a character file or another file
- give results such as a hit, a failed save, damage, or a roll with Advantage or Disadvantage
- include homebrew abilities, skills, conditions and books

### Changes to the draft

- Ids from the 2024 core rules now have one prefix, `5e-2024:`. It replaces `srd-5.2:`, `phb-2024:`, `dmg-2024:` and `mm-2024:`. For example, `srd-5.2:rule/ability-check` is now `5e-2024:rule/ability-check`. If your questions, characters or rules lists use the old ids, change the prefix and leave the rest of the id as it is.
- The book code `srd-5.2.1`, for the System Reference Document (SRD), is gone. If a question cites the SRD, cite the same rule in another book instead. The other book codes, such as `phb-2024`, stay the same.
- The guide now recommends writing questions in your own words.
