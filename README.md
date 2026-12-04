# Card Dashboard (web)

Static front end for the "Credit Card Dashboard (Plaid)" n8n workflow on n8n.accel-ar-ate.io.
The page holds no data or secrets. It calls the `/webhook/cards-api/*` webhooks, which require the
Card Dashboard Login (Basic auth) and only allow this site's origin via CORS.

Deploy: Vercel, no build step (static `index.html`).
