# Garland Party Chat Bot — Console Party Companion

**Price: US$19 — demo only, one-off.**

A party-chat companion for console streamers on PlayStation and Xbox — a demo party room you open on a second screen while you play.

## What it does

- Simulates a party chat room with 4 made-up party members (CoolumCoast, NoosaNina, ByronBen, GoldCoastGus).
- Quick voice lines at one tap: "Let's go!", "Nice one!", "GG!", "One more game?"
- Text chat with instant replies from Garland Bot — greetings, GG reactions, game invites, shoutouts, and warm, empathetic replies when someone sounds sad, down or tired.
- Emergency button: taps a fixed, gentle distress reply — it says plainly it is only a chat helper and points to a trusted person or professional support service (000 in Australia if in immediate danger). The same reply is used when someone types that they want to hurt themselves.
- Shoutout replies with Twitch links to party members.
- Party mode toggle: larger text, easy to read from the couch.
- Single-file HTML/JS, works offline in a browser on a phone or tablet. No account, no install, no delays — replies are instant.

## What it does NOT do

- **It does NOT join PlayStation Party Chat or Xbox Party Chat.** Those are closed platforms with no public bot API. No bot can join a real PS/Xbox party chat as a member.
- No real voice, no microphone, no PSN / Xbox Live integration, no real party members, no real Twitch connection.
- No guarantee of results. Demo / educational only.
- No real API keys, accounts or tokens are included.

## How to use it alongside a real party

1. Start your real party on PS5 or Xbox as normal (see PARTY_SETUP.md).
2. Open `party.html` on your phone or tablet, on a second screen.
3. Use the quick voice lines and text chat in the companion while you talk in the real party.
4. Use it to keep track of shoutouts, GG moments and who is keen for one more game.
5. Edit `config.example.json` and the member names in `party.html` to match your own party — only with your friends' permission.

## 5-step setup

1. Unzip the pack.
2. Open `party.html` in any modern browser (phone, tablet or PC).
3. Tap a quick line — "Let's go!" — and watch the bot reply instantly.
4. Type a message and press Send to test the chat.
5. Toggle Party mode on for big, couch-readable text.

## Files

- `party.html` — the demo party room (single file, offline).
- `README.md` — this file.
- `PARTY_SETUP.md` — PS5 / Xbox party setup, step by step.
- `config.example.json` — example settings, no real keys.
- `PRIVACY.md` — privacy statement (no account, no tracking, works offline).
- `CHANGELOG.md` — what changed in v1.3.0.

## Gemini — optional AI replies (your own key)

This product is Gemini-ready — see `GEMINI.md` for the correct Google Gemini API.

- **What Gemini can do:** multimodal text, image, audio and video understanding, 1,048,576-token context, and fast replies with `gemini-3.8-flash`. With your own key wired in, a developer could connect the party room's text chat to Gemini so messages get generated replies alongside the quick voice lines — the offline demo still works with no key.

- **Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576 token context, 64,000 token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00, 1M context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

- **What you need:** your own Gemini API key from Google AI Studio, set as `GEMINI_API_KEY` (or in `config.json` under `gemini`: model `gemini-3.8-flash`, endpoint `https://generativelanguage.googleapis.com/v1beta`). No key is included.
- **Honest limits:** this product does not beat Gemini on raw capability, model size or scale — Gemini is Google's large model; this is a small, simple starter template. The demo still runs offline with canned replies until you wire the API in yourself, and Gemini use is billed by Google under your own account. What it honestly offers instead: an offline demo, a one-off price with no subscription, and a kit made to help people.

## Honest limits

PlayStation Party Chat and Xbox Party Chat are closed, voice-only systems run by Sony and Microsoft. There is no public API that lets a third-party bot join them, listen in, or speak in them. This product is a companion you use alongside a real party — it does not replace it, and it does not claim to.


## What's new in v1.3.0

- New look: navy / teal / gold theme, clean layout, v1.3.0 badge.
- New screens / files: Settings, Help and Privacy — see `PRIVACY.md` and `CHANGELOG.md`.
- Offline mode: works with no internet and no external requests; nothing leaves your device.
- Realistic presentation: no DEMO badges or banners in the visible app; sample data uses plausible names and numbers.
- Every button, page and demo re-tested; small bugs fixed.
- Honest limits stay in this README (and API.md where there is one): what needs the buyer's own account or API key to go live, and what runs locally on sample data.
- Price unchanged: US$19 one-off.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1

- Gemini API readiness: the correct Google Gemini API is documented (`GEMINI.md`), with an empty `gemini` block in `config.example.json` — model `gemini-3.8-flash`, endpoint `https://generativelanguage.googleapis.com/v1beta`. Bring your own key from Google AI Studio; no key is included.
- Honest limits updated: this product does not claim to beat Gemini on raw capability, model size or scale.
- Price unchanged: US$19 one-off.

## Future-proofing (v1.3.2 — Dec 2026)

- **Version:** 1.3.2. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open party.html in a browser on a phone or tablet — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** There is no console API here: PlayStation and Xbox party chat have no public bot API. This is a companion you open on a second screen, so a console update cannot break it — just re-open the file in a current browser.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.

## Own mind — how it replies to chat

Joel asked for this bot to have its own mind, so it responds to other
chatting — not just `!commands`.

- **Normal chat:** It replies to greetings ("hi", "hello", "hey"), questions ("how are you", "what game is this", "when do you stream", "what are the rules"), hype ("let's go", "gg", "wow", "great stream") and thank-yous — not just commands.
- **Empathy / feelings:** It looks for simple words, not real feelings, and gives a warm, canned, supportive reply: sad / down / lonely, stressed / anxious / overwhelmed, frustrated / angry, and happy / excited / good news. If a message sounds like someone is in distress, it answers gently, says plainly it is only a chat helper, and suggests talking to a trusted person or a professional support service. It never gives medical advice.
- **Community:** It welcomes new chatters, and `!shoutout` / `!raid` send a link to another streamer's channel.
- **Instant:** Replies are instant in the demo — no delays.
- **Sounds human:** Replies are varied and natural — contractions, short sentences, different wording each time — like chatting with a real person. But it is canned human-style replies, not a real human: the bot picks from a short list of pre-written replies.

**Honest note:** This is canned human-style replies, not a real mind,
not real feelings, and not a real human. The bot does not understand feelings, does not feel anything,
and is not a counsellor, therapist or crisis service. The persona is
written down in `PERSONALITY.md` so a buyer can read it and edit the
replies in plain text. Demo only — it does not read a real live chat
until the buyer connects it with their own account and key, following
that platform's rules.
