# Blackjack

A browser-based Blackjack game built with vanilla HTML, CSS, and JavaScript — no dependencies, no build step. Just open the file and play.

## Play

Open `blackjack.html` in any modern browser. No installation required.

## Features

- **$1,000 starting chips** with five chip denominations: $5, $10, $25, $50, $100
- **Hit, Stand, Double Down** — standard player actions
- **Blackjack pays 3:2**
- **6-deck shoe** that reshuffles automatically when running low
- Dealer stands on hard 17, hits on soft 17 (standard casino rules)
- Animated card dealing and a game-over screen when chips run out

## How to Play

1. Click chip buttons to place your bet
2. Click **Deal** to start the round
3. Choose your action:
   - **Hit** — draw another card
   - **Stand** — end your turn and let the dealer play
   - **Double** — double your bet, take exactly one more card, then stand
4. Click **New Round** to play again after each hand

## Rules

| Outcome | Payout |
|---|---|
| Blackjack (A + 10-value) | 3:2 |
| Win | 1:1 |
| Push (tie) | Bet returned |
| Bust / Loss | Bet lost |

## Project Structure

```
blackjack/
└── blackjack.html   # entire game — markup, styles, and logic in one file
└── README.md
```
