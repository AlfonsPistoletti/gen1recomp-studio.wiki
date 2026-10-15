# Maps

The **Maps** workspace (key **1**) is where you paint towns, routes and buildings, and place everything the player meets there.

![The Maps workspace: map list on the left, toolbar and map in the middle, block palette and map properties on the right](images/screenshots/maps.png)

## Moving around

- **Map list (left):** pick a map. Type to search (**Ctrl+F**).
- **Zoom:** mouse wheel, or **+** / **−**. **0** fits the map to the window, **Shift+0** shows the whole world.
- **Pan:** drag with the middle mouse button, or hold **Space** and drag.
- **Neighbouring maps** are drawn around the open one, so towns and routes read as one world. Double-click a neighbour to open it.

### Map guides

The toggles in the toolbar show extra information on the map. Each has a key:

| Key | Shows |
|-----|-------|
| **G** | <img src="images/icons/grid3x3.svg" width="16" alt=""> Grid |
| **C** | <img src="images/icons/footprints.svg" width="16" alt=""> Collisions: where the player can't walk |
| **E** | <img src="images/icons/map-pin.svg" width="16" alt=""> Entities: warps, NPCs and signs |
| **N** | <img src="images/icons/layout-grid.svg" width="16" alt=""> Neighbouring maps |
| **W** | <img src="images/icons/swords.svg" width="16" alt=""> Wild encounters: the cells that can start a wild battle |
| **A** | <img src="images/icons/waves.svg" width="16" alt=""> Animated tiles: water and flowers moving like in the game |
| **P** | <img src="images/icons/palette.svg" width="16" alt=""> RED++ (Game Boy Color) colors; needs the [developer copy](Getting-started#which-gen1recomp-should-i-use) |

## Painting

### How the game builds a map

The game doesn't store a map as a picture, and not as single tiles either. It works in three layers:

1. **Tiles:** 8×8 pixel pieces of art. A **tileset** (for example *OVERWORLD* or *GYM*) holds the tiles for one kind of place.
2. **Blocks:** 32×32 pixel pieces, each made of 4×4 tiles. The tileset also holds the list of its blocks: a tree, a stretch of path, a piece of a house roof, and so on. One tileset can have up to 256 blocks.
3. **The map:** a grid of block numbers. Each square of the map only says "block 12 goes here".

So a map is painted **with blocks**, the way the original developers did it. That is what the **block brush** does, and it's the normal way to work. The block panel on the right shows the blocks of the map's tileset.

Where the player can walk is decided by the **tiles** inside a block: each tileset has a list of tiles the player can walk on. The player moves on a 16×16 grid, half a block.

### Painting single tiles

Sometimes no block looks quite right, for example a path that should end one tile earlier. The **tile brush** lets you paint single 8×8 tiles anyway, but the game still needs blocks: for every new combination of tiles you paint, the studio makes a new block for you and puts it on the map (or reuses a block the tileset already has with exactly those tiles).

Keep this in mind:

- Every new combination uses up one of the tileset's **256 blocks**, and they're shared by every map with that tileset. Painting many single tiles can fill them up fast.
- Where possible, paint with existing blocks first and use the tile brush only for the details.
- Because walking depends on the tiles, painting a tile can make a spot walkable or block it.

### The tools

| Key | Tool |
|-----|------|
| **S** | <img src="images/icons/mouse-pointer2.svg" width="16" alt=""> **Select:** pick, move and edit warps, NPCs and signs |
| **B** | <img src="images/icons/paintbrush.svg" width="16" alt=""> **Block brush:** paint with the blocks picked in the panel |
| **T** | <img src="images/icons/brush.svg" width="16" alt=""> **Tile brush:** paint single 8×8 tiles |
| **R** | <img src="images/icons/square.svg" width="16" alt=""> **Rectangle:** drag a rectangle; it is filled with the picked blocks |
| **F** | <img src="images/icons/paint-bucket.svg" width="16" alt=""> **Flood fill:** fill all connected identical blocks |

- **Pick blocks:** click one in the panel, or drag over several to paint them as a **stamp**.
- **Pick from the map:** right-click a block on the map to pick it up; right-drag to copy a whole area as a stamp.
- **Tile brush:** switch the panel to its **Tiles** view and pick a tile (drag for several), or right-click one on the map. The bottom of the panel shows how many of the 256 blocks the tileset already uses.
- **Panel size:** drag the bottom edge of the block panel up or down; double-click it to reset.
- To add your own tiles and blocks to a tileset, click **Edit** in the panel. See [[Tilesets and graphics]].

## Warps, people, signs and items

The **+** buttons in the toolbar add things at the cursor (or the middle of the view):

| Button | Adds |
|--------|------|
| **+** <img src="images/icons/door-open.svg" width="16" alt="warp"> | A **warp**: a door, staircase or exit |
| **+** <img src="images/icons/user-round.svg" width="16" alt="NPC"> | An **NPC**: a person or object that can talk, walk around or battle |
| **+** <img src="images/icons/signpost.svg" width="16" alt="sign"> | A **sign** |
| **+** <img src="images/icons/package.svg" width="16" alt="item ball"> | An **item ball**: a Poké Ball the player picks up |

Select one (tool **S**) to edit it on the right. Drag it to move it, or use the arrow keys. **Delete** removes it. For one the game already has, **Revert to base** puts just that one back the way the game has it; what it says has its own **Back to the game's text** button under the text.

### Warps and doors

- **Destination map** and **Destination warp** say where the warp leads.
- **Connect to a door…** is the easy way: pick the other map and click the spot there. Both sides are set at once (a warp is made there if needed), and a two-cell mat or double door follows along. Use one connect per door or staircase, also for buildings with many floors.

### What people and signs say

- **Create text** gives a person or sign new lines of their own.
- **New text for this one** gives them their own copy of a game line to change; the game's line stays as it is for everyone else.
- The text itself can also be edited in the [[Text]] workspace.

### Roles

A person's **Role** decides what happens when the player talks to them:

- **Shop clerk**, with what the shop sells;
- **Nurse** (heals the party) and **PC**;
- **Game Corner prize counter**;
- **Trainer**: class, team, how far they see and what they say (see [[Trainers]]);
- **Item ball**: any sprite works, a fossil for example. The game picks it up once and says "<player> found <item>!", so it needs no text;
- or running an **event** (see [[Events]]).

## Connections

Routes and towns are joined at their edges. In the map's properties, under **Connections**, pick the map for each side needed (north, south, west, east). The arrows shift it along that edge one block at a time. The other map gets the matching connection automatically.

## Map properties

Click an empty spot of the map (tool **S**) to see the map's own properties:

- **Music:** the song that plays.
- **Palette** and the RED++ **roof** color.
- **Border block / void fill:** the block repeated in the space around the map.
- **Rules:**
  - dark until Flash;
  - bike allowed;
  - a badge check that turns the player back;
  - whether the map counts as outdoors (Fly, Teleport, and how wild Pokémon appear).

## Wild Pokémon

The **Encounters** tab at the bottom of the right panel edits the map's wild Pokémon:

- **Grass** and **Water:** how often a battle starts, and which Pokémon at which level, with the chance of each slot.
- **Super Rod:** what bites on this map. The Old Rod and Good Rod are the same everywhere; edit them in [[Global settings]].
- Toggle **W** <img src="images/icons/swords.svg" width="16" alt=""> to see which cells can start a wild battle.

## Towns

In towns and buildings, the studio also edits:

- **Hidden things:** PCs, people drawn into the tiles (like the man on the Pokémon Center bench), hidden items and coins, and gym statues.
- **Landing spot:** where Fly, Teleport, Dig, Escape Rope and blacking out bring the player in this town.
- **Fly here:** adds one of your own towns to the Fly menu. No Pokémon Center is needed. The game's rules:
  - it's a map your mod adds (the game's own routes can't become Fly destinations);
  - it's outdoors: the OVERWORLD tileset, or **outdoors** ticked in its Rules;
  - it has a landing spot (Fly lands there);
  - the player has walked into the town once **after** Fly here was saved. Visits from before don't count.

  Put it on the Town Map too (Graphics › Town Map), so the Fly map's cursor has a place to point at.

## New maps

- **+ New** in the map list starts an empty map, or a copy of another one (handy for a new Pokémon Center or shop).
  - For a copy, **Its door is on** picks the town: click the door there and both sides are connected.
- **Resize** in the map's properties changes its size; pick which corner the old content stays in.
- **Revert** puts a game map back the way the game has it. It asks which parts to put back: layout, events, music, wild Pokémon, rules, and so on. For your own maps, the button is **Delete map**.

---

**Next:** [[Tilesets and graphics]]
