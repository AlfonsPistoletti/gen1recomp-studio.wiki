# Moves and items

Moves live in the **Moves** workspace (key **3**), items in the **Items** workspace (key **4**). Both work the same way: a list on the left (with search and a sort button), the move or item in the middle, and on the right everything that uses it.

## Moves

![The Moves workspace: move list on the left, the move's numbers, effect, battle details and animation in the middle, the Pokémon using it on the right](images/screenshots/moves.png)

### The move

- **Name** (up to 12 characters, as shown in battle) and **Type**.
- **Power:** base damage. **Accuracy %:** the chance to hit. **PP:** uses before it runs out.
- **Priority:** higher goes first; 0 is normal.

### Effect

What the move does besides damage: pick one of the game's own effects, like lowering a stat or putting to sleep. A short description below says what the picked effect does.

### Battle details

- **Damage category:** Gen 1 decides physical or special by the move's type. Set it here only to override that for this move.
- **High critical-hit ratio:** crits much more often, like Slash or Karate Chop.

### Battle animation

**Plays the animation of** another move. The animation is read from the player's game when the mod loads, so no animation data is copied into your mod.

### Used by

The right panel lists the Pokémon that learn the move: at the start, at a level (**Lv 9**), or by TM/HM, and the trainers whose Pokémon use it. Click one to open it.

### New moves

**+ New** above the list makes a new move as a copy of an existing one. Give it a name and change its numbers and effect. Then teach it to Pokémon (**Learned moves** on their page, see [Pokémon](Pokemon)) or make a TM for it (see [New items](#new-items)).

### Custom move effects

When none of the game's effects fits, build your own, without writing code. Click **Customize this effect**: it makes an editable copy of the move's effect (named like `STUDIO_POUND`), and a summary line says what it does, for example *hits 2 times; 33%: lowers the target's Defense by 1*.

![A custom move effect: hits 2 times, normal damage, and a 33% chance to lower the target's Defense](images/screenshots/moves_custom_effect.png)

- **Kind:** a damaging move, or a status move that does no damage.
- **Hits:** how many times it hits (once, 2 times, 2–5 times, …).
- **Damage:** the normal power formula, or for example a fixed amount or the user's level.
- **Recoil %** (of the damage dealt, to the user) and **Drain %** (of the damage dealt, healed).
- **Never misses:** ignores accuracy and evasion, like Swift.
- **Side effects (after damage):** one row each. A row has a chance in %, what happens (**Stat change**, **Status**, **Confuse**, **Flinch**, **Heal**, …), who it hits (the target or the user) and its details (which stat, by how much). **+ Step** adds a row, **×** removes it.

A custom effect can be shared by several moves: pick it in another move's **Effect** menu. **Remove unused custom effect** cleans up one that no move uses any more.

## Items

![The Items workspace: item list on the left, the item's name, price, effect, catching numbers and shops in the middle, the shops selling it on the right](images/screenshots/items.png)

### The item

- **Name** (up to 12 characters, as shown in the bag) and **Price**: shops sell it for this and buy it back for half.
- **Key item:** can't be sold or tossed, and plays the key-item jingle when received.

### Effect

What the item does. **Built-in** is the game's own behaviour, described below the menu (*Catches a wild Pokémon. Battle only.*).

**Customize this effect** makes an editable copy, built from blocks like the custom move effects:

- **Heal HP** and **Revive**;
- **Cure status**;
- **Restore PP**;
- **Stat EXP** (vitamins) and **Level up** (Rare Candy);
- **Repel** and **Escape wild battle**;
- **Throw as a ball**.

It also sets **where** the item can be used: in battle, outside battle, or both. One custom effect can be shared by several items. **Back to built-in** puts back the game's own behaviour.

### Catching

Balls have a **Catching** card:

- **Always catches:** like the Master Ball.
- **Roll range:** lower is better (Poké Ball 255, Great Ball 200, Ultra Ball 150).
- **HP factor:** lower means the Pokémon's HP matters more (Great Ball 8, the others 12).
- **Wobble factor:** only changes how often the ball shakes on a miss.
- **Throw animation** and **Flicker** (the Ultra/Master Ball palette strobe on the throw).

### Sold at

Every shop in the game, with a box to tick: ticked shops sell the item. **Map** opens the shop's map. New items go at the end of a shop's list.

You can also edit a shop's whole list on its clerk in the Maps workspace (role **Shop clerk**, see [Maps › Roles](Maps#roles)).

### New items

- **+ Item** makes a new item. Set its price and what it does.
- **+ TM/HM** makes a new TM or HM that teaches any move. Its page lists the Pokémon that can learn it: tick them one by one, use **All** / **None**, or **Same as…** another TM.

To hand out a new item, sell it in a shop, put it in an item ball on a map, or give it away with an event ([[Events]]).

## Going back

**Revert to base** puts a changed game move or item back the way the game has it. Your own moves and items have **Delete move** / **Delete item** instead.

---

**Next:** [[Trainers]]
