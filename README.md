# Portfolio site

Single self-contained HTML page. No build step, no backend, no dependencies
beyond Google Fonts. Opens by double-click and works offline; hosting just
gives it a URL.

**Live:** https://tinovil.github.io

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site — CSS, SVG previews and script all inline |
| `robots.txt` | Blocks search engines while IP clearance is outstanding |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Editing

Edit `index.html`, then:

```bash
env -u GH_TOKEN git add -A && env -u GH_TOKEN git commit -m "Update copy" && env -u GH_TOKEN git push
```

Pages redeploys in under a minute. Hard-refresh (Ctrl+Shift+R) if the browser
holds an old copy.

> The `GH_TOKEN` injected into the Claude environment is read-only. Every git
> command that writes must strip it with `env -u GH_TOKEN`, or you get a
> confusing auth failure instead of a permissions message.

## Making it publicly searchable

The page is deliberately not indexed. Cases 01-03 are anonymised employer work
and Case 01 is a live unbuilt project, so it should be cleared before it can be
found in a search. Two deletions when it is:

1. The `<meta name="robots" content="noindex, nofollow">` line in `index.html`
2. The `Disallow: /` line in `robots.txt`

## Pointing Triljoene.co.za at it

1. GitHub → repo Settings → Pages → Custom domain → `triljoene.co.za`
2. At the DNS host, four `A` records for the apex:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   (and a `CNAME` for `www` → `tinovil.github.io`)
3. Wait for DNS, then tick **Enforce HTTPS**
4. Update the three `https://tinovil.github.io/` references in `index.html`
   (`canonical`, `og:url`)
