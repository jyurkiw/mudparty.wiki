Two kinds of help while you write files by hand: JSON Schemas, so your editor knows every setting, and `mudparty-server check`, which reads a file as the server would and says what would stop it.

## Schemas for your editor

The repository's `schemas/` folder holds a JSON Schema for each YAML file you write:

| Schema | For |
|---|---|
| `character.schema.json` | `characters/*.yaml` |
| `routine.schema.json` | `routines/*.yaml` |
| `party.schema.json` | `parties/*.yaml` |
| `places-local.schema.json` | `places/*.local.yaml` |

With them, an editor with a YAML extension (VS Code's Red Hat YAML, for one) completes keys, shows each setting's description, and marks mistakes as you type.

**One file:** point it at its schema with a first line:

```yaml
# yaml-language-server: $schema=../schemas/routine.schema.json
schema: 1
name: newhaven-arena
```

**Whole folders:** in VS Code's settings (`settings.json`), with your own paths:

```json
"yaml.schemas": {
  "E:/Repos/mudparty/schemas/character.schema.json": "characters/*.yaml",
  "E:/Repos/mudparty/schemas/routine.schema.json": "routines/*.yaml",
  "E:/Repos/mudparty/schemas/places-local.schema.json": "places/*.local.yaml"
}
```

**Writing them again** from the mudparty you run, so they match it exactly:

```powershell
mudparty-server schema --out E:/mudparty-data/schemas
```

Without `--out` they go in `schemas/` under the data root (`--root`, or the current folder).

A schema checks how a file is written. What it means (a place that names no room, a parameter the routine doesn't declare) is checked when it's read, and against the world by `check`.

## `mudparty-server check`

```powershell
mudparty-server check characters/Ermias.yaml --level 1 --root E:/mudparty-data
mudparty-server check routines/newhaven-arena.yaml --root E:/mudparty-data
mudparty-server check places/newhaven.local.yaml --root E:/mudparty-data
```

It reads a character's, a routine's, a party's or a places local file as the server would, and prints it with everything filled in:

- every setting, defaults too;
- a routine's parameters, filled in (a character's routine is printed inline, so what's printed is itself a file that reads the same);
- each place as the room it names, in the long form (`{ room: 1/2150, name: "Newhaven, Arena" }`);
- the respawn time each lair will use;
- where each item of gear would be bought, in comments at the end.

Then it says, by file and field, what would stop the bot, and exits with 1 if anything would (0 if the file is fine):

```text
routines/newhaven-arena.yaml: do[1].at: every way from Newhaven, Arena (1/2150) to Newhaven, Healer (1/2190) is barred: the shortest goes west from Newhaven, Narrow Road (1/2146) by an exit for levels 1 to 3, and the character is level 5
characters/Ermias.yaml: gear[0]: no shop selling "club" can be walked to: ...
```

What it checks, besides everything the server checks when it reads a file:

- **Every place can be walked to and back** from the place of the routine's last rule, keeping to its `avoid` and `prefer_not`. With a `gear` rule, so can a shop for each item. A circuit's lairs have wait-rooms that can be walked to.
- **Level exits.** With `--level <n>`, a walk through a level exit that won't let a character of that level through counts as no walk. Without it, level exits aren't checked (it says so), and the game decides on the way.
- **Rooms by number** whose names have changed in the world.
- **A party's file**: that it's named after the party, that every member has a character file, that the leader is a member, and that no member is in an earlier party (by file name) first.

`check` reads the game data as the server does, importing it from `silvermere.db` first if `gamedata/` hasn't got it yet. Compile the room files first (`places compile`): it checks against them.

## When the server reads a file

- `mudparty.toml` is read at start; a mistake stops the server with the setting's name.
- A character file is read when the bot starts, and again whenever it changes. A mistake shows on the character's card, and a bot that's running keeps its old settings.
- A routine and its places are read when the bot starts. A mistake stops the bot, with the reason on its card.
