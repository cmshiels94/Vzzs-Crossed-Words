# Irish crossword

A crossword about Irish pop culture and history that runs in any web browser. A wrong letter turns red as soon as you type it, and a word turns gold once every letter is right. It saves your progress in the browser and can reveal a letter, a word or the whole puzzle if you're stuck.

## What's in this folder

- `index.html`: the crossword player, with the puzzles inside it.
- `README.md`: this page.

## Where it runs

Once GitHub Pages is switched on (Settings, then Pages, then deploy from the main branch), the crossword is live at `https://your-username.github.io/your-repository-name/`. Any change you commit goes live there within a couple of minutes.

## About saving progress

Progress is saved in the browser you play in. It survives closing the tab or restarting the computer, but it doesn't move between devices, and clearing your browser history for the site wipes it.

## Adding a new puzzle

Open `index.html` (on GitHub, click the file and then the pencil icon to edit it). Find the line `PUZZLES START`. Add your new puzzle inside the square brackets just below it, after the last puzzle, with a comma between them. Click **Commit changes** when you're done. Each puzzle looks like this:

```js
{
 "id": "irish-mix-2",
 "title": "My second puzzle",
 "made": "2027-01-05",
 "rows": 15,
 "cols": 15,
 "entries": [
  {"answer": "BONO", "clue": "U2 frontman born Paul Hewson", "row": 0, "col": 0, "dir": "across"},
  {"answer": "BOYNE", "clue": "River of a 1690 battle", "row": 0, "col": 0, "dir": "down"}
 ]
}
```

- `row` and `col` give the first square of the answer, counting from 0 at the top left.
- `made` is the date you made it, written year-month-day. It shows under the title as "Made 5 January 2027".
- `dir` is `across` or `down`.
- Put a space in a multi-word answer (`DERRY GIRLS`) and the clue shows `(5,5)`.
- Answers that cross must share the same letter in the crossing square.
- Give every puzzle a new `id` and never change the `id` of one people have already played, because saved progress is tied to it.

A dropdown to switch puzzles appears automatically once there is more than one.
