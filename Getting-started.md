# Getting started

This page takes you from download to your first saved change.

## What you need

- **[gen1recomp](https://github.com/bryanthaboi/gen1recomp) as a developer copy (recommended).** That is gen1recomp's source code, and only it comes with the tools that check a mod before you share it. The normal download (a release) works too, but only for trying things out: see [Which gen1recomp should I use?](#which-gen1recomp-should-i-use).
- **Your game imported once.** Start gen1recomp, pick Red, Blue or Yellow and give it your ROM. gen1recomp reads the data it needs out of your own ROM, and the studio works from that. Every version you imported shows up in the studio.
- **Windows.** The studio is a Windows app for now.

## Install the studio

1. Download the installer from the **[latest release](https://github.com/AlfonsPistoletti/gen1recomp-studio/releases/latest)**: the `-setup.exe` (or the `.msi`).
2. Run it. The installer isn't signed yet, so Windows may show a blue **"Windows protected your PC"** box. Click **More info**, then **Run anyway**.

The studio looks for updates by itself shortly after it starts. You can also check by hand: gear menu → **Check for updates…**.

## First start

1. **Your gen1recomp folder.** If the studio can't find gen1recomp by itself, it says *Could not reach gen1recomp*. Click **Choose gen1recomp folder…** and pick your gen1recomp developer copy (the source code folder; with a normal download, the folder with `gen1recomp.exe`). The studio remembers it. To switch later, open the gear menu.
2. **"No supported ROM imported"?** Make sure you have a gen1 rom imported in G1R, then start the studio again.

## Make a mod

Everything you change is saved into a **mod**: a folder inside gen1recomp's `mods` folder. The game's own files and your ROM are never touched, so you can't break your game.

1. Pick the **game** at the top left, for example *Red · Gen 1*.
2. Open the **mod picker** next to it and choose **+ New mod…**.
3. Type a **mod id**: a short name with letters, numbers, `_` or `-`, for example `my_first_mod`. Click **Create**.

The studio creates the mod's folder and selects it. You can look around without a mod, but you can't save.

### What's in a new mod

- `manifest.json`: the mod's name, version and the games it's for (edit it later with gear menu → **Mod details…**). With the developer copy, gen1recomp's own tool makes it (`modkit scaffold`); with a normal download, the studio writes a basic one itself.
- `main.lua`: loads the studio's file. You don't need to touch it.
- `studio_content.lua`: all your changes, rewritten on every save.

Later, on save, the studio adds your imported art and sounds (`assets/studio/`), a few more `studio_*.lua` files when you use those features, and `DIFFERENCES.md`, a list of everything the mod changes.

### Where it's saved

- **Developer copy:** in the `mods` folder of your gen1recomp folder.
- **Normal download:** in the game's save folder, `%APPDATA%\pokemon-love2d\mods\`, because that's the copy the game runs. In portable mode (a `portable.txt` next to `gen1recomp.exe`), it's the `mods` folder next to the game.

Gear menu → **Open mod folder** shows it.

> **Tip:** changes you made before creating the mod aren't lost. They go into the new mod on the next save.

## The screen at a glance

![The studio with its parts labeled: game and mod pickers, gear menu, workspaces, undo/redo, changes, Play from here and Save](images/screenshots/overview.png)

- **Top bar**, from left to right:
  - **Game** and **mod** pickers.
  - <img src="images/icons/settings.svg" width="16" alt="gear"> **Gear menu:** mod details, Validate, Export, Publish, Pack, your gen1recomp folder, updates, Report a bug.
  - **Workspace tabs:** Maps, Pokémon, Moves, Items, Trainers, Text, Events, Graphics, Global. Keys **1** to **9** switch between them.
  - <img src="images/icons/undo2.svg" width="16" alt="undo"> <img src="images/icons/redo2.svg" width="16" alt="redo"> **Undo / Redo:** one history for everything you change, in every workspace.
  - <img src="images/icons/file-diff.svg" width="16" alt="changes"> **Changes:** the page icon counts what your mod changes. Click it for a list, and click a line to jump there.
  - <img src="images/icons/play.svg" width="16" alt="play"> **Play from here** and <img src="images/icons/save.svg" width="16" alt="save"> **Save**.
- **Left:** the list of the workspace (maps, Pokémon, …), with search (**Ctrl+F**).
- **Middle:** the map, or the page of what you picked.
- **Right:** in Maps, the block palette above the properties of what you selected, and the **Encounters** tab at the bottom.

## Your first change

Let's put a new sign in Pallet Town.

1. Open the **Maps** workspace (key **1**) and pick **PALLET_TOWN** in the list.
2. Click **+** <img src="images/icons/signpost.svg" width="16" alt="sign"> (create Sign) in the toolbar, then click a free spot on the map.
3. With the sign selected, click **Create text** on the right and type what it should say.
4. Click <img src="images/icons/save.svg" width="16" alt="save"> **Save** (or press **Ctrl+S**).

The studio writes your changes into the mod, in a file called `studio_content.lua`. You never have to open it yourself.

## Try it in the game

Click <img src="images/icons/play.svg" width="16" alt="play"> **Play from here** in the top bar, then click a spot on the map. gen1recomp starts with your mod, and you stand right there, in your active save. Saving is switched off in these test runs, so your save file stays as it is.

More in [[Testing your mod]].

## Which gen1recomp should I use?

**Use the developer copy (the source code) if you want to share your mod.**

Before you release a mod, it has to pass gen1recomp's checks: **Validate** and **lint** (gear menu → **Validate**). They catch mistakes that would break the mod for players, or files a mod isn't allowed to contain. Only the developer copy comes with these tools, so with a normal download the studio can't run them.

What only works with the developer copy:

- **Validate** and **Pack**: check a mod and package it for sharing.
- The **RED++** (Game Boy Color) colors.
- Showing the game's own events in the Events workspace.

With a normal download you can still edit and test everything; those parts are just greyed out. **Don't release a mod you couldn't validate.**

### Getting the developer copy

1. On [gen1recomp's GitHub page](https://github.com/bryanthaboi/gen1recomp), click **Code → Download ZIP** and unpack it. (Or, if you use git: `git clone https://github.com/bryanthaboi/gen1recomp.git`.)
2. Put your ROM file into that folder and double-click **`Play-Windows.bat`**. The first time, it offers to install what's missing (Python 3 and LÖVE), sets the game up from your ROM and starts it.
3. In the studio, pick that folder: gear menu → the folder row.

More details: gen1recomp's [Running from source](https://github.com/bryanthaboi/gen1recomp/blob/main/docs/guides/running-from-source.md) guide.

## Undo, revert and starting over

- **Ctrl+Z** undoes your last change, also after saving, as long as the studio stays open.
- Changed things get a **Revert** (or **Back to the game's …**) button that puts them back the way the game has it. For a map, it asks which parts to put back: layout, events, music, wild Pokémon, rules, and so on.
- Switching to another mod with unsaved changes asks first; those changes would be lost.
- To start over completely, make a new mod. Your old one stays in the `mods` folder.

---

**Next:** [[Maps]]: painting maps, people, warps and wild Pokémon.
