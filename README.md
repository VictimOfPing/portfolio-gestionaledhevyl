# Dhevyl Group Gestionale

![Next.js](https://img.shields.io/badge/Next.js-16.2.3-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19.2.4-61DAFB?style=for-the-badge&logo=react&logoColor=0f172a)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7.7-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

Dhevyl Group needed a single operational system for apartments, reservations, cleaning work, staff availability, inventory and guest communication.
This project turns those workflows into an authenticated internal PWA with admin dashboards, staff mobile views, automated booking sync and scheduled task generation.

## Project Snapshot

| Field | Details |
| --- | --- |
| Client / Sector | Dhevyl Group, hospitality and short-term rental operations |
| Product Type | Authenticated internal management platform |
| Live Access | Private Vercel deployment, protected by user credentials |
| Screenshots | No UI screenshots committed; the dashboard is the primary portfolio capture |

## Screenshot

No product screenshot is committed to the repository. The main capture point is the authenticated admin dashboard at `/dashboard`, which shows same-day check-ins/check-outs, task progress, channel sync health and low-stock alerts in one operational view.

```text
Recommended screenshot path: docs/screenshots/dashboard.png
```

## Tech Stack

| Layer | Implementation |
| --- | --- |
| Frontend | ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=0f172a) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) |
| Backend | Next.js route handlers, server components, NextAuth credentials flow |
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white) with `@prisma/adapter-pg` |
| Data sync | Beds24 API integration, iCal feed import via `node-ical`, conflict detection and booking cancellation handling |
| Automation | ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white) Cron jobs for booking sync, daily task generation and pre-arrival WhatsApp messages |
| Reporting | Excel exports with `exceljs`, operational KPIs, booking sheets and open issue sheets |
| PWA | Web app manifest, service worker, offline fallback and install prompt |

## Features

- Role-based admin and staff areas, with a desktop admin sidebar and a mobile-first staff interface for daily work.
- Apartment and booking management with Beds24 account linking, iCal feed sync, source-aware parsing and overlap conflict notifications.
- Automatic daily task generation from check-ins and check-outs, plus staff suggestions based on workload, availability and recent apartment familiarity.
- Inventory tracking for linen and supplies, including staff allocations, stock movements and low-stock alerts.
- Cleaning reports, issue tracking, branded Excel exports and optional WhatsApp pre-arrival messages through Twilio.

## Project Structure

The application uses the Next.js App Router under `src/app`, with route groups separating the two core experiences:

```text
src/app/(admin)    Admin dashboard, apartments, calendar, program, staff, inventory and reports
src/app/(staff)    Staff program, staff calendar, assigned tasks and staff inventory
src/app/api        Route handlers for bookings, tasks, reports, integrations, cron jobs and auth
src/components     Feature components and reusable UI primitives
src/lib            Domain services for auth, booking sync, conflict checks, reports, inventory and messaging
prisma             PostgreSQL schema and seed data for local development
public             PWA manifest, icons, service worker and offline page
```

Business logic is kept in `src/lib` instead of being embedded directly in UI components. Prisma owns the domain model for users, apartments, bookings, daily tasks, reports, inventory, notifications, Beds24 accounts and iCal feeds.

## Results / Impact

- Delivered an internal PWA for a hospitality operations team managing apartments, staff tasks, bookings, cleaning reports and inventory from one place.
- Replaced manual reservation checks with scheduled Beds24/iCal synchronization and visible sync health on the dashboard.
- Reduced repetitive planning work by generating cleaning and check-in preparation tasks directly from booking dates.
- Added operational reporting through Excel exports and persisted audit-style records for messages, inventory movements, issues and cleaning reports.

## Running Locally

```bash
npm install
npm run dev
```

Create a local `.env` from `.env.example` and provide PostgreSQL, Auth and optional Twilio credentials before using the authenticated workflows.

```bash
npm run build
npm run lint
```

## Deployment

The project is configured for Vercel, including cron schedules for:

- `/api/cron/sync-bookings` every 15 minutes
- `/api/cron/generate-tasks` every day at 06:00
- `/api/cron/send-pre-arrival` every day at 09:00

Live access is private because the application contains authenticated business operations and customer booking data.

## Links

- Repository: [github.com/VictimOfPing/gestionaledhevyl](https://github.com/VictimOfPing/gestionaledhevyl)
- Contact: [codingplugin@gmail.com](mailto:codingplugin@gmail.com)
- Portfolio: [github.com/VictimOfPing](https://github.com/VictimOfPing)
