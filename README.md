# GATEForge 2027

GATE CS 2027 prep portal: past papers as timed exams, Subjects, Concepts, Formulae and a Time Table.

- `index.html`: the whole app (static page).
- `api/motivation.js`: Daily Motivation photo from Unsplash, one per IST day, CDN-cached until 12:00 AM IST (needs `UNSPLASH_ACCESS_KEY` in Vercel env; the Secret Key is not used).
- `api/ai.js`: Vercel function for Claude calls (needs `ANTHROPIC_API_KEY` in Vercel env).
- Paper JSON files are served from Supabase storage through the rewrite in `vercel.json`.

## Papers update
The PYQ page now lists 2007–2026, links to official PDFs and keys where confirmed, and provides an archive link for older years. Convert to Exam opens the existing PDF importer with year/set prefilled. Download and upload the paper and key; review extraction before saving. Import requires the existing configured AI service. Older archive sessions are not individually indexed; figures in imported text are not automatically reproduced. Existing hosted interactive papers still depend on Supabase. No live deployment or network integration tests were performed. The timer keeps its original deadline on resume.
