# Nudge

**A social accountability app.** Keep your to-dos and timetable in one place, share progress with friends, nudge them when they fall behind, and keep a daily streak going.

**Live demo:** https://nudge-umber-eight.vercel.app

## Features

- **To-dos and timetable:** personal tasks and a weekly schedule.
- **Friends:** send and accept friend requests, view a friend's board of shared to-dos, and send them reminders ("nudges").
- **Groups:** shared group tasks, with completion tracking and postponements.
- **Streaks and points:** finishing tasks earns points, and activity on consecutive days builds a streak. Both are updated on the server through `/api/streak`.
- **Notifications and feed:** reminders from friends and recent activity.
- **Auth:** sign up, log in, and forgot/reset password with Supabase Auth.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui |
| Backend | Supabase (Postgres, Auth), Next.js route handlers, middleware session refresh |
| Security | Postgres **Row Level Security** on every table, so users see only their own data and what friends or group members share |
| Hosting | Vercel |

The database schema and RLS policies are in [`supabase/schema.sql`](supabase/schema.sql).

## Run locally

1. Create a Supabase project and run `supabase/schema.sql` in its SQL editor.
2. Add a `.env.local` file:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your-project-url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```
3. Install and start:
   ```bash
   npm install
   npm run dev
   ```
4. Open http://localhost:3000.
