# Learn2UX

Bilingual (Arabic/English) UI/UX learning platform for design learners, with a custom admin dashboard for managing content.

**Live:** https://learn2ux.com/

## My role

I built this platform, including the bilingual frontend, the admin dashboard, and its integration with the backend services.

## Stack

- Next.js (App Router) with React 19 and TypeScript
- Tailwind CSS 4 with shadcn-style components (Radix primitives, class-variance-authority, tailwind-merge)
- Supabase (auth and data) via `@supabase/supabase-js` and `@supabase/ssr`
- Express + MongoDB backend for platform data
- Locale routing with `app/[lang]` and dictionary-based copy for Arabic and English
- React Hook Form with Zod validation, Recharts for dashboard charts, and Sonner toasts

## Key features

- Arabic and English experiences with proper RTL/LTR handling
- Learning content organized for UI/UX students
- Custom admin dashboard for managing the platform
- Supabase-backed authentication and data access
- Dashboard charts and data views with Recharts
- Accessible, component-driven UI built on Radix primitives

## Technical highlights

- Locale-first routing (`app/[lang]`) with dictionary files, so every page renders in Arabic or English with the correct direction.
- Combining Supabase with a separate Express + MongoDB backend, each handling the data it suits best.
- An admin dashboard built as part of the same Next.js app, sharing components with the public site.
- Form flows validated with Zod and React Hook Form across auth and admin screens.

## Local setup

```bash
git clone https://github.com/Emshaty68/Learn2UX.git
cd Learn2UX
npm install
```

Create a local `.env.local` file (placeholders only — never commit real values):

```bash
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
NEXT_PUBLIC_API_BASE_URL=https://your-api.example.com
```

Run the development server, then open http://localhost:3000:

```bash
npm run dev
```

Other scripts from `package.json`:

```bash
npm run build  # production build
npm run start  # start the production server
npm run lint   # run ESLint
```
