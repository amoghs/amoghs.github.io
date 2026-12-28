# amogh.me

Plain Jekyll site. GitHub Pages builds it on every push to `master`, so there is no build step.

**New blog post:** add `_posts/YYYY-MM-DD-some-slug.md`:

```
---
title: "Post title"
description: "One line summary."
cover: /assets/blog/some-slug/cover.jpg   # optional, 1400x788, plus a 160x160 cover-thumb.jpg next to it
---

Write in markdown.
```

It shows up at `/blog/some-slug/`. Posts with an `original:` link are the old eesel ones and are listed under "Old posts".

**Resume:** edit `resume.html`, and replace `amogh-sarda-resume.pdf`.
