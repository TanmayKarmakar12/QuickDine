# 🍽️ QuickDine

A full-stack restaurant discovery and table reservation web application built with **React**, **TypeScript**, **Node.js**, **Express.js**, and **MongoDB**. QuickDine lets users discover curated restaurants, filter by cuisine and price range, check real-time time slots, and manage their upcoming bookings from a clean, responsive dashboard.

🌐 **Live Demo:** [https://quick-dine-hxly.vercel.app](https://quick-dine-hxly.vercel.app)

---

## ✨ Features

- **Personalized Dashboard** — View a personalized welcome header, manage upcoming bookings with guest counts/dates/times, and cancel reservations directly from the dashboard.
- **Restaurant Discovery & Filtering** — Browse restaurants with multi-cuisine filtering (Italian, French, Japanese, Steakhouse, Vegetarian), price range toggles (`$`–`$$$$`), location updates, and sorting options.
- **Quick Reservations** — Reserve available time slots (e.g., `22:00` or `All Slots`) directly from restaurant listing cards.
- **Curated Recommendations** — Highlighted `Recommended` and `Exclusive` badges with ratings, cuisine tags, and locations.
- **Dedicated Client & Server Architecture** — Modular frontend (`client`) and backend (`server`) with TypeScript, seed data script (`seed.ts`), controllers, middlewares, models, and routes.
- **SPA Routing on Vercel** — Configured with `vercel.json` rewrites for seamless client-side navigation.

---

## 🛠️ Tech Stack

**Frontend (`client/`)**
- **React** + **TypeScript**[cite: 3]
- **Vite** (build tool & dev server)[cite: 3]
- **ESLint** (code linting)[cite: 3]

**Backend (`server/`)**
- **Node.js** + **Express.js** (TypeScript)[cite: 3]
- **MongoDB** (with structured `models/`, `controllers/`, `routes/`, and `middlewares/`)[cite: 3]
- **Cloudinary** (image/media storage)

**Deployment**
- **Vercel** (client & server configuration via `vercel.json`)[cite: 3]

---

## 📁 Project Structure

QuickDine/
├── client/                  # React + TypeScript + Vite frontend
│   ├── public/
│   ├── src/
│   ├── .env
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vercel.json          # SPA rewrite rules
│   └── vite.config.ts
│
└── server/                  # Node.js + Express + TypeScript backend
    ├── config/
    ├── controllers/
    ├── middlewares/
    ├── models/
    ├── routes/
    ├── .env
    ├── package.json
    ├── seed.ts              # Database seed script
    ├── server.ts            # Server entry point
    ├── tsconfig.json
    └── vercel.json

🚀 Getting Started (Local Setup)

Prerequisites

Node.js (v18+ recommended)
npm
MongoDB (local or MongoDB Atlas URI)

<img width="1912" height="940" alt="image" src="https://github.com/user-attachments/assets/2cc84df7-cbef-4f27-a5c7-ddb8cea66960" />

Live Link - https://quick-dine-hxly.vercel.app/
