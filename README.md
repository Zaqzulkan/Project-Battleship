# Battleship

The start of a Battleship game in JavaScript, with the game logic separated from the page and written next to its tests.

| File | Job |
|---|---|
| `gamelogic.js` | Ships, boards, players and turns |
| `platform.js` | Draws the 10x10 boards |
| `battleship.test.js` | Jest tests for the logic |

My favourite method name in here is `allShipsAreDoomed()`. I stand by it.

## Status

Not finished, and it sank with honour. The logic and the page do not fully speak to each other yet, there is no `index.html`, and the computer has no idea how to aim. I left it here because the split between logic, page and tests is the part worth looking at.

## What I practiced

- Classes with one job each
- Keeping the game logic away from the DOM so it can be tested

Part of [The Odin Project](https://www.theodinproject.com/).
