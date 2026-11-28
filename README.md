# Pluggist

EV charging station directory for drivers, with station search, trip planning, a "find charging near me" button, and ChargePal, an AI assistant for the 15 to 45 minutes spent charging.

**Status:** prototype. Last updated September 2025. Station data in the app is demo data for the Cleveland area. Not a live business.

**Demo:** repo homepage is https://pluggist.vercel.app (Vercel).

## What's in it

- **Station search and map** with MapLibre GL and browser geolocation
- **Trip planner** for Midwest routes
- **ChargePal**, a chat assistant on the charging page that offers local deals, area info, and charging tips
- **For business** pages for local partners who want to reach drivers while they charge
- **Subscription** page wired to Stripe (not live)
- **Suggest an installation**, blog, FAQ, resources, and an admin area
- **Peer-to-peer emergency charging** concept component (car-to-car charging)
- **MCP server** in `mcp-server/` and a Claude Desktop bundle (`pluggist-unified-v0.1.0.mcpb`)

## Stack

| Layer | Technology |
|---|---|
| App | Next.js 15 (App Router), React 19, TypeScript |
| UI | Tailwind CSS, Radix UI components, lucide icons, recharts |
| Maps | MapLibre GL |
| Data and auth | Supabase (`@supabase/ssr`, `@supabase/supabase-js`), NextAuth |
| Payments | Stripe (not live) |
| Hosting | Vercel |
| AI tooling | MCP server (Node) |

## Run locally

Node 18 or later.

```bash
npm install
cp .env.example .env.local   # fill in Supabase and the other keys it lists
npm run dev                  # http://localhost:3000
```

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

Setup helpers in the repo root: `setup.sh`, `supabase-setup.sh` (database), `setup-admin.sh` (admin user), `set-env-vars.sh`, and `deploy.sh`. Database schema lives in `supabase/migrations/` and `migrations/`.

## Layout

```
src/app/            Next.js routes: search, station, trip-planner, charging (ChargePal),
                    for-business, subscription, suggest-installation, blog, faq,
                    resources, about, admin, api
src/components/     React components
lib/                shared utilities
supabase/           migrations, edge functions, admin setup SQL
mcp-server/         MCP server (index.js)
public/             static assets
docs/               project notes
```

## License

Proprietary. See `LICENSE`.

Built by Brian Perkins.
