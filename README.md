# luksow.com

Source for [luksow.com](https://www.luksow.com) — Łukasz Sowa's personal site.

Static site built with [Astro](https://astro.build), TypeScript strict mode, plain CSS. Deployed to DigitalOcean App Platform via the config in `.do/app.yaml`.

## Run

```sh
npm install              # first time only
npx astro dev            # dev server (starts at localhost:4321, auto-picks next free port)
npx astro build          # production build → dist/
npx astro preview        # preview the production build
```

## Structure

```
src/
├── layouts/
│   └── BaseLayout.astro   # shared shell (head, nav, footer, global CSS, OG/Twitter meta)
├── pages/
│   ├── index.astro        # Home / About
│   ├── work.astro         # Work & Highlights
│   └── notes/
│       ├── index.astro    # Blog listing
│       └── [id].astro     # Dynamic blog post route
├── content/
│   └── notes/             # Markdown blog posts live here
└── content.config.ts      # Content collection schema (glob loader)

public/
├── favicon.svg            # ƛS lambdabar-S monogram
└── photo.jpg              # Profile photo
```

## Add a blog post

Drop a new `.md` file into `src/content/notes/` with frontmatter:

```markdown
---
title: "Post title"
date: 2026-04-11
description: "Optional one-line summary used in the listing and as meta description"
---

Post body in markdown.
```

The listing page and the dynamic route pick it up automatically.

## Deploy

`.do/app.yaml` configures DigitalOcean App Platform.
- Build command: `npm run build`
- Output dir: `dist`

Push to `master` to trigger a deploy (if the App is wired to the GitHub repo).
