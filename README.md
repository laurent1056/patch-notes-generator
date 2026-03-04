# Patch Notes → Player Changelog Generator
### Live Service Toolkit — App 3 of 5

Converts raw developer patch notes into a player-friendly community post and a ready-to-post Twitter/X thread. Supports trading card/collectible games, mobile, PC/console live service, and SaaS products.

Built to replicate live service communication workflows from Topps Digital (MLB BUNT, NFL BUNT) where the product scaled from $0 to $30M in revenue.

**Powered by:** Claude (Anthropic) · Deployed on Vercel

---

## Deploy in 5 Steps

### 1. Create a Vercel account
Go to [vercel.com](https://vercel.com) — free, no credit card needed.

### 2. Push to GitHub
```bash
cd patch-notes-generator
git init
git add .
git commit -m "Initial commit"
gh repo create patch-notes-generator --public --push
```

### 3. Import to Vercel
- [vercel.com/new](https://vercel.com/new) → Import your repo → Deploy

### 4. Add your API key
- Vercel dashboard → project → **Settings → Environment Variables**
- **Name:** `ANTHROPIC_API_KEY` · **Value:** `sk-ant-api03-...`

### 5. Redeploy
- Deployments tab → latest → Redeploy
- Live at `https://patch-notes-generator.vercel.app`

---

## Project Structure
```
patch-notes-generator/
├── api/
│   └── generate.js
├── public/
│   └── index.html
├── vercel.json
└── README.md
```

## Local Dev
```bash
npm i -g vercel && vercel dev
```
