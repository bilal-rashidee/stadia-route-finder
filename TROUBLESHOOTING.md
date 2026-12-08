# Stadia Maps Route Finder — Troubleshooting Guide

Nine common issues when building and deploying MapLibre GL JS + Stadia Maps Geocoding & Standard Routing, documented with real observations from Chrome DevTools (`F12` → Console & Network).

---

## 1. Map or API works on `localhost`, fails with `401` on live domain

**Symptom:** Tiles, `/geocoding/v1/search`, and `/route/v1` work locally, but fail with HTTP `401 Unauthorized` once deployed (for example, to GitHub Pages).

**Why it happens:** Stadia Maps allows keyless requests from `localhost` / `127.0.0.1` for local testing. Any public domain requires either an `api_key` or Domain Authentication configured in your Stadia Maps dashboard.

**What I observed in DevTools:**
- Opening the live GitHub Pages site (`https://bilal-rashidee.github.io/stadia-route-finder/`) before configuring Domain Authentication immediately returned HTTP `401` on vector tile requests (`https://tiles.stadiamaps.com/data/openmaptiles/8/180/114.pbf`) with 12 Console errors.
- Clicking **Get route** failed on `/geocoding/v1/search?text=Mumbai&size=1` and `Lonavala` with HTTP `401 Unauthorized` and JSON `{ "error": "No valid authentication provided." }`.

**Fix:**
1. Log into the Stadia Maps dashboard → **Manage Properties** → **Authentication Configuration**.
2. Add your exact live hostname (e.g., `bilal-rashidee.github.io`) without `https://` or trailing paths.
3. Leave the API key field blank in public client-side code so no secret key is committed to GitHub.

---

## 2. Opened directly as `file://` in the browser

**Symptom:** Opening `index.html` directly from disk (`file:///.../index.html`) shows a blank tile canvas and clicking **Get route** fails immediately.

**Why it happens:** A `file://` page has a `null` origin, which does not qualify for Stadia's `localhost` keyless allowance.

**What I observed in DevTools:**
- Before clicking anything, vector tile requests (`https://tiles.stadiamaps.com/data/openmaptiles/8/180/114.pbf`, etc.) returned HTTP `401` (with an error PNG body) and Console logged `Failed to load resource: the server responded with a status of 401 ()`.
- Clicking **Get route** failed on `/geocoding/v1/search` with `401 Unauthorized`.

**Fix:** Serve the folder over HTTP on `localhost`:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

---

## 3. Geocoding returns empty or unexpected results

**Symptom:** Clicking **Get route** returns "No location found" or routes to an unintended nearby venue even though `/geocoding/v1/search` returned HTTP `200`.

**Why it happens:** Short or ambiguous queries with `size=1` pick the top single match returned by the geocoder.

**What I observed in DevTools:**
- Searching `"Gateway of India, Mumbai"` with `size=1` resolved to `"Gateway Taproom, Mumbai, Maharashtra, India"`.
- Displaying the resolved `feature.properties.label` inside the route summary immediately surfaces when a query matched the wrong place.

**Fix:** Inspect the `/geocoding/v1/search` response in DevTools → **Network** → **Response**, and refine the query with city/region context (or increase `size` to let users pick from multiple candidates).

---

## 4. Map opens in the wrong part of the world (swapped coordinates)

**Symptom:** Map tiles load cleanly with zero errors, but the camera opens in open ocean or on the wrong continent.

**Why it happens:** GeoJSON and MapLibre GL JS expect `[longitude, latitude]` order, while Stadia's `/route/v1` JSON body uses `{ lat, lon }` objects and many developers instinctively write latitude first.

**What I observed in DevTools:**
- Swapping `center: [73.5, 18.8]` (between Mumbai and Pune) to `center: [18.8, 73.5]` moved `map.getCenter()` to `{ lng: 18.8, lat: 73.5 }` in the Arctic/Barents Sea north of Norway — rendering empty blue-gray ocean tiles with zero Console or Network errors.

