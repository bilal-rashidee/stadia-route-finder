# Stadia Maps Route Finder

A lightweight route finder built with **MapLibre GL JS** and the **Stadia Maps** Geocoding (`/geocoding/v1/search`) and Standard Routing (`/route/v1`) APIs, paired with a DevTools-verified troubleshooting guide and sample customer support replies.

- **Live demo:** https://bilal-rashidee.github.io/stadia-route-finder/
- **Repository:** https://github.com/bilal-rashidee/stadia-route-finder

## Features

- Forward geocoding via `/geocoding/v1/search` and routing via `POST /route/v1` (Driving, Walking, Bicycle)
- Precision-6 polyline decoding (`decodePolyline(leg.shape, 6)`) into GeoJSON `[lon, lat]` coordinates
- **Swap (`⇅`)** button to flip From/To cities cleanly
- **Dark map toggle** switching between `alidade_smooth` and `alidade_smooth_dark` (with `setStyle(..., { diff: false })` so the active route redraws automatically after `style.load`)
- Plain-English HTTP error explanations (`401`, `403`, `429`)

## Local Setup

1. Clone or download this folder.
2. Start a local HTTP server from inside the folder (required — opening via `file://` fails keyless auth):
   ```bash
   python -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser (leave the API key field blank for `localhost` keyless testing, or deploy with Stadia Domain Authentication).

## Screenshots

### Working route (`Mumbai → Lonavala`, customized UI & teal route)
![Working customized route](screenshots/00-working-customized.png)

### Dark map mode (`alidade_smooth_dark` with redrawn route)
![Dark mode route](screenshots/06-customized-dark-mode.png)

### Reproduced error: `file://` origin rejected with `401 Unauthorized`
![file protocol 401 error](screenshots/01-file-protocol-error.png)

### Reproduced error: Wrong polyline precision (`5` instead of `6`)
![Wrong polyline precision](screenshots/02-wrong-precision-5.png)

## Documentation

- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — 9 common MapLibre + Stadia Maps issues with real DevTools Console & Network observations
- [SUPPORT_REPLIES.md](SUPPORT_REPLIES.md) — 5 customer support ticket replies (including a real `localhost`-vs-invalid-key quirk hit during testing) + an internal engineering escalation template

## What I learned

- **Precision 6 vs. 5 matters silently:** Decoding Stadia's precision-6 `leg.shape` at precision 5 leaves the summary distance, time, and 25 text directions looking normal with zero Console errors, while pushing Mumbai–Pune coordinates to `~190° N, 728° E` off the map.
- **`localhost` can mask a broken API key:** On `http://localhost:8000`, Stadia's localhost keyless allowance let an invalid test key return `200 OK`, whereas testing outside `localhost` immediately returned `401` (`No valid authentication provided.`).
- **MapLibre `setStyle` wipes custom layers unless handled:** Toggling between `alidade_smooth` and `alidade_smooth_dark` requires `{ diff: false }` and listening for `style.load` to redraw the active GeoJSON route layer.
