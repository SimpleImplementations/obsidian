---
tags:
  - creature
---

*Gigante primigenio, ancestro sagrado de los goliaths, convertido en no-muerto por [[Orren el putrefacto]]. Nombre provisorio.*

```statblock
layout: 5e 2024
columnWidth: 340
name: Converted Primordial Goliath
size: Gargantuan
type: Undead
alignment: Chaotic Evil
initiative: "+8 (18)"
ac: 26
ac_class: "16 without the Stone Carving"
hp: 407
hit_dice: "22d20 + 176"
speed: "50 ft."
stats: [28, 14, 26, 6, 16, 18]
saves:
  - strength: 15
  - constitution: 14
  - wisdom: 9
skillsaves:
  - athletics: 15
  - perception: 9
  - intimidation: 10
damage_resistances: "Cold, Necrotic"
damage_immunities: "Poison"
condition_immunities: "Charmed, Exhaustion, Frightened, Poisoned"
senses: "Darkvision 120 ft., Passive Perception 19"
languages: "Understands Giant but only roars war cries"
cr: "20"
cr_detail: "PB +6"
traits:
  - name: Legendary Resistance (3/Day)
    desc: |-
      If the goliath fails a saving throw, it can choose to succeed instead.
  - name: Totem Carvings
    desc: |-
      Three ancestral carvings are embedded in the goliath's bones. Each one is an object with AC 18 and 40 hit points, immune to poison and psychic damage. A creature within reach of a carving can also tear it out as an action with a DC 18 Strength (Athletics) or Intelligence (Arcana) check.
      - **Stone Carving** (chest, reachable from the ground): while intact, the goliath gets +10 AC.
      - **Ancestor Carving** (skull, reachable only by climbing): while intact, Undying Ancestor works.
      - **Sky Carving** (hammer head): while intact, the goliath has Magic Resistance. It can only be targeted after Earthbreaker, by creatures within 5 feet of the impact point, until the start of the goliath's next turn.
  - name: Magic Resistance (Sky Carving)
    desc: |-
      The goliath has advantage on saving throws against spells and other magical effects.
  - name: Climbable Colossus
    desc: |-
      A Medium or smaller creature can climb onto the goliath with a DC 15 Strength (Athletics) or Dexterity (Acrobatics) check. While on it, the creature moves with the goliath and has advantage on attack rolls against it. At the end of each of the goliath's turns, each creature on it must succeed on a DC 20 Strength saving throw or fall, landing prone in an unoccupied space within 15 feet of the goliath.
  - name: Undying Ancestor (Ancestor Carving)
    desc: |-
      The goliath regains 30 hit points at the start of its turn if it has at least 1 hit point. If it takes radiant or fire damage, this trait doesn't function at the start of its next turn.
  - name: Primordial Rage
    desc: |-
      The first time the goliath is reduced to 203 hit points or fewer, it roars and enters a rage until it dies. While raging, it has resistance to bludgeoning, piercing, and slashing damage, its Ancestral Hammer deals an extra 7 (2d6) necrotic damage, and it can use Feast of the Fallen.
  - name: Ember Marrow
    desc: |-
      Whenever the goliath rolls damage, it deals an extra 7 (2d6) fire damage as part of that damage roll.
  - name: Siege Monster
    desc: |-
      The goliath deals double damage to objects and structures.
actions:
  - name: Multiattack
    desc: |-
      The goliath makes three Ancestral Hammer attacks. It can replace one of them with Boulder Hurl.
  - name: Ancestral Hammer
    desc: |-
      *Melee Attack Roll:* **+15**, reach 15 ft., one target. *Hit:* **31 (4d10 + 9) bludgeoning damage plus 7 (2d6) fire damage.** If the target is a Huge or smaller creature, it is pushed up to 15 feet straight away from the goliath.
  - name: Boulder Hurl
    desc: |-
      *Ranged Attack Roll:* **+15**, range 60/240 ft., one target. *Hit:* **31 (4d10 + 9) bludgeoning damage plus 7 (2d6) fire damage.** If the target is a Large or smaller creature, it has the Prone condition.
  - name: War Cry of the Dead Clan (Recharge 5–6)
    desc: |-
      *Wisdom Saving Throw:* **DC 18**, each creature of the goliath's choice within 60 feet that can hear it. *Failure:* **27 (6d8) psychic damage**, and the target has the Frightened condition until the end of its next turn. *Success:* Half damage only.
bonus_actions:
  - name: Call the Clan (Recharge 5–6)
    desc: |-
      Two [[Converted Goliath Ascendant|Converted Goliath Ascendants]] rise from the bones and offerings in unoccupied spaces within 30 feet of the goliath. They act immediately after the goliath in initiative.
  - name: Feast of the Fallen (Raging Only)
    desc: |-
      The goliath pulls the necrotic energy from one dead creature or destroyed undead within 60 feet. It regains 30 hit points, and the corpse crumbles to dust.
legendary_description: |-
  The goliath can take 3 legendary actions, choosing from the options below. Only one legendary action can be used at a time and only at the end of another creature's turn. The goliath regains spent legendary actions at the start of its turn.
legendary_actions:
  - name: Earthbreaker (1/Round)
    desc: |-
      The goliath brings its hammer down on a point within 15 feet of it. *Strength Saving Throw:* **DC 21**, each creature in a 20-foot-radius sphere centered on that point. *Failure:* **38 (7d10) bludgeoning damage plus 7 (2d6) fire damage**, and the target has the Prone condition. *Success:* Half damage only. The area becomes difficult terrain until cleared.
  - name: Hammer
    desc: |-
      The goliath makes one Ancestral Hammer attack.
  - name: Shake Off (Costs 2 Actions)
    desc: |-
      The goliath moves up to half its speed without provoking opportunity attacks. Each creature on it must succeed on a DC 20 Strength saving throw or fall.
habitat: "lugar sagrado goliath, Tierra de Orren"
treasure: "—"
```

### Descripción

Un ancestro de los goliaths del tamaño de una colina, armado otra vez con sus propios huesos. Las tallas que su pueblo le grabó durante siglos siguen encastradas en el hueso, y su martillo es un tótem entero arrancado de la tierra.
