# Complete ARS Character Structure — Alpha

See [README.md](README.md) for scope and source references.

```text
ARS Player Character [status = AUTHORITATIVE_ACTIVE]
├── Being [The effect and impact of a person's physical being.]
│   ├── Race
│   │   ├── Type
│   │   ├── Idiotype
│   │   └── Variation
│   ├── Physical Bodily Details
│   │   ├── Mass
│   │   │   └── Physique (State)
│   │   │       └── Size
│   │   │           ├── Stature
│   │   │           ├── Breadth
│   │   │           └── Depth
│   │   └── Structure
│   │       ├── Internal
│   │       ├── External
│   │       ├── Appendages
│   │       │   ├── Sensory
│   │       │   ├── Critical
│   │       │   ├── Trunks
│   │       │   ├── Prehensile
│   │       │   ├── Motor
│   │       │   ├── Defensive
│   │       │   └── Offensive
│   │       └── Systems for Operation
│   │           ├── Endo-Hormonal-Chemical
│   │           ├── Cognition
│   │           ├── Sensory
│   │           ├── Respiratory
│   │           ├── Circulatory
│   │           ├── Pulmonary-Respiratory
│   │           └── Cardio-Vascular
│   └── Life
│       ├── Body
│       │   ├── Strength [balance = Power]
│       │   ├── Fitness [balance = Depth]
│       │   ├── Agility / Dexterity
│       │   │   ├── Reflexes
│       │   │   ├── Coordination [balance = Versatility]
│       │   │   └── Speed
│       │   └── Perception [balance = Sense]
│       ├── Mind
│       │   ├── Concentration [balance = Power]
│       │   ├── Intelligence
│       │   │   ├── Reason [balance = Versatility]
│       │   │   ├── Knowledge [A measure of Learning, Education, and Experience. | status = USER_DECLARED]
│       │   │   └── Memory [balance = Depth]
│       │   ├── Ingenuity
│       │   └── Awareness [balance = Sense]
│       ├── Heart
│       │   ├── Faith
│       │   │   ├── Drive [balance = Power]
│       │   │   └── Discipline [balance = Depth]
│       │   ├── Personality [balance = Versatility]
│       │   └── Empathy [balance = Sense]
│       ├── Soul
│       │   ├── Presence [balance = Power]
│       │   ├── Essence [balance = Depth]
│       │   ├── Luck [balance = Versatility]
│       │   └── Intuition [balance = Sense]
│       ├── Derived
│       │   ├── Body
│       │   │   ├── Might
│       │   │   ├── Mobility
│       │   │   └── Prowess
│       │   ├── Mind
│       │   │   ├── Intellect
│       │   │   ├── Psyche
│       │   │   └── Creativity
│       │   ├── Heart
│       │   │   ├── Determination
│       │   │   ├── Attention
│       │   │   ├── Eloquence
│       │   │   ├── Understanding
│       │   │   └── Will
│       │   └── Soul
│       │       ├── Focus
│       │       └── Sixth Sense
│       └── Open for Use
│           ├── Body
│           │   ├── Senses
│           │   ├── Move
│           │   └── Fortitude
│           ├── Heart
│           │   ├── Wisdom
│           │   ├── Insight
│           │   └── Willpower
│           └── Unclassified
│               └── Attractiveness
├── Balance System
│   ├── axes
│   │   ├── Power
│   │   ├── Depth
│   │   ├── Versatility
│   │   └── Sense
│   ├── Body
│   ├── Mind
│   ├── Heart
│   └── Soul
├── Foundational Aspect and Base Attribute terminology
│   ├── Foundational Aspect [status = USER_DECLARED]
│   │   ├── Mind
│   │   ├── Heart
│   │   ├── Body
│   │   └── Soul
│   └── Base Attribute [status = USER_DECLARED]
│       └── Declared examples
│           ├── Strength
│           ├── Fitness
│           └── Dexterity
├── Combat [status = USER_DECLARED_ACTIVE]
│   ├── Accuracy
│   │   └── Tracking
│   └── Posture
│       └── Momentum [Measure]
├── Active unplaced structures
│   ├── Stamina [status = USER_DECLARED_ACTIVE]
│   │   ├── short term
│   │   ├── medium term
│   │   ├── long term
│   │   └── recovery
│   ├── Reach [status = USER_DECLARED_ACTIVE]
│   │   ├── horizontally
│   │   ├── laterally
│   │   └── vertically
│   ├── Carrying Capacity [status = USER_DECLARED_ACTIVE]
│   │   ├── lift
│   │   ├── push
│   │   ├── carry
│   │   ├── drag
│   │   ├── encumberance
│   │   └── encumberance class
│   ├── Magic [status = USER_DECLARED_ACTIVE]
│   │   ├── mana
│   │   ├── catalysts
│   │   ├── power
│   │   ├── resistance
│   │   ├── skills
│   │   │   ├── accuracy
│   │   │   ├── offence
│   │   │   ├── defence
│   │   │   └── utility
│   │   └── quadrangle
│   │       ├── power
│   │       │   └── conversion
│   │       ├── depth
│   │       │   └── capacity
│   │       ├── versitilty
│   │       │   └── accuracy
│   │       └── sense
│   │           └── spell focus
│   ├── Psionics [status = USER_DECLARED_ACTIVE]
│   │   ├── psi
│   │   ├── power
│   │   ├── resistance
│   │   ├── skills
│   │   │   ├── accuracy
│   │   │   ├── offence
│   │   │   ├── defence
│   │   │   └── utility
│   │   └── quadrangle
│   │       ├── power
│   │       │   └── conversion
│   │       ├── depth
│   │       │   └── capacity
│   │       ├── versitilty
│   │       │   └── accuracy
│   │       └── sense
│   │           └── psi focus
│   ├── Healing [status = USER_DECLARED_ACTIVE]
│   │   └── recovery rate
│   └── Actions and Activities [status = USER_DECLARED_ACTIVE]
│       ├── initiative
│       ├── interrupt resistance
│       │   ├── physical
│       │   │   ├── gross
│       │   │   └── fine
│       │   ├── mental
│       │   ├── spiritual
│       │   └── emotional
│       ├── interrupt ability
│       │   ├── physical
│       │   │   ├── gross
│       │   │   └── fine
│       │   ├── mental
│       │   ├── spiritual
│       │   └── emotional
│       ├── concurent actions
│       ├── actions
│       │   ├── instant
│       │   ├── fast
│       │   ├── short
│       │   ├── medium
│       │   ├── long
│       │   └── planned/staged
│       └── Attack requirements [status = USER_DECLARED_ACTIVE]
│           └── Required fields
│               └── interrupt scale
├── Other player-character fields
│   ├── Combat Hardeness [How hardboiled you are in combat.]
│   ├── Languages
│   ├── Name
│   ├── Legendary Feat Points
│   ├── Traits
│   ├── Mutations
│   ├── Skills
│   ├── Equipment
│   ├── Armor
│   ├── Weapons
│   └── Techniques
├── Character TODO subjects [status = TODO]
│   ├── Education
│   ├── Health
│   ├── Mental Health
│   ├── Combat Hardeness
│   ├── Sanity
│   ├── Stress
│   ├── Equiptment Encumberance Capacity
│   ├── Equipment Bulk
│   ├── Weight
│   ├── Physical llness
│   ├── Permanent Injuries
│   ├── Mental Illness
│   ├── Mental Trauma
│   ├── Lift Weight
│   ├── Carry Weight
│   └── Languages
├── Value-record pattern [status = USER_DECLARED_ACTIVE]
│   ├── fields
│   │   ├── Base
│   │   ├── Modifiers
│   │   ├── Working Total
│   │   ├── Measure
│   │   ├── Status
│   │   └── Meta
│   └── Superseded fields
│       └── 1 [etc. | status = SUPERSEDED_USER_CORRECTION]
├── Size calculation dependencies
│   └── Size [status = USER_DECLARED]
│       ├── Important when calculating
│       │   ├── Might
│       │   ├── Mobility
│       │   ├── Stride
│       │   └── Reach
│       └── Classification notes
├── Folding and composition
├── Ruleset detail ladder
│   ├── simulation
│   │   ├── body
│   │   │   ├── Strength
│   │   │   ├── Fitness
│   │   │   ├── Perception
│   │   │   ├── Coordination
│   │   │   ├── Reflexes
│   │   │   └── Speed
│   │   ├── mind
│   │   │   ├── Reason
│   │   │   ├── Concentration
│   │   │   ├── Ingenuity
│   │   │   ├── Awareness
│   │   │   ├── Learning
│   │   │   └── Memory
│   │   ├── heart
│   │   │   ├── Personality
│   │   │   ├── Drive
│   │   │   ├── Discipline
│   │   │   └── Empathy
│   │   └── soul
│   │       ├── Luck
│   │       ├── Essence
│   │       ├── Presence
│   │       └── Intuition
│   ├── Advanced balanced
│   │   ├── body
│   │   │   ├── Strength
│   │   │   ├── Fitness
│   │   │   ├── Perception
│   │   │   └── Coordination
│   │   ├── mind
│   │   │   ├── Reason
│   │   │   ├── Concentration
│   │   │   ├── Ingenuity
│   │   │   └── Awareness
│   │   ├── heart
│   │   │   ├── Personality
│   │   │   ├── Drive
│   │   │   ├── Discipline
│   │   │   └── Empathy
│   │   └── soul
│   │       ├── Luck
│   │       ├── Essence
│   │       ├── Presence
│   │       └── Intuition
│   ├── advanced
│   │   ├── body
│   │   │   ├── Strength
│   │   │   ├── Fitness
│   │   │   ├── Perception
│   │   │   └── Coordination
│   │   ├── mind
│   │   │   ├── Reason
│   │   │   ├── Concentration
│   │   │   └── Ingenuity
│   │   ├── heart
│   │   │   ├── Personality
│   │   │   ├── Drive
│   │   │   └── Empathy
│   │   └── soul
│   │       ├── Luck
│   │       ├── Presence
│   │       └── Intuition
│   ├── elementary
│   │   ├── body
│   │   │   ├── Strength
│   │   │   ├── Fitness
│   │   │   ├── Perception
│   │   │   └── Coordination
│   │   ├── mind
│   │   │   └── Reason
│   │   ├── heart
│   │   │   └── Personality
│   │   └── soul
│   │       └── Luck
│   ├── basic
│   │   └── Aspects only
│   │       ├── Life
│   │       ├── Body
│   │       ├── Mind
│   │       ├── Heart
│   │       └── Soul
│   └── fundamental
│       └── Aspects only
│           └── Life
├── Promoted ability configurations
│   ├── Expanded ability source
│   │   ├── Body
│   │   │   ├── Strength
│   │   │   │   ├── Lift
│   │   │   │   └── Carry
│   │   │   ├── Fitness
│   │   │   ├── Agility
│   │   │   │   ├── Coordination
│   │   │   │   ├── Reflex
│   │   │   │   └── Speed
│   │   │   └── Perception
│   │   ├── Mind
│   │   │   ├── Concentration
│   │   │   ├── Intelligence
│   │   │   │   ├── Reason
│   │   │   │   ├── Ingenuity
│   │   │   │   ├── Knowledge
│   │   │   │   └── Memory
│   │   │   └── Awareness
│   │   ├── Heart
│   │   │   ├── Drive
│   │   │   ├── Discipline
│   │   │   ├── Insight
│   │   │   └── Personality
│   │   ├── Soul
│   │   │   ├── Presence
│   │   │   ├── Essence
│   │   │   ├── Luck
│   │   │   └── Intuition
│   │   ├── Secondary
│   │   │   ├── Might
│   │   │   ├── Mobility
│   │   │   ├── Prowess
│   │   │   ├── Attention
│   │   │   ├── Psyche
│   │   │   ├── Intellect
│   │   │   ├── Eloquence
│   │   │   ├── Determination
│   │   │   ├── Understanding
│   │   │   ├── Focus
│   │   │   ├── Sixth Sense
│   │   │   ├── Will
│   │   │   └── Wisdom
│   │   └── Added
│   │       ├── Faith
│   │       └── Attractiveness
│   ├── 12 stat character
│   │   ├── Body
│   │   │   ├── Strength
│   │   │   ├── Fitness
│   │   │   └── Agility
│   │   ├── Mind
│   │   │   ├── Concentration
│   │   │   ├── Intelligence
│   │   │   └── Awareness
│   │   ├── Heart
│   │   │   ├── Discipline
│   │   │   ├── Personality
│   │   │   └── Empathy
│   │   ├── Soul
│   │   │   ├── Essence
│   │   │   ├── Luck
│   │   │   └── Intuition
│   │   └── Secondary
│   │       ├── Body
│   │       │   ├── Might
│   │       │   ├── Mobility
│   │       │   └── Prowess
│   │       ├── Mind
│   │       │   ├── Psyche
│   │       │   ├── Intellect
│   │       │   └── Attention
│   │       ├── Heart
│   │       │   ├── Will
│   │       │   ├── Insight
│   │       │   └── Eloquence
│   │       └── Soul
│   │           ├── Focus
│   │           ├── Wisdom
│   │           └── Sixth Sense
│   ├── Full fledged combat rpg
│   │   ├── Foundational Aspects
│   │   │   ├── Body
│   │   │   ├── Heart
│   │   │   ├── Mind
│   │   │   └── Soul
│   │   └── Abilities
│   │       ├── Might
│   │       ├── Prowess
│   │       ├── Mobility
│   │       ├── Attention
│   │       ├── Psyche
│   │       ├── Will
│   │       └── Luck
│   ├── 16 ability
│   │   ├── Body
│   │   │   ├── Strength
│   │   │   ├── Fitness
│   │   │   ├── Agility
│   │   │   └── Perception
│   │   ├── Mind
│   │   │   ├── Reason
│   │   │   ├── Creativity
│   │   │   ├── Concentration
│   │   │   └── Awareness
│   │   ├── Heart
│   │   │   ├── Discipline
│   │   │   ├── Drive
│   │   │   ├── Personality
│   │   │   └── Empathy
│   │   ├── Soul
│   │   │   ├── Focus
│   │   │   ├── Essence
│   │   │   ├── Luck
│   │   │   └── Intuition
│   │   └── Secondary
│   │       ├── Body
│   │       │   ├── Might
│   │       │   ├── Prowess
│   │       │   └── Mobility
│   │       ├── Mind
│   │       │   ├── Attention
│   │       │   ├── Intellect
│   │       │   └── Psyche
│   │       ├── Heart
│   │       │   ├── Eloquence
│   │       │   ├── Will
│   │       │   └── Insight
│   │       └── Soul
│   │           ├── Presence
│   │           ├── Wisdom
│   │           └── Sixth Sense
│   ├── 8 ability
│   │   ├── Foundational Aspects
│   │   │   ├── Body
│   │   │   ├── Heart
│   │   │   ├── Mind
│   │   │   └── Soul
│   │   └── Abilities
│   │       ├── Might
│   │       ├── Prowess
│   │       ├── Intellect
│   │       ├── Attention
│   │       ├── Eloquence
│   │       ├── Will
│   │       ├── Wisdom
│   │       └── Sixth Sense
│   ├── 6 ability
│   │   ├── Foundational Aspects
│   │   │   ├── Body
│   │   │   ├── Heart
│   │   │   ├── Mind
│   │   │   └── Soul
│   │   └── Abilities
│   │       ├── Might
│   │       ├── Prowess
│   │       ├── Intellect
│   │       ├── Attention
│   │       ├── Will
│   │       └── Sixth Sense
│   └── 4 ability
│       ├── Foundational Aspects
│       │   ├── Body
│       │   ├── Mind
│       │   ├── Heart
│       │   └── Soul
│       └── Ability Sets
│           ├── 1
│           │   ├── Prowess
│           │   ├── Intellect
│           │   ├── Will
│           │   └── Sixth Sense
│           ├── 2
│           │   ├── Prowess
│           │   ├── Insight
│           │   ├── Eloquence
│           │   └── Focus
│           ├── 3
│           │   ├── Might
│           │   ├── Intellect
│           │   ├── Will
│           │   └── Luck
│           └── 4
│               ├── Prowess
│               ├── Intellect
│               ├── Eloquence
│               └── Wisdom
├── Advancement
│   ├── Development points per adventure [3 to 5]
│   ├── Cost example [3 points: choose 1 new profession, 2 new talents, or 3 new interests]
│   ├── Development times
│   ├── Timing note [Traits apply immediately except mutations; mutations, skills, and abilities take time to develop.]
│   └── status [AUTHORITATIVE_ACTIVE]
└── Mecha-A Game [status = AUTHORITATIVE_ACTIVE | operator mecha relationship = UNRESOLVED]
    ├── Human component
    │   ├── Category terminology [status = UNRESOLVED]
    │   │   └── Candidate terms
    │   │       ├── Personnel
    │   │       ├── Crew
    │   │       ├── Operator
    │   │       └── Operators
    │   ├── roles [status = USER_DECLARED_MERGED_MECHA_A_ROLE_SET]
    │   │   ├── Officer
    │   │   ├── Specialist
    │   │   ├── Pilot
    │   │   ├── Mechanic
    │   │   ├── Operator
    │   │   └── Infantry
    │   ├── Base attribute scales
    │   │   ├── Physique
    │   │   ├── Psyche
    │   │   ├── Drive
    │   │   └── Spirit
    │   ├── integrity
    │   │   └── levels
    │   │       ├── Light
    │   │       ├── Heavy
    │   │       ├── Critical
    │   │       └── Mortal
    │   └── advanced
    │       └── Applied attributes
    │           ├── Might
    │           ├── Mobility
    │           ├── Attention
    │           ├── Vigor
    │           ├── Ingenuity
    │           ├── Will
    │           ├── Focus
    │           └── Luck
    ├── Optional or paired Mecha component
    │   ├── mark
    │   ├── Size measures [status = USER_DECLARED_BOTH_ACTIVE_DISTINCT]
    │   │   ├── Chassis Size
    │   │   └── Fully Equipped Size
    │   ├── Target sizes [status = USER_DECLARED_ACTIVE]
    │   │   ├── Tiny [human sized]
    │   │   │   ├── small
    │   │   │   ├── medium
    │   │   │   └── large
    │   │   ├── Small
    │   │   │   ├── small
    │   │   │   ├── medium
    │   │   │   └── large
    │   │   ├── Medium
    │   │   │   ├── small
    │   │   │   ├── medium
    │   │   │   └── large
    │   │   └── Large
    │   │       ├── small
    │   │       ├── medium
    │   │       └── large
    │   ├── Base attribute scales
    │   │   ├── Engine
    │   │   │   └── fields
    │   │   │       └── Engine Type
    │   │   ├── CPU
    │   │   │   └── fields
    │   │   │       └── System Type
    │   │   ├── Chassis
    │   │   │   └── fields
    │   │   │       ├── Type
    │   │   │       └── Size
    │   │   └── Autonomy
    │   │       └── fields
    │   │           └── OS
    │   ├── integrity
    │   └── advanced
    │       └── Applied attributes
    │           ├── Power
    │           ├── Mobility
    │           ├── Calculation Speed
    │           └── Machine Intelligence
    ├── Mecha-A Simple [status = USER_DECLARED_ACTIVE]
    │   ├── Abilities — Scale 5
    │   │   ├── Negligible
    │   │   ├── Terrible
    │   │   ├── Average
    │   │   ├── Great
    │   │   └── Amazing
    │   ├── Unskilled [candidate index = 0 | -5 | modifier status = NOT_A_MODIFIER | index status = TENTATIVE_USER_INTERPRETATION]
    │   └── Skills — Scale 7
    │       ├── Apprentice [index = 1]
    │       ├── Trained [index = 2]
    │       ├── Junior [index = 3]
    │       ├── Veteran [index = 4]
    │       ├── Senior [index = 5]
    │       ├── Master [index = 6]
    │       └── Grand-Master [index = 7]
    ├── Shared ARS interfaces
    │   └── combat
    │       ├── Accuracy
    │       │   └── Tracking
    │       └── Posture
    │           └── Momentum [Measure]
    └── Unresolved Mecha-A design decisions
        ├── all derived formulas
        ├── operator-to-Mecha relationship mechanics
        ├── canonical category term for Personnel, Crew, Operator, or Operators
        ├── human wound capacities
        ├── Mecha Integrity derivation
        ├── physical boundaries and dimensions of Mecha-A target Mecha size and subdivision labels
        ├── whether the target size scale applies to Chassis Size, Fully Equipped Size, or both
        ├── Positioning effects
        └── skill and trait applicability
```
