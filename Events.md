# Events

Events make things happen on a map: a person gives you a Pokémon, a guard blocks the way until you have a badge, a little cutscene plays when you enter a town. The **Events** workspace (key **7**) builds them from a list of commands, without writing code.

![The Events workspace: event list on the left, the event's trigger and commands in the middle, help for the selected command on the right](images/screenshots/events.png)

## What starts an event

Each event belongs to one map and **Runs when**:

- **Talking to an NPC or sign:** pick the person or sign (**Pick on map** works too).
- **Stepping on a cell:** the player steps on one cell of the map (**Click a cell on the map**).
- **Entering the map:** every time the player arrives on the map.

Tick **Only once (remembered in the save)** for things that should happen a single time, like a cutscene.

**+ New** above the list adds an event; you can also add one from a map. **Show on map** jumps to where an event is.

## Building an event

An event is a list of **commands** that run from top to bottom. Pick one from the **+ Add command** menu to add it at the end. Click a command to edit it; its buttons add a command right below it, move it up or down, duplicate or delete it.

| Group | Commands |
|-------|----------|
| **Message** | Show text, Emotion bubble |
| **Flags** | Set flag, Clear flag |
| **Conditions** | Flag is set, Has item, Has money, Has coins, Caught Pokémon, Ask yes/no, Won the battle |
| **Items & money** | Give / Take item, Give / Take money, Give / Take coins |
| **Pokémon** | Give Pokémon, Trade Pokémon, Heal party, Play cry |
| **Battle** | Trainer battle, Wild battle, Trainer's lost line |
| **Movement** | Move the player or an NPC, Walk along a path, NPC walks to a cell, Place / Turn / Show / Hide an NPC, Turn the player, Warp, … |
| **Screen & sound** | Wait, Fade, Move the camera, Camera back, Play music, Play sound |

The **Help** panel on the right explains the command you clicked.

### Texts

**Show text** uses one of the game's texts, or **Use own text instead** to type a line just for this event. See [[Text]] for the codes like `{PLAYER}`.

### Flags

A **flag** is an on/off switch stored in the save: "the player got the Pokémon", "the guard moved". **Set flag** turns one on, **Flag is set** checks it. Name new flags after your mod, like `MYMOD_GOT_GIFT`, so they never clash with another mod's. The game's own flags (`EVENT_…`) can be checked too; the studio suggests the ones already in use.

### If, Else and choices

- **If … (condition)** runs the commands inside it only when the condition is met: a flag is set, the player has an item, said yes, …
- **If … Else …** adds an **Else** part that runs otherwise.
- **Choice (menu)** shows a menu with your own **options**, each with its own commands.

### Cutscenes

- **Walk along a path:** **Draw on map** the path someone walks, starting from their cell. The player, an NPC, or both (**Follow**: one walks behind the other). Speed and "at the same time as the next command" are set on the command.
- **Move the camera** pans away from the player; **Camera back** returns.
- **Fade**, **Wait** and **Play music** set the mood.

**▶ Preview** (top right) plays the event on the map. Ifs take their first branch there, so check other branches in the game.

## The game's own events

With the [developer copy](Getting-started#which-gen1recomp-should-i-use) of gen1recomp, the list also has a section **The game's own events**, read from the game's scripts. Open one to see how the game does it. **Edit a copy** makes your own version to change.

## Examples

### A gift Pokémon (only once)

Runs when: talking to an NPC.

1. **If** flag `MYMOD_GOT_GIFT` is set → **Show text** "Take good care of it!"
2. **Else:**
   - **Show text** "I have a Pokémon for you!"
   - **Give Pokémon** EEVEE, level 15
   - **Set flag** `MYMOD_GOT_GIFT`

### A guard who wants a badge

Runs when: stepping on the cell in front of the guard.

1. **If** **Has item** BOULDERBADGE → nothing (the player may pass)
2. **Else:**
   - **Show text** "You need a badge to pass!"
   - **Move player** down 1 step

### A coin seller

Runs when: talking to an NPC.

1. **If** **Ask yes/no** "50 coins for ¥1000?":
   - **If** **Has money** 1000:
     - **Take money** 1000
     - **Give coins** 50
     - **Show text** "Here you go!"
   - **Else:** **Show text** "You don't have enough money."

Check for the **COIN CASE** first (Has item): without it, coins can't be seen or used.

## Going back

**Delete event** removes one of your events.

---

**Next:** [[Global settings]]
