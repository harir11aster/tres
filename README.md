# VLESS-WS on Hostless

Single fixed user, no database. Environment variables:

- `SECRET_KEY` (required, min 16 chars)
- `USER_UUID` (any valid UUID; if omitted it is derived from SECRET_KEY)
- `PUBLIC_DOMAIN` (the app's generated hostname, without https://)

Deploy from GitHub with the Dockerfile. The app listens on `PORT` (0.0.0.0) and answers
`/health` for the health check. Then open `https://<hostname>/panel/<USER_UUID>`
for the VLESS link, copy button and QR code.
