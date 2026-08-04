# TheFleetFly

**TheFleetFly** is a full-stack fleet management platform that helps teams manage vehicles, drivers, assignments, maintenance, fuel costs, routes, and live vehicle locations from one dashboard.

## Features

- Secure authentication with email/password, Google sign-in, JWT sessions, and password reset OTPs
- Vehicle and driver management with availability and assignment tracking
- Live GPS tracking with interactive maps and real-time Socket.IO updates
- Vehicle maintenance records, schedules, recurring reminders, and status monitoring
- Fuel logs and cost-per-kilometre reporting
- Route planning with waypoint support
- Team chat, notifications, and role-based access control
- Dashboard views for operational insights and fleet activity

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router, React Query |
| Maps & visualisation | Leaflet, React Leaflet, Google Maps, Recharts |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt, Google OAuth |
| Services | Brevo email API, Redis adapter for Socket.IO (optional) |

## Project Structure

```text
thefleetfly/
├── frontend/             # React and Vite client application
│   └── src/
│       ├── components/   # Reusable UI, maps, chat, maintenance components
│       ├── contexts/     # Authentication and realtime state
│       ├── pages/        # Dashboard and feature pages
│       └── services/     # API and client-side service modules
├── backend/              # Express API and realtime server
│   ├── controllers/      # Feature business logic
│   ├── models/           # MongoDB/Mongoose schemas
│   ├── routes/           # REST API routes
│   ├── middleware/       # Authentication, uploads, errors, sockets
│   └── services/         # Location, maintenance, and socket services
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB instance (local or Atlas)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/ArfaaTaj-savas/thefleetfly.git
cd thefleetfly
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
PORT=5001
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_strong_secret
JWT_EXPIRE=7d
GOOGLE_CLIENT_ID=your_google_client_id
BREVO_API_KEY=your_brevo_api_key
BREVO_FROM=your_verified_sender_email
# Optional for multi-instance realtime support
REDIS_URL=your_redis_connection_string
```

Start the API server:

```bash
npm run dev
```

### 3. Configure the frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5001/api
VITE_SOCKET_URL=http://localhost:5001
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

Start the frontend:

```bash
npm run dev
```

Open the local URL shown by Vite, usually `http://localhost:5173`.

## Available Scripts

| Location | Command | Purpose |
| --- | --- | --- |
| Root | `npm start` | Start the backend application |
| Backend | `npm run dev` | Run the API with Nodemon |
| Backend | `npm test` | Run Jest integration tests |
| Backend | `npm run seed` | Seed sample database data |
| Frontend | `npm run dev` | Start the Vite development server |
| Frontend | `npm run build` | Create a production frontend build |
| Frontend | `npm run lint` | Run ESLint checks |

## API Modules

The backend exposes REST endpoints under `/api` for:

- `auth` — registration, login, Google sign-in, account recovery
- `vehicles` — fleet vehicle records and updates
- `drivers` — driver management
- `assignments` — vehicle-driver assignment lifecycle
- `maintenance` — maintenance history, scheduling, and reporting
- `fuels` — fuel logs and fuel-cost reports
- `routes` — route and waypoint management
- `reports` — operational cost reporting
- `messages` — conversations and messages
- `location` — live location updates and retrieval

## Future Improvements

- Add broader automated test coverage for fleet workflows and permissions
- Add a complete API reference with request/response examples
- Add CI checks for testing, linting, and production builds
- Add route optimisation using graph algorithms for multiple delivery stops

## Contributors

Created by [ArfaaTaj-savas](https://github.com/ArfaaTaj-savas) and contributors.
