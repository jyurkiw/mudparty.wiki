## The commands

```text
mudparty-server [--root <data root>]
mudparty-server places compile [--area <name>] [--root <data root>]
mudparty-server check <file> [--level <n>] [--root <data root>]
mudparty-server schema [--out <folder>] [--root <data root>]
```

| Command | Does |
|---|---|
| `mudparty-server` | Runs the server on the data root (default: the current folder) until Ctrl-C. |
| `places compile` | Writes the compiled room files into `places/`. See [Places](Places). |
| `check <file>` | Prints a file as the server reads it, and what would stop it. See [Checking Your Files](Checking-Your-Files). |
| `schema` | Writes the JSON Schemas. See [Checking Your Files](Checking-Your-Files). |
| `--help` | Lists these. |

## Starting

```powershell
mudparty-server --root E:/mudparty-data
```

On start the server:

1. reads `mudparty.toml` and `secrets.yaml`;
2. imports the game data from `silvermere.db` into `gamedata/`, the first time;
3. reads every file in `characters/`, and watches the folder for changes;
4. starts every bot whose file says `autostart: true`;
5. serves the web page on `listen.client_hub` and the MudPlay proxy on `listen.proxy`, and prints both addresses.

## Stopping

Ctrl-C logs every character off cleanly before the server exits: each bot breaks off what it's doing, puts its character's statline back, sends `quit` and waits for the realm exit, for up to `logoff_timeout` (30 s). A character played through the proxy is logged off too. The server prints how each one ended.

## The web page

Open `http://127.0.0.1:7171/` (or your `listen.client_hub`). It has one card per character file, your main character first.

**Each card shows:** the name and class; HP and MP bars, and a purple XP bar with the experience still needed for the next level (or that it's ready to train); the room (map, room and name); what it's doing (`offline`, `connecting`, `logging_in`, `reconnecting`, `logging_off`, or in the game `fighting`, `resting`, `waiting` or `idle`); its target and the attack on it (a cast code or `melee`); the switches and who holds it; its party state; the routine's part and notes; a walk under way; why it last went offline; and a file error. Its **Sheet** and **History** buttons open windows (below).

**A bot's card has:**

| Control | Does |
|---|---|
| **Start** / **Stop** | Starts it as a bot, or logs it off. |
| **Wait** / **Ok** | A hold, as `@wait` and `@ok` (held by `web`). |
| **Pause** / **Go on** | Pauses movement, automation and the routine, as `@stop`; and goes on, as `@rego`. |
| combat, nuke, rest, all | The switches, as `@auto-combat`, `@auto-nuke`, `@auto-rest` and `@auto-all`. |
| **Kill** box | Attack this monster first, until it dies, as `@kill`. |
| **Go** box | Walk to a place. See [Walking](Walking). |
| **Send** box | A line for the game, as that character. |

### The sheet

Each card's **Sheet** button (with the level, charm and money beside it) opens the character's sheet. A bot reads it after logging in; **Refresh** reads it again once the bot isn't fighting or resting.

- **Stats** is the game's `st`, as the game lays it out. Each label, and the race and class, opens the game's own `help` for it.
- **Inventory** lists the coins (worth, weight, room for more), what's equipped (each with **Remove**; **Look** shows `look <name>`), and what's carried, each with **Equip**, **Drop**, **Give** to another character, and **Sell** when the character is in a shop that buys. An item's name opens `look <item>`. An action refreshes the sheet.

For a character you play in MudPlay, help, looks and actions are typed into your session, and the sheet fills when you type `st` or `i`.

### History

Each card's **History** button opens what the character has seen, less what the page shows elsewhere: chat, fight lines, monsters coming and going, and other text, with the lines sent and the card's notes greyed. Room displays, the sheets, `par`, and the output of commands such as `look`, `help`, `list` and `who` are left out. Each kind can be hidden. The last 500 lines are kept, until the server stops.

### Your main character

Your main character's card has the command line too: a line sent there goes into your MudPlay session, but never into the middle of a line you're typing; it waits, shown as queued, until your line has gone and its prompt has come back.

The page has no login, which is why it listens on loopback only.

## The server's own record

`mudparty.sqlite` in the data root is the server's:

- each character's own statline, while a bot's is set (see [Accounts and Login](Accounts-and-Login#the-statline));
- when each lair was last cleared, for circuits (see [Routines](Routines#circuit));
- where a character was last seen, for one left in the game when MudPlay dropped (see [Playing Through MudPlay](Playing-Through-MudPlay#when-mudplay-drops)).

Leave it be; delete it only to forget all three.
