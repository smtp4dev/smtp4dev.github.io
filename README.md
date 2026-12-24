# smtp4dev website

Official smtp4dev website, versioned documentation and email testing guides. This repository (`smtp4dev/smtp4dev.github.io`) is separate from the main application repository (`smtp4dev/smtp4dev`). The static build is deployed to GitHub Pages by [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

**Live site:** <https://smtp4dev.github.io/>

## Repository layout

| Path | Purpose |
|---|---|
| `scripts/` | Static site generator and validation scripts |
| `src/` | Guides data, styles and browser scripts |
| `public/` | Logos, screenshots, social card and static assets |
| `testing/` | Reproducible framework fixtures used by the integration-testing articles and CI |
| `.github/workflows/` | Pages deployment and integration-fixture CI |

Documentation Markdown and stable release tags live in the main repository, [`smtp4dev/smtp4dev`](https://github.com/smtp4dev/smtp4dev). The build reads `docs/` from that repository with `git archive <tag> docs` to create versioned snapshots. Product documentation is not copied into this repository.

## Quick start

Requires Node.js 22 or newer (CI uses Node 24), Git with the main repository tags fetched, and a clone of the main repository.

Clone both repositories as siblings:

```bash
git clone https://github.com/smtp4dev/smtp4dev.git
git clone https://github.com/smtp4dev/smtp4dev.github.io.git
cd smtp4dev.github.io
npm ci
npm run build      # writes dist/ using ../smtp4dev docs and tags
npm test           # validates generated pages and repository docs checks
npm run check:docs # repository docs checks only (relative links, fences, required pages, config coverage)
npm run preview    # serves dist/ at http://localhost:4173/
```

If the main repository is elsewhere, set `SMTP4DEV_REPO_DIR`:

```bash
SMTP4DEV_REPO_DIR=/path/to/smtp4dev npm run build
```

The build defaults to a root base path (`/`) and the `https://smtp4dev.github.io` origin. For a project-page deployment elsewhere, override with `BASE_PATH=/repo/ SITE_ORIGIN=https://<user>.github.io npm run build`. For a custom domain, set `BASE_PATH=/` and `SITE_ORIGIN=https://your.domain` (and add `public/CNAME`).

## How the site is organised

| Area | Source | Output |
|---|---|---|
| Home page | `scripts/lib/pages.mjs` | `/` |
| Versioned docs | `git archive <tag> docs` from `smtp4dev/smtp4dev` | `/docs/v<version>/<page>/` |
| Unversioned docs (version dialog) | latest stable tagged docs content + `versionModal()` | `/docs/<page>/` |
| Guides directory | `src/data/guides/*.mjs` | `/guides/` |
| Guide pages | one per guide object | `/guides/<slug>/` |
| Search index | generated from latest docs + guides | `/search-index.json` |
| Sitemap / robots / 404 | generated | `/sitemap.xml`, `/robots.txt`, `/404.html` |

### Versioned documentation

- Every stable git tag (`X.Y.Z`) in `smtp4dev/smtp4dev` that contains a `docs/` folder becomes a docs snapshot. Tags with no `docs/` folder (v3.9 and older) are skipped and linked to GitHub Releases from the dialog.
- Docs pages are read from the main repository tag with `git archive`, so historical versions never change.
- New releases are picked up when the main repository tag exists and the Pages workflow runs. The Pages workflow checks out `smtp4dev/smtp4dev` into `smtp4dev-main` with full history/tags and sets `SMTP4DEV_REPO_DIR`.
- **Editing files under `docs/` on `master` in the main repository does not change the live versioned docs until a new stable release tag is created and this repository's Pages workflow runs.** The website build/`npm test` still validates the main repository working-tree Markdown via `scripts/check-repo-docs.mjs` (relative links, code fences, required pages, every config property and CLI flag, and `appsettings.json` JSONC validity).
- `/docs/v3.20.0/testing/` is a versioned, indexable page. `/docs/testing/` is the unversioned resolver: it renders the latest page underneath a modal that asks the visitor to choose a version. Choosing a version keeps the current page and `#fragment`. If that page does not exist in the chosen version, the docs index opens with a short notice.
- Unversioned and older-version pages are `noindex,follow` with a canonical URL pointing at the latest version.
- Sidebar labels and ordering live in `DOC_NAV` in `scripts/lib/docs.mjs`. Hidden legacy pages are listed in `HIDDEN_PAGES`.
- Links between markdown files and relative images are rewritten at build time. External docs links open in a new tab. Raw HTML inside markdown is supported.

### Version dialog

`versionModal()` in `scripts/lib/templates.mjs` renders the dialog **statically** into every unversioned page, so it works before JavaScript runs:

- Choosing any version navigates to that version's copy of the same page.
- `X`, `Esc`, the scrim and "Continue to latest docs" all go to the latest versioned copy of the page.
- `src/client/site.js` adds focus management, an inert background, a `Tab` trap and `#fragment` preservation.
- On a versioned page the version pill links to the unversioned URL for the same page, which reopens the picker.

### Guides and SEO

Guides live in `src/data/guides/` as plain objects grouped by category (categories are defined in `src/data/categories.mjs` and wired in `scripts/lib/guides.mjs`):

```js
{
  slug: 'nodejs-nodemailer',          // /guides/nodejs-nodemailer/
  name: 'Nodemailer (Node.js)',
  short: 'One-line summary for cards and search.',
  metaTitle: 'Test Nodemailer emails with smtp4dev', // also used as the H1
  metaDescription: '110-160 characters for search results.',
  intro: 'Two or three sentences shown as the hero lede.',
  snippet: { language: 'javascript', label: 'send.js', code: '...' },
  steps: [{ title: 'Step title', text: 'Markdown with `inline code`.' }],
  officialDocs: [{ label: 'Nodemailer: SMTP transport', url: 'https://nodemailer.com/smtp' }],
  notes: ['Optional gotchas.'],
  caveat: 'Optional prominent caveat.'
}
```

The build validates guide data (required fields, http(s) URLs, step count, raw `<` outside inline code, meta description length). Every guide page includes:

- `TechArticle` and `BreadcrumbList` JSON-LD, canonical URL, Open Graph/Twitter tags.
- An SMTP settings card (host `localhost`, port `2525` or configured port, no TLS, no auth) and a Docker networking hint.
- Syntax-highlighted, copyable snippet; numbered steps; API verification snippet; official docs links; previous/next navigation and related guides.
- Internal smtp4dev docs links (for example `.../docs/Installation.md`) are automatically rewritten to latest-stable docs URLs (`/docs/v<latest>/...`) so they never open the version dialog. Unversioned URLs are only used when someone follows an external link that omits the version.

To add a guide, add an object to the matching file in `src/data/guides/`, run `npm run build && npm test`, and check it in `npm run preview`. Guide metadata is also the source of truth for the home page "Field notes" teasers and the search palette.

### Tested integration-testing articles

`/guides/integration-testing/` contains one article per framework in the Languages & frameworks category (ASP.NET Core, Express, Next.js, NestJS, Django, Flask, FastAPI, Laravel, Symfony, Rails, Spring Boot, Go, Rust, Phoenix/Elixir, Python/pytest and PHP/PHPUnit). Each article shows **both** options:

1. **CLI** — spawn `smtp4dev --delivertostdout="*" --exitafter=1 …`, send through the framework, and parse the raw MIME message from stdout.
2. **REST API** — run smtp4dev with HTTP enabled, `DELETE /api/Messages/*`, send, poll `GET /api/Messages?pageSize=50` (`results`), then assert `/api/Messages/{id}/raw` and `/plaintext`.

The code shown on every article is read at build time from the matching fixture under `testing/frameworks/<slug>/` — it is not hand-copied into the article data. `.github/workflows/integration-articles.yml` runs all 16 fixtures in a matrix on Ubuntu against the real smtp4dev release binary (Linux x64) and fails if a fixture breaks. `scripts/lib/integration.mjs` validates that every CLI test uses `--delivertostdout`/`--exitafter` and every API test touches `/api/Messages` and `/api/Messages/*`.

Adding or changing an article:

1. Create/edit `testing/frameworks/<slug>/` with the app, CLI test and API test (fixtures use `SMTP4DEV_BIN` if set, otherwise `smtp4dev` on `PATH`; fixtures use CLI on SMTP 2525 and API on SMTP 2526 / HTTP 5001).
2. Add the metadata entry in `src/data/integration/index.mjs` (lists the files to display, summaries, notes, official docs and the verified result).
3. Run the fixture locally (`bash testing/run-fixture.sh <slug>` on Linux/macOS or the equivalent command from the article), then `npm run build && npm test` and `npm run preview`.
4. Confirm the framework guide (`guideSlug`) now shows its "Tested integration testing guide" callout and the search palette includes the Testing entry.

Testing helpers in the fixtures use only standard library HTTP/process APIs where possible (`HttpClient` in .NET/Java, `fetch` in Node, `urllib` in Python, `ureq` in Rust, `Net::HTTP` in Ruby, `:httpc` in Elixir) so the examples stay close to what a reader can paste into their own suite.

### Search

`/search-index.json` is built from the latest docs pages and all guides. The search palette opens from the docs search button or `Ctrl/Cmd+K` on any page, supports arrow keys and Enter, and targets the current docs version when opened from a versioned docs page. On home/guides pages docs hits use the unversioned URL so the version dialog appears.

### Home assets

- Real smtp4dev logos: `public/assets/brand/logo.png` and `logo-dark.png` (from `Rnwood.Smtp4dev/ClientApp/public/` in the main repository). Do not redraw the wordmark.
- Favicon is cropped from the real logo (`favicon.png`).
- App screenshots in `public/assets/screenshots/` mirror the `docs/*.png` screenshots in the main repository.
- Social card: `public/assets/og-image.png` (1200×630).

## Deployment

`.github/workflows/pages.yml` runs on pushes to `master`, a daily schedule, and manual dispatch. It:

1. Checks out this website repository and checks out `smtp4dev/smtp4dev` into `smtp4dev-main` with full history/tags.
2. Sets `SMTP4DEV_REPO_DIR` to the main checkout.
3. Runs `npm ci`, `npm run build`, and `npm test`.
4. Uploads `dist/` as the Pages artifact and deploys it with `actions/deploy-pages`.

GitHub Pages must be configured with **Source: GitHub Actions** (Settings → Pages). The workflow needs `pages: write` and `id-token: write`. When the GitHub Pages environment has a branch policy, allow `master` (and any tag patterns you run the workflow from).

To update the live site after a new stable release tag is pushed in `smtp4dev/smtp4dev`, manually trigger this workflow:

```bash
gh workflow run pages.yml --repo smtp4dev/smtp4dev.github.io --ref master
```

The daily schedule also picks up new main-repo tags reasonably soon. For a custom domain, set `BASE_PATH=/`, `SITE_ORIGIN=https://your.domain` in the workflow, add `public/CNAME`, and update the links in `README.md`, the main repository release-notes template, and the main repository's maintainer guide.

## Content rules

- Keep the real smtp4dev logo and the Postmark Editorial look (Fraunces / Instrument Sans / DM Mono, warm paper, navy ink, vermilion accent).
- Every guide must contain verified product configuration (exact keys/UI labels), link official documentation, and mention the Docker host exception where relevant.
- Internal links must be generated with `href()` from `scripts/lib/common.mjs` so the base path stays portable. `npm test` fails on broken internal links, anchors, images, missing dialogs, sitemap drift, repository docs link/fence/config-reference errors. External URLs are not fetched automatically by `npm test`.
- No analytics or tracking scripts are included.
