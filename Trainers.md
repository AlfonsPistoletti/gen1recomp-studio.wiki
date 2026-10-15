# Trainers

The **Trainers** workspace (key **5**) edits the trainer classes (Youngster, Lass, Hiker, …): their teams, prize money, portrait and how clever they battle.

![The Trainers workspace: classes on the left, the class's portrait, name, prize money and teams in the middle, its AI on the right](images/screenshots/trainers.png)

## Classes and teams

In Gen 1 a trainer on the map is a **class** plus a **team number**. All Youngsters share one class (name, portrait, prize money, AI); each Youngster you meet fights with one of the class's teams.

- The list on the left shows every class with its number of teams. Classes the game never uses are marked **unused**.
- **Name:** up to 13 characters, shown as "YOUNGSTER wants to fight!".
- **Prize money:** the game pays this × the level of the team's last Pokémon. The hint lists what each team pays.

## Teams

Each **Team** card holds the Pokémon of one team:

- Pick the **species** and **Lv** (level) of each Pokémon. The arrows change the order, **×** removes one, **+ Pokémon** adds one.
- **Team name** (the box next to the title): a note for you, to tell teams apart. The game doesn't show it.
- **Duplicate** copies the team to a new one at the end.
- **+ Team** adds a new, empty team. Map people pick a team by its number (team 1, team 2, …).
- **Fought at:** where the team is fought: a map and the person's number on it. Click it to open the map.

### Moves

Below each Pokémon are the moves the game gives it: the latest four it learns by its level, plus the special moves some gym leaders' Pokémon get.

**Custom moves** lets you pick its four moves yourself. **Default moves** goes back to the game's choice.

All trainer Pokémon have the same fixed strength values (DVs): the game has no per-Pokémon setting for that.

## AI

The right panel decides how cleverly the class battles.

### Move choice

Without any layer, the trainer picks a random move. Each layer you tick makes it smarter:

1. **Avoid useless status moves:** strongly avoids sleep/poison/paralysis moves when your Pokémon already has a status condition.
2. **Set up on the 2nd turn:** prefers stat-changing moves (and a few like Swift, Haze, Reflect) on its Pokémon's second move choice.
3. **Prefer super-effective moves:** prefers moves that are super effective against your Pokémon, and avoids not-very-effective ones when it has something better.

### Items & switching

Without this, the class never uses items or switches. **+ Use items** lets it:

- use an **item** (a Potion, for example), or **switch** Pokémon instead;
- **Uses per Pokémon:** how often, per Pokémon of its team;
- a **chance** (out of 256; empty = always);
- **Only below 1/N HP** (empty = at any HP);
- **Only when statused:** uses the item only while its Pokémon has a status condition (like Full Heal).

## Portrait and colors

- **Import…** your own portrait, or **Use portrait of…** another class.
- Imported pictures are turned into the Game Boy's 4 shades; tick **Full color** to keep the colors as they are.
- **Palette:** the portrait's colors in battle.
- **Colors** (top right): preview in the Game Boy colors or in RED++ colors.

## New classes

**+ New** above the list makes a new class as a copy of an existing one: its teams, prize money, portrait and AI. Rename it and change what you like.

## Trainers on the map

A trainer on a map is a person with the role **Trainer (battles)** (select the person in the Maps workspace, see [Maps › Roles](Maps#roles)). The **Trainer** box above the role shows which class and team they fight with; **Open team in Trainers →** jumps here.

### The game's trainers

For a trainer the game already has, you can change the **class** and the **team** they fight with. Their line of sight, which lines they say and when they count as beaten are the game's own data, which mods can't change.

Their lines' **wording** can be changed, right in the panel: it shows the trainer's line of sight and their three lines, **Before the battle**, **In the battle, when it loses** and **When talked to after losing**, each with its own text box.

### Your own trainers

Give any other person (one you added, or one that only talked) the role **Trainer (battles)**, pick the class and team, and click **Set up**. Then:

- **Line of sight:** how many cells ahead they spot the player (0 = only when talked to). Only a standing person (Movement: **STAY**) can spot the player.
- **Encounter music:** the class's usual music, another one, or none.
- **Before the battle:** what they say when they spot the player.
- **In the battle, when it loses:** an optional line inside the battle (**Add** creates it).
- **When talked to after losing:** what they say afterwards.

The studio builds the events this needs for you (each cell the trainer sees becomes a step event, shown with an eye on the map) and gives them their own **beaten flag**. If you move or turn the trainer later, the panel says so; **Update** rebuilds the events.

## Going back

**Revert to base** puts a changed game class back the way the game has it: teams, prize money, portrait and AI. Your own classes have **Delete trainer** instead.

---

**Next:** [[Text]]