**Fix:** Always verify `[lng, lat]` order anywhere MapLibre expects a coordinate array (`center`, `Marker.setLngLat`, and GeoJSON `LineString` coordinates).

---

## 5. Route line disappears or scatters across the map (wrong polyline precision)

**Symptom:** Distance, travel time, and turn-by-turn directions look completely normal, but the route line is missing or shoots across the globe.

**Why it happens:** Stadia Maps `/route/v1` (Valhalla) encodes `leg.shape` at **precision 6** (`1e6`). Decoding with **precision 5** (`1e5`, the Google Encoded Polyline default) multiplies every latitude and longitude by 10.

**What I observed in DevTools:**
- Changing `decodePolyline(leg.shape, 6)` to `decodePolyline(leg.shape, 5)` kept the summary (`155.8 km · 2 hr 5 min`) and all 25 turn-by-turn steps intact with **0 Console errors**.
- However, Mumbai–Pune coordinates jumped to ~`190° N, 728° E` — outside Earth's valid `[-90, 90]` latitude bounds — so both markers appeared in Mumbai and Pune with no route line visible between them.

**Fix:** Explicitly pass `6` to `decodePolyline(leg.shape, 6)`.

---

## 6. Invalid or expired API key (`401` / `403`) — and why `localhost` can hide it

**Symptom:** A mistyped, revoked, or expired key causes `401 Unauthorized` or `403 Forbidden` in production, yet sometimes appears to work during local testing.

**Why it happens:** Stadia Maps validates `api_key=...`, but requests originating from `http://localhost` can still succeed under the `localhost` keyless allowance.

**What I observed in DevTools:**
- Entering `invalid-test-key-12345` in the API key box on `http://localhost:8000` still returned `200 OK` and drew the Mumbai–Pune route.
- Sending the exact same `api_key=invalid-test-key-12345` outside `localhost` (via `curl`) immediately failed with `HTTP/1.1 401 Unauthorized` and `{ "error": "No valid authentication provided." }`.

**Fix:** Don't rely on `localhost` to verify an API key. Test the key directly with `curl` (no `localhost` `Origin`) or test on your deployed domain, and verify the status code in DevTools → **Network**.

---

## 7. Domain authentication `Origin` / `Referer` mismatch

**Symptom:** You added your domain in Stadia Maps Authentication Configuration, but live requests still return `401`.

**Why it happens:** The hostname configured in the dashboard does not match the `Origin` or `Referer` header sent by the browser (for example, `www.example.com` vs `example.com`, or including `https://` or a repo path like `/stadia-route-finder/`).

**Fix:** Open DevTools → **Network**, click any failing `401` request, check **Request Headers** (`Origin` and `Referer`), and ensure the exact host (e.g. `bilal-rashidee.github.io`) is listed under **Manage Properties → Authentication Configuration**.

---

## 8. Rate limit or quota exceeded (`429 Too Many Requests`)

**Symptom:** Geocoding or routing requests suddenly fail with HTTP `429`.

**Why it happens:** Burst rate limit hit (such as firing `/geocoding/v1/search` on every keystroke) or monthly credit quota reached.

**Fix:** Trigger requests on button click or debounce input by 300–500 ms, and check credit usage in the Stadia Maps dashboard.

---

## 9. Blank map with zero Console errors (missing `#map` height)

**Symptom:** The side panel renders normally and DevTools Console shows zero errors, yet the map area is completely blank white.

**Why it happens:** MapLibre GL JS sizes its WebGL canvas to the `#map` container. Without explicit height or positioning, `#map` collapses to `0px`.

**What I observed in DevTools:**
- Replacing `#map { position: absolute; inset: 0; }` with `#map { }` gave `#map` a bounding box of `1280 × 0 px`, hiding the entire map and attribution with **0 Console errors**.

**Fix:** Give `#map` explicit dimensions in CSS (`position: absolute; inset: 0;` or `width: 100%; height: 100vh;`).
