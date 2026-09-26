# Deployment

The site is served by GitHub Pages from the `gh-pages` branch on the custom domain
**kalapritidesigns.com**. The domain comes from `public/CNAME`, which the build copies into `dist/`,
so no repository settings change is needed to keep it. https://stackified.github.io/kalapriti/
redirects to the custom domain.

## The workflow

`.github/workflows/deploy.yml` (`build-and-deploy`) runs on pushes and pull requests to `dev` and
`main`, and on manual dispatch. Concurrency is keyed per branch, so a `dev` run never cancels a
production deploy.

Every run:

1. Sets up Node.js 22 with the npm cache and runs `npm ci`.
2. Runs `npm run lint`.
3. Runs `npm run build`.
4. Verifies `dist/`:
   - `index.html` uses root-relative asset URLs (`src="/assets/...`)
   - no `/kalapriti/` subpath remains in `index.html`
   - `dist/CNAME` exists and contains `kalapritidesigns.com`
   - `dist/404.html` exists and uses `pathSegmentsToKeep = 0`
5. Uploads `dist/` as a build artifact (kept for 7 days).

Only a **push to `main`** goes further: `peaceiris/actions-gh-pages` publishes `dist/` to the
`gh-pages` branch with the built-in `GITHUB_TOKEN`.

## Branch flow

```
feat/... fix/... chore/...  --PR-->  dev  --PR-->  main  -->  gh-pages  -->  kalapritidesigns.com
                                     checks only    checks + publish
```

1. Cut a branch from `dev` and open a pull request into `dev`. CI runs the checks on the pull
   request and again on the push after merge; `dev` never deploys.
2. When `dev` is ready for release, open a pull request from `dev` into `main`.
3. Merging into `main` runs the checks and publishes the site.

## Manual deploy

`npm run deploy` builds and publishes `dist/` to `gh-pages` from a local machine. It skips the CI
verify step, so use it only when CI is unavailable, and run the checks yourself first.

## If the host changes

The `404.html` fallback and the restore snippet in `index.html` exist only because GitHub Pages has
no SPA rewrites. If the site moves to a host with rewrites, both can be removed. If the domain
changes, update `public/CNAME`, the absolute URLs in `index.html`, `public/sitemap.xml` and
`public/robots.txt`, and the checks in the workflow.
