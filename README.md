# PAYANI 🚆
### Travel Together. Book Smarter.

PAYANI is a railway group-travel planning and booking platform inspired by modern railway reservation systems. It helps travellers discover journeys, coordinate group bookings, manage reservations, and track booking-related updates through a unified interface.

## 🌐 Live Application

- **Live Website:** https://payani.netlify.app
- **Backend API:** https://payani-api.onrender.com
- **Backend Health:** https://payani-api.onrender.com/health/ready
- **GitHub Repository:** https://github.com/Deepthi-M03/PAYANI-

> **Important:** PAYANI currently operates in simulation mode. Train timetable data, booking confirmations, passenger allocations, and payments are simulated. It is not connected to an authorised IRCTC booking API and does not issue real railway tickets or process real payments.

---

## ✨ Features

### 🚉 Train Search & Journey Discovery
- Search journeys between railway stations.
- Explore available simulated train routes.
- Compare journey options based on duration, changes, and arrival time.
- View route information and map-based journey visualisations.
- Access station directions through Google Maps.

### 🎫 Booking Management
- Select journeys and enter passenger details.
- Create and manage sandbox bookings.
- View booking status and booking history.
- Simulated passenger coach and berth allocation.
- Access booking details from the dashboard.

### 👥 Group Travel
- Create and coordinate travel groups.
- Manage group-related journey information.
- Support group booking workflows.

### 💳 Sandbox Payments
- Simulated payment processing.
- Payment success and failure scenarios.
- Booking confirmation workflow.
- No real money is transferred.

### 🔄 Cancellation & Refunds
- Cancel confirmed sandbox bookings.
- Track cancellation history.
- Initiate simulated refunds.
- View refund status and transaction history.

### 🔔 PAYANI Pulse
- Journey reminders and notifications.
- Configurable reminder preferences.
- Scheduled arrival alerts based on timetable information.
- In-app reminder experience.

### 🔗 Connect
- Messaging integration workflow with a WhatsApp adapter in dry-run mode.
- Designed to support future communication integrations.

### 🧠 Intelligence
- Journey insights and travel-related information.
- Decision-support features for comparing journey options.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database migrations | Alembic |
| Validation | Pydantic |
| Authentication | JWT, Argon2 |
| Maps | MapLibre, OpenStreetMap ecosystem |
| Frontend hosting | Netlify |
| Backend hosting | Render |
| Database hosting | Neon |
| Version control | Git & GitHub |

---

## 🏗️ Architecture

PAYANI follows a frontend-backend architecture.

```text
             USER
               |
               v
       React + TypeScript
        (Netlify Hosting)
               |
               v
        FastAPI Backend
        (Render Hosting)
               |
               v
       PostgreSQL Database
        (Neon Hosting)
```

The frontend communicates with the backend through API endpoints. PostgreSQL stores application data, while Alembic manages database schema migrations.

---

## 🧪 Testing & Verification

The project has undergone automated and live application testing.

| Area | Verification |
|---|---|
| Backend automated tests | Passed |
| Frontend tests | Passed |
| Frontend production build | Passed |
| End-to-end journey tests | Passed |
| Backend readiness endpoint | Passed |
| User registration and login | Tested |
| Train search | Tested |
| Journey selection | Tested |
| Sandbox payment | Tested |
| Booking confirmation | Tested |
| Booking cancellation | Tested |
| Refund initiation | Tested |
| Group workflows | Tested |
| Pulse | Tested |
| Connect | Tested |
| Intelligence | Tested |

*Live feature testing was performed against the deployed application. This does not imply integration with real railway reservation or payment providers.*

---

## 🚀 Run Locally

### Prerequisites

- Node.js
- npm
- Python
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Deepthi-M03/PAYANI-.git
cd PAYANI-
```

### 2. Backend setup

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -e ".[dev]"
```

Configure the required environment variables and PostgreSQL database using the project's environment configuration.

Run database migrations:

```bash
alembic upgrade head
```

Start the backend:

```bash
python -m uvicorn payani.main:app --reload --host 127.0.0.1 --port 8000
```

### 3. Frontend setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local frontend URL displayed by Vite.

---

## 🔐 Security & Responsible Usage

- Passwords are protected using Argon2 hashing.
- Authentication uses JWT-based mechanisms.
- Application data is stored in PostgreSQL.
- Payment operations are sandbox-only.
- WhatsApp integration operates in dry-run mode.
- PAYANI is not affiliated with Indian Railways or IRCTC.
- No real railway tickets or seat availability are provided.

---

## 🔮 Future Scope

- Integration with authorised railway data providers, subject to access approval.
- Real-time train status through authorised APIs.
- Enhanced group journey coordination.
- Improved notification integrations.
- Advanced travel recommendations.
- Further performance, accessibility, and security improvements.

---

## 👩‍💻 Project

**PAYANI – Travel Together. Book Smarter.**

Developed as a full-stack software engineering project demonstrating frontend development, backend API design, database management, authentication, booking workflows, deployment, and integration architecture.

**GitHub:** https://github.com/Deepthi-M03/PAYANI-

**Live Demo:** https://payani.netlify.app

---

*PAYANI is an independent educational and portfolio project. It is not an official railway booking platform.*
