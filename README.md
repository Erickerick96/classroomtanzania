# Classroom Tanzania

A learning app for Tanzanian students (Standard 1 through university), covering NECTA and ZEC syllabi, past papers, mock exams, and cross-student progress analytics.

**Start here:** [`docs/technical-documentation.md`](docs/technical-documentation.md) — full architecture, how the code is built, and what to know before making changes.

## Quick facts

- **Frontend:** `index.html` is the entire app (React via CDN, precompiled, no build step). See the technical doc, Section 3, before editing.
- **Backend:** Supabase (Postgres + Auth + Storage). Schema lives in `database/schema.sql`.
- **Hosting:** currently deployed on Hostinger (Apache) — `.htaccess` matters there, `_headers` does not (that's Netlify syntax, kept for reference only).

## Deploying the frontend

Upload everything in the repo root **except** the `database/` and `docs/` folders to your web host's public directory:
`index.html`, `manifest.json`, `sw.js`, `_headers`, `.htaccess`, the icon PNGs, and the PDFs.

## Setting up the backend

On a fresh Supabase project, run `database/schema.sql` once in the SQL Editor. That's the complete, current, correctly-ordered schema — it supersedes everything in `database/migrations_history/`, which is kept only as a historical record of how the live project actually got here incrementally.

You'll also need to:
1. Deploy `database/delete-account-edge-function.ts` as a Supabase Edge Function named `delete-account`
2. Create a `avatars` Storage bucket (handled by `schema.sql`, just confirm it exists after running it)
3. Connect a real SMTP provider in Supabase's Auth settings — the default mailer is capped at 2 emails/hour and won't survive real signups

## Known gaps

See Section 9 of the technical doc for the honest list of what's not built yet.
