# AfriEarners 🌍 — Automated Money Blog

> Real ways Africans earn dollars online. Fully automated content engine.

## What This Is

A Next.js blog that generates up to 3 articles per run using the Groq API, with scheduled runs up to three times daily. Designed to rank on Google and earn money through AdSense for the "make money online Africa" niche.

**Tech:** Next.js 15 · Vercel · Groq API · GitHub Actions

---

## 🚀 Setup in 30 Minutes

### Step 1 — Clone and install
```bash
git clone https://github.com/YOUR_USERNAME/afriearners.git
cd afriearners
npm install
```

### Step 2 — Configure Groq

Create a Groq API key for article generation.

Store it as `GROQ_API_KEY` in your local `.env.local` file for local generation. For scheduled generation, add it as a GitHub Actions repository secret named `GROQ_API_KEY`.

The article generator uses curated fallback image URLs and does not require an Unsplash API key.

### Step 3 — Set up environment variables
```bash
cp .env.example .env.local
# Edit .env.local and add your keys
```

### Step 4 — Generate your first articles
```bash
node scripts/generate-articles.js
```

This generates up to 3 articles in the `/posts` folder per run.

### Step 5 — Test locally
```bash
npm run dev
# Open http://localhost:3000
```

### Step 6 — Deploy to Vercel
```bash
# Push to GitHub
git add .
git commit -m "Initial deploy"
git push origin main

# Connect repo to Vercel at vercel.com
# Add environment variables in Vercel dashboard:
# GROQ_API_KEY, NEXT_PUBLIC_SITE_URL
```

---

## 🤖 Setting Up Automation (GitHub Actions)

The workflow runs three times per day using GitHub Actions.

### Required repository secret

Add `GROQ_API_KEY` under Settings → Secrets and variables → Actions.

The workflow generates up to 3 articles per run, or up to 9 articles per day if all scheduled runs succeed.

### Schedule

- 06:00 Kigali time
- 12:00 Kigali time
- 18:00 Kigali time

The workflow commits generated articles to the `posts/` directory. Vercel can deploy from GitHub integration, or an optional `VERCEL_DEPLOY_HOOK` repository secret can trigger a deployment explicitly.

## 💰 Adding Google AdSense

1. Apply at https://adsense.google.com
2. Add your site URL
3. Wait for approval (1–14 days)
4. Replace the `<div className="ad-slot">` placeholders in:
   - `src/app/page.js`
   - `src/app/blog/page.js`
   - `src/app/blog/[slug]/page.js`

With your actual AdSense code like:
```html
<ins class="adsbygoogle"
  style="display:block"
  data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
  data-ad-slot="XXXXXXXXXX"
  data-ad-format="auto"
  data-full-width-responsive="true">
</ins>
```

---

## 📁 Project Structure

```
afriearners/
├── posts/                    ← Articles (auto-generated here)
├── scripts/
│   └── generate-articles.js  ← The automation engine
├── src/
│   ├── app/
│   │   ├── page.js           ← Homepage
│   │   ├── blog/page.js      ← Blog listing
│   │   └── blog/[slug]/      ← Individual articles
│   ├── components/
│   │   ├── Navbar.js
│   │   └── GSAPInit.js       ← GSAP animations
│   └── lib/
│       └── posts.js          ← Post reading utilities
├── .github/workflows/
│   └── generate-articles.yml ← Cron automation
├── .env.example              ← Copy to .env.local
└── next-sitemap.config.js    ← Auto sitemap for SEO
```

---

## 📊 Expected Results

| Month | Articles | Traffic | Earnings |
|-------|----------|---------|----------|
| 1–2   | 500–1000 | 0–500/mo | $0 |
| 3–4   | 1500+    | 500–2K/mo | $5–$50 |
| 5–6   | 3000+    | 2K–10K/mo | $50–$300 |
| 7–12  | 6000+    | 10K–50K/mo | $300–$2000 |

---

## 💡 Tips for Faster Growth

1. **Share every article** in Facebook groups, WhatsApp groups, and Twitter
2. **Submit sitemap** to Google Search Console immediately after launch
3. **Post your personal story** — "How I built this blog from Rwanda" gets massive engagement
4. **Add more topics** to the `TOPIC_BANK` in `scripts/generate-articles.js`
5. **Review articles weekly** — occasionally edit the best ones to add personal insights

---

Built with ❤️ in Rwanda 🇷🇼 — Let's make Africa earn!
