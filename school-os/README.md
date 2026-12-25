# School OS

**Fees, attendance & students — finally in one place**

## Live demo

**https://school-os-ot76.onrender.com**

Demo login: `admin@demo.local / demo12345` (seeded demo data — free-tier demo may sleep when idle, first load can take ~50 seconds)

Teacher login also seeded: teacher@demo.local / demo12345

## Demo videos

- 🎬 Tamil demo: [`demo-tamil.mp4`](demo-tamil.mp4)
- 🎬 English demo: [`demo-english.mp4`](demo-english.mp4)

> If the video files are not embedded in this repository view, they are attached in GitHub Releases / available on request — just ask.

## Who it's for

Schools, coaching centres, tuition institutes and training academies.

## Features

- Multi-tenant institutes with admin/teacher roles
- Students — class/batch, roll number, parent name/phone, live search
- Batches/classes with teacher, schedule and capacity
- Attendance — bulk mark per batch/day, duplicate-safe, per-student % report
- Fees — structures, invoices, part-payments, paid/partial/unpaid, due list
- Notices by audience
- Parent notification templates with simulator mode (stored, never sent in demo)
- Dashboard — students, fees collected/due, today's attendance %

## Screenshots

![School OS screenshot](screenshots/landing-desktop.png)
![School OS screenshot](screenshots/dashboard-desktop.png)
![School OS screenshot](screenshots/attendance-desktop.png)

## Tech stack

Next.js 15 (App Router), TypeScript, SQLite via Node's built-in `node:sqlite`
(Postgres-ready data layer), JWT-cookie auth + bcrypt, Zod validation on every
API endpoint, Vitest automated tests, Docker + docker-compose, Render deployment.

## Scalability & architecture (honest)

Layered backend: API routes → services (business rules) → repositories
(tenant-scoped queries) → storage adapter. Database indexes on hot paths,
pagination on lists, rate limiting, stateless auth — designed to scale
horizontally. Today's demo runs on a single free-tier instance with SQLite,
which comfortably serves a small business / tens of businesses. The documented
scale path for high traffic: Postgres + connection pooling → Redis
cache/rate-limit/queue → multiple app instances → CDN → read replicas →
partitioning. Architecture is ready for that growth; hosting tier grows with
the client.

## Customisation offer

I deploy and customise this product for your business: your branding, your
features, your domain, hosting setup, staff training and support. Tell me
what your business needs and I will tailor it.

> Source code is private. This page is the public product presentation;
> clients receive a deployed, customised system — not just code.

## Contact

GitHub: [@raajddeveloper](https://github.com/raajddeveloper) · [← All products](../README.md)
