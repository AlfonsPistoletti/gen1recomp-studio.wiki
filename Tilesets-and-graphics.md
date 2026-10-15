# Tilesets and graphics

The **Graphics** workspace (key **8**) holds the game's pictures. The menu at the top of the left panel switches between its views: **Tilesets**, **Sprites**, **Images**, **Palettes** and **Town Map**.

Your mod never contains the game's own art. Anything you reuse from the game is rebuilt from the player's own ROM when the game loads; only art you import is saved into your mod.

## Tilesets

A tileset holds the 8×8 **tiles** and the 32×32 **blocks** built from them that maps are painted with (see [Maps › How the game builds a map](Maps#how-the-game-builds-a-map)). **Edit** in the Maps block panel opens the map's tileset here.

![The Tilesets view: tilesets on the left, the tileset's tiles and blocks in the middle, tile and block details and the maps using it on the right](images/screenshots/tilesets.png)

### Adding to the game's tilesets

The game's own tiles and blocks are read-only; you **add** to them. Blocks framed in blue are your mod's: click one to edit it.

- **+ Import tiles:** add tiles (and blocks) from a picture, below the game's tiles.
- **+ New block:** a new block. Click a tile, then click where it goes in the block. To copy one of the game's blocks, select it first, then **+ New block**.
- **+ Blocks from another tileset…:** copy blocks from a different tileset, together with their tiles.
- **Mark walkable, ledge, water and cut tiles** shows on the tiles how the game treats them. Select a tile or block to see and set its details on the right: walkable, tall grass, water, door, warp, counter, …
- **Surfable water** (right panel) says whether the player can surf on this tileset's water and shore tiles.
- **Used by** lists the maps painted with the tileset.
- Only the **last** block can be deleted (block numbers must not shift, maps use them). **Remove additions** takes all your additions away again.

Every tileset holds at most **256 blocks**. The [tile brush](Maps#painting-single-tiles) adds blocks here too.

### Your own tilesets

**+ New** → **A new tileset from a picture** starts a whole new tileset from your own art. Its tiles and blocks are all yours to change.

### Animated tiles

**Animate…** makes a tile move like water or flowers: draw or import its frames and pick a **speed** (slow, normal, fast). **+ Animated block** adds a block with animated tiles. The spinner puzzles' tileset (gyms and facilities) can't get animations of its own.

### Colors

- **Colors** (top): preview in the Game Boy grays or in **RED++** colors.
- Added tiles can get their own RED++ palette (**Give it RED++ colors**).

## Sprites

The people and objects walking around the overworld.

![The Sprites view: sprites on the left, the walking preview and frames in the middle, art, RED++ colors, where it's used and the player's sprites on the right](images/screenshots/sprites.png)

- Each sprite has a **kind**: it **walks** (frames for each direction), **turns** (faces all directions but never walks) or is **still** (an object).
- **Preview** shows it in each direction; **Frames** shows every frame. The right-facing frames are the left ones mirrored, like in the game.
- The game's art is read-only: it comes from your ROM, so it can't be edited or copied into a mod.
- **Use the art of…** another sprite, or **Import sheet…** your own (you choose its kind when importing). With your own sheet, **Replace stand ↓…** and the other frame buttons change one frame at a time.
- **+ New:** a new sprite from a picture.
- **RED++ colors:** the color set it wears in RED++ mode, or **varies** (each person on a map gets one). With the Game Boy colors, a sprite takes the palette of the map it stands on.
- **Used by:** the maps and people it appears as, and whether the player wears it.
- **The player:** which sprite the player wears **On foot**, **On the bike**, **Surfing** and **Flying**. Pick one and click **Use this**. On foot also sets the Town Map marker and the player in Oak's intro.

## Images

Any other picture of the game: the title screen, battle screens, the Town Map, fonts, and so on.

- **Replace…** with your own picture of the **same size**.
- **Use the art of…** shows another game image of the same size in its place.
- **Back to the game's** undoes it.

Pokémon pictures, trainer portraits, sprites and tilesets aren't replaced here; their own pages handle them.

## Palettes

The four colors of a palette, from **lightest** (white in the art) to **darkest** (black in the art). The game picks a palette per map (towns, routes, caves, …) and per Pokémon.

- Change the colors of a game palette, or **+ New** for your own.
- **Used by** lists the maps and Pokémon that use it; **Preview on** draws one of them in the palette.
- A palette that maps still name can't be deleted until they pick another one.

Maps pick their palette in their properties, Pokémon and trainers on their own pages.

## Town Map

The map of the region on the START menu and the Fly screen.

- **Paint the Town Map** with the game's tiles, or **+ Import tiles** your own.
- **Places:** pick a map, then **Place on the map** and click a square. Give it a **Name**, or put it on the **Same spot as…** another map (like a building in its town).
- **Cursor comes after…:** where the cursor stops at the place when the player moves through the map.
- **Show places** marks every place on the map.
- **Back to the game's Town Map** undoes everything.

New towns you can fly to (see [Maps › Towns](Maps#towns)) show up at their place here on the Fly screen.

## Importing art

- **Shades:** the Game Boy shows 4 shades. Imported pictures are turned into them, from lightest to darkest. Pokémon and trainer pictures can keep their colors with **Full color**.
- **Size:** each import says the size it needs. Make your picture that size, or the import fits it.
- **Transparency:** for sprites and battle pictures, transparent pixels stay transparent.
- Imported pictures are saved into your mod's `assets/studio/` folder when you save.

---

**Next:** [Pokémon](Pokemon)
