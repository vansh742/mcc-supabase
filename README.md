# Matoshri Coaching Classes — Khamgaon

A modern, responsive single-page React + Vite website for **Matoshri Coaching Classes**, Shivalay Vihar, Behind Sunny Palace, Khamgaon, Maharashtra 444303.

## Quick Start

```bash
npm install
npm run dev
```

On Windows PowerShell where script execution is restricted, use `npm.cmd`:

```powershell
npm.cmd install
npm.cmd run dev
```

## Production Build

```bash
npm run build
npm run preview
```

## Supabase Backend Setup

The Admission Enquiry Form saves directly to `public.enquiries` in Supabase using `@supabase/supabase-js` and a publishable key.

1. Copy `.env.example` to `.env.local` and set:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
2. Apply [`supabase/schema.sql`](supabase/schema.sql) to configure columns (`board`, `status`), validation checks, index, and least-privilege RLS policies (`INSERT` only for `anon`/`authenticated`; enquiries stay private and viewable in the Supabase Table Editor).

## Customizing Content

All editable content is centralized in [`src/data/siteContent.js`](src/data/siteContent.js):
- **Phone number, WhatsApp link & timings** (`INSTITUTE_INFO`)
- **Quick stats strip** (`HERO_STATS`)
- **Courses & subject details** (`COURSES`)
- **Why Choose Us features** (`WHY_CHOOSE_US`)
- **Toppers & parent testimonials** (`TOPPERS`)

The hero image is stored at `public/hero-student.jpg` and can be swapped with any portrait photograph.
