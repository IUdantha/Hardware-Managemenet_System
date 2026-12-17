# Hardware Store Management System

A full-stack **MERN** web application (MongoDB, Express.js, React, Node.js) that runs the day-to-day operations of a hardware store in one place: inventory, sales, suppliers, deliveries, customers, employees and finance, with separate dashboards for each user role.

Built as a group project for the *IT Project (ITP)* module, Year 2 Semester 2, at the Sri Lanka Institute of Information Technology (SLIIT), 2023.

---

## What it does

The system replaces spreadsheets and paperwork with one web app. Each team member owned one business module, built end to end: database models, REST APIs and React screens.

| Module | Main features |
| --- | --- |
| **User management and authentication** | Login and registration, role-based access (Admin, Manager, Employee, Customer, Supplier), manager accounts, profile pages |
| **Inventory** | Add, update and track items; store and supplier stock requests |
| **Sales** | Add items to orders, order lists, invoices, invoice editing |
| **Supplier** | Supplier profiles, supplier contracts, contract management |
| **Delivery** | Drivers, delivery scheduling, delivery tracking and delivery reports |
| **Customer** | Customer profiles, feedback, and inquiries with responses |
| **Employee** | Employee records, profiles and leave requests, with manager approval |
| **Finance** | Payments, loans, maintenance costs, a finance overview and reports |

**Shared features:**
- **Secure login** with hashed passwords (bcrypt) and JWT tokens.
- **Role-based dashboards and sidebars**, so each user sees only their own tools.
- **PDF reports** (jsPDF), such as finance, payment, loan and delivery reports.
- **Charts** for overviews (Chart.js).
- **Email notifications** (EmailJS) and **profile photo uploads** (Firebase Storage).
- Form validation and confirmation pop-ups.

## Tech stack

| Layer | Tools |
| --- | --- |
| Front end | React, React Router, Redux Toolkit, Axios, React Toastify, jsPDF, Chart.js |
| Back end | Node.js, Express.js, express-validator, express-async-handler |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Tokens (JWT), bcrypt.js |
| Other services | Firebase Storage (images), EmailJS (emails) |

## Architecture

```
React front end (pages, components, Redux slices per module)
        │   REST API calls (Axios)
        ▼
Express back end (routes → controllers → Mongoose models)
        │   JWT authentication middleware
        ▼
MongoDB database
```

Each module has its own folder at every layer (`routes/`, `controllers/`, `models/` in the back end; `pages/`, `components/`, `features/` in the front end), so team members could work in parallel without conflicts.

## Project structure

```
Hardware-Management-System/
├── backend/
│   ├── server.js          Express app entry point
│   ├── config/            Database connection
│   ├── middleware/        Authentication and error handling
│   ├── models/            Mongoose schemas, one folder per module
│   ├── controllers/       Business logic, one folder per module
│   └── routes/            REST API routes, one folder per module
└── frontend/
    └── src/
        ├── app/store.js   Redux store
        ├── pages/         Screens for each module
        ├── components/    Reusable UI, sidebars, lists and records
        └── features/      Redux slices, API services, hooks, validators
```

## Run it locally

**Requirements:** Node.js and a MongoDB database (local or MongoDB Atlas).

**1. Clone and install**

```bash
git clone https://github.com/IUdantha/Hardware-Managemenet_System.git
cd Hardware-Managemenet_System
npm install
cd frontend && npm install && cd ..
```

**2. Create a `.env` file** in the main folder (never commit it):

```
NODE_ENV=development
PORT=5000
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<a-long-random-secret>
```

**3. Start the back end and front end together**

```bash
npm run dev
```

The API runs on http://localhost:5000 and the React app on http://localhost:3000.

## Team

Group project, ITP module, SLIIT, 2023. Each member developed one module from database to user interface.
