# TTT-800

**An unbeatable Tic-Tac-Toe engine powered by the Minimax algorithm.**

TTT-800 is a browser-based Tic-Tac-Toe game where you play against an AI opponent that uses Minimax to evaluate possible moves and make optimal decisions.

## Overview

The objective is simple: build a Tic-Tac-Toe engine that cannot be beaten.

The AI explores possible game states, evaluates their outcomes and selects the move that maximises its chances of winning while accounting for the opponent's optimal responses.

A perfect game should always result in either a CPU victory or a draw.

## Features

- [ ] Play against an AI opponent.
- [ ] Optimal decision-making using Minimax.
- [ ] Interactive browser-based GUI.
- [ ] Win, loss and draw detection.
- [ ] Restart and replay functionality.
- [ ] Responsive design.
- [ ] Move evaluation and game-state analysis.

## Algorithm

TTT-800 uses the **Minimax algorithm**, a recursive decision-making algorithm for two-player, zero-sum games.

The AI evaluates possible future moves under the assumption that both players play optimally.

- Maximising player: attempts to maximise the evaluation score.
- Minimising player: attempts to minimise the evaluation score.
- Terminal states: evaluated as wins, losses or draws.

The algorithm searches the available game tree to identify an optimal move.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Game structure |
| CSS3 | Interface and styling |
| JavaScript | Game logic and AI |
| Git & GitHub | Version control |
| GitHub Pages | Deployment |

## Running Locally

1. Clone the repository.
2. Open the project directory.
3. Open `index.html` in a browser.

Alternatively, use the VS Code Live Server extension.

## Future Development

- Game statistics and match history.
- Improved interface and animations.
- Performance analysis of the AI.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
