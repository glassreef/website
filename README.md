# GlassReef Website (`glassreef.dev`)

Static landing page, interactive UI screenshot gallery, quickstarts, and [`llms.txt`](./llms.txt) for **[GlassReef](https://glassreef.dev)**.

## Local Preview

Zero build step required — serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8787 --bind 127.0.0.1
```

## Deployment

Pushes to `main` automatically validate asset references / inline SVGs and deploy to **Cloudflare Pages** (`glassreef-website`) via [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml).
