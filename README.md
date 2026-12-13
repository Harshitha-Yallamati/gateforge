# GATEForge 2027

GATE CS 2027 prep portal: past papers as timed exams, Subjects, Concepts, Formulae and a Time Table.

- `index.html`: the whole app (static page).
- `api/ai.js`: Vercel function for Claude calls (needs `ANTHROPIC_API_KEY` in Vercel env).
- Paper JSON files are served from Supabase storage through the rewrite in `vercel.json`.

## DSCForge 2027 (at /dsc)

AP DSC SA and PGT prep portal, served from `dsc/index.html` at `/dsc/`. Claude calls go through `api/dsc-ai.js` (same key and daily limits).
