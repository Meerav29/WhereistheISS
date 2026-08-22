# Project Audit — WhereistheISS

Single-file, client-side satellite pass predictor (`index.html`, ~454 lines, no build tooling).

## Security

1. **No Subresource Integrity (SRI) on third-party scripts** — `cdn.tailwindcss.com` and `cdnjs.cloudflare.com/.../satellite.min.js` (index.html:9, 17) are loaded with no `integrity`/`crossorigin` attributes. If either CDN is compromised, arbitrary JS runs on the page with no protection.
2. **No CSP** — with three external script/font origins in play, a `Content-Security-Policy` meta tag would meaningfully reduce blast radius if a CDN is compromised.
3. **Tailwind via CDN script (`cdn.tailwindcss.com`)** is explicitly flagged by Tailwind's own docs as unsuitable for production (large bundle shipped to every visitor, no purge, occasional CDN outage = fully unstyled page). Should be replaced with a built/purged stylesheet.

## Reliability

4. **Single-shot geolocation, no retry/refresh** — `getCurrentPosition` is called once at load; if it fails or the browser is slow to prompt, there's no way to retry without a full page reload.
5. **CelesTrak fetch has no timeout/retry** — `fetchTle` (index.html:179) relies solely on the browser's default fetch behavior; a slow/hanging CelesTrak response could leave the "Loading satellites…" state stuck indefinitely (fine when it errors, less fine when it just hangs).
6. **Pass calculation blocks the main thread** — `calculateAndDisplayPasses` loops 10,080 times (7 days × 1-minute steps) synchronously inside a `setTimeout(…, 50)` (index.html:330). On slower devices/mobile this causes a visible freeze; a Web Worker would keep the UI responsive, especially if more satellites are added later.

## Accessibility

7. **No `aria-live` regions** — toast notifications (index.html:126) and the passes list/header updates are pure DOM swaps with no `aria-live`, so screen reader users get no announcement when location resolves, TLEs load, or errors occur.

## Maintainability

8. **No lint/format/test tooling, no CI** — there's no `package.json`, linter, or `.github/workflows`; regressions in the orbital math or UI logic would only be caught by manual testing.
9. **Monolithic single file** — all HTML/CSS/JS lives in one 454-line `index.html`. Fine at this size, but the inline minified `satelliteHelpers` block (index.html:305–307) is unreadable and hard to review/debug as-is.
10. **No LICENSE file** — repo has no license despite being public; worth adding if you want to clarify reuse terms.

## Minor

11. Hardcoded `defaultLocation` (Park Forest Village, PA, index.html:93–98) is presumably a real place tied to the author — not a functional bug, just worth knowing it ships in the client bundle.
12. Satellite list mixes real/likely-decayed NORAD IDs (e.g. `STARLINK-30121` at 55000, `GPS BIIR-2` at 37753) — worth periodically verifying these NORAD catalog numbers are still valid/active, since a bad ID silently produces "TLE data unavailable" with no indication why.

## Bottom line

The app is small and functionally solid (good TLE caching, graceful geolocation fallback, decent error toasts), but it's running production-critical third-party scripts with no integrity checks and no CSP, and has zero automated testing. The highest-value, lowest-effort fixes are the SRI/CDN issues and adding `aria-live` regions.
