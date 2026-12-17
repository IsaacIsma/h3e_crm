# Project memory

## Product intent & audience

- Commercial CRM + affiliate tracking system to promote online courses.
- Three role-based user types: administrators, sales representatives (reps), and ambassadors (affiliates).
- Users communicate in French; UI copy likely French-facing.
- Deployment target: user's own VPS (static build served via Nginx or similar); data stays in Supabase, not self-hosted.

## Brand personality & voice

- Professional B2B tooling, but polished and non-generic (production-quality, "not cookie cutter" per `.bolt/prompt` style guidance).

## Visual design & UX direction

- Stack: Vite + React, Tailwind CSS, lucide-react icons, `@/` path alias (per `.bolt/prompt`).
- Inferred direction: dashboard-style layouts (CRM tables, pipelines, affiliate stats), role-adapted navigation.

## Decisions, constraints & rationale

- Backend is Supabase; connection is pre-configured in the project (no manual setup needed). Keys ship with the downloaded project so it runs as-is on the VPS.
- Never reveal secret values (e.g. `SUPABASE_ANON_KEY`) in chat or memory; direct users to the Supabase dashboard (Project Settings → API Keys) for external use.
- Anon key is browser-public but gated by row-level security; advise sharing only with trusted parties.
- Deployment guidance given: download project zip from Bolt (desktop only) → `scp` to VPS → Node 18+ → `npm install && npm run build` → serve `dist` (Nginx or `npx serve dist`). Data is not in the zip; it lives in Supabase.

## Open questions & assumptions

- Assumed: Supabase handles auth and role-based access (admin/reps/ambassador roles); confirm whether roles live in a profiles table or Supabase auth metadata.
- Unknown: exact course catalog, commission structure for affiliates, and CRM data model (contacts, deals, tracking links).
- Unknown: language of the final UI (French assumed).
- Open: whether the user will set up a domain name / HTTPS (Nginx config) on the VPS; assistance offered but not yet requested.