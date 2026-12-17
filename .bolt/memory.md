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
- Destructive actions appear as small icon buttons (Trash2) — top-right on cards or right on table rows — always followed by a confirmation modal. Edit uses a Pencil icon next to it, opening a modal form (often reusing the creation form in edit mode).
- Formations: cards with pencil + trash top-right (admin-only); edit modal covers name, description, duration, price, status.
- Ambassadors page: card list with pencil + trash top-right of each card (admin-only).
- Leads view: table grouped by formation; each prospect row has pencil + trash on the right.
- Period filter ("Cette semaine") is a dropdown (Cette semaine / Ce mois / Tout afficher); only in wired views (Prospects, Pipeline, Relances) since ambassador list shows cumulative stats.
- "Copier le lien d'inscription" button: dropdown to pick a formation (or "Toutes les formations"), then click an ambassador to copy their link; green check confirms copy for 2 seconds.
- Public signup page: formation field is a dropdown of active formations; link params pre-select the formation and ambassador code.

## Decisions, constraints & rationale

- Backend is Supabase (pre-configured). Never reveal secret values in chat or memory; point users to the Supabase dashboard (Project Settings → API Keys). Anon key is browser-public but gated by RLS.
- Deployment guidance given: download zip from Bolt → `scp` to VPS → Node 18+ → `npm install && npm run build` → serve `dist`. Data stays in Supabase.
- Mutating/admin operations go through Supabase Edge Functions, per project conventions.
- All destructive/edit actions are admin-only; DB RLS enforces this even when UI hides controls.
- Formation deletion: prospects remain in CRM, detached from the formation.
- Ambassador deletion: Edge Function deletes both ambassador profile and login account; refused with clear error if tracking links are still attached. Leads remain, unassociated.
- Ambassador edit: name, email, phone only; referral code and login account unchanged.
- Prospect edit: first name, last name, phone, email, and associated formation.
- Prospect deletion: also removes activity history; ambassador links only unassociated.
- Period filter state lives in `App` (prospects filtered there) and is passed as props into `SectionView`.
- Registration links encode ambassador code + formation; self-registering prospects are auto-attached to the correct formation.
- **Signup removed from login screen (user request):** login page is now email + password only — no "Créer un compte" link, no full-name field, no signup confirmation message; error message on failure is "Email ou mot de passe incorrect." Accounts are created exclusively by the admin (e.g., via ambassador creation). Users can no longer self-register.

## Open questions & assumptions

- Assumed: Supabase handles auth and role-based access; roles likely live in a profiles table, confirmed only implicitly.
- Unknown: exact course catalog, commission structure, full CRM data model beyond leads.
- Open: whether the user will set up a domain/HTTPS on the VPS; assistance offered but not yet requested.