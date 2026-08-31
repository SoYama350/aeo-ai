<div align="center">

# AEO.ai

**Score your content for AI-search citation readiness — and get actionable fixes.**

An "Answer Engine Optimization" SaaS that analyzes content against how AI answer
engines (ChatGPT, Perplexity, Google AI Overviews) parse and cite it, returns an AEO
score, and recommends improvements.

🌐 **Live demo:** https://my-business-opencode.vercel.app

</div>

---

## 📸 Screenshot

| |
|---|
| **Landing hero** — URL analyzer + "See Demo" + pricing/feature sections (captured from the production build, no env vars needed for this page) |
| <img src="docs/screenshots/landing-hero.png" width="760" alt="AEO.ai landing — URL analyzer hero"> |

*Dashboard/history need Supabase + OpenRouter env vars — those screenshots will be added once deployed.*

## ✨ Features

- **AEO scoring** — content is scored 0–100 with sub-metrics: citation readiness, question coverage, and structural quality.
- **AI-powered analysis** — uses OpenRouter (GPT-4o-mini) with structured JSON output to produce scores + recommendations.
- **Freemium usage limits** — free tier (5 analyses/day) vs Pro/Enterprise (100/day), with automatic daily reset.
- **Subscriptions & payments** — Lemon Squeezy checkout + webhooks for Pro upgrades.
- **Auth** — GitHub OAuth via NextAuth, with session-based route protection.
- **History** — past analyses are saved per user and viewable on a history page.
- **Data export** — export your analyses.

## 🎯 Why I built it

Most SEO tooling still optimizes for *search engines* — crawl charts, keyword stuffing, backlinks. But the way people actually discover content is shifting to **AI answer engines** (ChatGPT, Perplexity, Google AI Overviews): users don't click ten blue links; they ask a question and expect *one cited answer*. If your page can't be parsed, quoted, and cited cleanly, you're invisible to the fastest-growing discovery channel.

AEO.ai answers: *"Would an AI engine cite this page?"* — and if not, *what exactly to fix*. It's for content teams who want a concrete score, not vibes.

. I built it because I kept reading articles about "Answer Engine Optimization" *in theory* — and nobody had shipped a tool that scored and prescriptively fixed it.

.


## ⚖️ Key decisions & tradeoffs

**1. OpenRouter vs. OpenAI SDK**
- **Chose**: OpenRouter with GPT-4o-mini + JSON mode**
- **Why**: one abstraction key unlocks dozens of models — honestly, cheaper to experiment with model choice (Pro/Enterprise tiers get a stronger model via a single config change,no code fork) and GBP/USD billing keeps costs predictable for a freemium SaaS

- **Tradeoff accepted**: an extra network hop, and vendor-sdk differences leak slightly (function-call shapes vary by provider... mitigated by a thin `analyze` boundary)

**2. Structured JSON output vs. free-form LLM prose**
- **Chose**: JSON mode with zod-style validated response shape on the `analyze` route**
- **Why**: the LLM's output feeds a table of scores + recommendations — free-form prose would need a parser*that itself lies*. JSON mode makes the data contract explicit and testable)
- **Tradeoff accepted**: models that support JSON mode are slightly constrained — fine for a scoring use-case,where determinism matters more than creativity



**3. Supabase + RLS vs. rolling auth/DB by hand**
- **Chose**: Supabase PostgreSQL with RLS files shipped in repo (`supabase-schema.sql`, `rls-policies.sql`)**
- **Why**: MVPhas zero servers to patch;its RLS is meaningful security,not decoration(profiles/analyses scoped to the owning user by policy)
- **Tradeoff accepted**: vendor coupling + migration discipline;worth it at this scale



**4. GitHub OAuth (NextAuth v5) vs. email/password**
- **Chose**: social login only, session-based protection via middleware on protected paths (/dashboard, /history, /upgrade)**
- **Why**: fastest to real auth with zero password-reset flows to build/harden;jobsite-style trust for a SaaS
- **Tradeoff accepted**: no anonymous browsing of dashboards;users who avoid GitHub can't sign up—— acceptable for the target dev/content audience





## 💥 What failed / what I'd do differently**

- **Mock-mode confusion**: early on, unexplored supabase calls silently returned a stub client (see `src/lib/supabase.ts`)—— great for demoing, but **dangerous if you mistake it for real persistence**. I'd make mock mode print a loud console warning so visitors don't file "why is my data gone" bug reports
- **Rate-limit drift**: paid-tier limits were tuned manually;I'd wire them to the subscription record so overrides happen without redeploys
- **No e2e tests yet**: the analyze route has unit-ish coverage in spirit,but I'd add Playwright against the demo deployment(login → analyze → see score card) next—— credibility for a paid product
- **Vercel demo URL without guaranteed uptime**: the live demo is on a free Vercel project;I'd move it behind a paid alias before sharing it widely—— free URLs sleep degrade trust




## 🤖 How I used AI here

- **AI generated**: boilerplate route scaffolding,auth wiring, database schema skeleton, and UI primitives from shadcn — structural big-surface-area work

- **Human-owned**: the AEO scoring rubric itself (what "citation readiness" means, how sub-metrics weigh into the score)\*—— the product's core judgment**, not delegated to AI;;the RLS policy correctness;and every decision in the tradeoffs section above
- **The tell**: unstructured JSON mode was AI's first suggestion for parsing LLM output—— I pushed back and made the data contract explicit,because a paid customer's score table doesn't deserve a flaky parser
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
