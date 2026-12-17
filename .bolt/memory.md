# Project memory

## Product intent & audience

- Commercial CRM + affiliate tracking system to promote online courses.
- Three role-based user types: administrators, sales representatives (reps), and ambassadors (affiliates).
- Users communicate in French; UI copy is French-facing.
- Deployment target: user's own VPS (static build served via Nginx or similar); data lives in Supabase, not self-hosted.

## Brand personality & voice

- Professional B2B tooling, polished and non-generic (production-quality, per style guidance in `.bolt/prompt`).

## Visual design & UX direction

- Stack: Vite + React, Tailwind CSS, lucide-react icons, `@/` path alias (per `.bolt/prompt`).
- Dashboard-style layouts (CRM tables, pipelines, affiliate stats), role-adapted navigation.
- Established UX pattern: destructive actions appear as small icon buttons (Trash2) — on cards (top-right) or table rows — always followed by a confirmation modal before executing.
- Ambassadors page: card list; deletion icon top-right of each card (admin-only).
- Leads view: grouped by formation; delete icon at the right of each prospect table row; confirmation modal warns that the prospect and its activity history are permanently deleted.

## Decisions, constraints & rationale

- Backend is Supabase (pre-configured, runs as-is). Never reveal secret values in chat or memory; point users to the Supabase dashboard (Project Settings → API Keys) for external use. Anon key is browser-public but gated by RLS.
- Deployment guidance given: download zip from Bolt (desktop) → `scp` to VPS → Node 18+ → `npm install && npm run build` → serve `dist` (Nginx or `npx serve dist`). Data stays in Supabase, not in the zip.
- Mutating/admin operations go through Supabase Edge Functions, per the project's existing edge function conventions.
- Ambassador deletion (admin-only): Edge Function deletes both the ambassador profile and their login account. Refused with a clear error if tracking links are still attached — user must reassign/remove those first. Leads remain, simply unassociated.
- Prospect/lead deletion (admin-only): follows the same trash-icon + confirmation pattern; deleting a lead also removes its activity history; linked ambassadors are unaffected (only the association is removed). Reps and ambassadors cannot delete leads.
- Destructive-action permissions are enforced as admin-only across features.

## Open questions & assumptions

- Assumed: Supabase handles auth and role-based access; roles likely live in a profiles table (edge functions reference them), confirmed only implicitly.
- Unknown: exact course catalog, commission structure, full CRM data model beyond leads (contacts, deals, tracking links).
- Open: whether the user will set up a domain/HTTPS on the VPS; assistance offered but not yet requested.