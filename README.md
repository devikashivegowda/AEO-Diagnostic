# AEO Diagnostic — AI Search Rank Checker

> Ask GPT-4o & Gemini the same shopper question. See if your product gets recommended — and get a report card on what to fix.

Built for the [Pixii.ai](https://pixii.ai) engineering assessment.

---

## What it does

1. You enter your **product name** + a **shopper query** (e.g. "best magnesium for seniors")
2. All 3 AI models are queried **simultaneously**
3. You get a **report card** showing:
   - Which AIs ranked you and at what position
   - An AEO Score (0–100)
   - Why you're not ranking
   - Specific fixes for your copy & positioning
   - A rewritten positioning statement

---

## APIs used

| API | Purpose |
|---|---|
| OpenAI GPT-4o | Shopper query + ranking |
| Google Gemini 1.5 Flash | Shopper query + ranking |

---

## Deploy in 5 minutes

### 1. Clone & setup

```bash
git clone https://github.com/YOUR_USERNAME/aeo-diagnostic
cd aeo-diagnostic
npm install
```

### 2. Get your API keys

- **OpenAI**: https://platform.openai.com/api-keys
- **Google Gemini**: https://aistudio.google.com/app/apikey

### 3. Add keys to Vercel

Deploy to Vercel first:
```bash
npx vercel
```

Then in your Vercel dashboard → Project → Settings → Environment Variables, add:

```
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=AI...
```

Redeploy after adding keys:
```bash
npx vercel --prod
```

### 4. Local development

Create `.env.local`:
```
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=AI...
```

Run locally:
```bash
npx vercel dev
```

Visit `http://localhost:3000`

---

## Project structure

```
aeo-diagnostic/
├── api/
│   └── diagnose.js     ← Vercel serverless function (3 API calls in parallel)
├── index.html          ← Full frontend (single file)
├── vercel.json         ← Routing config
├── package.json
└── .gitignore          ← .env never committed
```

---

## If I had more time

- Cache results in a database (Supabase/PG) for trend tracking over time
- Shopify integration — auto-pull product title/description
- Weekly automated re-checks with email alerts
- Amazon Rufus integration for actual marketplace AI testing
- Side-by-side copy editor with AI rewrite suggestions inline