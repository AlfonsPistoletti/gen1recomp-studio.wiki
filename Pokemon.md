# Pokémon

The **Pokémon** workspace (key **2**) edits every species: stats, types, evolutions, moves, the Pokédex entry, art and cry. You can also add new Pokémon.

![The Pokémon workspace: species list on the left, the Pokémon's page in the middle, Pokédex entry and cry on the right](images/screenshots/pokemon.png)

## Finding a Pokémon

- The list on the left shows every species. Type to search (**Ctrl+F**).
- The <img src="images/icons/arrow-down-up.svg" width="16" alt="sort"> sort button orders the list: by Pokédex number, name, type, or any base stat (and their total).
- Changed Pokémon are marked **edited**, your own ones **new**.

## Stats and types

- **Name**, **Type 1** and **Type 2** (for a single type, leave Type 2 empty).
- **Base stats:** HP, Attack, Defense, Speed and Special, with their total.
- **Catch rate:** how easy it is to catch (higher is easier).
- **Base EXP:** how much experience defeating it gives.
- **Growth rate:** how fast it levels up.

## Evolutions

**+ Evolution** adds one. Pick what it **evolves into** and how:

- **Level:** at a level;
- **Item:** with an evolution item (a stone, for example);
- **Trade:** when traded.

A Pokémon can have several evolutions (like Eevee). **Remove** takes one away.

## Moves

- **Learned moves:** the moves it learns by level. **+ Learned move** adds one; pick the move and the level.
- **Starting moves:** up to 4 moves it knows at level 1.
- **TM/HM:** tick the machines it can learn.

To make a new TM or HM, see [[Moves and items]].

## Pokédex entry

On the right, under **Pokédex & cry**:

- **Category:** shown as "SEED POKéMON".
- **Height** in feet and inches, **weight** in tenths of a pound (150 = 15.0 lb).
- **Entry text:** one line per row; a blank line starts a new page. The boxes below show how it looks in the game.

## Art

![The Art card: front and back sprites, menu icon, battle palette and Full color](images/screenshots/pokemon_art.png)

- **Front** and **Back sprite:** **Import…** your own picture, or **Use art of…** another Pokémon.
  - Imported pictures are turned into the Game Boy's 4 shades. Tick **Full color** to keep the colors as they are.
  - Front sprites come in a few sizes; the import lets you pick one.
  - The **drawn 1× / 2×** menu under each sprite sets how big the game draws it in battle. The game draws its 32×32 back sprites doubled.
  - Reusing the game's own art doesn't copy it into your mod: the game builds it from the player's own ROM when it loads, so your mod stays free of game art.
- **Menu icon:** the small picture in the party menu. Pick one of the game's icon shapes, or **Import…** your own (16×16, two frames for the little animation).
- **Battle palette:** the colors the game paints the Pokémon in during battle. In RED++ mode the game uses RED++'s colors for the same palette name.
- **Colors** (top right of the page): preview the pictures in the Game Boy colors or in RED++ colors.

## Cry

- **Import sound…:** a WAV, OGG, MP3 or FLAC file of your own. Keep it short: a cry is a second or two.
- **Use the cry of…:** borrow another Pokémon's cry.
- The game's own cries can't be played in the studio: the game creates them while it runs. For a new cry in the Game Boy style, the card links to a Gen 1 cry synthesizer. Make one there, export it as .wav and import it.

## New Pokémon

1. Click **+ New** above the list.
2. Pick the Pokémon to start from, then give the new one a name (up to 10 letters) and an id (in capitals, like `MY_MON`).
3. The copy gets the next free Pokédex number and starts with the original's stats, moves, menu icon, cry and its own copy of the Pokédex text.

Things to know:

- Its art starts as the original's (reused from the player's ROM, as above), or as placeholder pictures if the original's art can't be reused. Import its own art on the **Art** card.
- To make it appear in the game, put it in a [wild table](Maps#wild-pokémon), in a trainer's team ([[Trainers]]), or give it away with an event ([[Events]]).
- As long as nobody plays your mod yet, you can rename your own Pokémon's id; the studio updates every place that uses it.

## Going back

- **Revert to base** puts a changed game Pokémon back the way the game has it: stats, moves, art, menu icon and cry together. It's one undo step, so **Ctrl+Z** brings your changes back.
- For your own Pokémon, the button is **Delete Pokémon**.

---

**Next:** [[Moves and items]]
