# Getting started

This page takes you from download to your first saved change.

## What you need

- **[gen1recomp](https://github.com/bryanthaboi/gen1recomp).** The normal download (a release) works. So does a developer copy of its source code, which also unlocks a few extra tools (see [Normal download or developer copy?](#normal-download-or-developer-copy)).
- **Your game imported once.** Start gen1recomp, pick Red, Blue or Yellow and give it your ROM. gen1recomp reads the data it needs out of your own ROM, and the studio works from that. Every version you imported shows up in the studio.
- **Windows.** The studio is a Windows app for now.

## Install the studio

1. Download the installer from the **[latest release](https://github.com/AlfonsPistoletti/gen1recomp-studio/releases/latest)**: the `-setup.exe` (or the `.msi`).
2. Run it. The installer isn't signed yet, so Windows may show a blue **"Windows protected your PC"** box. Click **More info**, then **Run anyway**.

The studio looks for updates by itself shortly after it starts. You can also check by hand: gear menu → **Check for updates…**.

## First start

1. **Your gen1recomp folder.** If the studio can't find gen1recomp by itself, it says *Could not reach gen1recomp*. Click **Choose gen1recomp folder…** and pick the folder with `gen1recomp.exe` (or the source code folder). The studio remembers it. To switch later, open the gear menu.
2. **"No supported ROM imported"?** Start gen1recomp once with your Red, Blue or Yellow ROM, then start the studio again.

## Make a mod

Everything you change is saved into a **mod**: a folder inside gen1recomp's `mods` folder. The game's own files and your ROM are never touched, so you can't break your game.

1. Pick the **game** at the top left, for example *Red · Gen 1*.
2. Open the **mod picker** next to it and choose **+ New mod…**.
3. Type a **mod id**: a short name with letters, numbers, `_` or `-`, for example `my_first_mod`. Click **Create**.

The studio creates `mods/my_first_mod/` and selects it. You can look around without a mod, but you can't save.

> **Tip:** changes you made before creating the mod aren't lost. They go into the new mod on the next save.

## The screen at a glance

> _Screenshot with the parts labeled: TODO_

- **Top bar**, from left to right:
  - **Game** and **mod** pickers.
  - <img src="images/icons/settings.svg" width="16" alt="gear"> **Gear menu:** mod details, Validate, Export, Publish, Pack, your gen1recomp folder, updates, Report a bug.
  - **Workspace tabs:** Maps, Pokémon, Moves, Items, Trainers, Text, Events, Graphics, Global. Keys **1** to **9** switch between them.
  - <img src="images/icons/undo2.svg" width="16" alt="undo"> <img src="images/icons/redo2.svg" width="16" alt="redo"> **Undo / Redo:** one history for everything you change, in every workspace.
  - <img src="images/icons/file-diff.svg" width="16" alt="changes"> **Changes:** the page icon counts what your mod changes. Click it for a list, and click a line to jump there.
  - <img src="images/icons/play.svg" width="16" alt="play"> **Play** and <img src="images/icons/save.svg" width="16" alt="save"> **Save**.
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

- <img src="images/icons/play.svg" width="16" alt="play"> **Play** starts gen1recomp with your mod.
- **Play from here** (next to it): click a spot on the map, and the game starts right there, from your active save. Saving is switched off in these test runs, so your save file stays as it is.

More in [[Testing your mod]].

## Normal download or developer copy?

Some features need the developer copy of gen1recomp, because the tools for them only come with it:

- **Validate** and **Pack**: check a mod and package it for sharing.
- The **RED++** (Game Boy Color) colors.
- Showing the game's own events in the Events workspace.

With a normal download, those parts are greyed out. Everything else works the same.

## Undo, revert and starting over

- **Ctrl+Z** undoes your last change, also after saving, as long as the studio stays open.
- Most pages have a **Revert to base** button that puts a map, Pokémon or trainer back the way the game has it.
- Switching to another mod with unsaved changes asks first; those changes would be lost.
- To start over completely, make a new mod. Your old one stays in the `mods` folder.

---

**Next:** [[Maps]]: painting maps, people, warps and wild Pokémon.
