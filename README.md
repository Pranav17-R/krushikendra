# Trishul Krushi Kendra

A full-stack web platform for an agricultural supply business — product catalog, dealer network, and admin-managed content with image uploads.

## Features

- Product catalog with categories, managed through an admin panel
- Dealer directory with seeded dealer and product data
- JWT authentication with bcrypt password hashing and cookie-based sessions
- Image uploads to Cloudinary (Multer + Cloudinary storage)
- Server-side rendered pages with EJS, plus a REST API

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express.js, JWT, bcryptjs |
| Database | MongoDB (Mongoose) |
| Views | EJS templates |
| Media | Cloudinary, Multer |

## Project Structure

```
krushikendra/
├── backend/    # Express API: config, controllers, middleware, models, routes
│   ├── seed-dealers.js
│   └── seed-products.js
└── frontend/   # Public views and assets
```

## Getting Started

```bash
git clone https://github.com/Pranav17-R/krushikendra.git
cd krushikendra/backend
npm install
npm run dev
```

Configure environment variables (MongoDB URI, JWT secret, Cloudinary credentials) in `backend/.env` before starting.

---

Built by [Pranav Raut](https://github.com/Pranav17-R) — final-year B.Tech Computer Engineering student building full-stack and AI products.
