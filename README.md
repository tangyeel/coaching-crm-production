# CoachFlow CRM

A multi-tenant CRM for coaching institutes with separate portals for a platform owner, institute admins, teachers, parents and students.

**Live app:** https://coaching-crm-production.vercel.app

## The problem

Coaching institutes manage batches, attendance, tests, fees and parent updates in different places. CoachFlow gives each role its own view of the same data: admins run the institute, teachers mark attendance and marks, and parents and students check progress and fees from their own portal.

## Demo

- Live app: https://coaching-crm-production.vercel.app
- Pages include `/admin`, `/dashboard/*`, `/institute/*`, `/parent/*`, `/student/*`, `/enroll`, `/login`

## Tech Stack

- Next.js 14 (App Router), React 18, TypeScript
- Supabase (PostgreSQL)
- JWT and bcrypt for auth, Zod for input validation
- Recharts and Chart.js for charts
- Nodemailer for email
- Meta WhatsApp Cloud API for notifications and webhook
- Razorpay webhook for invoice payments
- Groq SDK for AI-assisted features
- Docker and GitHub Actions keep-alive workflow

## Features

- **Super admin:** onboard and approve institutes, view institute analytics, payments and students.
- **Institute admin:** manage students, teachers, batches, attendance, exams and marks, fees and invoices, reports, and announcements.
- **Teachers:** mark attendance and enter marks for their batches.
- **Parents and students:** sign up with an invite, view attendance, marks, batches, fees and announcements.
- **Enrollment:** public enrollment form and invite-code signup for parents.
- **Auth:** login, logout, change password, forgot and reset password.
- **Automation:** fee-reminder cron route, WhatsApp webhook, Razorpay payment webhook, and notification sending.
- **Exports:** CSV report export and Excel import for students.

## How It Works

- Pages live under `src/app/`. API route handlers live under `src/app/api/`.
- Auth uses JWT cookies, with passwords hashed by bcrypt. Roles are checked on server routes.
- Data is stored in Supabase. SQL setup and maintenance scripts are in `scripts/` (migrations, RLS, indexes, seed).
- Server-side encryption is used for stored WhatsApp credentials (`ENCRYPTION_KEY`). `JWT_SECRET` is required at startup.
- Outbound messages, email, payments and cron are handled by dedicated API routes.

## Getting Started

1. Create a `.env` file from `.env.example` and fill the Supabase, JWT, encryption, SMTP, cron and WhatsApp values.
2. Install dependencies and run the dev server:

```bash
npm install
npm run dev
```

Open http://localhost:3000.

3. Run database setup scripts (see `scripts/`), or apply them to your Supabase project in order.
4. Type check:

```bash
npm run typecheck
```

Production:

```bash
npm run build
npm start
```

## Project Structure

```text
src/app/             Pages (admin, dashboard, institute, parent, student) and API routes
src/app/api/         Auth, students, teachers, batches, attendance, exams, fees, invoices,
                     reports, notifications, webhooks, cron
scripts/             Database migrations, RLS, indexes, seeding, keep-alive
admin_dashboard.html, dashboards.html   Early static dashboard pages
Dockerfile, docker-compose.yml          Container setup
```

## Environment Variables

`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `JWT_SECRET`, `ENCRYPTION_KEY`, `CRON_SECRET`, `APP_URL`, `GROQ_API_KEY`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `SMTP_SECURE`, `WHATSAPP_VERIFY_TOKEN`, `RAZORPAY_WEBHOOK_SECRET`, `SUPER_ADMIN_EMAIL`, `SUPER_ADMIN_NAME`, `SUPER_ADMIN_PASSWORD`, `APPWRITE_ENDPOINT`, `APPWRITE_PROJECT_ID`, `APPWRITE_API_KEY`, `NODE_ENV`

## Highlights

- Built role-based portals that share one database schema.
- Added provider webhooks for WhatsApp and Razorpay with signature and token checks.
- Wrote scripts to apply migrations, enable RLS and add indexes instead of doing them by hand.

## Status

Active. Live on Vercel.
