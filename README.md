# Hayah · حياة

A bilingual (Arabic and English) web system for an Obstetrics & Gynecology department, with a public site for patients and private dashboards for patients, nurses, doctors and the admin.

**Live demo:** https://hayah-beige.vercel.app

## Features

**Public site**
- Services with prices, contact page and awareness library with search and categories
- Arabic (right-to-left) and English, light and dark themes
- Patient sign-up with a one-time guided tour

**Booking and billing**
- Self-booking in 30-minute slots over a 14-day window (Cairo time)
- Cancellation with a reason, which frees the slot
- Medical insurance discounts applied to bookings and bills

**Dashboards**
- Role-based access for admin, doctor, nurse and patient
- Admin creates staff accounts and manages the clinic
- Doctors manage their weekly schedule and see only their own patients
- Private uploads for scans, lab results and reports

## Tech stack

React 19, TanStack Start, TypeScript, Tailwind CSS 4, shadcn/ui, Recharts, Supabase (PostgreSQL, Auth, Row Level Security, Storage), Vitest.

## Security

Access rules are enforced in the database with Row Level Security, not only in the interface.

## Run locally

1. Create a [Supabase](https://supabase.com) project.
2. In its SQL editor, run the files in `drizzle/migrations/` in number order.
3. Copy `.env.example` to `.env` and fill in your values. Keep `SUPABASE_SERVICE_ROLE_KEY` secret.
4. Install and start:
   ```bash
   npm install
   npm run dev
   ```

The first account that registers becomes the admin, so create yours before sharing the link.

| Command | What it does |
|---|---|
| `npm test` | Run the tests |
| `npm run typecheck` | Check types |
| `npm run build` | Production build |

The database design is in [`docs/ERD.md`](docs/ERD.md).

## Team

Ashraqat · Mohamed Hossam · Youssef Nabeel (backend)

> Educational project. Medical content is for awareness and is not medical advice.
