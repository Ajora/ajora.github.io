# ajora.github.io

A Jekyll site. GitHub Pages builds and publishes it whenever something is pushed to `main`.

## Write a post

Add a file to `_posts/` named `YYYY-MM-DD-short-name.md`, for example `_posts/2026-12-14-not-the-model-1.md`:

```markdown
---
title: "Not the Model, issue 1"
description: "Optional one line for search results and link previews."
---

The post, in Markdown.
```

- The date in the file name is the post's date. The short name becomes the address: `ajora.github.io/posts/not-the-model-1.html`.
- `description` is optional. Without it, the first paragraph is used, cut to 160 characters.
- To remove a post, delete its file.
- This repository is public, so anything committed here, including unfinished drafts, can be read on GitHub.

## Preview on your own computer (optional)

Needs Ruby. Then, in this folder:

```
bundle install
bundle exec jekyll serve
```

and open http://localhost:4000.

## Publish

1. Create a public GitHub repository named exactly `ajora.github.io`.
2. Push this folder to its `main` branch.
3. In the repository's Settings → Pages, set the source to "Deploy from a branch", branch `main`, folder `/ (root)`.

The site appears at https://ajora.github.io a minute or two after each push.

## Visitor counts

Counted with Cloudflare Web Analytics (free, no cookies). In Cloudflare's dashboard, open Web Analytics, add the site `ajora.github.io`, copy the token from the JavaScript snippet it shows, and paste it into `cloudflare_analytics_token` in `_config.yml`. Counts appear in that dashboard. Local previews are never counted, and RSS readers are not counted at all.

## Credits

Set in Alegreya and Alegreya Sans by Huerta Tipográfica, under the SIL Open Font License (`assets/fonts/OFL-*.txt`).
