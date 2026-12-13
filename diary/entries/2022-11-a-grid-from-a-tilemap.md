---
title: "Two \"first commits\" and a very red grid"
date: 2022-11-29
summary: "I committed \"first commit\" twice, then taught a tilemap to become a grid for A*. Debug colours included."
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
18 November 2022. I drop 47 files into git in one go (a scene, a "Boy" sprite sheet, an urban Tiled map) and call it "first commit". Eleven days later I do it again. Same message, second "first commit". Either I forgot the first one counted, or the first one was just moving boxes and the second is where the idea actually shows up. Let's go with the second one.

That second "first commit" rewrites `Pathfinding.ts`, and the plan is simple: take the Tiled layer, turn it into a matrix where `0` is walkable and `1` is a wall, hand it to the `pathfinding` library and let A* do the thinking. Someone else's algorithm, my name on the demo. Perfect.

The trick is to be pessimistic: everything starts blocked, and only the tiles that really exist in the layer get opened up:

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

After that the grid and the finder are just library calls, which is the nicest kind of code to write:

```ts
finder: PF.AStarFinder = new PF.AStarFinder({
  allowDiagonal: true,
  dontCrossCorners: true,
});

createGrid() {
  this.grid = new PF.Grid(this.matrix);
}
```

And the path is recomputed every second with `setInterval`. Elegant? No. Does it follow a moving target? Yes. Moving on.

The same commit also adds a debug mode, which says a lot about how that went. It paints the grid over the map with `Graphics`: red for walls, green for floor, blue for the path. Nobody writes that much debug drawing for fun, so my guess (the commit won't confess) is that lining up tile coordinates with world coordinates fought back.

End of the chapter: a beautiful blue path across a red and green map. Nobody walks on it yet. It's a very expensive screensaver.
