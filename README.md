# Pulse | Community Health Signal Dashboard

Pulse is an exploratory community-health reporting platform that organizes area-level signals into geographic visualizations, trends and plain-language summaries. It is designed to demonstrate how multiple community roles could contribute to public-health situational awareness.

**Demo:** https://pulse-community-platform.lovable.app

## Implemented features

- Area dashboard and map with severity markers, reported signals and trend charts.
- Separate reporting routes for citizens, doctors, laboratories, pharmacies and volunteers; account/role flows and a report-history interface.
- Supabase-backed zone/report storage; server functions for reading zone records and submitting reports with input validation; database triggers and row-level policies in migrations.
- English/Telugu structured zone summaries via a server-side Lovable AI gateway with Zod schema validation, including uncertainty language and precaution suggestions.

## Architecture

| Layer | Technology |
| --- | --- |
| Application | React, TypeScript, TanStack Router/Start, Vite |
| UI and visuals | Tailwind, Radix UI, Recharts, Leaflet |
| Data | Supabase/PostgreSQL, migrations and Drizzle schema |
| AI | AI SDK, Lovable gateway, Zod structured output |

`src/routes/` contains role and area views; `src/lib/pulse-data.functions.ts` handles zone/report operations; `zone-summary.functions.ts` generates structured summaries; `supabase/migrations/` and `drizzle/` track data schema and policies.

## Local development

```sh
git clone https://github.com/RaghuSasidhar/pulse-community-platform.git
cd pulse-community-platform
bun install
bun run dev
```

For connected features, configure your own Supabase development project and apply the repository's migrations. Configure `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, corresponding server variables, and a server-only `LOVABLE_API_KEY` where required. Never commit service credentials. `bun run build` creates the application build.

## Current scope and limitations

Pulse is a prototype, not a certified public-health surveillance or diagnosis system. Area visibility, report aggregation and role flows are demonstrable, but the current public-area read policy is not a guarantee of individual report confidentiality or production-grade role enforcement. Use synthetic data only until privacy, authorization, abuse prevention and clinical/public-health validation are completed. AI-generated summaries are not confirmed outbreak findings.
