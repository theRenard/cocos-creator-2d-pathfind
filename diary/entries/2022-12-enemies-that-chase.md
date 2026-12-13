---
title: "Enemies that chase (and a flip-flop)"
date: 2022-12-12
summary: "A character learns to walk, then there are many of them, then I refactor the 320-line monster I just made. Also, one boolean has an identity crisis."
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
December is where the blue line finally gets someone to walk on it. In "add move" the script starts pushing a node along the computed path, and I touch the map too, because of course I do. The same commit also flips `dontCrossCorners` from `true` to `false`. Remember that, it comes back.

Then "move enemy" makes it look alive. The movement is a tween from tile to tile, and when one finishes the next path is computed and the next tween starts. Walk, think, walk, think, like a tourist with no map:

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

It also keeps track of which way it's going (up, down, left, right) and tells an `AnimationManager`, so the right animation plays. And `dontCrossCorners` goes back to `true` in the very same commit. Eight days, one flip, one flip back. My reading: with corners allowed the characters probably started cutting through walls like ghosts, and I went "ah. no."

Then comes "multiple enemies", the biggest step of the month: 9 files, about 700 lines added. The script gets renamed to `EnemyBehavior.ts`, and an `Enemy` prefab and an `EnemyManager` show up. One enemy becomes many. Many enemies are, as it turns out, many times the code.

And then, that same evening (12 December, 23:30, the hour of questionable decisions), I look at `EnemyBehavior.ts`, now about 320 lines of everything-in-one-place, and decide it has to go. Its job gets split into `Enemy.ts` (the character) and `PathFinding.ts` (the grid and the search). The file I created that morning is deleted by night. It lived a short, intense life. The project keeps this shape from here on.

Chapter ends with several enemies chasing the player and code I can actually explain. Progress.
