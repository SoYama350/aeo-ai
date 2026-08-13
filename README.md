<div align="center">

# AEO.ai

**Score your content for AI-search citation readiness — and get actionable fixes.**

An "Answer Engine Optimization" SaaS that analyzes content against how AI answer
engines (ChatGPT, Perplexity, Google AI Overviews) parse and cite it, returns an AEO
score, and recommends improvements.

🌐 **Live demo:** https://my-business-opencode.vercel.app

</div>

---

## ✨ Features

- **AEO scoring** — content is scored 0–100 with sub-metrics: citation readiness, question coverage, and structural quality.
- **AI-powered analysis** — uses OpenRouter (GPT-4o-mini) with structured JSON output to produce scores + recommendations.
- **Freemium usage limits** — free tier (5 analyses/day) vs Pro/Enterprise (100/day), with automatic daily reset.
- **Subscriptions & payments** — Lemon Squeezy checkout + webhooks for Pro upgrades.
- **Auth** — GitHub OAuth via NextAuth, with session-based route protection.
- **History** — past analyses are saved per user and viewable on a history page.
- **Data export** — export your analyses.

## 🧱 Tech stack

| Layer | Technology |
|------|------------|
| Framework | Next.js (App Router), TypeScript |
| Auth | NextAuth v5 (GitHub provider) |
| Database | Supabase (PostgreSQL) with Row Level Security |
| AI | OpenRouter API (GPT-4o-mini, JSON mode) |
| Payments | Lemon Squeezy (checkout + webhooks) |
| UI | Tailwind CSS, Shadcn UI, Lucide icons |
| Deployment | Vercel |

## 🚀 Getting started

**Prerequisites:** Node.js 18+, a [Supabase](https://supabase.com) project, an [OpenRouter](https://openrouter.ai) API key, a [Lemon Squeezy](https://lemonsqueezy.com) account, and a GitHub OAuth app.

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env.local
#   fill in Supabase, OpenRouter, Lemon Squeezy, and NextAuth/GitHub OAuth vars

# 3. Apply the database schema
#    Run supabase-schema.sql and rls-policies.sql in the Supabase SQL editor
#    (migrations also live under supabase/migrations/)

# 4. Run the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment variables

See [`.env.example`](./.env.example) for the full list: Supabase URL/keys, OpenRouter key, Lemon Squeezy keys/IDs/webhook secret, NextAuth secret, and the public app URL.

> ℹ️ Without env vars configured the app runs in a mock Supabase mode (see `src/lib/supabase.ts`) so the UI is explorable without a backend.

## 🗄️ Database

- `profiles` — user profile + subscription tier + daily usage counters
- `analyses` — saved AEO analyses (scores, recommendations, content snippet)
- Migrations in [`supabase/migrations/`](./supabase/migrations/); standalone SQL in [`supabase-schema.sql`](./supabase-schema.sql) and [`rls-policies.sql`](./rls-policies.sql).
- Row Level Security is enforced via [`rls-policies.sql`](./rls-policies.sql).

## 📜 License

MIT — see [LICENSE](./LICENSE).

<div align="center">
<sub>AEO.ai — Answer Engine Optimization.</sub>
</div>
