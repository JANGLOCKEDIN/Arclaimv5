# AR Claim V4 — Google Apps Script response retry update

This package keeps the JSONP v2 Apps Script protocol and updates the browser client with four bounded attempts and clearer response diagnostics.

## Update
1. Replace the GitHub Pages repository root `index.html` with this package's `index.html`.
2. Keep the existing `/exec` URL and passphrase saved in Cloud settings.
3. The Apps Script deployment does not need another change if it already contains the matching `GoogleAppsScript.gs` with protocol `ar-claim-jsonp-v2` and is deployed as a New version with access set to Anyone.
4. Open the V4 site in a fresh browser tab, hard refresh, then select Cloud → Sync now.

If the app still fails, open the Apps Script editor → Executions immediately after attempting sync. A `Completed` execution suggests script logic ran but the Content Service response delivery failed; no execution suggests the browser did not reach the deployment URL. Do not share the passphrase or any URL containing it.
