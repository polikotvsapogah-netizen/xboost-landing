# Xboost — Easy Boost for X/Twitter

Marketing landing + admin dashboard preview for an X/Twitter boosting service driven by a Telegram bot.

## What's inside

Single self-contained `index.html` (no build step, no npm, no React) with:

- Dark / light theme toggle (persisted)
- 4-language switcher: RU / EN / 中 / ES (persisted)
- Hero with kinetic typography + animated dot field reactive to cursor
- Horizontal infinite marquee with live stats
- Service cards (followers / likes / retweets / views)
- **Live admin dashboard preview**:
  - 3 stat tiles with slot-machine digit-flip counters
  - Recent links submitted by clients (mock data, refreshes every 6 s)
  - Recent balance top-ups (mock data, refreshes every 6 s)
  - "Ago" column ticks every second
- 3-step "How it works"
- Pricing (3 tiers)
- Final CTA + footer

## Animations (vanilla CSS + JS)

1. Kinetic hero typography (per-character mask reveal, staggered)
2. Horizontal infinite marquee
3. Slot-machine digit flip on counters
4. Scroll-linked hero shrink
5. Magnetic CTA buttons (cursor pull)
6. Canvas dot field reactive to cursor
7. Section-entry stagger via IntersectionObserver
8. Card float + 3D tilt on hover
9. Animated wordmark (logo letters fade-in)
10. Live "ago" counter (per-second tick)

All animations respect `prefers-reduced-motion`.

## Stack

- Pure HTML + CSS + vanilla JavaScript
- Geist + Geist Mono via Google Fonts
- No build step — open `index.html` directly in a browser, or host static

## Deploy

Drop `index.html` on any static host. GitHub Pages, Vercel, Netlify, Cloudflare Pages — all work without configuration.

## Roadmap

- [ ] Hook dashboard tables to live Telegram-bot API
- [ ] Real auth for admin view
- [ ] Stripe / Telegram Stars / USDT payment integration
- [ ] Telegram bot itself
