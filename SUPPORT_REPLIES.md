# Sample Support Replies & Escalation Template

Written in my own support voice — clear, direct, and focused on helping the customer fix the issue once without back-and-forth.

---

## Ticket 1: Map works on localhost, blank / 401 on live site

**Subject:** Re: Map works locally but fails with 401 after deploying

Hi there,

Thanks for reaching out — I see what's happening here.

Stadia Maps allows keyless requests from `localhost` so you can test locally without any setup, but once you deploy to a live URL, requests without authorization return a `401 Unauthorized` (`No valid authentication provided`).

Since this is a browser-based app, the cleanest fix is **domain authentication** (that way you don't expose an API key in your public frontend code):
1. Log into your Stadia Maps dashboard.
2. Open **Manage Properties** → **Authentication Configuration**.
3. Add your exact live hostname (for example, `yourusername.github.io` or `yourdomain.com` — just the domain, without `https://` or any `/path`).

Save that, give it a minute, and do a hard refresh on your live page. If it still throws a `401`, reply with your live URL and a screenshot of the failing request's **Origin** and **Referer** headers from your browser's Network tab (`F12` → Network) and I'll check the match with you.

Best,  
Bilal

---

## Ticket 2: Route directions look fine, but the line is missing or scattered

**Subject:** Re: Turn-by-turn directions work, but the route line is off the map

Hi there,

Good news — since you're getting the distance and turn-by-turn directions back, your routing request itself is working!

When the directions look right but the line either disappears or shoots across the map, it's almost always a **polyline precision mismatch**. Stadia Maps' `/route/v1` endpoint returns `leg.shape` encoded at **precision 6** (`1e6`), whereas many polyline decoders default to **precision 5** (`1e5`). Using precision 5 multiplies every coordinate by 10 (pushing coordinates past `±90°` latitude or scattering them across continents).

Two quick things to check in your decoder:
1. Pass `6` explicitly when decoding `leg.shape`:
   ```js
   const coords = decodePolyline(leg.shape, 6);
   ```
2. Make sure each decoded point is pushed as `[longitude, latitude]` (MapLibre/GeoJSON puts longitude first, even though Valhalla encodes lat first).

Try updating that precision to `6` and let me know if the route snaps right onto the roads!

Best,  
Bilal

---

## Ticket 3: Map is completely blank with no Console errors

**Subject:** Re: Map won't show up and DevTools Console is empty

Hi there,

When a MapLibre map is completely blank and the Console shows zero errors, it usually means the map loaded cleanly — the container just has `0px` height.

MapLibre sizes its canvas to fit the `#map` element, so if `#map` doesn't have an explicit height or full-screen positioning in CSS, it collapses to `0px` tall.

Check your CSS for `#map` and make sure it has explicit dimensions, for example:
```css
#map {
  position: absolute;
  inset: 0;
}
```
*(Or `width: 100%; height: 100vh;` if it sits inside another layout container.)*

You can confirm this in 10 seconds by opening DevTools (`F12` → Elements), hovering over `<div id="map">`, and checking whether its height is `0`. Add the CSS above, refresh, and let me know if the map appears!

Best,  
Bilal

---

## Ticket 4: Getting `429 Too Many Requests` errors

**Subject:** Re: Hitting 429 rate-limit responses from geocoding/routing

Hi there,

A `429 Too Many Requests` response means your requests hit either a short-term burst limit or your account's credit quota.

Here are the two quickest things to check:
1. **Input triggers:** If your search box calls `/geocoding/v1/search` on every keystroke (`input` event) without debouncing, typing one city name can fire 6–10 requests in a second. Adding a 300–500 ms debounce (or only calling the API when the user submits) usually clears burst `429`s right away.
2. **Quota usage:** Check your Stadia Maps dashboard to make sure your monthly credits haven't maxed out.

If you're still hitting `429`s after debouncing, send over the approximate request rate and timestamps you're seeing and I'll be happy to look deeper.

Best,  
Bilal

---

## Ticket 5 (From real testing): Invalid API key worked on `localhost`, failed with `401` on deploy

**Subject:** Re: My API key worked on localhost, why am I getting 401 now that it's live?

Hi there,

That's a really common gotcha — thanks for flagging it!

On `http://localhost`, Stadia Maps still allows requests through under the `localhost` keyless testing allowance even if the `api_key` query parameter has a typo or an inactive key. Because of that, a broken key can look completely fine locally and then suddenly return `401 Unauthorized` (`No valid authentication provided`) as soon as you deploy to a live URL.

Here's how to verify and fix it in a minute:
1. **Test the key outside `localhost`:** Run a quick check from your terminal (replacing `YOUR_KEY` with your actual key):
   ```bash
   curl -i "https://api.stadiamaps.com/geocoding/v1/search?text=Mumbai&size=1&api_key=YOUR_KEY"
   ```
   If it returns `401`, double-check or regenerate the key in your Stadia Maps dashboard.
2. **Better option for public web apps:** If this app runs in the browser on a public site, leave the API key out of client-side code altogether and add your live hostname under **Manage Properties → Authentication Configuration** instead.

Let me know what `curl` returns (with the key redacted!) or if domain auth gets you back up and running.

Best,  
Bilal

---

## Internal Engineering Escalation Template

**Title:** `[Endpoint / Service] Short summary of reproducible issue`

**Summary:**  
1–2 sentences describing what the customer is hitting and why client configuration has been ruled out.

**Account & Request Details:**  
- Account / Property ID (if applicable):  
- Endpoint(s) affected (e.g., `POST /route/v1`, `GET /geocoding/v1/search`):  
- HTTP status code & exact response body:  

**Reproduction Steps:**  
1. Exact URL / JSON payload (API key redacted):  
2. Relevant headers (`Origin`, `Referer`, `Content-Type`):  
3. Observed response vs. expected response:  

**What I Already Checked:**  
- Verified domain auth configuration / valid API key outside `localhost` (`curl`)  
- Verified coordinate order (`[lon, lat]` vs `{ lat, lon }`) and precision (`6`)  
- Reproduced independently outside the customer's codebase  

**Customer Impact:**  
- Blocking production / dev, number of users affected, and any workaround provided in the meantime:  
