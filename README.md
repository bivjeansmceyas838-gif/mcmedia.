# McMedia starter

A mobile-friendly React + Vite starter for McMedia. It includes:
- Email/password registration and login through Supabase Auth
- Sign out
- Text post creation and feed loading from Supabase
- A responsive mobile-first layout
- SQL schema with Row Level Security policies

## You need
- A Supabase account and project: https://supabase.com/
- A browser-based coding environment or a computer with Node.js
- A modern browser

## Setup
1. Create a Supabase project.
2. Open the Supabase SQL Editor and run `supabase/schema.sql`.
3. In Supabase project settings, copy the Project URL and the public publishable key (or legacy anon key).
4. Copy `.env.example` to `.env` and fill in those two values:
   ```
   VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_PUBLISHABLE_OR_ANON_KEY
   ```
5. Install dependencies and run:
   ```
   npm install
   npm run dev
   ```
6. Build for deployment:
   ```
   npm run build
   ```

## Mobile-phone workflow
You can manage the project from an Android browser using a browser-based development environment such as StackBlitz or another service that supports importing a GitHub repository and running Vite. Create a GitHub repository, upload these project files, then open that repository in your chosen online IDE.

## Important security notes
- Never expose the Supabase service-role key in frontend code or `.env` variables prefixed with `VITE_`.
- Keep Row Level Security enabled.
- This is a foundation, not a complete Facebook replacement. It does not yet include image/video uploads, likes, comments, messaging, friend requests, groups, shops, charity payments, or a wallet.
- Do not process real donations or wallet balances until payment provider onboarding, server-side verification, fraud controls, and applicable legal/compliance requirements are implemented.
