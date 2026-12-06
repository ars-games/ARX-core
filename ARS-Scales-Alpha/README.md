# ARS — Scale Architecture

**Alpha material · Public viewing only.** Original design by Michael Stuart (m.A.R.S.). [Public viewing notice](LICENSE.md).

ARS uses descriptor families, lexical grades, numerical ranks and recursive refinement to represent the same domain at different levels of detail. A scale is not necessarily numerical; identical terms in different scales do not establish equivalent values.

## Resolution views

| View | Content | Reference | JSON |
| --- | --- | --- | --- |
| Simple | Compact anchor terms | [Simple](documents/Scales_Simple_v1_3.md) | [JSON](json/Scales_Simple_v1_3.json) |
| Complex | Full lexical grades and modifiers | [Complex](documents/Scales_Complex_v1_3.md) | [JSON](json/Scales_Complex_v1_3.json) |
| Absolute | Tiers, ranks, thresholds and recursive coordinates | [Absolute](documents/Scales_Absolute_v1_3.md) | [JSON](json/Scales_Absolute_v1_3.json) |

**Ability — Simple**

No Function → Minimal → Poor → Average → Great → Exceptional → Unique → Heroic → Super Heroic → Mega

**Skill — Simple**

Knowledge of Skill → Trainee → Proficient → Expert → Master → Heroic → Super Heroic → Mega

**Difficulty — Simple**

Trivial → Easy → Average → Hard → Extremely Hard → Impossible → Heroic → Super Heroic → Miraculous

## Descriptor structure

```text
Dexterity::High::Average-High
Size > Large::Medium-Small
```

A categorical band differs from an intrinsic descriptor grade. Semantic components differ from refinements. [Descriptor architecture](documents/Descriptor_Architecture.md) explains the notation and the nine local coordinates of a containing band.

## Scale library

| Subject | Reference |
| --- | --- |
| 162 descriptor families / 544 values | [Descriptor families](documents/Descriptor_Families.md) · [JSON](json/Descriptor_Families.json) |
| Ability and Being ranks | [Reference](documents/Ability_and_Being_Ranks.md) |
| Skill scales | [Reference](documents/Skill_Scales.md) |
| Difficulty scales | [Reference](documents/Difficulty_Scales.md) |
| Dice and resolution scales | [Reference](documents/Dice_and_Resolution.md) |
| Item and material scales | [Reference](documents/Item_Scales.md) |
| Authority scales | [Reference](documents/Authority_Scales.md) |
| Mecha-A Simple | [Reference](documents/Mecha_A_Simple.md) · [JSON](json/Mecha_A_Simple.json) |

The [historical registry](json/Historical_Scales.json) retains the original extracted table structures, source locators and workbook context. The [historical index](documents/Historical_Scales.md) provides subject navigation. Historical variants are retained independently from the current descriptor system and game-specific scales.
