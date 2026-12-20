# Abbey's Delights

Mobile-first online shop for a home bakery in Gqeberha: menu, cart, and Paystack checkout (set-price items paid in full, custom cakes paid as a deposit with an automatic balance request).

## Stack

React + Vite + Tailwind CSS v4, hosted on Cloudflare Pages (+ Pages Functions), Supabase Postgres, Paystack, Resend.

## Run locally

```sh
npm install
npm run dev     # http://localhost:5173
npm run build   # production build into dist/
npm run lint
```

Build and test at 375px wide first (Chrome DevTools, Cmd+Shift+M, iPhone SE).

## Build plan

1. Setup: repo, React + Vite + Tailwind, first deploy to Cloudflare Pages ← current
2. Mobile MVP: category chips, product cards, cart with cake options
3. Database, checkout and Paystack webhook
4. Admin page and balance requests
5. Load all 23 products and photos
6. Desktop layout (md: 768 / lg: 1024)
7. Testing and launch

## Secrets

Never commit keys. Local Functions secrets go in `.dev.vars`, Vite public vars in `.env.local` (both git-ignored); production values go in Cloudflare Pages settings.
