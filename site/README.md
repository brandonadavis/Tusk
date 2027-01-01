# Tusk site

Static site served at https://tusk.moonfolk.org by a Cloudflare Worker (static assets only, no script).

- `public/index.html`: landing page
- `public/sandbox-picker.html`: Google Drive picker, loaded in an iframe by the extension. **Keep this exact path and do not send `X-Frame-Options`/`frame-ancestors` headers that block extension origins.**
- `public/privacy.txt`: privacy policy

Local preview: `npx wrangler dev --config site/wrangler.jsonc`

Deploy: `npx wrangler deploy --config site/wrangler.jsonc` (needs a Cloudflare login or `CLOUDFLARE_API_TOKEN`).
