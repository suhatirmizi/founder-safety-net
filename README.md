# Founder Safety Net — Truly Passive Income Site

A "set it and forget it" tool that shows entrepreneurs 5 ways to recover their startup investment. **Zero ongoing management required.**

## 💰 How You Make Money (Passively)

When visitors click partner links and sign up, you get paid automatically:

| Partner | Est. Commission | How to Apply |
|---------|-----------------|--------------|
| Stripe Atlas | $100-200/signup | [stripe.com/partners](https://stripe.com/partners) |
| Mercury Bank | $50-100/signup | [mercury.com/partners](https://mercury.com/partners) |
| Firstbase | $50-150/signup | Email: partners@firstbase.io |
| Gusto | $100+/signup | [gusto.com/partners](https://gusto.com/partners) |

## ✅ What Makes This Passive

- **No email list** — Nothing to manage or send
- **No user accounts** — No support tickets  
- **No content updates** — Tax info rarely changes
- **Static hosting** — Free forever on Vercel

---

## 🚀 ONE-TIME SETUP (30 min total)

### Step 1: Deploy to Vercel (5 min)
1. Go to [github.com](https://github.com) → Create new repo → Upload this folder
2. Go to [vercel.com](https://vercel.com) → "Import Project" → Select repo → Deploy
3. Done! Site is live at `yourname.vercel.app`

### Step 2: Get Your Affiliate Links (20 min)
Apply to each program, then edit `src/pages/index.js` line 12-17:

```javascript
const AFFILIATE_LINKS = {
  stripeAtlas: 'https://stripe.com/atlas?ref=YOUR_ID',
  firstbase: 'https://firstbase.io?ref=YOUR_ID',
  mercury: 'https://mercury.com?ref=YOUR_ID',
  gusto: 'https://gusto.com?ref=YOUR_ID',
};
```

### Step 3: Custom Domain (Optional, 5 min)
1. Buy domain at [namecheap.com](https://namecheap.com) (~$10/year)
2. In Vercel dashboard → Settings → Domains → Add your domain
3. Update DNS as instructed

---

## 📈 Expected Revenue

| Monthly Visitors | Affiliate Signups (0.3%) | Monthly Revenue |
|-----------------|-------------------------|-----------------|
| 1,000 | 3 | $300-600 |
| 5,000 | 15 | $1,500-3,000 |
| 10,000 | 30 | $3,000-6,000 |

---

## 🔧 Local Testing (Optional)

```bash
npm install
npm run dev
# Open http://localhost:3000
```

---

**That's it!** After the one-time setup, the site runs forever with zero maintenance. Affiliate commissions deposit automatically.
