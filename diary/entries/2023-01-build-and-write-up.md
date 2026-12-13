---
title: "Build and write-up"
date: 2023-02-20
summary: "Packaging the demo as a web build, then a README with a preview and a link to the blog article."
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
---
After a month of silence, `adbe4a1` ("build game", 18 January 2023) makes the demo shippable: a web-desktop build template, an idle animation and a project icon.

The last two commits, a month later on 20 February, are about explaining it. `f5ba258` adds a preview screenshot and a README, and the `package.json` suggests the deploy route: a `gh-pages` script that publishes the `build/web-desktop` folder. `ba86ae4` is a one-line README change.

The README links to a live demo and to an article on my blog, so the code was meant to be read together with the text. I do not know from the commits what I learned writing it, so this chapter stays short.
