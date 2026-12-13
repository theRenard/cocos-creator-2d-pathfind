---
title: "Enemies that chase"
date: 2022-12-12
summary: "Making a character actually walk the path, then many of them, then cleaning up the code that grew along the way."
tags: ["project"]
status: "draft"
period:
  from: 2022-12-02
  to: 2022-12-12
commits:
  from: "39864a4"
  to: "af5fa11"
  count: 4
reconstructed: true
generated: true
---
December is where the path turns into movement. In `39864a4` ("add move") the script starts walking a node along the computed path, and the map itself changes in the same commit.

Then `795a690` ("move enemy") adds the pieces that make it look alive. The script now knows which way it is moving (up, down, left, right) and hands that to an `AnimationManager`, so the right animation plays. There is also a small but telling change: `dontCrossCorners` goes from `false` to `true`. I read it as the enemies cutting through wall corners and me turning that off.

`61c6423` ("multiple enemies") is the biggest step of the month, with 9 files and about 700 lines added. The script is renamed to `EnemyBehavior.ts`, and an `Enemy` prefab and an `EnemyManager` appear. One enemy becomes many.

Two days later, on the same evening of 12 December, `af5fa11` is a refactor. `EnemyBehavior.ts`, which had grown to about 320 lines, goes away. Its job is split into `Enemy.ts` (the character) and `PathFinding.ts` (the grid and the search). This is the shape the project keeps from here on.

The chapter ends with several enemies chasing the player and code that is easier to explain.
