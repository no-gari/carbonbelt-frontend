# carbonbelt — frontend

Next.js 15 (App Router) Mini App that signs in via Worldcoin SIWE
(`@worldcoin/minikit-js`) and exchanges the SIWE payload for JWTs from
the Carbonbelt Django backend.

## Auth flow

```
[ World App webview ]
      │
      │ 1. GET  /api/nonce        → set httpOnly siwe cookie
      ▼
[ MiniKit.commandsAsync.walletAuth ] (signs SIWE message)
      │
      │ 2. POST /api/complete-siwe
      │      ├─ verifySiweMessage(payload, nonce)
      │      └─ POST {API_BASE_URL}/v1/user/wallet_login/
      │             → { accessToken, refreshToken }
      ▼
[ clientCookie.set( accessToken / refreshToken ) ]
[ router.push('/') ]
```

Logout: `clientCookie.remove(...)` + redirect to `/login`.
Token refresh: handled in `src/middleware.ts` by calling
`POST /v1/user/refresh/` when the access token is within 1 hour of expiry.

## Local setup

```bash
cd frontend
cp .env.example .env.local
# fill in NEXT_PUBLIC_API_BASE_URL and NEXT_PUBLIC_WORLD_APP_ID
pnpm install   # or npm install
pnpm dev       # http://localhost:3000
```

`MiniKit.isInstalled()` is only true inside the World App webview, so
plain-browser dev will still load but the login button will toast an
error. Tunnel the dev server (e.g. ngrok) and register the URL with
your Worldcoin developer portal app to test the full flow.
