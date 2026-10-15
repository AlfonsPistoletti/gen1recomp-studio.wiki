# Troubleshooting

## Reporting a bug

In the studio: gear menu → **Report a bug…**. It shows what goes into the report (studio version, game, what happened this session; your user folder's name is left out), copies it and opens the bug form on GitHub. Paste it into the **Log** field and describe what went wrong.

## Starting the studio

**"Windows protected your PC" when installing.** The installer isn't signed yet. Click **More info**, then **Run anyway**.

**"Could not reach gen1recomp".** The studio didn't find your gen1recomp folder. Click **Choose gen1recomp folder…** and pick the developer copy (the source code folder) or, with a normal download, the folder with `gen1recomp.exe`.

**"No supported ROM imported".** Import a ROM into gen1recomp. Then start the studio again.

**A game shows as "coming soon".** The studio doesn't edit that generation yet (Gold, Silver, Crystal and later).

**Validate, Pack, RED++ colors or the game's own events are greyed out.** They need the [developer copy](Getting-started#which-gen1recomp-should-i-use) of gen1recomp.

## Editing

**"Choose or create a mod first" / "Open a mod first".** New Pokémon, imported art, sounds and tiles are saved into a mod. Pick one in the mod picker, or **+ New mod…**.

**The tile brush says the tileset has 256 blocks.** That's the most a map can use. Paint with blocks the tileset already has, or delete your own unused ones in Graphics › Tilesets (see [Maps › Painting single tiles](Maps#painting-single-tiles)).

**"… already has its own assets_transforms file, so vanilla art cannot be reused".** Your mod has its own art recipe, written by hand or another tool. The studio can only reuse the game's art through its own recipe, so import art instead.

**"… is still used by …".** A song, palette or other record can't be deleted while something uses it. Pick another one there first.

**Switching mods asks about unsaved edits.** Switching mods (or the gen1recomp folder) loads the other mod fresh. Save first if you want to keep your changes.

## In the game

**My change doesn't show up.**

- Did you **save**? Play from here saves for you; starting the game yourself plays what's on disk.
- Is the mod switched on in the game's mod list, and is it for this game (gear menu → **Mod details…** → **Games**)?
- Some things happen once per save: an **Only once** event, a gift whose flag is already set, a beaten trainer. Test them from a save where they haven't happened yet.
- A new Fly town only shows up after you've walked into it (see [Maps › Towns](Maps#towns)).

**"… is not a walkable cell".** Play from here needs a cell the player can stand on. Pick another one.

**"Can't start the game".** The studio couldn't run gen1recomp. Check that the gen1recomp folder (gear menu) is still right, and that the game starts on its own.

**The game crashes at a door.** A warp leads to a map or warp that doesn't exist. The studio warns about these when you save; select the warp and fix its destination, or use **Connect to a door…**.

**My save file changed while testing.** It shouldn't: saving is off in Play from here runs. If it did, please [report it](#reporting-a-bug).

## Validate

**Validate reports problems.** Each line names a file and the problem. Problems in files the studio writes (`studio_content.lua`, `studio_*.lua`) are most likely the studio's fault: please [report them](#reporting-a-bug) with the Validate output. For problems in files you edited by hand, see [gen1recomp's wiki](https://github.com/bryanthaboi/gen1recomp/wiki).

## Game bugs

Problems with the game itself (not the studio) belong in [gen1recomp's issues](https://github.com/bryanthaboi/gen1recomp/issues).
