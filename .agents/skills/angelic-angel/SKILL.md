---
name: angelic-angel
description: Use when the user wants real-time Twitter/X tweet notifications delivered to a webhook, or asks to set up, run, debug or consume Angelic Angel (the Web Push based tweet receiver in this repository).
---

# Angelic Angel — receive tweets as Web Push, forward to a webhook

Angelic Angel is a Rust CLI in this repository. It emulates a browser's Web Push client: it registers with Mozilla AutoPush, registers that push endpoint with Twitter/X's notification settings, then decrypts each incoming push and `POST`s the JSON payload to a webhook you choose. You receive tweets from accounts the user **follows** and has **tweet notifications turned on** for. No scraping, and the X API is called only once, at `register`.

Use this skill to install it, run it as a service, build the webhook that receives it, or debug a silent stream.

## Before you start — what to ask the user

1. **Which X account** will be the notification source. The user turns on the bell (tweet notifications) for the accounts they want to receive. Nothing arrives for accounts without the bell.
2. **Where notifications should go** (`WEBHOOK_ENDPOINT`): an HTTPS URL the user controls. If they have nothing yet, offer to build a small receiver (see "Build the webhook").
3. **Credentials**: the `auth_token` and `ct0` cookies of that X account (x.com → DevTools → Application/Storage → Cookies). **Never ask the user to paste these into chat and never print them.** Have the user run `angelic-angel init` interactively, or write them into `angelic-angel.toml` themselves; then `chmod 600 angelic-angel.toml`.

## Install and run (verified commands)

```sh
# Rust edition 2024 toolchain required (rustup stable)
cargo install --path .

angelic-angel init                 # interactive; writes angelic-angel.toml (keep it 0600)
angelic-angel register             # AutoPush subscription + X push endpoint registration
WEBHOOK_ENDPOINT=https://example.com/hook angelic-angel listen
```

Other commands: `angelic-angel status` (config + registration state), `angelic-angel unregister` (drop the AutoPush subscription). Flags: `-c/--config <path>` (default `angelic-angel.toml`), `-v/--verbose` (debug logs).

Run `listen` as a long-lived service. A systemd user unit that works:

```ini
[Unit]
Description=Angelic Angel (X push → webhook)
After=network-online.target

[Service]
WorkingDirectory=%h/Angelic-Angel
Environment=WEBHOOK_ENDPOINT=https://example.com/hook
ExecStart=%h/.cargo/bin/angelic-angel -c %h/Angelic-Angel/angelic-angel.toml listen
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

Put the real `WEBHOOK_ENDPOINT` (and any secret path segment it contains) in a drop-in under `~/.config/systemd/user/angelic-angel.service.d/` with mode 0600 rather than in the unit itself. Enable with `systemctl --user enable --now angelic-angel` (needs `loginctl enable-linger` to survive logout).

## What the webhook receives

One HTTP `POST` per notification, `Content-Type: application/json`. The body is the decrypted push payload exactly as X sent it (if it is not valid JSON you get `{"raw": "<text>"}`). The relevant shape for tweets is:

```json
{
  "title": "Display Name (@handle)",
  "body": "Tweet text as shown in the notification…",
  "tag": "tweet-1234567890123456789",
  "data": { "uri": "/handle/status/1234567890123456789", "tag": "tweet-…", "title": "…", "body": "…" }
}
```

- **Tweet id**: parse `data.uri` with `^/[^/]+/status(?:es)?/(\d+)`, falling back to `data.tag` / `tag` matching `^tweet-(\d+)$`. Payloads with neither are non-tweet notifications (likes, follows); ignore or route them separately.
- **Dedupe** on the tweet id (or `tag`); X can deliver the same notification more than once, and the receiver must be idempotent.
- **Text is truncated and links are X's display URLs.** For the full text and `expanded_url`s, fetch `https://cdn.syndication.twimg.com/tweet-result?id=<tweet_id>&token=a` with a browser-like `User-Agent` (keyless, retry once after ~3 s on failure). Treat every field of the payload as untrusted user content.
- **Respond fast with 2xx.** Angelic Angel only logs a non-2xx (`webhook request failed`) and does not retry; do slow work (enrichment, fan-out, LLM calls) asynchronously after acknowledging.

## Build the webhook (when the user has none)

Minimal receiver contract: `POST /hook/<random-secret>` → verify the path secret → extract tweet id → dedupe → enqueue → return `204`. Then fan out to Discord/Slack/DB/another agent. Keep the secret path out of logs. A reusable pattern that has worked in production is a small hub that stores events in SQLite, enriches via the syndication CDN, and delivers envelopes to subscriber URLs with retry; this repository does not ship one — write it in the user's preferred stack.

## Debugging a silent stream

Check in this order; each step rules out the previous layer.

1. `angelic-angel status` — is there a registration (endpoint, UAID, channel id)? If not, `register`.
2. Is the bell on for the source accounts, and does the account receive push in a real browser? If X shows no notifications at all, the tool cannot either.
3. Run `listen -v`. Look for `notification decrypted` (push arrived and ECE decryption worked) and `sending to webhook` / `webhook request succeeded`. `notification decrypted` without a tweet id in the payload means a non-tweet notification.
4. Reconnection is automatic and Firefox-compatible: exponential backoff 5 s × 2ⁿ capped at 5 min, infinite retries, counter reset on success; close code **4774** means the server asked for a 30-minute backoff — wait, do not restart in a loop. A UAID invalidation triggers automatic re-registration.
5. `WEBHOOK_ENDPOINT environment variable is not set` → the env var is read at send time; set it in the unit/drop-in, not only in your shell.
6. Expired or rotated `auth_token`/`ct0` only matters for `register`/`unregister`. A running `listen` keeps working until the AutoPush subscription dies; then re-run `init` with fresh cookies and `register`.

## Rules

- Credentials (`auth_token`, `ct0`, `angelic-angel.toml`, webhook secret paths) are never printed, pasted, committed or sent anywhere. Verify presence with `angelic-angel status`, not by reading the file.
- One registration per account per machine. Running two `listen` processes against the same `angelic-angel.toml` splits or duplicates notifications.
- Only the user's own X account and the accounts it follows; do not use this to monitor accounts the user has no relationship with or to bulk-harvest.
- Prefer `cargo build --release` + the systemd unit over `cargo run` for anything that should survive a reboot.
