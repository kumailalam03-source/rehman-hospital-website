# Rehman General & Surgical Hospital Swat — Single-scroll SEO deployment

## Package contents
- `index.html` — the complete single-file, continuous-scroll website, including the CEO welcome screen and all main sections.
- `assets/hospital-logo.webp` — hospital logo asset.
- `googlea28742077c06451c.html` — original Google Search Console verification file (kept unchanged).
- `robots.txt` and `sitemap.xml` — crawler directives and the single-page sitemap.
- `vercel.json` and `netlify.toml` — lightweight deployment configuration.

## Important
This is a deployment package only. It does not deploy, delete, or change any live website or Search Console property.

The canonical URL and sitemap currently use the Vercel URL previously supplied:
`https://rehman-general-hospital-website-alvx5g94p.vercel.app/`

If the hospital's live production website now uses a different custom domain, update the canonical URL in `index.html` and the URL in `sitemap.xml` and `robots.txt` to that exact domain before deployment.

## Deploy
Upload the contents of this folder to the existing website repository/root directory. Keep the Google verification file at the site root. Do not remove or rename it.
After deployment, verify that these URLs open:
- `/`
- `/robots.txt`
- `/sitemap.xml`
- `/googlea28742077c06451c.html`

Then use the same existing Search Console property to resubmit `/sitemap.xml` if needed. Do not create a new property unless the website domain has changed.

## SEO notes
- Single URL sitemap because this is a one-page, continuous-scroll website.
- Main navigation uses in-page section anchors.
- Hospital structured data is embedded in `index.html`.
- Doctor profiles do not display consultation schedules or closed days.
