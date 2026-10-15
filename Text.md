# Text

The **Text** workspace (key **6**) holds every line of dialogue in the game: what people and signs say, trainers' lines, Pokédex entries, battle messages and more.

![The Text workspace: text list with search and filter on the left, the text with its code buttons and in-game preview in the middle, who uses it on the right](images/screenshots/text.png)

## Finding text

- **Search** (**Ctrl+F**) looks through both the text's name (like `_Route3Youngster2BattleText`) and its wording, so you can type part of a sentence you saw in the game.
- The menu next to it picks **All** texts, or only the ones used **On maps** (people and signs).
- **Used by** (right) shows who says the text: a person or sign on a map (**Show on the map** jumps there) or a Pokédex entry. When it's empty, the game may still use the text from battle, menus or a script.

Most of the time you don't need this workspace: what a person, sign or trainer says can be edited right on the map, in the right panel when you select them (see [Maps](Maps#what-people-and-signs-say)).

## How text works in the game

The text box shows **two lines** at a time, and each line fits **18 characters**. The studio shows it like this:

- one line per row;
- a **blank line** starts a new page: the box waits for A/B (▼), then clears;
- longer texts scroll up line by line.

Below the text, boxes show how it will look in the game. A warning appears when a line can get wider than the box; names count at their longest (7 letters).

## Special codes

The buttons above the text insert them. Hover a button to see what it does.

| Code | Button | What it does |
|------|--------|--------------|
| `{PLAYER}` | Player | The player's name (up to 7 letters; RED if unnamed). |
| `{RIVAL}` | Rival | The rival's name (up to 7 letters; BLUE if unnamed). |
| `{DONE}` | Done | Ends the text. The box closes on the next A/B press, with no arrow. Most lines end with this. |
| `{PROMPT}` | Prompt | Ends the text with the blinking ▼ and waits for A/B. Used when something follows: a choice, another text, a battle. |
| `{USER}` | User | Battle text: the Pokémon using the move. |
| `{TARGET}` | Target | Battle text: the Pokémon the move is used on. |
| | New page | Inserts a blank line. |

A few rarer codes (`{RAM:…}`, `{NUM:…}`, `{SCROLL}`, …) appear in the game's own texts; **What the commands do** under the text explains them all. Keep them as they are unless you know what they fill in.

Every text must end with `{DONE}` or `{PROMPT}`. The preview says so when the ending is missing.

## New texts

- **+ New** adds a new text with a name of your choice.
- On a map, **Create text** (a new line for a person or sign) and **New text for this one** (an own copy of a game line) make one for you and link it right away.

## Going back

- **Revert to base** puts a changed game text back the way the game has it.
- Outside this workspace, every text box has **Back to the game's text** under it.

---

**Next:** [[Events]]
