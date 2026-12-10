# Hotel Booking System — Angular

A hotel booking front end in Angular 17 with a full admin area: rooms, bookings, users, ads and charts, plus a guest-facing booking flow.

**Live demo:** https://hotel-booking-system.vercel.app
**API:** Upskilling Egypt API (`https://upskilling-egypt.com:3000/api/v0`)

## Features

- **Auth** — login, register, forgot password with a verification flow, and profile management.
- **Guest flow** — browse rooms and room details, check availability by date, book, and see your own bookings.
- **Admin dashboard** — charts for bookings and revenue, room management (create, edit, delete, upload images), booking management with status changes, user and ads management.
- **Favourites** and room reviews with star ratings.
- **i18n** — English and Arabic, direction switching with the language.
- **Dark mode** and a responsive layout from 390px up.

## Stack

| | |
|---|---|
| Framework | Angular 17 (standalone components, SSR build with prerendering) |
| UI | Angular Material 17, Bootstrap 5, Chart.js via ng2-charts, Quill editor, ngx-dropzone |
| i18n | @ngx-translate/core |
| Payments | Stripe.js (test mode) |
| Build | Angular CLI 17 |
| Deploy | Vercel (static, `dist/hotel-system/browser`) |

## Run locally

```bash
npm install
npm start        # http://localhost:4200
npm run build
```

## Notes

The backend is the public Upskilling Egypt teaching API, shared with other students. No API keys or secrets are stored in this repository.
