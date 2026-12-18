# OpenRin Blog Starter Template

English | [简体中文](./README_zh_CN.md)

Zero-code starter template for deploying an [OpenRin](https://github.com/openRin/Rin) blog to Cloudflare Workers + D1 + Queues with automated channel-based upgrades via [`@openrin/preset-blog`](https://www.npmjs.com/package/@openrin/preset-blog).

## Repository Layout

- `package.json` — single dependency (`@openrin/preset-blog`) and `dev` / `build` / `sync` / `deploy` / `typecheck` scripts.
- `rin.config.ts` — wires the blog preset via `defineBlogAppConfig()`.
- `wrangler.jsonc` — starter Cloudflare Workers, D1 (`DB`), and Queue (`TASK_QUEUE`) configuration.
- `.github/workflows/deploy.yml` — self-contained GitHub Actions build, migration, deploy, and smoke-test workflow.
- `.github/workflows/sync-template.yml` — weekly & manual sync workflow for pulling managed template updates from `openRin/rin-template` without overwriting `wrangler.jsonc` or `rin.config.ts`.
- `.gitignore` — ignores local build artifacts, dependencies, lockfiles, and secrets.

## Quick Start

1. Click **Use this template → Create a new repository** to create your own blog repository.
2. In the Cloudflare Dashboard, create an API token with:
   - **Account → Workers Scripts → Edit**
   - **Account → D1 → Edit**
   - **Account → Queues → Edit**
   - **Account → Account Settings → Read**
3. In your new GitHub repository, open **Settings → Secrets and variables → Actions → Secrets** and add:
   - `CLOUDFLARE_API_TOKEN`
   - `CLOUDFLARE_ACCOUNT_ID`
4. Open the **Actions** tab and run **Deploy OpenRin Blog** (or push to `main`).
5. When deployment completes, visit `https://<worker>.<subdomain>.workers.dev/admin/setup` to finish initial site setup (your exact `*.workers.dev` URL is printed at the end of the GitHub Actions deploy log and shown in **Cloudflare Dashboard → Workers & Pages**).

> **Tip:** To connect a custom domain with Static Page Cache, add `Workers R2 Storage: Edit` (Account) and `Zone: Read`, `Workers Routes: Edit`, `Transform Rules: Edit`, `Cache Rules: Edit` (Zone) to your API token, set `SITE_DOMAIN=blog.example.com` under **Actions → Variables**, and re-run the workflow.

## Release Channels & Auto-Upgrades (`RIN_VERSION`)

At deploy time, `.github/workflows/deploy.yml` reads the `RIN_VERSION` repository variable (**Actions → Variables**) or manual `workflow_dispatch` `version` input to resolve `@openrin/preset-blog` — no upstream git merges required. You can also switch channels and trigger upgrades directly from **Admin → Plugins & Updates** once GitHub Deploy is connected.

| `RIN_VERSION` Value | Source / npm Tag | Best For |
| :--- | :--- | :--- |
| `release` (default) | npm `latest` | Production blogs (tracks stable releases) |
| `rc` | npm `rc` | Release candidates ahead of stable |
| `alpha` | npm `alpha` | Early feature previews |
| `nightly` | npm `nightly` | Daily automated snapshots (01:30 UTC) |
| `dev` | Source build (`openRin/sdk` + `openRin/Rin` `main`) | Bleeding-edge testing only (not published to npm; unstable — back up D1 data before switching, not recommended for production) |
| `1.0.0` / `1.0.1` | Exact npm semver pin | Fully frozen deployments |

> **Warning:** `dev` is not published to npm — when `RIN_VERSION=dev` is selected, CI clones both `openRin/sdk` (`main`) and `openRin/Rin` (`main`), builds all `@openrin/*` SDK and blog packages from source, and installs them locally. Because `main` may contain breaking or unstable changes, always back up your D1 database before switching to `dev` and avoid using it for production blogs.

Uncomment the `schedule` trigger in `.github/workflows/deploy.yml` if you want weekly unattended upgrades on your chosen channel.

## Syncing Upstream Template Updates

`.github/workflows/sync-template.yml` checks `openRin/rin-template` weekly (Mondays at 04:00 UTC) and can also be triggered manually anytime from **Actions → Sync Upstream Template → Run workflow**:

- Syncs only template-managed files (`package.json`, `.gitignore`, `.github/workflows/deploy.yml`, `.github/workflows/sync-template.yml`) and **never** overwrites your `wrangler.jsonc`, `rin.config.ts`, or `README*`.
- Opens or updates a pull request (`chore/sync-rin-template`) when updates are available.
- Because GitHub's default `GITHUB_TOKEN` cannot push changes under `.github/workflows/`, workflow updates automatically fall back to opening an issue with the diff and copy-paste local sync commands. To enable automatic workflow PRs, add an optional Personal Access Token with `workflow` scope as an Actions secret named `TEMPLATE_SYNC_TOKEN`.

## Upgrading from Rin v0.3.x

Migrating an existing Rin v0.3.x deployment? See the [Rin v0.3.x → v1 Migration Guide](https://docs.openrin.org/en/guide/migration-v0).

## Extra Plugins (`RIN_PLUGINS`)

Install external or official standalone plugins by setting `RIN_PLUGINS` under **Actions → Variables** (comma- or newline-separated), for example:

```text
openRin/plugin-db-migrator#main
```

Then re-run the deploy workflow (or manage plugins from **Admin → Plugins & Updates**).

## Optional Variables (`Actions → Variables`)

| Variable | Description |
| :--- | :--- |
| `RIN_VERSION` | Release channel (`release`, `rc`, `alpha`, `nightly`, `dev`) or exact semver pin (e.g. `1.0.0`) |
| `RIN_PLUGINS` | Extra GitHub/npm plugins bundled at build time |
| `SITE_DOMAIN` | Custom domain for Static Page Cache (e.g. `blog.example.com`) |
| `WORKER_NAME` | Override Cloudflare Worker name (default: `rin-blog` from `wrangler.jsonc`) |
| `DB_NAME` | Override D1 database name (default: `rin-blog` from `wrangler.jsonc`) |
| `D1_LOCATION` | Region hint for new D1 databases (`apac`, `wnam`, `enam`, `weur`, `eeur`, `oc`; default: `apac`) |
| `QUEUE_NAME` | Override Cloudflare Queue name (default: `rin-blog-tasks`) |

## Local Development

```bash
bun install
bun run dev      # Start local Worker + Admin dev server
bun run build    # Production build to .rin/dist/
bun run deploy   # Provision D1/Queue, run migrations, and deploy to Cloudflare
```

For full documentation, see [openRin/Rin](https://github.com/openRin/Rin).
