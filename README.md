# Efru Perfume

An online perfume store with a public storefront and a private dashboard where the owner manages products and orders.

## Features

**Customers**
- Browse the perfume collection
- Place orders without creating an account

**Owner**
- Secure sign-in
- Add, edit and remove perfumes
- Review incoming orders

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router 7, Axios |
| Backend | Node.js, Express 5 |
| Database | PostgreSQL (Neon serverless) |
| Authentication | JWT, bcryptjs |

## Project Structure

```
├── src/       # Storefront and owner dashboard
└── server/    # Express API and database seed
```

## Getting Started

### 1. API

```bash
git clone https://github.com/petrosasmamaw/efru_perfume.git
cd efru_perfume/server
npm install
node seed.js       # create tables and seed data
npm run dev        # http://localhost:5000
```

`server/.env`:

```env
PORT=5000
DATABASE_URL=your_neon_connection_string
JWT_SECRET=your_secret
CLIENT_URL=http://localhost:5173   # comma-separated for several origins
```

### 2. Frontend

```bash
# from the repository root
npm install
npm run dev
```

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | API used in production |
| `VITE_API_URL_LOCAL` | API used on localhost (default `http://localhost:5000`) |

## API Overview

| Endpoint | Access | Purpose |
|---|---|---|
| `GET /api/health` | Public | Health check |
| `/api/auth` | Public | Signup, login, session and logout |
| `GET /api/perfumes` | Public | List perfumes |
| `/api/perfumes` (writes) | Owner | Manage perfumes |
| `POST /api/orders` | Public | Place an order |
| `GET /api/orders` | Owner | Review orders |

## Author

**Petros Asmamaw** — [@petrosasmamaw](https://github.com/petrosasmamaw)
