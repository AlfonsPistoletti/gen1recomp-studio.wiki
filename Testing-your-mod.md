# Testing your mod

Try your changes in the game early and often. The studio starts the game for you, right where you want to test, and checks your mod before you share it.

## Play from here

1. Open the map you want to test in the **Maps** workspace.
2. Click <img src="images/icons/play.svg" width="16" alt="play"> **Play from here** in the top bar.
3. A red bar over the map asks you to click the cell where the game should start. Click one the player can walk on. **Esc** or **Cancel** stops.

![Play from here: the red bar over the map asks for the cell where the game should start](images/screenshots/play_from_here.png)

The studio saves your changes first (the game plays what's on disk), then starts gen1recomp with your mod:

- The player continues your **active save**, moved to the cell you picked. Without a save, a new game starts there.
- **Saving is switched off** in these test runs, so your real save file stays as it is. Play as much as you like.
- Your mod is included even when it's switched off in the game's mod list.

To try something again, close the game, change it in the studio, and use Play from here again.

### Things to keep in mind

- Some things only happen once per save, like an **Only once** event or a gift whose flag is already set in your save. Test those from a save where they haven't happened yet.
- A town only shows in the **Fly** menu after you've walked into it (see [Maps › Towns](Maps#towns)).
- When you save, the studio warns about **warps that would crash the game** (a door leading to a map or warp that doesn't exist).

## Validate

Before you share your mod, let gen1recomp check it: gear menu → **Validate** (**Ctrl+V**).

The studio saves first, then runs gen1recomp's mod checks, `modkit validate --strict` and `lint`. That can take a minute. A window shows the result:

- **✓ Validate + lint passed:** the mod is ready to share. `validate` checks that the game can load it; `lint` checks that it contains no data or art from the game ("no ROM-derived content").
- **✗ Validate / lint reported problems:** each line names the file and the problem. Fix those in the studio and validate again. If a message is unclear, use gear menu → **Report a bug…** and paste it.

![The Validate window: modkit validate and lint both report ok](images/screenshots/validated.png)

Validate needs the [developer copy](Getting-started#which-gen1recomp-should-i-use) of gen1recomp, because the check tools only come with it. **Don't release a mod you couldn't validate.**

---

**Next:** [[Sharing your mod]]
