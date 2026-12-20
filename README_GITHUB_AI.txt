AYF v12.1 — GitHub Pages + Secure AI Gateway
================================================

CONTENTS
- Index.html: the AYF site UI. Existing design, notifications and image-only upload behavior retained.
- Code.gs: original Apps Script file kept for reference only; it is NOT used by the GitHub Pages AI connection.
- cloudflare-worker/worker.js: secure server-side Gemini proxy.
- cloudflare-worker/wrangler.toml: optional Wrangler configuration.

IMPORTANT
The browser never receives the Gemini API key. The key is stored as a Cloudflare Worker secret. GitHub Pages serves the static site; Cloudflare Worker handles AI requests.

STEP 1 — Publish the website on GitHub Pages
1. Open your AYF repository on GitHub.
2. Upload/replace the site homepage with Index.html renamed to index.html (GitHub Pages expects index.html at the published root).
3. Keep any existing image/assets folders from your repository if your current deployment uses them.
4. In Settings > Pages, select Deploy from a branch, branch main, folder /(root), then Save.
5. Copy the exact published website origin, e.g. https://YOUR-USERNAME.github.io (for a project site, include the repository path only in the page URL; ALLOWED_ORIGIN is the origin without path).

STEP 2 — Create the secure Cloudflare Worker
1. Sign in to Cloudflare Dashboard and open Workers & Pages.
2. Create a Worker named ayf-ai-gateway.
3. Replace its code with cloudflare-worker/worker.js and deploy.
4. In Worker Settings > Variables and Secrets, add: 
   - Secret: GEMINI_API_KEY = your Gemini API key (never place it in GitHub or Index.html).
   - Variable: ALLOWED_ORIGIN = the exact site origin, e.g. https://YOUR-USERNAME.github.io
   - Variable: GEMINI_MODEL = gemini-3.5-flash-lite (optional; this is the default).
5. REQUIRED: add a Rate Limiting binding named AI_LIMITER, set to 20 requests per IP per 60 seconds. The Worker intentionally refuses AI requests until this binding exists, to avoid exposing an unthrottled billable endpoint.
6. Copy the Worker URL, e.g. https://ayf-ai-gateway.YOUR-SUBDOMAIN.workers.dev.

STEP 3 — Connect the website to the Worker
1. Open Index.html in the GitHub repository editor.
2. Find: const AYF_AI_ENDPOINT = 'https://YOUR-AYF-AI-WORKER.workers.dev/api/chat';
3. Replace only the placeholder with your actual Worker URL + /api/chat.
4. Commit the change.

STEP 4 — Test
- Open the live GitHub Pages site, open the AI assistant, and ask: "ما مهام المتابعة والتقييم؟"
- Then ask a question about a number already present in the dashboard to verify context is passed.
- If CORS appears, make ALLOWED_ORIGIN exactly match the browser's site origin (scheme + hostname + optional port; no trailing slash or page path).
- If the API returns a configuration error, check the Gemini key, API access, model availability and quota in Google AI Studio.

MODEL / COST
Default model is gemini-3.5-flash-lite. Google model availability and free quotas can vary by account, region and date; do not assume unlimited free use. Check current pricing and model availability before production use.

SECURITY & PRIVACY
- Never commit GEMINI_API_KEY to GitHub or send it in chat.
- CORS origin checking is a browser-origin restriction, not user authentication; a public website's Worker URL can still be called by non-browser clients. The Worker requires the AI_LIMITER binding and enforces its per-IP limit; monitor usage.
- The assistant context includes project/indicator/dashboard summaries and the total record count only; raw individual records are excluded. Do not add identifiable or sensitive beneficiary records, complaints, phone numbers, or personal data to the context unless the organization has approved that processing.
- The website's localStorage data remains local to each browser; this AI connection does not add central database sync.

NOTES
- This package does not publish to GitHub or Cloudflare automatically. You must deploy using your own accounts.
- The original Code.gs is retained but not required for the GitHub Pages deployment.
- Image-only upload restrictions in the supplied site remain in place; this AI feature does not add file uploads.
