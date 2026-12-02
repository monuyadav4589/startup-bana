# Startup Bana (Supabase edition)
React + TypeScript + Tailwind + Supabase (auth, Postgres with RLS, Edge Function for AI).

## Setup
1. Create a project at supabase.com. In **SQL Editor**, run `supabase/schema.sql`.
2. `cp .env.example .env` and fill `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` (Project Settings → API).
3. `npm install && npm run dev`
4. AI backend (key never reaches the browser):
   ```
   npm i -g supabase
   supabase login && supabase link --project-ref YOUR_REF
   supabase secrets set ANTHROPIC_API_KEY=sk-ant-...
   supabase functions deploy ai-deck
   ```
   Optional: `supabase secrets set AI_MODEL=<model id>`.
5. Auth → Providers: Email is on by default; turn off "Confirm email" for faster local testing.

## Security model
Every table has Row Level Security; access requires membership of the workspace (`is_member()`). Only owners can rename/delete a workspace. The AI function reads data with the caller's JWT, so RLS applies there too.

## Notes
- PDF export uses built-in fonts, so ₹ prints as "Rs.".
- `workspace_members` already supports teammates; an invite UI is not built yet.
- Not yet built: documents/storage, tasks, finance, and the other modules.
