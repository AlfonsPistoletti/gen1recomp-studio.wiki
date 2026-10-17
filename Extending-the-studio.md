# Extending the studio

Your mod can add its own features to the studio: **kinds** you place on maps (a spawner, a hidden switch, a teleporter …), **areas** you paint over cells (a spawn zone, a slippery floor …) and **event commands** (start a wild battle, show a special effect …).

Every extension has two halves:

1. **A description** in a file called `studio_extensions.json`: its name, color, icon, and which values the studio asks for. From this the studio builds the buttons and forms.
2. **Lua code** in your mod that makes it do something in the game. It reads the values you entered in the studio.

The studio only edits the data; your Lua decides what happens. This page walks you through setting up both. You need to be comfortable writing a little Lua for gen1recomp mods.

Gen 1 (Red, Blue, Yellow) only for now.

## Step 1: Describe your extension

In your mod's folder (next to `manifest.json`), create `studio_extensions.json`. This example describes one of each: a placed **Spawner**, a painted **Wild zone** and a **Wild battle now** command.

```json
{
  "kinds": [
    { "id": "spawner", "label": "Spawner", "color": "#e8a33d", "icon": "sparkles", "place": "object",
      "hint": "Shows a wandering Pokémon here when the map is entered.",
      "fields": [
        { "key": "species", "label": "Pokémon", "type": "species", "default": "PIKACHU" },
        { "key": "level", "label": "Level", "type": "int", "min": 1, "max": 100, "default": 5 }
      ] },
    { "id": "zone", "label": "Wild zone", "color": "#d4357a", "icon": "swords", "place": "cells",
      "hint": "Each step on a painted cell may start a wild battle.",
      "fields": [
        { "key": "species", "label": "Pokémon", "type": "species", "default": "RATTATA" },
        { "key": "level", "label": "Level", "type": "int", "min": 1, "max": 100, "default": 3 },
        { "key": "chance", "label": "Chance (1 in N steps)", "type": "int", "min": 1, "default": 8 }
      ] }
  ],
  "commands": [
    { "verb": "my_mod:battle", "label": "Wild battle now", "help": "Starts a wild battle right away.",
      "params": [
        { "key": "species", "label": "Pokémon", "type": "species", "default": "MEW" },
        { "key": "level", "label": "Level", "type": "int", "min": 1, "max": 100, "default": 10 }
      ] }
  ]
}
```

Replace `my_mod` with your mod's id. The studio adds your mod's id to each kind for you: in your Lua, the Spawner is `my_mod:spawner` and the zone is `my_mod:zone`.

