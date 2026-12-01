# Word Game Mini App Kit — daily 5-letter word game for any language (website + Telegram Mini App + bot)

![Result grid](og.png)

Launch your own **daily “guess the 5-letter word” game** in any language in one evening — as a fast static website **and** a Telegram Mini App with a bot — on free Cloudflare hosting ($0/month).

**Live demo** (Ukrainian build of the same code): https://bukvytsia.pages.dev · Telegram: [@bukvytsia_game_bot](https://t.me/bukvytsia_game_bot)

**Get the kit:** https://bukvytsia.pages.dev/kit/ — **$14 USDT** (TRC20), instant download link after payment, no account needed. By card / PayPal: [itch.io](https://kraiwen.itch.io/daily-word-game-template) ($14.99).

> This repository is a public showcase (README, screenshots, FAQ). The source code is delivered as a zip after purchase.

## What you get

| Part | What it does |
|---|---|
| `gen.py` | Static site generator, Python 3.8+, **zero dependencies**. One `config.json` → complete site |
| `config.json` | Name, logo, language, time zone, alphabet, on-screen keyboard, colors, every UI string, SEO texts, FAQ |
| `build_words.py` | Builds the accepted-words list from any Hunspell dictionary (~100 languages), expanding affix rules |
| `bot/worker.js` | Telegram bot on Cloudflare Workers + D1: Mini App menu button, inline sharing of the result grid, daily “new word” reminders, `/stop`, `/health`, source tracking |
| `bot/test.mjs` | Offline tests for the bot |
| `examples/en`, `examples/uk` | Ready English (207 answers / 5,100 words) and Ukrainian (420 answers / 25,993 words) setups |

**Game features:** same word for everyone, switches at midnight in your time zone · free-play mode · stats and streaks · emoji-grid sharing (Telegram, copy, native share) · dark mode · physical keyboard with layout remap · answers not stored as plain text · JSON-LD, sitemap, Open Graph · optional crypto ad banner (A-ADS) and privacy-friendly analytics.

## Who it is for
- Telegram channel and community owners who want a daily engagement mechanic in their own language or niche (brand words, school vocabulary, slang).
- Mini App developers who want a working, deployed reference with inline sharing and reminders instead of starting from zero.
- Language teachers and local media.

## FAQ
**Which languages?** Any language with 5-letter words and a Hunspell dictionary (or your own word list). Cyrillic, Latin, Greek and others work; keyboard rows are configurable.

**Do I need a server?** No. The site is static; the bot runs on the Cloudflare Workers free tier with D1.

**License?** Use it in unlimited own and client projects and modify freely; don't resell or publish the kit itself as a template. Example word lists keep their own licenses.

**Support?** Questions about setup or a payment — use the contact form on the kit page (include your order ID).

**Is it a copy of a specific game?** No — it is an original implementation of the word-guessing genre with its own design; you set your own name, colors and branding.
