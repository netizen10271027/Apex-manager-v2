# Apex Manager — Full classroom prototype

## Files
- `src/index.js`: Cloudflare Worker, login API, WebSocket signaling, classroom UI.
- `wrangler.toml`: Durable Object binding and migration.

## Cloudflare secrets
Create/keep these Worker secrets:
- `SESSION_SECRET`: a long random secret.
- `USERS_JSON`: JSON object mapping usernames to passwords, for example:
  `{"علیرضا":"CHANGE_ME_1","محمد حسین":"CHANGE_ME_2"}`

Never put real passwords in GitHub. Add the remaining approved accounts in the Cloudflare secret.

## Binding
Bind Durable Objects as `CHAT_ROOMS` to class `ChatRoom`. The migration in wrangler.toml is needed for a new deployment. If the existing deployment already applied migration `v1`, do not create a duplicate migration; retain the existing migration history.

## Features in this prototype
- Approved-account login
- Multi-room WebSocket chat and online member list
- Audio/video peer-to-peer mesh calling (designed for up to 7 participants)
- Browser screen sharing
- Shared live whiteboard
- Small file transfer to currently connected peers using WebRTC data channels (700 KB maximum)
- Red/black responsive classroom layout

## Important limitations
This is a prototype, not a fully tested production Skyroom replacement. Mesh calls can become unstable as participants increase. STUN-only WebRTC may fail on restrictive networks; reliable calls need a TURN service or SFU, which is not included here. File transfer only reaches peers with an open WebRTC data channel and is not stored on the server. Room membership is not password-protected and rooms are joinable by any logged-in account. The 7-person cap is a UI/design target, not enforced as a hard server-side limit in this prototype. Test with two devices first.
