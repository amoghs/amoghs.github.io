# amogh.me

Plain Jekyll site. GitHub Pages builds it on every push to `master`, so there is no build step.

**New note:** add `_posts/YYYY-MM-DD-some-slug.md`:

```
---
title: "Post title"
description: "One line summary."
cover: /assets/blog/some-slug/cover.jpg   # optional, 1400x788, plus a 160x160 cover-thumb.jpg next to it
---

Write in markdown.
```

It shows up at `/notes/some-slug/`. Posts with an `original:` link are the old eesel ones.

**Resume:** edit `resume.html`, and replace `amogh-sarda-resume.pdf`.

**Old notes:** `old: true` adds the "An old one" line at the top. For a video, copy the `<video class="reel">` tag from the silly videos note.

**Star a favourite:** add `starred: true` to the note's front matter, and it moves to the favourites section at the top of the blog page.