All the options are listed in the [Reference](#reference) below.

## Step 2: Write the Lua

Create `extensions.lua` in your mod's folder. This one makes the three entries above work:

```lua
return function(mod)
  local function mapDef(id) return mod.game.data.maps[id] end

  -- Spawner objects: a Pokemon-looking person wanders there while the map is live
  mod.events:on("map.entered", function(ev)
    local def = mapDef(ev.mapId)
    for _, obj in ipairs(def and def.objects or {}) do
      local c = obj.custom
      if type(c) == "table" and c.kind == "my_mod:spawner" then
        mod.world:spawnNpc(ev.mapId, { x = obj.x, y = obj.y, sprite = "SPRITE_MONSTER", movement = "WALK", range = "ANY_DIR" })
      end
    end
  end)

  -- Wild zone cells: a step there starts a wild battle 1 in `chance` times
  mod.events:on("world.stepped", function(ev)
    local def = mapDef(ev.mapId)
    local cells = def and def.customCells and def.customCells["my_mod:zone"] or {}
    for _, cell in ipairs(cells) do
      if cell.x == ev.x and cell.y == ev.y and math.random(cell.chance or 8) == 1 then
        mod.world:startWildBattle(cell.species, cell.level or 5)
        return
      end
    end
  end)

  -- the "Wild battle now" command
  mod.commands:register("my_mod:battle", function(ctx, species, level)
    mod.world:startWildBattle(species, level)
  end)
end
```

What the code reads is described in [What the studio saves](#what-the-studio-saves). See gen1recomp's modding docs for everything `mod.events`, `mod.world` and `mod.commands` offer.

## Step 3: Load the Lua from main.lua

Open your mod's `main.lua` and add one line that loads `extensions.lua`, next to the line that loads the studio's file:

```lua
return function(mod)
  require("mods.my_mod.studio_content")(mod)
  require("mods.my_mod.extensions")(mod)
end
```

The studio never rewrites `main.lua` or `extensions.lua`, so your code is safe there. Don't put code into `studio_content.lua`: the studio rewrites it on every save.

## Step 4: Use it in the studio

1. Open your mod in the studio (or reopen it, if it was open: the file is read when a mod opens).
2. **Maps workspace:** the toolbar now has
   - a **+** button with your kind's icon for each **placed** kind: click it, then move the new object where you want it and fill in its values on the right;
   - a paint button for each **area** kind: set the values on the right, drag on the map to paint, right-drag to erase. With the Select tool, click a painted cell to change it on its own.
3. **Events workspace:** your commands are in the command menu under **Mods**, with input fields for their values.
4. **Save.**

If something in `studio_extensions.json` is wrong (bad JSON, an unknown type …), the studio skips that entry and logs a warning. Gear menu → **Report a bug…** shows the log.

## Step 5: Test in the game

Use **Play from here** on a map with your kinds. Change the Lua, close the game and play again; the studio doesn't need to be reopened for Lua changes. Run **Validate** before you share the mod.

## Reference

### Kinds

| Key | Meaning |
|-----|---------|
| `id` | A plain name (letters, digits, `_`). The studio adds your mod's id: `my_mod:spawner`. |
| `label` | The name shown in the studio. |
| `place` | `"object"`: placed like a person, one per click. `"cells"`: painted over cells. |
| `color` | The marker color, like `"#e8a33d"`. |
| `icon` | One of: bell, box, bug, circle-dot, crosshair, droplet, egg, eye, flag, flame, gem, ghost, heart, key, leaf, lock, map-pin, music, package, shield, skull, sparkles, star, swords, target, zap. |
| `sprite` | Placed kinds: the object's sprite (default `SPRITE_POKE_BALL`; the game needs one). |
| `visible` | Placed kinds: `true` shows the object in the game; by default it's hidden (`hidden = true`), and only your Lua does something with it. |
| `fields` | The values the studio asks for (below). |
| `hint` | A line of help in the studio. |

### Commands

| Key | Meaning |
|-----|---------|
| `verb` | The name your Lua registers with `mod.commands:register`. Start it with your mod's id. |
| `label`, `help` | What the event editor shows. |
| `params` | The command's values, in this order (same format as fields). |

### Fields

Each field has a `key` (a plain name; `x`, `y` and `kind` are taken), a `label`, a `type`, and optionally a `default`, `min`, `max`, `hint`, and `options` (a list, for `select`).

| Type | Edited as |
|------|-----------|
| `text` | a line of text |
| `int` | a number (`min`, `max`) |
| `bool` | a checkbox |
| `select` | a menu of `options` |
| `species`, `item`, `move` | the game's ids, with search |
| `map`, `sprite` | a map id, a sprite id |
| `flag` | an event flag name |

### What the studio saves

**A placed kind** is a map object with a `custom` table:

```lua
{ index = 5, name = "PALLET_TOWN_OBJ_5", x = 12, y = 9, sprite = "SPRITE_POKE_BALL",
  movement = "STAY", range = "NONE", hidden = true,
  custom = { kind = "my_mod:spawner", species = "PIKACHU", level = 5 } }
```

**Painted cells** are a list per kind on the map:

```lua
customCells = {
  ["my_mod:zone"] = { { x = 4, y = 8, species = "RATTATA", level = 3, chance = 8 }, ... },
}
```

**A command** is an ordinary event row: `{ "my_mod:battle", "MEW", 10 }`.

The game keeps these as they are: map objects and maps accept extra fields.
