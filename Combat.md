A bot's `combat` says what it attacks and with what. The engine looks at the room on every prompt and every combat line, and sends a command only when it would change what's happening.

```yaml
combat:
  targeting:                     # what to attack: the first rule naming a monster here wins
    - kill_order
    - priority: ["*shaman*", "*mage*", "acolyte"]
    - assist_leader
    - fight_back
  tiers:                         # attack spells, top down: the first that fits is cast
    - { spell: lbol, min_mp: 60 }
    - { spell: mmis, min_mp: 5 }
  room_tiers:                    # room spells, when enough monsters are here
    - { spell: fbal, min_mp: 40, min_enemies: 3 }
  melee: a                       # the attack command when no spell fits; none by default
```

With no `combat` at all, a bot never attacks.

## Targeting

`targeting` is a list of rules read from the top. The first rule that names a monster in the room wins. A rule with no value may be written as its bare name: `- kill_order` is `- kill_order: true`, and `- kill_order: false` turns it off.

| Rule | Picks |
|---|---|
| `kill_order` | The monster an `@kill <name>`, or the page's **Kill** box, named, until it dies. |
| `priority: [names]` | Monsters by name, in the order listed. Each is a case-blind glob: `*` stands for anything, so `"*kobold*"` takes `large kobold thief`, and `"*rat"` takes `fat giant rat`. |
| `assist_leader` | What the party leader is attacking, from the leader's `<Leader> moves to attack <target>.` and `moves to cast <spell> upon <target>.` lines, if the leader did so within `stale.target` (6 s; see [Server Config](Server-Config#stale)). |
| `fight_back` | A monster that has attacked the bot. |

What the engine knows of the room:

- **Its monsters** come from the room display's `Also here:` line. A name counts as a monster only if it is a monster name from the game data, or ends with one (`large kobold` is a `kobold`), so a player is never attacked by mistake.
- **A monster that leaves** (`<monster> just left to the north.`, or upwards, downwards) comes off the list, and a target that ran is let go.
- **A monster that arrives** is seen from its arrival line, though each monster's is its own words (`A angry giant rat creeps into the room from nowhere.`, `kobold moves into the room from the east.`): the monster is the longest run of words before `into the room` that's a monster's name, whatever source follows. A player walking in isn't one.
- **The leader's target** is taken as here as soon as the leader attacks it (`<Leader> moves to attack <target>.`), seen arriving or not, so a party bot that never looks round still assists against every newcomer.
- **A kill** is the experience line (`You gain 40 experience.`), or, past the experience a character may hold untrained, `You have progressed too far without training to acquire anymore experience!` in its place. On a kill the bot picks its next target at once, and never casts at the corpse.
- **Once picked, a target is kept** until it dies or leaves, so the bot doesn't flip between monsters. A kill order takes over at once.
- **Shared names:** the game attacks the first monster of a name, so two `kobold`s are fought in the game's order.

**Two cautions**:
- **`fight_back` rarely fires yet.** It answers only `<monster> moves to attack you!`. Most attacks print the monster's own words (`The kobold thief stabs you for 4 damage!`), which aren't read yet ([#85](https://github.com/jyurkiw/mudparty/issues/85)). To fight what comes, name the monsters in `priority`.
- **Don't use `priority: ["*"]` on a bot that goes into town.** Shopkeepers are monsters too, and it would attack them as it shops ([#89](https://github.com/jyurkiw/mudparty/issues/89)).

## Spell tiers

```yaml
tiers:
  - { spell: lbol, min_mp: 60 }
  - { spell: mmis, min_mp: 5 }
```

Every round the bot casts the first tier whose `min_mp` its MP meets and whose cost it can pay (the cost comes from the game data). As MP falls the choice drops down the list, and it climbs back as MP comes back.

| Setting | Meaning |
|---|---|
| `spell` | The spell's cast code, the short word the game accepts (`mmis`, `lbol`). |
| `min_mp` | Cast it only while MP is at least this. 0 or more. |

- A spell repeats every round by itself, so the bot sends a cast only when the choice changes, and at most one change a round.
- `Your spell has no effect on <monster>.` marks that spell useless against that monster for the session, and the bot moves to the next tier, then to melee. `Your weapon has no effect against this monster!` marks melee the same way.
- With `nuke` switched off (`@auto-nuke off`), no spell is cast; the bot uses `melee`.

## Room spells

```yaml
room_tiers:
  - { spell: fbal, min_mp: 40, min_enemies: 3 }
```

A room tier is cast (its bare cast code) when at least `min_enemies` monsters are in the room and its `min_mp` and cost are met. Room tiers come before single-target tiers. A room spell is never cast at fewer monsters than its `min_enemies`, even when nothing else can hurt the target.

| Setting | Meaning |
|---|---|
| `spell` | The cast code. |
| `min_mp` | Cast only while MP is at least this. |
| `min_enemies` | At least this many monsters here. 1 or more. |

## Melee

```yaml
melee: a
```

The command for a plain attack when no tier fits, sent as `<command> <target>`: `a`, or `bs` for a backstab. **The default is `none`: a bot with no `melee` never attacks with its weapon.** Casters may leave it so; fighters must set it.

## Stealth opener

```yaml
stealth_opener:
  spell: mmis
  require: sneaking    # sneaking | hidden | either
```

Read from the file, but not used yet: the Avenger and Assassin spell backstab is [#11](https://github.com/jyurkiw/mudparty/issues/11).

## Switches

| Switch | Effect | How |
|---|---|---|
| Combat off | Picks no fights; still reads the room. | `automation.combat: false`, `@auto-combat off`, the page's combat button |
| Nuke off | Melee only. | `automation.nuke: false`, `@auto-nuke off`, the page's nuke button |
| A `@wait` hold | Picks no new fight; the fight going on goes on, and so does a kill order. | `@wait` / `@ok`, the page's **Wait** / **Ok** |
| `@stop` | Pauses combat with everything else. | `@stop` / `@rego`, the page's **Pause** / **Go on** |

## Known oddities

- The attack is sometimes sent a second time just after `*Combat Engaged*`, which silvermere answers with `*Combat Off*`, a few times before a fight settles. The kills still happen ([#87](https://github.com/jyurkiw/mudparty/issues/87)).
