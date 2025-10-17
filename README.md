# Clínica VIP — SaaS skeleton (Billing + Stripe module)

This archive contains a minimal Next.js (App Router) project skeleton with:
- Tailwind CSS (dark premium theme styles)
- Prisma schema (Postgres recommended; fallback to SQLite possible)
- Stripe module: checkout endpoint and webhook handler
- Billing page (/dashboard/billing) and BuyPlanButton component

IMPORTANT:
- Replace `.env` values with your LIVE Stripe keys and production DATABASE_URL.
- Configure a Stripe webhook endpoint: https://YOUR_DOMAIN/api/stripe/webhook and copy the signing secret into STRIPE_WEBHOOK_SECRET.
- Run `npm install`, then `npx prisma migrate dev --name init` and `npm run dev`.

