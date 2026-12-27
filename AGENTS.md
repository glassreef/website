# GlassReef Website (`glassreef/website`) — Agent Guide

Static landing page, interactive UI showcase, OSS stack overview, persona journeys, and quickstart site hosted on Cloudflare Pages at **[https://glassreef.dev](https://glassreef.dev)**.

---

## Structure
- **`index.html`:** Single-page static site (zero build step required) with clickable lightbox screenshot gallery (`assets/screens/*.jpg`), Day-2 runbook links, and quickstarts.
- **`assets/`:** Brand marks (`glassreef-logo.png`, `glassreef-mark.png`) and UI/federation screenshots (`assets/screens/*.jpg`).
- **`_headers`:** Cloudflare Pages security headers.

## Rules & Conventions
- **User-First Copy:** Focus on user value, requirements, API keys, prebuilt installs, and day-to-day workflows — link out to `glassreef/control-plane/docs/` for deep technical internals.
- **Two-Tier Collaboration Framing:** Keep **Reef Commons (Tier-1 DMZ — Default)** and **Direct Fleet Peering (Tier-2 Advanced)** clearly distinct, and link to **`https://glassreef.net`** for the Public Reef Directory.
- **Screenshots:** Store showcase images as optimized JPEGs under `assets/screens/` and ensure every tab works in the full-size lightbox.
- **Zero Secrets or Legacy Traces:** Never include private hostnames, tokens, or legacy upstream names.
