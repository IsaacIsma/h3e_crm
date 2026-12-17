# Project memory

## Product intent & audience

- Commercial CRM + affiliate tracking system to promote online courses.
- Three role-based user types: administrators, sales representatives (reps), and ambassadors (affiliates).
- Users communicate in French; UI copy likely French-facing.

## Brand personality & voice

- Professional B2B tooling, but polished and non-generic (production-quality, "not cookie cutter" per `.bolt/prompt` style guidance).

## Visual design & UX direction

- Stack: Vite + React, Tailwind CSS, lucide-react icons, `@/` path alias (per `.bolt/prompt`).
- Inferred direction: dashboard-style layouts (CRM tables, pipelines, affiliate stats), role-adapted navigation.

## Decisions, constraints & rationale

- Backend is Supabase; connection is pre-configured in the project (no manual setup needed).
- `SUPABASE_ANON_KEY` is a secret: never reveal its value in chat. Direct users to Supabase dashboard (Project Settings → API Keys) for external use.
- Treat config/env files as sensitive; omit actual keys, tokens, or credentials from this memory and responses.
- Anon key is browser-public but gated by Supabase row-level security policies; advise sharing only with trusted parties.

## Open questions & assumptions

- Assumed: Supabase handles auth and role-based access (admin/reps/ambassador roles); confirm whether roles live in a profiles table or Supabase auth metadata.
- Unknown: exact course catalog, commission structure for affiliates, and CRM data model (contacts, deals, tracking links).
- Unknown: language of the final UI (French assumed).