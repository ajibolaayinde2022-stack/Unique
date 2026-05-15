# Uworld — Autonomous Revenue Platform

A full-stack frontend for the Uworld platform combining:
- Price tracker with deal alerts
- AI content generation
- Newsletter management (Free + Pro tiers)
- Digital product store

## Tech stack
- React 18 + Vite
- CSS custom properties (dark theme)
- Google Fonts: Syne + DM Sans

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Deploy to Vercel (free live link in 2 minutes)

1. Push this folder to a GitHub repo
2. Go to https://vercel.com → New Project → Import your repo
3. Vercel auto-detects Vite — click Deploy
4. Your live URL: https://uworld.vercel.app (or similar)

## Deploy to Netlify

```bash
npm run build
# Drag the `dist/` folder to https://app.netlify.com/drop
```

## Next steps (backend)
- Price scraper: Puppeteer / Playwright scraping Jumia, Konga, Slot
- AI articles: OpenAI or Claude API
- Newsletter: Resend or Mailchimp API
- Payments: Paystack (Nigeria) or Stripe
- Database: Supabase (free tier)
