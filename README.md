# NOLLÉ — Vercel + Next.js foundation

This is the first development foundation for the NOLLÉ custom website.

## Stack
- Next.js App Router + TypeScript
- Vercel deployment
- Supabase PostgreSQL, Auth and Storage
- GitHub source control

## Important status
This is a **foundation scaffold**, not a finished store. The public homepage is a visual starting point. Login screens are intentionally non-functional until the security policies and authentication flows are implemented. No real orders, customer data or financial data should be entered yet.

## 1. Create the GitHub repository
Create a private repository named `Nolle-website` and upload the contents of this folder to its root. If the existing repository already contains work you want to preserve, create a branch first and merge carefully; do not overwrite it blindly.

## 2. Run locally
Requires Node.js 20.9 or newer.

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## 3. Create Supabase project
Create a new Supabase project. In Project Settings → API, copy:
- Project URL → `NEXT_PUBLIC_SUPABASE_URL`
- anon/public key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Keep the service-role key server-only. Do not put it in a `NEXT_PUBLIC_` variable or commit it to GitHub.

Apply `supabase/migrations/0001_initial_schema.sql` in the Supabase SQL Editor, or use the Supabase CLI migration workflow.

**Security note:** RLS is enabled on all application tables, but policies are intentionally not yet open to users. The next implementation step must add narrowly scoped role-based policies and secure server actions before any dashboard data can be used.

## 4. Deploy to Vercel
Import the private GitHub repository in Vercel. Add the two public Supabase variables to Development, Preview and Production environments. Deploy the project.

Do not add a custom domain or publish the store publicly until the authentication, RLS policies, order workflow and checkout have been tested.

## 5. Next implementation milestones
1. Supabase role model, secure RLS policies and server-side auth.
2. Product/category administration and image storage.
3. Guest checkout, request references, acceptance and order snapshots.
4. Customer tracking with server-side phone/reference verification and rate limiting.
5. Store Dashboard.
6. Business Dashboard and agency accounting.
7. Website editor, reviews, delivery table and legal pages.
8. Full test pass before launch.

## Financial model
- A customer payment at the agency reduces the customer's outstanding balance and creates an agency receivable.
- An agency settlement reduces the receivable and increases available cash by the net collected amount.
- Agency deductions are recorded as expenses once; do not subtract them twice.
- Direct/Other payments increase available cash immediately.
- Money Taken reduces available cash but is not a business expense.
