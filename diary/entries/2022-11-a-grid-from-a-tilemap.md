---
title: "A grid from a tilemap"
date: 2022-11-29
summary: "From an empty Cocos project to a first A* path computed on a grid built from the Tiled map."
tags: ["project"]
status: "draft"
period:
  from: 2022-11-18
  to: 2022-11-29
commits:
  from: "4f0b101"
  to: "03a55d4"
  count: 2
reconstructed: true
generated: true
---
The project starts on 18 November 2022 with a single big commit (`4f0b101`, 47 files). It already contains a scene, a "Boy" sprite sheet and an urban Tiled map. Both commits are named "first commit", so the first one is really the scaffold and the second one is where the idea starts to exist.

That second commit, `03a55d4`, is the one that matters. It rewrites `Pathfinding.ts` and, from the diff, the approach is clear: take the Tiled layer, turn it into a matrix where `0` is walkable and `1` is blocked, hand that matrix to the `pathfinding` library, and run A* on it. The script sets up the matrix, builds the grid, computes a path, and then recomputes the path every second with `setInterval`, so a moving target is followed.

I seem to have wanted to *see* what was happening, because the same commit adds a debug mode. It draws the grid over the map with `Graphics`: red for blocked tiles, green for walkable ones, blue for the current path. Nothing in the commit message says so, but the amount of debug code suggests that getting the tile coordinates to line up with the world coordinates was the hard part.

The chapter ends with a path that is computed and visible, but nobody walks along it yet.
