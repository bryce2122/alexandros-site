# alexandros.ai — static site

Fully self-contained static site: vanilla HTML/CSS/JS, no frameworks, no CDNs,
no external requests. All content loads from relative paths.

## Contents

| File | What it is |
|---|---|
| `index.html` | Landing page: manifesto, corpus stats, the four findings, contribute |
| `preprint.html` | The full preprint, rendered client-side from `data/PREPRINT.md` |
| `audit.html` | Interactive explorer over the 157 scope-audit records |
| `theorems.html` | The nine composed theorems — three Lean source files, tinted |
| `style.css` | Single shared stylesheet (light/dark via `prefers-color-scheme`) |
| `data/` | All data: `stats.json`, `audit.json`, `titles.json`, `theorems.json`, `PREPRINT.md` |

## Preview locally

The preprint, audit, and theorems pages load their data with `fetch()`. Browsers
block `fetch` of local files under `file://` (CORS), so **serve the folder over
HTTP** instead of double-clicking the files:

```bash
cd site
python3 -m http.server 8000
# open http://localhost:8000/
```

(Any static server works: `npx serve`, `ruby -run -e httpd .`, etc.
`index.html` itself has no fetches and renders fine even from `file://`;
the three data-driven pages show a friendly instruction box if their fetch
is blocked.)

## Deploy

The site is pure static files — deploy the **contents of this `site/` folder**
(including `data/`) to any static host. No build step.

- **Netlify (fastest):** app.netlify.com → "Deploy manually" → drag the `site/`
  folder onto the drop zone. Done.
- **Vercel:** `npx vercel` from inside `site/` (framework preset: "Other",
  no build command, output directory `.`), or import via vercel.com and set the
  root directory to `site/`.
- **GitHub Pages:** push the folder to a repo, Settings → Pages → deploy from
  branch, root (or `/docs` if you rename the folder). Or use
  `gh-pages -d site` if the folder lives inside a larger repo.
- **Cloudflare Pages / S3+CloudFront:** upload as-is; everything is
  relative-pathed, so it works from a subdirectory too.

## Pointing the alexandros.ai domain

1. Deploy first, then add `alexandros.ai` as a custom domain in the host's
   dashboard (Netlify: Domain settings → Add custom domain; Vercel: Project →
   Settings → Domains; GitHub Pages: Settings → Pages → Custom domain).
2. At your DNS registrar:
   - **Apex `alexandros.ai`:** `A`/`ALIAS`/`ANAME` record to the host's target
     (Netlify load-balancer IP `75.2.60.5`, Vercel `76.76.21.21`, or GitHub
     Pages' four `185.199.108–111.153` addresses — check the host's current docs).
   - **`www.alexandros.ai`:** `CNAME` to the host-provided target
     (`<site>.netlify.app`, `cname.vercel-dns.com`, or `<user>.github.io`).
3. Let the host issue its automatic HTTPS certificate, and set apex → www (or
   the reverse) redirect in the host dashboard so one canonical URL wins.

## Data shapes (for maintenance)

- `audit.json` — array of 157 records:
  `{arxiv_id, claim_anchor, bound, deployed_config, evaluation, verdict}`
  with `verdict ∈ {inside, outside, not_evaluable}` (41/29/87 across 71 papers).
- `titles.json` — object: `arxiv_id → title` (covers all 71 audited papers).
- `theorems.json` — array of 3: `{file, src}` (Lean 4 sources).
- `stats.json` — object of corpus stats (`papers`, `results`, `claims`,
  `lean_statements`, …). The landing-page stats band is static HTML; if the
  corpus numbers change, update `index.html` to match.
- `PREPRINT.md` — the preprint; rendered by the small converter inside
  `preprint.html` (headings, paragraphs, pipe tables, lists, bold/italic/code).
