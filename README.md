# Fit Journey — 60 Day Transformation

A responsive React + Vite fitness tracker with Supabase authentication, private progress-photo storage, persistent measurements/checklists, workout and vegetarian diet plans, reminders, CSV export, dark/light mode and optional AI-assisted progress observations.

## 1. Run locally

Requirements: Node.js 18+.

```bash
npm install
cp .env.example .env
npm run dev
```

Open the local URL printed by Vite. Without Supabase credentials the UI runs in local demo mode; records are saved in this browser's local storage. Local demo mode is not secure cloud storage and photos are not synced.

## 2. Create Supabase backend

1. Create a project at https://supabase.com/dashboard.
2. Open Project Settings → API and copy Project URL and anon/public key.
3. Put them in `.env` as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
4. In Supabase SQL Editor, run all SQL from `supabase/schema.sql`.
5. In Authentication → Providers, enable Email. Configure email confirmation and redirect URLs for localhost and your deployed domain.
6. Restart Vite after editing `.env`.

The SQL creates tables, enables Row Level Security, and creates a **private** `progress-private` bucket. Every uploaded object must be inside the authenticated user's UUID folder. Never expose the Supabase service-role key in frontend code.

## 3. Optional AI observations

The progress coach uses an Edge Function. It currently analyzes recorded measurements and notes, not visual body-fat or medical characteristics.

Install Supabase CLI, link your project, then run:

```bash
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase functions deploy progress-insights
supabase secrets set OPENAI_API_KEY=YOUR_OPENAI_API_KEY
```

The function validates the user's JWT, reads only that user's measurement history, and calls the AI provider from the server. The OpenAI key stays in Supabase secrets, never in the browser. If the key is not configured, it returns general rule-based guidance.

For actual photo-based AI comparisons, build a separately consented workflow that creates a short-lived signed URL server-side and sends only the selected photo to the analysis provider. This starter intentionally does **not** send private photos to an AI provider automatically.

## 4. Deploy

You can deploy the Vite project to Vercel, Netlify or Cloudflare Pages:
- Build command: `npm run build`
- Output directory: `dist`
- Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as deployment environment variables.
- Add the deployed site URL to Supabase Authentication → URL Configuration → Site URL / Redirect URLs.
- Deploy the Edge Function separately using Supabase CLI.

## Privacy and security notes

- The storage bucket is private. Do not change it to public.
- RLS policies restrict database rows to `auth.uid()`.
- Storage policies restrict objects to a folder named with the owner's auth UUID.
- The frontend uses only the anon/public key. Never put a service-role key in `.env` with a `VITE_` prefix.
- Browser local storage is only a convenience for guest demo mode; it is not encrypted and is not private from other people using the same device/browser profile.
- Signed-in photo uploads are stored in private Supabase Storage. This app does not currently display remote photo thumbnails; it stores photo metadata and can be extended with short-lived signed URLs for owner-only viewing.
- Use a strong password, enable email confirmation, and configure production redirect URLs.
- Progress photos are sensitive personal data. Delete them when no longer needed. Do not upload photos of other people without consent.

## Included plan

The included weekly split is repeated through the 60-day program:
- Mon chest/triceps
- Tue back/biceps
- Wed legs/core
- Thu recovery/cardio
- Fri shoulders/chest
- Sat full body/core
- Sun rest

Diet plan is vegetarian and egg-free, with approximate protein values. Adjust portions and protein to your needs and food labels. The sample target is 100–120 g/day; whey is optional.
