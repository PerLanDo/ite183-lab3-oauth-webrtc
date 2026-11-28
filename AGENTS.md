# Rules for every agent working in this folder

Project: ITE183 Lab 3. Google + GitHub OAuth 2.0 sign-in, multi-user (max 8) WebRTC video call and chat.
Server in Bonezegei Scripting Language (BSL) v1.3.4, built on the starter repo `msuiit-ph/BSL_OAuth_and_WebRTC`.
Read `docs/decisions.md` before changing anything.

## Never break

1. Server code is BSL only (`app.bzg`, using the `http` package from `bzg install`). Browser code is vanilla HTML/CSS/JS in `public/index.html`.
2. **No secrets in git.** `config.bzg` and `*.pem` are git-ignored. Edit only `config.example.bzg` in commits. Exposed secrets or private keys cost -50% (visible) or -25% (in history).
3. Never type passwords, client secrets or provider-console steps for the owner. Stop and report instead.
4. Don't stop or kill processes you didn't start. Port 3000 on this PC belongs to another app; the lab server uses 443.

## How to work

- Setup: `bzg install`, `cp config.example.bzg config.bzg`, make certs (see "SSL certificate" in `README.md`).
- Run: `bzg run` or `bonezegei app.bzg`, then open `https://localhost`.
- Commit small steps with clear messages. Don't push unless asked.
- Never claim something works unless you ran it. Quote real output.
