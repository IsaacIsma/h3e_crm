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
- Established UX pattern: destructive actions appear as small icon buttons (Trash2) — top-right on cards or right on table rows — always followed by a confirmation modal before executing. Edit actions use a Pencil icon next to the delete icon, opening a modal form (often reusing the existing creation form in edit mode).
- Formations: cards with pencil + trash top-right (admin-only); edit modal covers name, description, duration, price, status.
- Ambassadors page: card list with pencil + trash top-right of each card (admin-only).
- Leads view: table grouped by formation; each prospect row has pencil + trash on the right.
- Period filter ("Cette semaine") is a dropdown with three options: Cette semaine (last 7 days), Ce mois, Tout afficher; lives only in views where filtering is wired (Prospects, Pipeline, Relances) — removed elsewhere since ambassador list is cumulative stats.
- "Copier le lien d'inscription" button: dropdown to pick a formation (or "Toutes les formations"), then click an ambassador to copy their link; green check confirms copy for 2 seconds.
- Public signup page: formation field is a dropdown of active formations; link params pre-select the formation and ambassador code.

## Decisions, constraints & rationale

- Backend is Supabase (pre-configured, runs as-is). Never reveal secret values in chat or memory; point users to the Supabase dashboard (Project Settings → API Keys) for external use. Anon key is browser-public but gated by RLS.
- Deployment guidance given: download zip from Bolt → `scp` to VPS → Node 18+ → `npm install && npm run build` → serve `dist`. Data stays in Supabase, not in the zip.
- Mutating/admin operations go through Supabase Edge Functions, per the project's existing edge function conventions.
- All destructive/edit actions are admin-only; DB RLS already rejects these operations for reps and ambassadors (UI hides controls, DB enforces).
- Formation deletion: prospects remain in CRM, simply detached from the formation.
- Ambassador deletion: Edge Function deletes both ambassador profile and login account; refused with clear error if tracking links are still attached (user must reassign/remove them first). Leads remain, unassociated.
- Ambassador edit: name, email, phone only; referral code and login account remain unchanged.
- Prospect edit: first name, last name, phone, email, and associated formation.
- Prospect deletion: also removes activity history; ambassador links only unassociated, ambassadors unaffected.
- Period filter state (`period`, `setPeriod`) lives in `App` because prospect filtering happens there; passed as props into `SectionView` rather than kept in sub-views.
- Registration links now encode both ambassador code and selected formation; prospects self-registering via link are auto-attached to the correct formation in the CRM.

## Open questions & assumptions

- Assumed: Supabase handles auth and role-based access; roles likely live in a profiles table (edge functions reference them), confirmed only implicitly.
- Unknown: exact course catalog, commission structure, full CRM data model beyond leads (contacts, deals, tracking links).
- Open: whether the user will set up a domain/HTTPS on the VPS; assistance offered but not yet requested.