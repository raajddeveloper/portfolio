# Restaurant QR OS

**Guests order from the table. Your kitchen just cooks**

## Live demo

**https://restaurant-qr-os.onrender.com**

Demo login: `owner@demo.local / demo12345` (seeded demo data — free-tier demo may sleep when idle, first load can take ~50 seconds)

Public QR menu demo (no login): https://restaurant-qr-os.onrender.com/menu/spice-route?table=T1

## Demo videos

- 🎬 Tamil demo: [`demo-tamil.mp4`](demo-tamil.mp4)
- 🎬 English demo: [`demo-english.mp4`](demo-english.mp4)

> If the video files are not embedded in this repository view, they are attached in GitHub Releases / available on request — just ask.

## Who it's for

Restaurants, cafes, hotels and cloud kitchens that want QR table ordering without commission apps.

## Features

- Public QR menu per table — customers browse and order without login or app install
- Mobile-first menu with category chips, veg-only filter, cart with GST total
- Downloadable per-table QR codes, generated locally
- Kitchen board — new → preparing → ready → served → billed, auto-refresh
- Menu management — categories, veg/non-veg, price, GST rate, availability toggle
- GST bills — per-item tax, print, mark paid, unpaid tracking
- Dashboard — today's orders, revenue, popular dishes
- Prices always re-read from database server-side, never trusted from the browser

## Screenshots

![Restaurant QR OS screenshot](screenshots/landing-desktop.png)
![Restaurant QR OS screenshot](screenshots/kitchen-desktop.png)
![Restaurant QR OS screenshot](screenshots/public-menu-mobile.png)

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
