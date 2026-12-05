# Hotel Booking and Management Website

A Next.js website for browsing hotel information and booking a stay, with an administration area for hotel operations.

## Features

- Public landing page, gallery, restaurant, contact, and stay-booking sections
- Booking form and payment interface
- Admin dashboard with analytics, booking calendar, rooms, guests, notifications, and settings views
- Responsive interface styled with Tailwind CSS

## Requirements

- Node.js LTS and npm

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Next.js (usually `http://localhost:3000`).

## Production build

```bash
npm run build
npm start
```

The admin interface is available at `/admin` in the development application. Review the project configuration and connect any required booking or payment services before using it with real data.

## Project structure

- `src/app/` — Next.js routes, including the admin and booking pages
- `src/components/` — shared layout and page sections
- `public/` — static assets

