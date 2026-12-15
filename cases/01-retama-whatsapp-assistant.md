# Retama Studio: a 4-language business site with an AI assistant on WhatsApp

**Type:** my own studio, built and run end to end (not a client project)
**Where:** Adeje, Tenerife, Spain
**Built:** November to December 2026
**Live:** https://retama.eu

## The problem

Small businesses in south Tenerife (salons, boat trips, excursions, restaurants) get most enquiries on WhatsApp, in Spanish, English, German and Russian, often at night. Owners can't answer every message fast, and many of them barely show up on Google or in AI search answers. I needed a studio site that sells a fix for exactly this, and that proves it works by doing it for my own business first.

## What I built

1. **Business site, retama.eu.** Static, mobile first, in ES / EN / DE / RU, hosted on Netlify. A local landing page for Adeje, a multilingual blog, schema markup, sitemap and an llms.txt file so AI search tools can read the offer.
2. **AI assistant on the site and on WhatsApp.** One Cloudflare Worker serves the site chat and the WhatsApp webhook. It answers only from a fixed fact sheet about the studio, with no prices invented and no bookings confirmed.
3. **Human handoff rules.** The bot answers new contacts only. It stays quiet with saved contacts and anyone I chatted with in the last 6 months. If someone asks for a person, wants to book or pay, or asks something outside the facts, it says I'll reply in the same chat and goes silent for 24 hours. When I write to a client myself, it stays out of that chat for 72 hours.

## Stack

- Cloudflare Workers + KV (conversation memory: last 12 turns, kept 7 days)
- WhatsApp Cloud API (Meta), webhook verified with the X-Hub-Signature-256 signature; 360dialog coexistence supported as a second mode
- Groq API, model openai/gpt-oss-120b, with a facts-only system prompt
- Netlify for the static site
- Node test suite: 21 automated checks for both bot modes (studio and demo)

## Engineering decisions

- **Official API only.** Unofficial WhatsApp Web bridges were ruled out: they break WhatsApp's rules and risk a ban on the business number.
- **Privacy by default.** Message text is never written to logs; only phone numbers are stored for the "stay quiet" list.
- **Abuse limits.** Per-contact rate limit, size caps on input and output, API keys kept in Worker secrets.
- **Language follows the client.** The bot replies in the language of the latest message, whatever the site page language was.
- **One codebase, many businesses.** A preset switch turns the same bot into a demo for a fictional restaurant, salon or boat company, which I use in sales.

## Result / what's live

- retama.eu is live in 4 languages; Ahrefs site audit health score 100 (December 2026).
- The WhatsApp assistant has been connected to the studio's number since late November 2026. [GAP for Tim: confirm it answers live from an outside number]
- [GAP for Tim: number of conversations or leads handled, any client who found the studio this way, a quote or screenshot of a real chat with personal details removed]

## What this shows

Taking a vague business pain ("I miss WhatsApp messages") to a working product: talking to owners, choosing a safe integration path, writing the guardrails, shipping it, and running it on my own business before selling it.

**Links:** https://retama.eu · [GAP: demo video or screenshots in cases/assets/01-retama/]
