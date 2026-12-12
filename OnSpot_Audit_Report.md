# OnSpot Architecture & Pre-Submission Audit Report

This report documents the verified state of the **OnSpot** web application based on direct inspection of the source code, database migrations, configuration files, and build/lint/typecheck runs.

---

## 1. Verified Tech Stack

- **Framework:** Next.js `16.5.1` (App Router, Turbopack, `proxy.ts` session middleware)
- **UI Library:** React `19.3.0` (`react-dom` `19.3.0`)
- **Language:** TypeScript `6.0.3`
- **Database & Auth:** Supabase (`@supabase/supabase-js` `^2.117.3`, `@supabase/ssr` `^0.12.7`)
- **Linting:** ESLint `9.39.5` with `@next/eslint-plugin-next` `^16.4.0` and `eslint-config-next` `^16.4.0`
- **Styling:** Custom CSS design system (`app/globals.css`)

---

## 2. Feature Status Table

| Feature | Status | Implementation & Notes |
| :--- | :--- | :--- |
| **Email Auth (Login / Signup / Logout)** | **Working** | Supabase Auth session + auth state listener in `context/AppContext.tsx` and `components/modals/LoginModal.tsx`, with local fallback when unconfigured. |
| **Jobs Feed & Realtime** | **Working** | Reads `public.jobs` and subscribes to Supabase Realtime in `context/AppContext.tsx`; falls back to `lib/initialData.ts` demo shifts (`JOB-0101`, etc.) when offline/unconfigured. |
| **Post Work Requirement** | **Working** | `POST /api/jobs` (`app/api/jobs/route.ts`) verifies user via `serverClient.auth.getUser()`, validates inputs, and inserts with `dealer_id: user.id`. |
| **Job Applications** | **Working** | `POST /api/applications` (`app/api/applications/route.ts`) verifies user, validates UUID `job_id`, checks open slots, and inserts into `public.applications`. Non-UUID demo shifts apply locally (`"Demo shift – saved locally"`). |
| **Saved Jobs (Bookmarks)** | **Working** | Syncs with `public.saved_jobs` in `context/AppContext.tsx` with `localStorage` fallback. |
| **User Profile** | **Working** | Syncs with `public.profiles` in `context/AppContext.tsx` with `localStorage` fallback. |
| **Notifications** | **Partial** | Managed in React state and `localStorage` (`context/AppContext.tsx`). `public.notifications` exists in `supabase/migrations/initial_schema.sql` but is not yet queried live. |
| **In-App Chat** | **Partial** | Reads, subscribes, and inserts into `public.messages` when authenticated (`components/modals/ChatModal.tsx`), paired with a simulated `(auto-reply demo)` response. |
| **Wallet Balance & Withdraw** | **Demo** | Hardcoded initial state (`₹4,200`) in `components/ProfileDrawer.tsx` (labeled `Demo`); resets only in local UI state. |
| **Payment Checkout** | **Demo** | Simulated `setTimeout` UPI/Card checkout UI in `components/modals/PaymentModal.tsx` (labeled `Demo`). |
| **Camera / Profile Photo** | **Demo** | Uses `navigator.mediaDevices.getUserMedia` or local file upload saved to `localStorage` / `avatarUrl` (`components/modals/CameraModal.tsx`, labeled `Demo`). No Supabase Storage upload. |
| **Worker Location Tracker** | **Demo** | Uses `navigator.geolocation.watchPosition` with simulated checkpoint fallback (`components/modals/LocationTrackerModal.tsx`, labeled `Demo`). |

---

## 3. Security Verification

- **Service Role Key Isolation:** `SUPABASE_SERVICE_ROLE_KEY` is used only in `lib/supabase/server.ts` (`getSupabaseAdminClient()`). It is never imported in any `'use client'` file and has no `NEXT_PUBLIC_` prefix.
- **Row Level Security (RLS):** Enabled (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY`) on all 6 tables in `supabase/migrations/initial_schema.sql`: `profiles`, `jobs`, `applications`, `saved_jobs`, `messages`, and `notifications`.
- **API Route Guards:** Both `app/api/jobs/route.ts` and `app/api/applications/route.ts` verify the authenticated user server-side via `serverClient.auth.getUser()` and validate request payloads before database writes.
- **Session Refresh:** `proxy.ts` refreshes the Supabase SSR session on non-static routes using `@supabase/ssr`.
- **Security Headers:** Configured in `next.config.mjs` (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, `poweredByHeader: false`).
- **Git Secret Hygiene:** `.env.local` is untracked and gitignored; `.gitignore` covers `.env`, `.env.*`, `!.env.example`, `*.tsbuildinfo`, `next-env.d.ts`, `.vercel`, and `*.log`.

---

## 4. Known Issues & Remaining Work

1. **Notifications Persistence:** Wire `AppContext.tsx` notification reads/writes to `public.notifications` instead of `localStorage`-only state.
2. **Media Storage:** Upload profile photos from `CameraModal.tsx` to a Supabase Storage bucket instead of storing Data URLs in `localStorage` / `profiles.avatar_url`.
3. **Real Payments & Wallet Ledger:** Replace the `PaymentModal.tsx` and `ProfileDrawer.tsx` wallet demos with a real payment provider (e.g., Razorpay/Stripe) and database-backed payout records.
4. **Live Chat Without Auto-Reply:** Remove the simulated `(auto-reply demo)` timer in `ChatModal.tsx` once live dealer-to-worker messaging is active in production.
5. **Live GPS Persistence:** Persist or broadcast verified shift check-in coordinates if real-time dealer tracking is required.
