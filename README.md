# Nisala Villa — Hotel Website and Management Dashboard

## Overview

This Next.js application combines a public hotel website with an administration interface. The public pages present the property, gallery, restaurant, local trip ideas, contact information, and a stay-booking flow. The project includes Nisala Villa and Nisala Suite room options.

## Public website

- **Landing page:** hero and property introduction
- **Stay booking:** guest details, contact fields, check-in/check-out dates, room selection, and availability feedback
- **Payment interface:** a card-details form and booking preview UI
- **Property information:** gallery, restaurant, reviews, contact section, and trip-planning recommendations, including Sri Lankan destinations

The payment component is a user interface, not evidence of a connected payment processor. Do not enter real card data or use this application for live bookings until a secure server-side booking and payment integration is implemented and verified.

## Administration area

The `/admin` route provides an interactive dashboard shell with views for:

- Analytics
- Booking calendar
- Room management
- Guest management
- Notifications
- Settings

The current repository is a frontend project; inspect and configure a trusted data service before treating dashboard information as live or authoritative.

## Technology

- Next.js App Router and React
- JavaScript and TypeScript components
- Tailwind CSS for styling
- Framer Motion for animation
- Recharts, Heroicons, and Lucide icons for dashboard visualizations and UI

## Requirements

- Node.js LTS
- npm

## Local development

```bash
npm install
npm run dev
```

Open the URL printed by Next.js (usually `http://localhost:3000`). The public home page is `/`; the admin dashboard is `/admin`; the booking page is `/book-your-stay`.

## Build and run in production mode

```bash
npm run build
npm start
```

Other package scripts can be listed with `npm run`. Do not assume a payment or booking backend is available just because the corresponding UI is present.

## Code map

- `src/app/` — route entry points, global layout/styles, and admin routes
- `src/app/admin/components/` — analytics, calendar, guest, room, notification, navigation, and settings views
- `src/components/sections/` — public website sections and booking/payment forms
- `public/` — static images and other public assets
- `next.config.js`, `tailwind.config.js`, `tsconfig.json` — application configuration

## Before deployment

Connect booking, payment, and administration features to a secure backend; validate all inputs server-side; protect administrator routes; and configure secrets only in the deployment environment. The browser must never receive payment secrets or privileged credentials.
