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
The project starts on 18 November 2022 with one big drop of 47 files: a scene, a "Boy" sprite sheet and an urban Tiled map. The first two commits are both called "first commit", so the first is really the scaffold and the second is where the idea starts to exist.

That second commit is the one that matters. It rewrites `Pathfinding.ts`, and the approach is clear: take the Tiled layer, turn it into a matrix where `0` is walkable and `1` is blocked, hand the matrix to the `pathfinding` library, and run A* on it.

Everything starts blocked, and only the tiles that actually exist in the layer are opened up:

```ts
createMatrix() {
  this.matrix = Array(this.matrixHeight)
    .fill(BLOCKED)
    .map(() => Array(this.matrixWidth).fill(BLOCKED));
}

populateMatrixFromVerticesData() {
  const { vertices } = this.tiledLayer;
  for (let row = 0; row < vertices.length; row++) {
    if (vertices[row] !== undefined) {
      const cols = Object.keys(vertices[row]).map((key) => parseInt(key));
      for (const col of cols) {
        this.matrix[row][col] = WALKABLE;
      }
    }
  }
}
```

Then the grid and the finder are plain library calls:

```ts
finder: PF.AStarFinder = new PF.AStarFinder({
  allowDiagonal: true,
  dontCrossCorners: true,
});

createGrid() {
  this.grid = new PF.Grid(this.matrix);
}
```

The path is recomputed every second with `setInterval`, so a moving target is followed.

I seem to have wanted to *see* what was happening, because the same commit adds a debug mode. It draws the grid over the map with `Graphics`: red for blocked tiles, green for walkable ones, blue for the current path. Nothing in the commit message says so, but the amount of debug code suggests that getting the tile coordinates to line up with the world coordinates was the hard part.

The chapter ends with a path that is computed and visible, but nobody walks along it yet.
