# Switched-off server programs

These two files used to run on Vercel as live server programs:

- `results.js` read each state's election-night results feed (served at /api/results).
- `feed-check.js` was a debugging helper for those feeds (served at /api/feed-check).

They were switched off on Dec. 23, 2026, after every 2026 race was certified. The site now reads the
saved results in `public/results-final.json` and needs no server program. This also stops the Vercel
CPU-usage warnings.

To switch them back on for a future election night:
1. Rename this folder from `api-off` back to `api`.
2. In `vercel.json`, add back: `"functions": { "api/*.js": { "maxDuration": 30 } },`
3. In `scripts/test-night.mjs`, change `../api-off/results.js` back to `../api/results.js`.
4. Delete or rename `public/results-final.json` so the pages read live results again.
