# Huddle: OAuth 2.0 & WebRTC Video Calling (ITE183 Lab 3)

Video calling with live chat. Users sign in with **Google** or **GitHub** (OAuth 2.0), then join a call of up to **8 people**. The server is written in **Bonezegei Scripting Language (BSL) v1.3.4** and serves everything over **HTTPS**. Video and audio go directly between browsers with **WebRTC**. Signaling and chat travel over a **WebSocket** to the BSL server.

Built on the starter repository [msuiit-ph/BSL_OAuth_and_WebRTC](https://github.com/msuiit-ph/BSL_OAuth_and_WebRTC).

**Member:** PERLAN JUBAY ([@PerLanDo](https://github.com/PerLanDo)). This lab was done solo (see [Member contributions](#member-contributions)).

![Login page](docs/screenshots/01-login.jpg)

---

## Contents

1. [Quick start](#quick-start)
2. [OAuth setup (Google + GitHub)](#oauth-setup)
3. [SSL certificate](#ssl-certificate)
4. [Terminal output](#terminal-output)
5. [What I changed](#what-i-changed)
6. [Key code snippets](#key-code-snippets)
7. [How it works](#how-it-works)
8. [Screenshots](#screenshots)
9. [Demo video](#demo-video)
10. [Member contributions](#member-contributions)
11. [Security checklist](#security-checklist)
12. [Troubleshooting](#troubleshooting)

---

## Quick start

Requirements: **Bonezegei v1.3.4** (`bonezegei --version`), OpenSSL (comes with Git for Windows), and a browser with a camera and microphone.

```bash
# 1. install the BSL "http" package into lib/
bzg install

# 2. make your private config (git-ignored) and fill in the OAuth values
cp config.example.bzg config.bzg

# 3. make a self-signed certificate (git-ignored), see "SSL certificate" below
mkdir -p cert
openssl req -x509 -newkey rsa:4096 -keyout cert/key.pem -out cert/cert.pem -sha256 -days 365 -nodes -subj "/CN=localhost"

# 4. run
bzg run              # or: bonezegei app.bzg
```

The terminal prints `Open https://localhost`. Open that URL. The certificate is self-signed, so the browser warns you the first time: choose **Advanced → Proceed to localhost (unsafe)**.

> The server listens on port 443, as in the starter. On Linux/macOS that needs `sudo bzg run`. To use another port, change `http(443, ...)` at the top of `app.bzg`, add the port to `baseUrl` and both redirect URIs in `config.bzg` (for example `https://localhost:8443`), and use the same URLs in the Google and GitHub consoles.

## OAuth setup

All values go in **`config.bzg`**, which is git-ignored. Only `config.example.bzg` (placeholders) is committed.

### Google

1. Google Cloud Console → **APIs & Services → OAuth consent screen**: set it up (External, and add every account that will sign in as a test user).
2. **Credentials → Create credentials → OAuth client ID → Web application**.
3. Authorized redirect URI: `https://localhost/google-callback`
4. Copy the Client ID and Client secret into `googleClientId` and `googleClientSecret`.

### GitHub

1. GitHub → **Settings → Developer settings → OAuth Apps → New OAuth App**.
2. Homepage URL: `https://localhost`. Authorization callback URL: `https://localhost/github-callback`
3. **Generate a new client secret**, then copy the Client ID and secret into `githubClientId` and `githubClientSecret`.

### GitHub Codespaces / live deployment

Codespaces and live hosts already serve HTTPS, so no certificate is needed. Set `baseUrl` and both redirect URIs to the public URL (for example `https://<codespace>-443.app.github.dev`) and register the same callback URLs with Google and GitHub.

## SSL certificate

`app.bzg` serves HTTPS, so it needs `cert/cert.pem` (certificate) and `cert/key.pem` (private key). Both are made locally and are **never committed**: `.gitignore` ignores the whole `cert/` folder plus `*.pem` and `*.key`.

```bash
mkdir -p cert
openssl req -x509 -newkey rsa:4096 -keyout cert/key.pem -out cert/cert.pem -sha256 -days 365 -nodes -subj "/CN=localhost"
```

Windows notes (Git Bash):

- If OpenSSL says it can't open `openssl.cnf`, run `export OPENSSL_CONF="$(cygpath -m /mingw64/etc/ssl/openssl.cnf)"` first.
- Put `MSYS_NO_PATHCONV=1` in front of the command so `-subj "/CN=localhost"` isn't turned into a Windows path.

Check the result with `openssl x509 -in cert/cert.pem -noout -subject -enddate`.

To avoid the browser warning, you can use [`mkcert`](https://github.com/FiloSottile/mkcert) instead: `mkcert -install`, then `mkcert -key-file cert/key.pem -cert-file cert/cert.pem localhost 127.0.0.1 ::1`.

On GitHub Codespaces or a live host with its own HTTPS, you can skip the certificate (see above).

## Terminal output

Captured on Windows 11 (2026-11-29):

```text
$ bonezegei --version
Bonezegei Script Interpreter v1.3.4
Author: Jofel A. Batutay (Bonezegei)
Build Version: v1.3.4a (New Repo)
Platform: Windows

$ bzg install
Reading dependencies from package.json...
  Installed   'http' for arch=x86

$ bzg run
Open https://localhost
Running 1 script(s) concurrently...
[bzg run] Starting 'start': bonezegei app.bzg
(the server keeps running until Ctrl+C; output captured to a file, so lines can appear out of order)

$ curl -k -o /dev/null -w "%{http_code}" https://localhost/
200
```

Route checks against the running server (`curl -k`, no sign-in):

| Request | Result |
|---|---|
| `GET /` | `200` (login page) |
| `GET /api/me` | `401 Sign in required.` |
| `GET /login/google` | `302` to `accounts.google.com/o/oauth2/v2/auth?...&state=...&nonce=...` |
| `GET /login/github` | `302` to `github.com/login/oauth/authorize?...&state=...` |
| `POST /logout` with a foreign `Origin` | `403 Invalid request origin.` |
| `GET /nope` | `404` |

> 📸 Terminal screenshots: `docs/screenshots/terminal-version.png`, `terminal-install.png`, `terminal-run.png` (add them, then uncomment the lines below).

<!--
![bonezegei --version](docs/screenshots/terminal-version.png)
![bzg install](docs/screenshots/terminal-install.png)
![bzg run](docs/screenshots/terminal-run.png)
-->

## What I changed

### `app.bzg` (server, BSL)

Starts from the starter's `app.bzg`. Changes are marked `// Lab 3 change` in the code.

| Change | Why |
|---|---|
| New `media` message (`{kind:"media", video:0/1, audio:0/1}`) relayed to the other participants | The new UI shows a muted-mic badge and an avatar card when someone turns their camera off. |
| Participant info now includes `provider` (`google` / `github`) and media state | Shown as a badge on each video tile and in the People list. |
| **Room codes.** After connecting, the browser sends `{kind:"hello", room:"K7P2QX", name, avatar}`. Codes are 6 characters from `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no 0/O/1/I). Signals, chat, media and leave messages only go to people in the same room (`broadcastRoom()`). | Several groups can use one server without seeing each other. Bad codes get `{kind:"error"}`, and nothing is relayed before a valid `hello`. |
| **Display name and avatar.** `hello` carries the chosen name (1–40 bytes, otherwise the Google/GitHub name) and avatar (`photo`, `c0`–`c7` or `e0`–`e7`, otherwise `photo`). A new `profile` message changes them during a call. | Settings dialog in the UI. The server checks every value, so a client can't send anything else. |
| Participant data kept in one array per field (`participantName[]`, `participantAvatar[]`, …) instead of an array of objects | BSL 1.3.4 has no reference counting. An object held both in an array and in a local variable was freed at the end of a handler, and its memory reused. Under reconnect load this garbled participant data and crashed the server. Strings and numbers are copied, so per-field arrays avoid the problem. A reconnect stress test (60 cycles, ~180 connections, abrupt drops) passes with 0 errors. |
| `/brand/*` route serves the brand images (`.svg` as `image/svg+xml`) | Only flat lowercase file names with one dot are allowed, so nothing outside `public/brand` can be read. |
| A denied consent screen redirects to `/?error=denied` | The login page shows a friendly message instead of a plain-text error page. |
| Clearer messages at start-up | Warns if `config.bzg` still has the `YOUR_...` placeholders, and points to the SSL certificate section if the certificate is missing. |

Kept from the starter: the OAuth 2.0 code flow with `state` check, server-side code exchange with the client secret, profile fetch, `HttpOnly; Secure; SameSite=Lax` session cookie, origin check on `/logout` and on the WebSocket, max 8 participants, and the signal/chat relay.

### `public/index.html` (complete UI redesign)

| Area | Starter | Now |
|---|---|---|
| **Login page** | Heading and two plain buttons | Split-screen landing page: hero with a preview grid and feature chips. Branded Google and GitHub buttons, a "how sign-in works" note, and an error banner if consent is denied |
| **Top bar** | Heading and logout | Brand, room name with call timer, **Live** indicator, participant counter (`n / 8`), signed-in user chip with avatar and provider, sign-out |
| **Video grid** | Auto-fit figures | Adaptive grid that picks columns from the participant count (1, 2, 2×2, 3×2, 3×3), full-height tiles, mirrored self-view, name labels, provider badge, **speaking highlight** (Web Audio level meter), **mic-off badge**, **avatar card when the camera is off**, "Connecting…" state |
| **Lobby** | "Join call" button | "Ready to huddle?" card over your own preview: mic and camera toggles, **Create a new room**, or type a friend's **room code** and **Join**. Invite links like `/?room=K7P2QX` fill in the code, even after the sign-in redirect |
| **Room code** | (one shared call) | The code shows in the top bar and on the "You're the first one here" card. Clicking it copies the invite link. After leaving, the code stays in the box so you can rejoin |
| **Settings** | (none) | Gear button: change your **display name** and **avatar** (Google/GitHub photo, a coloured initial or an emoji) with a live preview. Saved in this browser. If you're in a call, everyone sees the change right away |
| **Media controls** | Text buttons | Round icon control bar: mic, camera, red **Leave** / green **Join**, participants, chat (with **unread badge**), full screen. Tooltips, and shortcuts **Ctrl+D** (mic) and **Ctrl+E** (camera) |
| **Chat** | Plain list | Side panel with **Chat / People** tabs. Message bubbles (yours on the right), timestamps, grouped consecutive messages, join/leave system notes, auto-growing textarea (Enter sends, Shift+Enter adds a new line), 1000-character counter, toast preview when the panel is closed |
| **Feedback** | Status line | Toast notifications for joins, leaves, errors and permission problems |
| **Responsive** | One breakpoint | Desktop, tablet (panel becomes an overlay) and phone layouts (2-column grid, compact controls). Respects `prefers-reduced-motion` |

The WebRTC logic (offer/answer, ICE candidate queueing, track replacement when the camera or mic is turned on later) is the starter's, kept as-is so call behaviour stays the same.

The element IDs the instruction lists are kept, so `/api/me`, `/signal`, the peer connections and chat work as before: `#login`, `#session-status` (loading screen), `#error` (login error banner), `#app`, `#identity` (signed-in user chip), `#status` (participant counter), `#logout`, `#videos`, `#local`, `#join`, `#leave`, `#video-toggle`, `#audio-toggle`, `#chat-log`, `#chat-form`, `#chat-input`, `#chat-send`.

### Other files

- `config.example.bzg`: committed template with the same `YOUR_...` placeholders as the lab instruction. The real `config.bzg` is git-ignored.
- `.gitignore`: the instruction's list (`config.bzg`, `cert/`, `*.pem`, `*.key`, `.DS_Store`, `Thumbs.db`, `.vscode/`) plus `lib/` and logs, added **before** any secret was created.
- `LICENSE`: the starter's MIT license.
- `public/brand/`: logo, favicon and illustrations for the "Huddle" brand (guide in `docs/brand/BRAND.md`).
- Removed the earlier prototype (short-polling `server.bzg`, `public/app.js`, `public/style.css`, its tests and notes), because the starter's `http` package now provides HTTPS, OAuth and WebSocket.

## Key code snippets

### Backend (`app.bzg`): messages stay inside one room

Every chat, media and leave message goes through `broadcastRoom()`, so only people with the same room code receive it:

```js
function broadcastRoom(room, skipId, text) {
    for (var i = 0; i < maxParticipants; i = i + 1) {
        if (i != skipId && participantSessions[i] != null && participantRoom[i] == room) {
            server.send(i, text);
        }
    }
}
```

### Backend (`app.bzg`): relaying camera and mic state

The new `media` message lets every tile show a muted-mic badge or an avatar card when the camera is off:

```js
} else if (kind == "media") {
    // Lab 3 change: relay camera/microphone on/off so tiles can show mute badges.
    var video = flag(incoming, "video");
    var audio = flag(incoming, "audio");
    participantVideo[clientId] = video;
    participantAudio[clientId] = audio;
    var update = stringifyJSON({kind: "media", from: clientId, video: video, audio: audio});
    broadcastRoom(room, clientId, update);
}
```

### Login view (`public/index.html`): branded OAuth buttons and error state

The two buttons are plain links to the server's OAuth routes, styled as branded buttons. The `#error` banner appears when the provider redirects back with `?error=`:

```html
<p id="error" class="login-error" role="alert" hidden></p>
<a class="oauth google" href="/login/google"> <svg>…Google logo…</svg> Continue with Google </a>
<a class="oauth github" href="/login/github"> <svg>…GitHub logo…</svg> Continue with GitHub </a>
```

### Video layout (`public/index.html`): grid that scales up to 8 people

The script sets `data-count` on `#videos`, and CSS picks the number of columns:

```css
.videos { display: grid;
  grid-template-columns: repeat(var(--cols, 1), minmax(0, 1fr)); grid-auto-rows: minmax(0, 1fr); }
.videos[data-count="2"] { --cols: 2; }
.videos[data-count="3"], .videos[data-count="4"] { --cols: 2; }
.videos[data-count="5"], .videos[data-count="6"] { --cols: 3; }
.videos[data-count="7"], .videos[data-count="8"], .videos[data-count="9"] { --cols: 3; }
```

### Video tiles (`public/index.html`): speaking highlight

A Web Audio level meter adds the `speaking` class (a glowing border) while someone talks:

```js
meter.timer = setInterval(() => {
  analyser.getByteTimeDomainData(data);
  let sum = 0;
  for (const v of data) sum += (v - 128) * (v - 128);
  const rms = Math.sqrt(sum / data.length);
  tile.classList.toggle("speaking", rms > 6 && !tile.classList.contains("mic-off"));
}, 150);
```

### Chat (`public/index.html`): message bubbles with sender avatars

Each message is built with `textContent` (never `innerHTML`), so chat text can't inject HTML. Messages from the same person in a row are grouped:

```js
function addChat(user, text, mine, fromId) {
  const entry = document.createElement("div");
  entry.className = "msg" + (mine ? " mine" : "") + (lastSender === fromId ? " cont" : "");
  // ...name + time in .meta...
  const bubble = document.createElement("div");
  bubble.className = "bubble";
  bubble.textContent = text;
  body.append(meta, bubble);
  entry.append(avatar(user), body);
  chatLog.appendChild(entry);
}
```

## How it works

```text
Browser A ──HTTPS──▶ BSL app.bzg ◀──HTTPS── Browser B
   │   GET /login/github → 302 to GitHub (state)            │
   │   GitHub → /github-callback?code&state                 │
   │   server: code + client secret → access token (HTTPS)  │
   │   server: GET api.github.com/user → session cookie     │
   │                                                        │
   ├──WSS /signal (offer / answer / ICE / chat / media)─────┤
   │                                                        │
   └───────────── WebRTC audio + video (peer-to-peer) ──────┘
```

1. **Sign-in:** `/login/google` or `/login/github` redirects to the provider with a random `state`. The provider sends the user back with a `code`. The server checks `state`, swaps the code for an access token (using the client secret, server-side only), fetches the profile, and sets an `HttpOnly` `bsl_session` cookie.
2. **Session:** the page calls `/api/me`. `401` shows the login page, `200` shows the call screen.
3. **Signaling:** **Create a new room** (or **Join** with a code) opens `wss://localhost/signal`. The server accepts only signed-in users from its own origin and assigns a slot (max 8 on the server). The browser then sends `hello` with the room code, name and avatar, and the server tells everyone **in that room** who is there.
4. **Mesh call:** each newcomer sends an offer to every existing participant. The server relays the offer, answer and ICE candidates to that participant only. Media flows peer-to-peer. A Google STUN server helps across networks; a TURN server would be needed behind strict NATs.
5. **Chat, media state and profile changes** are broadcast through the same WebSocket, only to that room.

## Screenshots

| | |
|---|---|
| ![Login](docs/screenshots/01-login.jpg) | *Add:* `02-google-signed-in.png` (signed in with Google) |
| *Add:* `03-github-signed-in.png` (signed in with GitHub) | *Add:* `04-call-grid.png` (several participants in the call) |
| *Add:* `05-chat.png` (chat messages during the call) | |

> To show several participants solo: open the call in two browsers (for example Chrome signed in with Google and Edge or an incognito window signed in with GitHub), and optionally a phone on the same network. Save the screenshots in `docs/screenshots/`.

## Demo video

The video shows the server running, the redesigned login page, sign-in with Google and with GitHub, and a live call with more than one participant: video feeds, names/avatars, camera and mic toggles, and chat.

**Video link:** _add your link here (YouTube unlisted / Google Drive / OneDrive, set to "Anyone with the link can view")_

## Member contributions

This lab was done solo.

| Member | GitHub | Contributions |
|---|---|---|
| PERLAN JUBAY | [@PerLanDo](https://github.com/PerLanDo) | Everything: BSL v1.3.4 setup, Google and GitHub OAuth apps, `config.bzg` and certificates, `app.bzg` changes (room codes, media and profile messages, crash fix, brand route), full UI redesign of `public/index.html` (login, video grid, controls, chat, settings), README and demo video |

## Security checklist

- [x] `config.bzg`, `cert/`, `*.pem` and `*.key` are in `.gitignore` (added before any secret was created).
- [x] Only `config.example.bzg` (placeholders) is committed.
- [x] Client secrets are used only on the server (code exchange). They never reach the browser.
- [x] Session cookie is `HttpOnly; Secure; SameSite=Lax`. `/logout` and the WebSocket check `Origin`.
- [x] Git history checked on all branches (2026-11-29): no `config.bzg`, `.pem` or `.key` file was ever committed, and searching `git log --all -p` for client secrets and private keys finds nothing. Run these again before submitting; both should print nothing:
  - `git log --all --name-only --pretty=format: | grep -E "config\.bzg$|\.pem$|\.key$"`
  - `git log --all -p | grep -E "GOCSPX-[A-Za-z0-9_-]{10}|BEGIN [A-Z ]*PRIVATE KEY-----"`
- [ ] If the repo is private, add `jofelbatutay` as a collaborator.

## Troubleshooting

| Problem | Fix |
|---|---|
| `TLS setup failed` | `cert/cert.pem` / `cert/key.pem` are missing. Generate them (see above). |
| OpenSSL: `Can't open ...openssl.cnf` | Git Bash: `export OPENSSL_CONF="$(cygpath -m /mingw64/etc/ssl/openssl.cnf)"` |
| `redirect_uri_mismatch` (Google) or "redirect_uri is not associated" (GitHub) | The redirect URI in `config.bzg` must exactly match the one in the provider console, including the port. |
| "Invalid or expired OAuth state" | Start sign-in again from the login page in the same browser. |
| Camera or mic blocked | Allow it in the browser's site settings, then join again. |
| Two tabs show the same user | Sessions are cookies, so one browser profile = one user. Use another browser or an incognito window for a second user. |
| Joined but no video between two networks | STUN only. Strict NATs need a TURN server. |
