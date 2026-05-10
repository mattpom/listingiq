# 🔍 ListingIQ
### Etsy SEO Intelligence · Rank Higher · Sell More

> AI-powered titles, tags, and descriptions built for Etsy's search algorithm. Stop guessing. Start ranking.

---

## What It Is
ListingIQ is a single-file PWA that generates complete Etsy SEO packages — optimized title, 13 keyword tags, full product description, and an SEO score report — using AI in seconds.

**Monetization:** Freemium — 3 free analyses/month. Pro = $7.99/month via Stripe (unlimited, history, bulk, CSV export).

---

## Files
| File | Purpose |
|------|---------|
| `listingiq.html` | The entire app — single HTML file, Vercel-ready |

> Note: ListingIQ calls the Anthropic API directly from the browser. For production, proxy through a Cloudflare Worker (see BrokeBites worker as template) to hide your API key.

---

## What It Generates
- **SEO Title** — Up to 140 characters, keyword-optimized for Etsy search
- **13 Tags** — Click-to-copy individual tags or copy all at once
- **Full Description** — 150-250 words, benefits-first, ready to paste
- **Score Report** — Overall, Title Strength, Keyword Density, Buyer Appeal, Opportunity scores
- **SEO Insights** — 3 actionable improvement suggestions

---

## Deploy in 2 Steps

### Step 1 — Add Your API Key (dev/testing only)
In `listingiq.html`, find the `callClaude` function. For production, proxy through Cloudflare Worker.

### Step 2 — Deploy to Vercel
1. Go to [vercel.com](https://vercel.com) → New Project
2. Upload `listingiq.html`
3. Deploy — live at `listingiq.vercel.app` or your custom domain

---

## Add Stripe
In `listingiq.html`, find `handleCheckout()` and replace:
```js
window.open('https://buy.stripe.com/your-listingiq-link', '_blank');
```
With your Stripe payment link.

---

## Categories Supported
Digital Downloads · Printables · Jewelry · Home Decor · Clothing · Art & Prints · Planners · Gifts · Stickers · Handmade

---

## Revenue Model
| Tier | Price | Limit |
|------|-------|-------|
| Free | $0 | 3 analyses/month |
| Pro | $7.99/month | Unlimited + all features |

---

## Tech Stack
- Vanilla HTML/CSS/JS — zero dependencies
- Anthropic Claude API (claude-sonnet-4)
- Vercel (hosting)
- Stripe (payments)
- localStorage for history

---

Built by [BrokeHouseCo](https://brokehouseco.etsy.com) · Part of the Mattpom Digital Ventures portfolio
