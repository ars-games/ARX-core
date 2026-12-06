# Descriptor architecture

**Alpha material · Public viewing only.** Michael Stuart (m.A.R.S.). [Rights notice](../LICENSE.md).

A descriptor can have a governing parent, a scalar grade, semantic components, a containing band or tier, local refinements and independently attached defining fields. A semantic component is not a finer grade of its parent.

## Intrinsic grade and containing band

```text
Body
+-- Dexterity
    +-- Reflex Speed     (semantic component)
    +-- Coordination     (semantic component)
```

```text
Dexterity::High::Average-High
Size > Large::Medium-Small
```

`>` enters the containing categorical band. `::` addresses the internal grade or refinement. `-` expresses a compound local grade. The containing band remains intact throughout local refinement.

## Local refinement within Large

| Small | Medium | Large |
| --- | --- | --- |
| Large::Small-Small | Large::Small-Medium | Large::Small-Large |
| Large::Medium-Small | Large::Medium-Medium | Large::Medium-Large |
| Large::Large-Small | Large::Large-Medium | Large::Large-Large |

Weight, condition, material, definition, measurements and qualifiers can remain independently attached. No numeric weight-to-grade conversion is specified.

## Resolution

- [Simple](Scales_Simple_v1_3.md): compact anchors.
- [Complex](Scales_Complex_v1_3.md): detailed lexical grades and modifier families.
- [Absolute](Scales_Absolute_v1_3.md): tier, rank, metadata and structural refinement.

Lower-resolution views need not preserve enough information for unique reconstruction of the higher-resolution state. Lexical ordering does not assert equal intervals.

*Source: Scales_Entire_Chat_Consolidated.md, sections 3–8; original v1.3 documents.*
