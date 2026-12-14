# Cloudflare deployment draft

GitHub Pages remains the current host. These files prepare an alternative
deployment; they do not connect a Cloudflare account, change DNS, or change
repository visibility.

## The configuration

`wrangler.json` describes an assets-only Cloudflare Worker. There is no Worker
script, server, page generator, or build step. The existing HTML is uploaded
unchanged.

- `name` identifies the Cloudflare project, not its public domain. Use
  `cookiesforthecat` when creating the Worker in Cloudflare.
- `compatibility_date` pins the platform behavior to a known date.
- `workers_dev` enables the temporary Cloudflare address for testing.
- `assets.directory` points to the repository root, where the pages live.
- `html_handling` keeps directory URLs such as `/termine/`, redirecting
  `/termine` and `/termine/index.html` to that form.
- `not_found_handling` serves our `404.html` with an HTTP 404 for missing files.

`.assetsignore` starts by excluding everything and then permits only the site
files: the nine HTML pages, assets, icons, robots, sitemap, manifest, and calendar
downloads. Repository metadata, `daten/`, `skripte/`, configuration, and project
documentation are excluded. The GitHub Pages `CNAME` file is excluded too;
Cloudflare domains are configured separately.

New pages or new root-level public files need an explicit entry in
`.assetsignore`. New images and press downloads under `assets/`, and generated
`.ics` files under `termine/kalender/`, are included automatically.

## Cloudflare settings for the first test deployment

Connect the existing GitHub repository through Workers Builds. Grant the
Cloudflare GitHub app access to this repository only. Use these settings:

| Setting | Value |
| --- | --- |
| Worker name | `cookiesforthecat` |
| Production branch | `main` |
| Root directory | repository root |
| Build command | empty |
| Deploy command | `npx --yes wrangler@4.173.1 deploy` |
| Non-production deploy command, if enabled | `npx --yes wrangler@4.173.1 versions upload` |

Use Node.js 22.19.0 or newer; Wrangler is pinned so deployments do not silently
switch CLI versions. Cloudflare's Git connection supplies deployment access;
no Cloudflare credentials belong in the repository. No calendar credentials
are needed in Cloudflare because it deploys the already-generated files.

If the Git integration is connected before this draft is merged, select this
PR's branch for the initial test rather than deploying the unconfigured `main`.
Once merged, use `main` as the production branch.

The initial address is `cookiesforthecat.<account-subdomain>.workers.dev`.
No custom domains or routes are included in this draft. Adding the real domain
and changing DNS are separate migration steps.

## Verify before switching hosting

For a local configuration check, with Node.js 22.19.0 or newer installed:

```sh
npx --yes wrangler@4.173.1 deploy --dry-run
```

This validates the deployment without publishing it. A local server can be
started with `npx --yes wrangler@4.173.1 dev`.

On the temporary Cloudflare address, check:

- All page links, images and press downloads, including both UTF-8 text files.
- `/termine/`, `/termine` and `/termine/index.html` resolve to the same page.
- `/termine/kalender.ics` and individual calendar downloads work.
- A nonexistent path returns the site's 404 page and HTTP status 404.
- `/AGENTS.md`, `/daten/termine.json` and `/skripte/termine.py` return HTTP 404.
- A real calendar sync that commits an update to `main` triggers a deployment.

The calendar continues to run through `.github/workflows/termine.yml` on
GitHub. It commits only when files change; no-change hourly checks should not
trigger a Cloudflare deployment. Verify the bot-commit deployment before
disabling GitHub Pages.

Canonical links and calendar subscription URLs continue to use
`www.cookiesforthecat.de`. On the temporary host those links intentionally
lead to the existing public site. Test subscriptions on the real domain again
after the DNS switch.
