# GlassReef Website (`glassreef.dev`)

Static landing page, interactive UI screenshot gallery, architecture overview (including **Reef Commons DMZ** and **Direct Fleet Peering**), and self-hosting quickstarts for **[GlassReef](https://glassreef.dev)**.

## Deploy on Cloudflare Pages (30 Seconds)

1. In **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**, select **`glassreef/website`**.
2. Build settings:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
3. Click **Save and Deploy**.
4. Under **Custom domains**, add **`glassreef.dev`** (and optionally **`www.glassreef.dev`**) — Cloudflare automatically configures DNS and HTTPS since your domain is already on Cloudflare.
