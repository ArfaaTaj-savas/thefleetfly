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

## API Modules

The backend is organised into REST API modules for:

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
- Add route optimisation using graph algorithms for multiple delivery stops

## Contributors

Created by [ArfaaTaj-savas](https://github.com/ArfaaTaj-savas) , [urwashi-kumari](https://github.com/urwashi-kumari) and [PRAKRITISINGH88](https://github.com/PRAKRITISINGH88).
