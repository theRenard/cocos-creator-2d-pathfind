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
December is where the path turns into movement. In "add move" the script starts walking a node along the computed path, and the map itself changes in the same commit. The same commit also flips `dontCrossCorners` from `true` to `false`.

Then "move enemy" adds the pieces that make it look alive. The movement is a tween from tile to tile, and when one tween finishes the next path is computed and the next tween starts:

```ts
startFollowingPath() {
  this.createPath();
  const nextPosition = this.path[1];
  if (nextPosition) {
    const [x, y] = nextPosition;
    const position = this.convertMatrixPositionToPosition([x, y], true);
    tween(this.node)
      .to(this.moveDuration, { position }, {
        onStart: () => {
          this.move(this.node.getPosition(), position);
          this.animate();
        },
        onComplete: () => {
          this.startFollowingPath();
          this.animate();
        },
      })
      .start();
  }
}
```

The script also knows which way it is moving (up, down, left, right) and hands that to an `AnimationManager`, so the right animation plays. In the same commit `dontCrossCorners` goes back to `true`. I read the two flips as an experiment: with corners allowed, characters probably cut through wall corners, so I put it back.

"Multiple enemies" is the biggest step of the month, with 9 files and about 700 lines added. The script is renamed to `EnemyBehavior.ts`, and an `Enemy` prefab and an `EnemyManager` appear. One enemy becomes many.

Later that same day, on the evening of 12 December, a refactor lands. `EnemyBehavior.ts`, which had grown to about 320 lines, goes away. Its job is split into `Enemy.ts` (the character) and `PathFinding.ts` (the grid and the search). This is the shape the project keeps from here on.

The chapter ends with several enemies chasing the player and code that is easier to explain.
