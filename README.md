# Stardust Expedition

A tiny deck-building card game in a single self-contained HTML file.

## Play

Open `index.html` in any browser. No build step, no dependencies, works offline.

## How it works

- You are the Cartographer, dueling five star guardians in sequence.
- Each turn you have 3 energy and a hand of 5 cards drawn from your deck.
- Cards attack, block, draw, heal, generate energy, or raise your Strength.
- The guardian's next move is always telegraphed as an **Intent**, so every turn is a small puzzle: spend energy on damage, or save HP with block?
- After each victory you draft 1 of 3 reward cards into your deck and rest (+6 HP), so your deck grows from 10 cards into a build of your own making.
- Beat all five guardians to chart the Final Constellation.

## Design notes

- Readable intent + block that expires each turn creates real decisions with only three numbers to track.
- Drafting after each fight gives roguelike progression in a five-minute run.
- Everything (markup, styles, game logic) lives in one file for instant play and easy review.
