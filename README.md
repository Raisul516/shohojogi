# Shohojogi

**A marketplace that connects people in Bangladesh with verified local workers** (electricians, plumbers, carpenters, mechanics and more). Find a worker, book them, chat, pay and leave a review.

**Live:** https://shohojogi-beta.vercel.app

<p align="center"><img src="header.jpg" width="700" alt="Shohojogi"></p>

## Team project: my part

Built by a team. The original repository is [maisha0055/Shohojogi](https://github.com/maisha0055/Shohojogi). My work:

- **bKash payments**: integrated the bKash payment flow on the backend.
- **Booking notifications and messages**: alerts when a booking is requested, accepted or rejected, and the in-app messages around it.

## What it does

- **Find workers** by service, location and rating, shown on a map.
- **Book a service**: the worker gets an alert and accepts or rejects. If they reject, the request moves to the next worker.
- **Chat in real time** with Socket.IO.
- **Pay** with cash or online (bKash).
- **Verified workers**: a worker uploads their national ID. Gemini AI reads it, a face check compares it with the worker's photo, and an admin gives final approval.
- **Ratings, reviews and loyalty points** for completed jobs.
- **English and Bangla** interface.

## Tech stack

| Part | Built with |
|---|---|
| Website | React, React Router, Tailwind CSS, Leaflet maps, face-api.js |
| API | Node.js, Express, Socket.IO, JWT, bcrypt |
| Database | PostgreSQL |
| Services | Google Gemini (ID reading), Cloudinary (images), bKash |
| Hosting | Vercel |

## Run it locally

Needs Node.js 18+ and PostgreSQL.

```
cd finalone/backend
npm install
npm run dev                     # API on http://localhost:5000

cd finalone/worker-calling-frontend
npm install
npm start                       # website on http://localhost:3000
```

Create `finalone/backend/.env` with at least:

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=shohojogi
DB_USER=postgres
DB_PASSWORD=your_password
JWT_SECRET=any_long_random_text
FRONTEND_URL=http://localhost:3000
```

Optional, for the matching features: `GEMINI_API_KEY`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, and the `BKASH_*` keys. In `finalone/worker-calling-frontend/.env`: `REACT_APP_API_URL=http://localhost:5000/api`.
