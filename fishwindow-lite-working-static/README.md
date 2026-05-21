# FishWindow Lite

This app was rebuilt from scratch to be stable.

## Why this version is different

Earlier versions depended on serverless API routes and fragile automatic OpenStreetMap waterbody searches. This version is intentionally simpler and more reliable:

- No npm build required
- No serverless API routes
- No Vercel framework preset needed
- No backend
- No AI
- No Overpass dependency
- Works as a static website/PWA
- Uses map + user click/save workflow
- Uses browser geolocation when available
- Uses client-side weather lookup
- Stores spots/catches locally

## Deploy to Vercel

Use these settings:

- Framework preset: Other
- Build command: leave blank
- Output directory: .
- Install command: leave blank

Or upload to Netlify / Cloudflare Pages / any static web host.

## How to use

1. Open the site.
2. Tap Use my location, or search for a town/lake/pond.
3. Open the Map tab.
4. Click the water, shoreline, bridge, dock, or area you want to fish.
5. Save it as a spot.
6. Open Plan to see bite score, likely fish, bait, tactics, and hourly activity.
7. Log catches over time.

## Important limitation

This app does not automatically verify that a body of water is public, legal to fish, or contains specific species. Always check local rules, access, and regulations.
