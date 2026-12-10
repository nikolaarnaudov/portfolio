---
name: deploy-to-gh-pages
description: Orchestrates the deployment of the Angular workspace to GitHub Pages. Use when the user asks to deploy to GitHub Pages, publish the site, or run the deployment script.
---

# Deploy to GitHub Pages

## Quick Start

When the user wants to deploy the project to GitHub Pages, execute the following command:

```bash
npm run deploy
```

To inspect the merged output in `dist/gh-pages` without publishing to the branch, use
`npm run deploy:dry-run`.

## How it works

This project contains a custom deployment script (`scripts/deploy.js`) that automates the entire GitHub Pages deployment process for the multi-project Angular workspace.

The script performs the following steps automatically:
1. Detects the host, owner and repository name from the git remote (`git config --get remote.origin.url`) and derives the base href from them — `/pages/<owner>/<repo>/` on GitHub Enterprise, `/<repo>/` on github.com, `/` for a `<owner>.github.io` user site. Nothing is hardcoded, so a renamed clone deploys correctly. Set `PAGES_BASE_HREF` to override for other hosting setups.
2. Discovers every project in `angular.json` that has a build target. No project list is hardcoded — adding a prototype requires no change to the script.
3. Builds each project with its own base href: `landing-page` at the site root, every other project at `/<base-href>/<project-name>/`.
4. Merges the build outputs into a single `dist/gh-pages` directory (landing page at the root, each prototype in its own subdirectory).
5. Copies the landing page's `index.html` to `404.html`, so an unknown path lands on the portal instead of GitHub's 404 page.
6. Generates a `.nojekyll` file to prevent GitHub from ignoring files that start with underscores or dots.
7. Publishes `dist/gh-pages` to the `gh-pages` branch via the `gh-pages` npm package, with `dotfiles: true` so `.nojekyll` is actually included.

You do not need to manually build or move files. Running `npm run deploy` handles everything.

## Deep links

All apps use Angular's hash location strategy (`withHashLocation()`), because GitHub Pages is a
static file server and cannot rewrite unknown paths to `index.html`. Shared links to a specific
page therefore look like `/pages/<org>/<repo>/<prototype>/#/<route>`. If a deep link 404s, check
that the app's `app.config.ts` still passes `withHashLocation()` to `provideRouter`.

## First deployment

The `gh-pages` branch is created by the first successful run. If the deployed URL shows the
repository instead of the site, confirm the repo's **Settings → Pages** source is set to the
`gh-pages` branch.

## Sharing one prototype instead of the whole workspace

This skill deploys everything in `projects/` to *this* repo's own Pages — a private working
preview that gets overwritten on every run. To share a single prototype in the org-wide
gallery instead — a permanent, versioned, discoverable link — use the `publish-to-gallery`
skill (`npm run publish-prototype`) instead.
