# HSMS — Housing Society Management System

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live-Demo-1976d2)](https://hsms-kappa.vercel.app)
[![License](https://img.shields.io/badge/License-ISC-blue.svg)](backend/package.json)
[![Status](https://img.shields.io/badge/Status-Active-success.svg)](https://github.com/inam003/HSMS)

**A full-stack platform for managing housing society operations, residents, finances, security, facilities, and community communication.**

[Live Application](https://hsms-kappa.vercel.app) · [Deployment Guide](DEPLOYMENT.md) · [SRS Document]((SRS)%20Document.docx) · [Design Document](Design%20Document.docx)

</div>

## Overview

**HSMS (Housing Society Management System)** is a web-based application that digitizes and centralizes housing society administration.

The system provides tools for:

- Resident and unit management
- Billing and expense tracking
- Staff and attendance management
- Vehicle and visitor management
- Guard and patrol monitoring
- Amenities and bookings
- Notices and complaints
- Community polls
- Role-based authentication

## Key Features

### Resident Management

- Maintain resident profiles
- Associate residents with housing units
- Manage resident information and account access

### Billing and Payments

- Create and manage society bills
- Track resident payments
- Maintain billing history
- Record expenses and financial activity

### Administration

- Manage society units
- Manage staff and vendors
- View administrative reports
- Maintain system records

### Security Operations

- Register and manage security guards
- Record visitor entries
- Maintain patrol logs
- Track vehicle registrations

### Community Services

- Publish society notices
- Submit and resolve complaints
- Create and participate in polls
- Manage amenities and bookings

### Authentication

- JWT-based authentication
- Password encryption with bcrypt
- Protected backend routes
- Role-based access through the React application

## Technology Stack

### Frontend

- React 19
- Vite 8
- React Router
- Material UI
- Emotion
- Axios
- ESLint

### Backend

- Node.js
- Express 5
- MongoDB
- Mongoose
- JWT
- bcryptjs
- CORS
- dotenv

### Deployment

- Vercel
- MongoDB Atlas

## Project Structure

```text
HSMS/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
├── DEPLOYMENT.md
├── vercel.json
├── (SRS) Document.docx
└── Design Document.docx
```

## Backend API Groups

| API Route | Purpose |
|---|---|
| `/api/auth` | Authentication |
| `/api/admin` | Administration |
| `/api/residents` | Resident management |
| `/api/units` | Unit management |
| `/api/staff` | Staff and vendors |
| `/api/vehicles` | Vehicle records |
| `/api/bills` | Billing |
| `/api/expenses` | Society expenses |
| `/api/notices` | Announcements |
| `/api/complaints` | Complaint management |
| `/api/polls` | Community polls |
| `/api/guards` | Security guards |
| `/api/visitors` | Visitor records |
| `/api/patrol` | Patrol logs |
| `/api/amenities` | Amenities and bookings |

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB or MongoDB Atlas
- Vercel CLI for combined local deployment

## Environment Variables

Create a `.env` file in `backend/`:

```env
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/hsms
JWT_SECRET=your_secure_secret
CLIENT_ORIGIN=http://localhost:5173
PORT=5000
```

For Vercel deployment, configure:

- `MONGO_URI`
- `JWT_SECRET`
- `CLIENT_ORIGIN` — optional for same-origin deployments
- `PORT` — optional for local development

Never commit secrets or prefix environment variables with `VITE_`.

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/inam003/HSMS.git
cd HSMS
```

### 2. Install frontend dependencies

```bash
cd frontend
npm install
```

### 3. Install backend dependencies

```bash
cd ../backend
npm install
```

### 4. Configure the environment

Add the required variables to `backend/.env`.

### 5. Start the services

Start the backend:

```bash
cd backend
npm run dev
```

Start the frontend in another terminal:

```bash
cd frontend
npm run dev
```

The frontend runs at `http://localhost:5173`, while the backend runs at `http://localhost:5000` by default.

Vite forwards `/api` requests to the backend.

## Run Through Vercel

From the repository root:

```bash
vercel dev
```

Keep the Vercel project root at the repository root so it loads `vercel.json`.

## Available Frontend Commands

Run these commands inside `frontend/`:

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Available Backend Commands

Run these commands inside `backend/`:

| Command | Purpose |
|---|---|
| `npm run dev` | Start the server with nodemon |

## Data Models

The MongoDB/Mongoose data layer includes models for:

- Admin
- Resident
- Unit
- Staff and vendors
- Staff attendance
- Vehicles
- Security guards
- Visitors
- Patrol logs
- Bills and payments
- Expenses
- Notices
- Complaints
- Polls and poll options
- Amenities and bookings

## Health Check

Verify that the backend is running:

```text
GET /api/health
```

Expected response:

```json
{
  "message": "HSMS API is running..."
}
```

## Deployment

The repository is configured for deployment as a combined Vercel project:

- `/` and non-API routes serve the React application
- `/api` and `/api/*` routes serve the Express backend
- Direct visits to SPA routes fall back to `index.html`
- Static assets use normal filesystem routing
- MongoDB Atlas is accessed through `MONGO_URI`

See [DEPLOYMENT.md](DEPLOYMENT.md) for complete deployment instructions.

## Documentation

Additional project documentation is available in the repository:

- Software Requirements Specification: [(SRS) Document.docx]((SRS)%20Document.docx)
- System Design Document: [Design Document.docx](Design%20Document.docx)
- Deployment Guide: [DEPLOYMENT.md](DEPLOYMENT.md)

## License

The backend package is configured with the ISC license. Repository-wide licensing should be confirmed before public distribution.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make and test your changes
4. Submit a pull request
