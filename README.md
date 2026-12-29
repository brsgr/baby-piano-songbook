# Baby piano songbook

Full-screen, color-coded sheet music for a five-key baby piano. It has 33 children's songs, laid out for a phone or tablet in landscape.

**Play it here:** https://brsgr.github.io/baby-piano-songbook/

## How to use it

- Pick a song from the menu.
- Press the key with the same color and number: 1 yellow, 2 orange, 3 green, 4 blue, 5 purple.
- Wider shapes last longer. A dashed shape is a rest.
- Swipe or use the arrows to turn the page in a longer song.
- In full screen, the phone stays awake until you leave full screen.
- A star (`5*`) marks a stand-in for a note the piano doesn't have.

The songs assume the keys play do, re, mi, fa, sol from left to right.

## Adding a song

Everything is in `index.html`, with no build step. Songs are in the `songs` list in the script at the bottom:

```js
["Hot Cross Buns", [
  "3/Hot|2/cross|1/buns/2;3/hot|2/cross|1/buns/2"
]]
```

- Each string is one line of music.
- Each note is `key/word/beats`. Beats default to 1.
- `|` separates notes and `;` is a bar line.
- `r` is a rest, and `*` after a key marks a stand-in note.

Add new songs at the end of the list, because the page remembers the last song by its position. The menu sorts itself.

## Running it locally

Open `index.html` in a browser.
