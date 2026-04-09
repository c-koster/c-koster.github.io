# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
hugo server          # local dev server at http://localhost:1313 with live reload
hugo --gc --minify   # production build to public/
```

## Architecture

This is a Hugo static site using the [Dream theme](https://github.com/g1eny0ung/hugo-theme-dream) (installed as a git submodule at `themes/dream`). It deploys to GitHub Pages via GitHub Actions (`.github/workflows/hugo.yaml`) triggered on push to `hugo-refactor`. The live domain is `www.cultonkoster.com`.

**Content** lives in `content/`:
- `content/about/me.md` — the sidebar "about" bio (the `index.md` beside it marks it as a headless bundle)
- `content/posts/` — project/research cards shown as a masonry grid on the homepage

**Theme overrides** in `layouts/`:
- `layouts/_default/baseof.html` — overrides the theme's base template to inject Google Tag Manager (`GTM-TVKNWC6`)
- `layouts/partials/gtm.html` — the GTM snippet partial
s
**Static assets** in `static/`:
- `static/images/` — profile photo and project cover images
- `static/CNAME` — custom domain declaration

**Social links** are configured in `data/socials.toml` using Ionicon icon names (see https://ionic.io/ionicons).

**Nav bar custom items** are added via `[params.navItems]` in `hugo.toml`.

**Deployment**: The GitHub Actions workflow builds Hugo and deploys via `actions/deploy-pages`. GitHub Pages must be set to source = "GitHub Actions" in repo settings for deployment to work.

**Documentation & Development**:
- https://gohugo.io/getting-started/quick-start/ 
- https://themes.gohugo.io/themes/hugo-theme-dream/