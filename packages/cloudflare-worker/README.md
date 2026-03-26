# cloudflare-worker

Cloudflare Worker tray hub — session coordination, TURN credentials, WebRTC signaling

## Webapp Serving

The worker also serves the built SLICC webapp as static assets via Cloudflare Workers Static Assets. Browser visitors (requests with `text/html` in the `Accept` header) receive the SPA, while API clients continue to get JSON responses.

Routes like `/join/:token` and `/controller/:token` serve the webapp when accessed from a browser, allowing the tray joining flow to be handled client-side.

Before deploying, build the webapp:

```bash
npm run build -w @slicc/webapp
```
