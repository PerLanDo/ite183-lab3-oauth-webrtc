# Decision log

Decisions 1–15 (2026-11-23) described a first prototype: a custom short-polling server on BSL_Socket over plain HTTP, 1:1 rooms, and no GitHub sign-in. They are **superseded** by the official lab instructions and starter repo. The old version is still in git history (commit `16f1894` and earlier).

| # | Date | Decision | By |
|---|------|----------|----|
| 16 | 2026-11-24 | Rebuild on the starter repo `msuiit-ph/BSL_OAuth_and_WebRTC`: `app.bzg` with the BSL v1.3.4 `http` package (HTTPS, OAuth helpers, WebSocket). | owner (lab instructions) |
| 17 | 2026-11-24 | Sign-in with Google and GitHub OAuth 2.0 (authorization code flow, server-side code exchange). Facebook is dropped (not in the lab). | owner (lab instructions) |
| 18 | 2026-11-24 | Secrets live in `config.bzg` (git-ignored). `config.example.bzg` with placeholders is committed. `*.pem` is git-ignored. | owner (lab instructions) |
| 19 | 2026-11-24 | Local HTTPS on port 443 with a self-signed certificate in `cert/`. Port configurable via `serverPort`. | proposed by Claude |
| 20 | 2026-11-24 | Group calls of up to 8 people (mesh), per the starter. STUN `stun.l.google.com` kept from the starter. | starter |
| 21 | 2026-11-24 | Whole UI lives in `public/index.html` (redesigned login, video grid, controls, chat), as the lab asks. | owner (lab instructions) |
| 22 | 2026-11-24 | Added a `media` WebSocket message so tiles can show mic/camera state. | proposed by Claude |
| 23 | 2026-11-24 | Brand "Huddle" (assets in `public/brand/`, guide in `docs/brand/BRAND.md`), served by a locked-down `/brand/*` route. Gemini originals in `docs/brand/*.jpg` are git-ignored. | owner |
| 24 | 2026-11-24 | Rooms by 6-character code: the lobby has **Create a new room** and **Join** with a code. Messages are only relayed within a room. Invite links use `/?room=CODE`. | owner |
| 25 | 2026-11-24 | Settings dialog: display name (1–40 bytes) and avatar (provider photo, 8 colours, 8 emoji), stored in localStorage and sent to the room via `hello` / `profile`. The server checks every value. | owner |
| 26 | 2026-11-24 | Server keeps participant data in per-field arrays of strings/numbers, never objects in arrays (BSL 1.3.4 use-after-free crash under reconnect load). | proposed by Claude |
| 27 | 2026-11-29 | Match the lab instruction exactly where it names something: port 443 fixed in `app.bzg` (no `serverPort`), `YOUR_...` placeholders in `config.example.bzg`, the instruction's `.gitignore` list (including `cert/`, so the certificate guide moved into `README.md`), the starter's `LICENSE`, and the element IDs `#session-status`, `#error`, `#identity`, `#status`. Replaces the `serverPort` part of #19. | owner |
| 28 | 2026-11-29 | Solo submission: README lists one member; the multi-user demo uses two browsers (Google and GitHub accounts). | owner |

Deadline: Lab 3 and Lab 5 repos due **2026-11-29**.

