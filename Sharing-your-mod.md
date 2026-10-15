# Sharing your mod

How mods are published, and the rules they have to follow, are gen1recomp's to decide. Read its **[Publishing guide](https://github.com/bryanthaboi/gen1recomp/wiki/Guide-Publishing)** first.

This page only shows how the studio helps with those steps. Everything is in the gear menu <img src="images/icons/settings.svg" width="16" alt="gear"> next to the mod picker.

![The gear menu: Mod details, Mod page, Validate, Export .zip, Publish on GitHub, Pack, Open mod folder, the gen1recomp folder, updates and Report a bug](images/screenshots/gear_menu.png)

## Before you share

1. **Validate** (**Ctrl+V**): gen1recomp's checks must pass. See [Testing your mod › Validate](Testing-your-mod#validate). This needs the [developer copy](Getting-started#which-gen1recomp-should-i-use).
2. **Mod details…:** the mod's `manifest.json`, what the game's mod list shows and how it loads the mod. Saved straight to the file when you click **Save details** (not part of undo).
   - **Shown to players:** **Name**, **Description** (what players read before enabling it), **Version** (raise it for every release you share), **Category** (the mod list groups by it), and **Experimental** (players confirm before enabling it).
   - **Loading:** the **Profile** (most studio mods are *Content*), the **Priority** (lower loads first; where two mods change the same thing, the later one wins), the **Engine version** range of gen1recomp the mod needs, and which **Games** it's for.
   - **Other mods** it needs, works with or conflicts with.
   - **GitHub:** your repository, so players' launchers can update the mod from your releases.

   ![The Mod details window: name, description, version, category, experimental, profile, priority, engine version and games](images/screenshots/manifest.png)
3. **Mod page…:** the mod's `README.md`, the page people see on its GitHub repository. **Start from the outline** fills in a first version from the mod details.

The studio also writes `DIFFERENCES.md` into your mod on every save: a list of everything the mod changes, grouped like the studio's changes list.

## Ways to share

The studio offers three ways. Which one to use is up to you and the publishing guide.

- **Export .zip…:** a `.zip` of your mod, ready to hand out. Players install it in the game from the mod list.
- **Pack…** (**Ctrl+P**): runs gen1recomp's `modkit pack`, which validates first and writes a `.modpkg` file into the game folder. The window shows where.
- **Publish on GitHub…:** uploads the mod to its own GitHub repository. GitHub then builds the release players install and update from (the studio copies gen1recomp's release setup into the mod the first time).
  - Needs [Git](https://git-scm.com). The first upload opens a GitHub sign-in window.
  - **GitHub repository:** your GitHub name and the repository's name, like `your-name/your-mod`. **Create it on GitHub…** opens the page to make it.
  - Set the **Version** and say **What changed**; the window shows the build's progress and links to the release.

## What's in your mod

The studio keeps your mod within gen1recomp's rules, so you don't have to look after them by hand:

- Your changes go into `studio_content.lua` (and a few `studio_*.lua` files next to it); your imported art and sounds into `assets/studio/`.
- The game's own data and art are never copied into the mod. Game art you reuse is rebuilt from each player's own ROM when the game loads.

---

**Next:** [[Troubleshooting]]
