---
title: Rook
order: 3
kind: game
status: in development
description: A chess puzzle game for iPhone with 30,000 puzzles and Stockfish built in. It all works in airplane mode.
started: 2026-12-22
platforms: [iPhone]
stack: [SwiftUI, TypeScript, Stockfish]
cover_image: /assets/images/projects/rook.webp
cover_width: 1280
cover_height: 720
cover_alt: "The same Rook puzzle in light mode and in dark mode, where a streak of 24 has set the board's frame on fire"
thumbnail: /assets/images/projects/rook-thumb.webp
links:
  - label: Play the web version
    url: https://knightfall.goodbran.com/
  - label: Source code
    url: https://github.com/GoodBran/knightfall
---

Rook is a chess puzzle game for iPhone, with 30,000 puzzles and the Stockfish engine included, so it all works offline. It isn't released yet. You can play its web version, [Knightfall](https://knightfall.goodbran.com/), in your browser today.

## How it plays

Find the best move, then try a different one and see how Stockfish responds.

- **Keep a streak.** Solve on the first try, without hints or analysis. At 5 in a row the board's frame catches fire, and it burns higher at 10 and 25.
- **Look closer.** Stockfish grades your moves, and you can explore the best line from any position.
- **Watch the bird.** The rook beside the board blinks while you think, jumps when you find the move and shakes its head at a miss.
- **Move between devices.** Progress transfers between Rook and Knightfall with a file.

## How it's made

The app is SwiftUI and needs iOS 17 or later. It shares its chess rules, puzzle selection and scoring with the web game, running the same TypeScript code inside the app. Stockfish runs on the phone as WebAssembly.
