---
title: "Ship it, then explain it"
date: 2023-02-20
summary: "The demo gets a web build, a README, and one last tweak with a very unhelpful label."
tags: ["project"]
status: "draft"
period:
  from: 2023-01-18
  to: 2023-02-20
commits:
  from: "adbe4a1"
  to: "ba86ae4"
  count: 3
reconstructed: true
generated: true
cover: "assets/pathfinding-preview.png"
---
Then a month of nothing. On 18 January 2023 I build the game for the web and the demo becomes shippable: a web-desktop build template, an idle animation and a project icon. The demo goes from "works on my machine" to "works on a machine".

A month later, 20 February, I finally explain what I made. First a preview screenshot and a README, and `package.json` shows the deploy route: a `gh-pages` script that publishes `build/web-desktop`. Then one last tweak that changes exactly one line of the README, labelled... "update". Of course it is. 10/10 label, tells you absolutely nothing.

![The cover image from the README: a path across a city map, in big pixel letters.](assets/pathfinding-preview.png)

The README links to a live demo and to a blog article, so the code was meant to be read together with the text. What I learned writing it, the history doesn't say, and I'm not going to pretend I remember. Short chapter. Sometimes that's all the story there is.
