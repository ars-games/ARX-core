# Four-Axis Character Structure and Role-Playing Scale Design Reference

# ARX Core

**Alpha · Design reference · Markdown and JSON**  
Original design by **Michael Stuart**. See the [public viewing notice](ARS-Scales-Alpha/LICENSE.md).

How do you describe the same thing at the right level of detail without changing what it means? A quick judgment at the table might need one word. A designer might need the words in between. A reference record might also need to say which tier that word belongs to, which rank it has in that table, and how it can be refined.

This alpha contains two design references. [ARS Scale Architecture](ARS-Scales-Alpha/README.md) documents descriptors, abilities, skills, and difficulty. [ARS Character Profile Structure Alpha](ARS-Character-Profile-Structure-Alpha/README.md) documents the player-character model and Mecha-A Game.

## Reference collections

- [ARS Scale Architecture](ARS-Scales-Alpha/README.md) covers descriptors, ability and skill scales, difficulty, and historical tables.
- [ARS Character Profile Structure Alpha](ARS-Character-Profile-Structure-Alpha/README.md) covers the ARS player-character structure and Mecha-A Game. See the [character tree](ARS-Character-Profile-Structure-Alpha/COMPLETE_CHARACTER_STRUCTURE.md) and [matching JSON](ARS-Character-Profile-Structure-Alpha/complete_character_structure.json).
- [ARS REDUX website](https://ars-games.github.io/) introduces the design, Story Systems, and Twin Suns.

## Start with the question you're asking

| I want to… | Start here |
| --- | --- |
| Make a quick description without extra subdivisions | [Simple scale](ARS-Scales-Alpha/documents/Scales_Simple_v1_3.md) · [JSON](ARS-Scales-Alpha/json/Scales_Simple_v1_3.json) |
| Tell neighboring grades or skill stages apart | [Complex scale](ARS-Scales-Alpha/documents/Scales_Complex_v1_3.md) · [JSON](ARS-Scales-Alpha/json/Scales_Complex_v1_3.json) |
| Keep the containing tier, rank or threshold metadata, and refinements where the source defines them | [Absolute scale](ARS-Scales-Alpha/documents/Scales_Absolute_v1_3.md) · [JSON](ARS-Scales-Alpha/json/Scales_Absolute_v1_3.json) |
| See what a descriptor address means | [Descriptor architecture](ARS-Scales-Alpha/documents/Descriptor_Architecture.md) |
| Find the vocabulary for a particular quality | [Descriptor families](ARS-Scales-Alpha/documents/Descriptor_Families.md) · [JSON registry](ARS-Scales-Alpha/json/Descriptor_Families.json) |

Simple, Complex, and Absolute are **views at different resolutions**. Start with the least detail the question needs. Moving from Simple to Complex can reveal distinctions that Simple deliberately drops; it cannot recover a more specific value that was never recorded. A rank in one table is not a universal score.

## Read one descriptor

Start with the source example `Size > Large::Medium-Small`:

```text
Size
  > Large             containing band
    ::Medium-Small    position within that band
```

The object stays in **Large**. The refinement narrows the description *within* that band. It does not assign a weight, a measurement, or a grade in some other family. Those can be carried separately when known. Likewise, the architecture treats Reflex Speed and Coordination as components of Dexterity, not as successive grades of Dexterity.

This is why the scale family matters. A reader can see `Average` in both an ability ladder and a difficulty ladder. One describes capability and the other a challenge. Matching words are not a conversion rule.

## Consult the source records without merging them

- **Historical tables:** [Historical scales index](ARS-Scales-Alpha/documents/Historical_Scales.md) and [source registry](ARS-Scales-Alpha/json/Historical_Scales.json) cover Ability and Being ranks, Skill, Difficulty, Dice and Resolution, Items and Materials, and Authority. Keep a table's source and scope with any value you quote.
- **Recorded differences:** The [Complex ability reference](ARS-Scales-Alpha/documents/Scales_Complex_v1_3.md#complex-ability-scale) notes that two source tables reverse the final two heroic labels at ranks 14 and 15. The documentation records the difference rather than silently choosing a universal order.
- **Game-specific configuration:** [Mecha-A Simple](ARS-Scales-Alpha/documents/Mecha_A_Simple.md) has its own [ability and skill definitions](ARS-Scales-Alpha/json/Mecha_A_Simple.json). Its vocabulary and indexes are not automatically mapped onto the general scales.

## Work with the files

Read the Markdown for meaning and context. Use the JSON when you need the structured records, source references, or original table rows. When citing a value, keep its **family, view or source table, and version** together. Preserve blanks and tentative entries as recorded; do not fill them by interpolation or turn them into game rules.

The Scale Architecture resolution documents are version **1.3.0**. The [release metadata](ARS-Scales-Alpha/release_metadata.json) records the alpha status and usage terms. The [public viewing notice](ARS-Scales-Alpha/LICENSE.md) covers both reference collections.
