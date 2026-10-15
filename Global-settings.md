# Global settings

The **Global** workspace (key **9**) holds the settings that apply to the whole game. Pick a section on the left (changed ones are marked **edited**); the **Changed** panel on the right lists everything your mod changes in Global, each with a **Revert** button.

The studio only offers settings the game really reads. A value set back to the game's own is dropped from your mod instead of saved.

![The Global workspace: sections on the left, the type chart in the middle, the changed settings with Revert buttons on the right](images/screenshots/global.png)

## Game

### Overworld

- **Walking speed** and **Bike speed:** frames per step; fewer is faster (16 = the game's walk, 8 = its bike).
- **Turn window:** how long a tap may last to only turn instead of stepping.
- **Poison:** how many steps between hits, and the HP lost each time.
- **Blackout money divisor:** blacking out costs your money divided by this (2 = half).
- **Day-Care EXP per step.**

### Limits

**Level cap** (Pokémon stop gaining levels there) and **Bag size** (how many different items the bag holds).

### Type chart

- **Effectiveness:** rows attack, columns defend. Click a cell to cycle 1× → 2× → 0× → ½× (right-click goes back). Against a Pokémon with two types, the game multiplies both.
- **Types:** each type's name as shown in the game (up to 8 letters, like ELECTRIC), and whether moves of that type use Attack/Defense (**physical**) or Special.
- **New type** adds your own type. Give Pokémon and moves the new type on their pages.

### Status conditions

For Sleep, Freeze, Poison, Burn and Paralysis:

- **Catch bonus:** how much easier the status makes catching;
- **Shake bonus:** only how often the ball shakes when a catch fails;
- **Burn: Attack divided by** and **Paralysis: Speed divided by**.

What the statuses do in battle (damage, skipped turns) is the game's own code and stays as it is.

### Wild encounters

- **Slot chances:** how likely each of the ten slots of a wild table is, for every map.
- **Old Rod** and **Good Rod:** what they catch everywhere.

The tables themselves, and the Super Rod lists, are set per map in the Maps workspace ([Wild Pokémon](Maps#wild-pokémon)).

### Badges

The badges in their order: the trainer card shows them, badge gates and HM rules check them. A badge is an item whose id contains `BADGE`; it never shows in the bag. The trainer card has room for 8.

### Field moves

Which badge each HM (Cut, Fly, Surf, Strength, Flash) needs outside of battle.

## New game

### Oak's speech

The intro before a new game. Each **step** is one thing Oak does: says a line, shows a picture or a Pokémon (and plays its cry), asks for the player's or rival's name, asks a question.

- **+ Insert a step below…** adds your own lines, pictures and questions.
- A **question** (yes/no, or your own answers) can set a **flag** for each answer, which events check later (see [[Events]]).
- Steps the game needs (like the naming) can be moved but not removed.
- **Back to the game's speech** undoes all of it.

### Start values

- Where a new game starts (map, cell, facing) and the player's **money**.
- **Blackout point:** where the player wakes up after blacking out, before they visit a Pokémon Center.
- The **names** Oak offers for the player and the rival.

### Starter Pokémon

What the three Poké Balls in Oak's Lab hold, at which level, and how Oak asks about each one (Red and Blue). The rival takes the ball the game gives him for your pick; his teams are edited in [[Trainers]].

## Other

### Gift Pokémon

The Pokémon people give the player (Eevee, Lapras, the fossils, …): which Pokémon and at which level. What they say about it are texts; the buttons open them. Needs the [developer copy](Getting-started#which-gen1recomp-should-i-use), which has the game's scripts to read the gifts from.

### In-game trades

The trades people offer: what they want, what the player gets, and its nickname. A trade happens once. **+ New trade** adds one; an NPC offers it with the **Trade Pokémon** event command.

### Game Corner prizes

What each prize counter trades for coins: three prizes per counter, items or Pokémon. Any person or sign can be made a prize counter (Maps, select it, **Role**).

### Slot machines

The symbols on the Game Corner's three slot wheels. For a coin seller at another price, use an event (see the coin seller example in [[Events]]).

### Music & sounds

- **+ New song…** and **+ New sound…** import your own sound files (WAV, OGG, MP3, FLAC). A song can have a **loop part**: the first file plays once, the loop part repeats.
- **Replace with a file…** plays your own file wherever the game plays one of its songs or sounds.
- A map's song is picked in its properties ([Maps](Maps#map-properties)), and events can play songs and sounds.

---

**Next:** [[Testing your mod]]
