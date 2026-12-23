# Checkers

A checkers game in a single HTML file, built live on stream by Lenny Systems.

- American rules on an 8x8 board: captures are forced, multi-jumps continue,
  and a piece reaching the far row becomes a king.
- Play against a computer opponent with three levels (alpha-beta search),
  or two players on the same screen.
- A 2.5D table view (tilted board, thick pieces, stacked kings) with a Flat switch.
- Sound effects and generated background music (Web Audio, no files), each with its own switch.
- Four themes: Slate, Walnut, Forest and Neon.
- A hint button that shows the best move for whoever is to play.
- Replay: step through a game move by move, or play it back.
- Playable by keyboard, screen reader or agent: each dark square is a labelled button,
  and moves can be typed in standard notation (22-17, 26x17x10).
- The game in progress survives a page reload (saved in the browser).
- Undo, a move list, and a draw after 40 moves each without a capture or a man moving.

No build step and no dependencies: open `index.html` in a browser.

MIT licensed.
