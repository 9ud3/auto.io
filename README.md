# HalalMM Escrow Frontend

React + Vite frontend for a crypto middleman / escrow platform with:

- Landing page
- Register page
- Login page
- Protected dashboard
- Supabase-ready authentication wiring
- Vercel-friendly deployment setup

## Local setup

1. Install dependencies:

```bash
npm install
```

2. Copy `.env.example` to `.env` and add your Supabase credentials:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

3. Start the dev server:

```bash
npm run dev
```

## Supabase backend notes

The current app includes email/password auth wiring through Supabase. To turn this into a working escrow backend, add:

- An `escrows` table
- A `transactions` or `release_events` table
- Storage buckets for dispute evidence
- Row Level Security policies for buyers, sellers, and admins

Suggested `escrows` columns:

- `id`
- `title`
- `buyer_id`
- `seller_id`
- `amount`
- `currency`
- `chain`
- `wallet_address`
- `status`
- `release_condition`
- `created_at`

## Deployment

### Vercel

1. Import the project into Vercel.
2. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as environment variables.
3. Deploy.

### Cloudflare DNS

1. Add your custom domain in Vercel.
2. In Cloudflare DNS, point the domain records to the values Vercel gives you.
3. Keep the proxy setting aligned with Vercel's instructions for that record type.
