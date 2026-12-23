---
title: Roll Home
order: 2
kind: game
status: coming to iPhone
description: A marble puzzle for iPhone. Swipe the marble into the hole on 63 small boards, until the game starts lying to you.
started: 2026-12-21
platforms: [iPhone]
stack: [Swift, SpriteKit]
cover_image: /assets/images/projects/roll-home.webp
cover_width: 1280
cover_height: 720
cover_alt: "Three Roll Home screens: a Kitchen board, a Backstage board and the Garden level map"
thumbnail: /assets/images/projects/roll-home-thumb.webp
links:
  - label: Play three boards
    url: https://rollhome.goodbran.com/
  - label: Source code
    url: https://github.com/GoodBran/roll-home
---

Roll Home is a marble puzzle for iPhone: swipe, and the marble rolls until something stops it. Get it into the hole. Version 1.0 is still being tested, but you can [play three boards in your browser](https://rollhome.goodbran.com/) now.

## How it plays

The walls are your brakes, so the puzzle is finding the right order of swipes. That works for a few levels. Then some of the controls start to lie, and the phone in your hand might be part of the puzzle.

- **63 levels in seven chapters.** They run from Kitchen (gentle) to Backstage (merciless), nine levels each.
- **39 badges.** Collecting them unlocks new marbles and boards.
- **No ads and no accounts.**

## How it's made

The game is written in Swift with SpriteKit and needs iOS 17 or later. A Python tool generates and solves the levels, and separate checks cover the game rules, hints and marble motion. Music and sound effects were made with ElevenLabs.
