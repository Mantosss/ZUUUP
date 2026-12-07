# 🏎️ ZUUUP! — Online Cab Booking Platform

**ZUUUP!** is a full-stack MERN-based online cab booking platform inspired by modern ride-hailing applications. It connects riders with captains through real-time ride requests, live GPS tracking, Socket.IO communication, OTP-based ride verification, and cash payment confirmation.

Built with a modern, racing-inspired identity, ZUUUP! focuses on making cab booking fast, simple, and convenient.

---

## ✨ Features

### 👤 Rider Features

| Feature | Description |
|---|---|
| 🔐 Register & Login | JWT-based user authentication |
| 🗺️ Live Map | Google Maps integration to display the current location |
| 📍 Location Search | Google Places autocomplete for pickup and destination |
| 🚗 Ride Booking | Select vehicle type, view estimated fare, and book a ride |
| ⏳ Live Ride Tracking | Track captain location and ride status in real time |
| 💰 Cash Payment | Cash payment confirmation with real-time captain notification |
| 🔑 Forgot Password | Email OTP verification for password reset |
| 👤 Profile Management | View and update profile information |

### 🧑‍✈️ Captain Features

| Feature | Description |
|---|---|
| 🔐 Register & Login | Separate authentication system for captains |
| 🟢 Active Status | Captain status automatically becomes active after login |
| 🗺️ Live Location | Real-time GPS location tracking |
| 🔔 Ride Requests | Receive incoming ride requests with pickup, destination, distance, and fare |
| ✅ Accept / Ignore | Accept or ignore incoming ride requests |
| 🔑 OTP Verification | Verify the rider's OTP before starting a ride |
| 💰 Payment Notification | Receive payment alerts through toast messages and browser notifications |
| 🏁 Finish Ride | Confirm payment and complete the ride |
| 📊 Dashboard Statistics | View today's rides, today's earnings, total rides, and total earnings |
| 🔑 Forgot Password | Email OTP-based password reset |

### ⚙️ Core System Features

| Feature | Description |
|---|---|
| 🔌 Socket.IO | Real-time communication between riders and captains |
| 📡 GPS Tracking | Captain's location is broadcast every 10 seconds |
| 🌍 Google Maps API | Location autocomplete, distance calculation, and route information |
| 💵 Dynamic Fare Calculation | Fare calculated using base fare, distance, and travel duration |
| 📧 Nodemailer SMTP | Email OTP delivery for password resets |
| 🛡️ Authentication & Authorization | Protected routes and role-based access control |
| 🔄 Real-Time Ride Updates | Live ride requests, ride status, payment alerts, and ride completion |

---

## 🔄 Ride & Payment Workflow

The complete ride lifecycle works as follows:

```text
1. Rider books a ride
          ↓
2. Captain receives a real-time ride request
          ↓
3. Captain accepts the ride
          ↓
4. OTP is sent to the rider
          ↓
5. Captain verifies the OTP
          ↓
6. Ride starts
          ↓
7. Captain reaches the destination
          ↓
8. Rider confirms cash payment
          ↓
9. Socket.IO sends a payment notification
          ↓
10. Captain receives a payment alert
          ↓
11. Captain confirms and finishes the ride
          ↓
12. Ride status and dashboard statistics update
          ↓
13. Rider and captain return to their home screens
```

---

## 💵 Dynamic Fare Calculation

ZUUUP! uses a dynamic fare calculation system based on the selected vehicle type, travel distance, and estimated duration.

**Fare Formula:**

```text
Total Fare = Base Fare
           + (Distance in KM × Rate per KM)
           + (Duration in Minutes × Rate per Minute)
```

Each vehicle category can have its own fare rates.

---

## 🛠️ Technology Stack

### Frontend

- **React 18** — Component-based user interface
- **Vite** — Frontend development and build tool
- **Tailwind CSS** — Utility-first styling
- **GSAP** — Smooth animations and transitions
- **Socket.IO Client** — Real-time communication
- **Axios** — HTTP requests
- **React Router v6** — Client-side navigation
- **Remix Icons** — UI icons

### Backend

- **Node.js** — JavaScript runtime
- **Express.js** — Backend web framework
- **MongoDB Atlas** — Cloud database
- **Mongoose** — MongoDB object modeling
- **Socket.IO** — Real-time bidirectional communication
- **JWT** — Authentication and authorization
- **bcrypt** — Password hashing
- **Nodemailer** — SMTP email delivery
- **Google Maps API** — Location services and distance calculation

---

## 🚀 Getting Started

Follow these steps to run ZUUUP! locally.

### 1. Clone the Repository

```bash
git clone <repository_url>
cd ZUUUP
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend` directory:

```env
PORT=3000

MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

GOOGLE_MAPS_API=your_google_maps_api_key

# SMTP Configuration (Gmail)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_gmail_app_password
SMTP_FROM="ZUUUP Support <your_email@gmail.com>"
```

**Start the backend server:**

```bash
npm start
```

For development with automatic server restarts:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_BASE_URL=http://localhost:3000
```

**Start the frontend development server:**

```bash
npm run dev
```

### 4. Access the Application

Open your browser and visit:

```text
http://localhost:5173
```

---

## 📁 Project Structure

```text
ZUUUP/
│
├── Backend/
│   ├── controllers/       # Request handlers
│   ├── models/            # Mongoose database models
│   ├── routes/            # Express API routes
│   ├── services/          # Business logic and services
│   ├── middlewares/       # Authentication middleware
│   ├── socket.js          # Socket.IO configuration
│   ├── server.js          # Backend entry point
│   └── .env               # Backend environment variables
│
├── frontend/
│   ├── src/
│   │   ├── pages/         # Application pages
│   │   ├── components/    # Reusable UI components
│   │   ├── context/       # React context providers
│   │   └── App.jsx        # Application routes
│   │
│   └── .env               # Frontend environment variables
│
├── vercel_deployment_guide.md
└── README.md
```

---

## 🔐 Environment Variables Reference

| Variable | Location | Description |
|---|---|---|
| `PORT` | Backend | Backend server port |
| `MONGODB_URI` | Backend | MongoDB connection string |
| `JWT_SECRET` | Backend | Secret key for JWT authentication |
| `GOOGLE_MAPS_API` | Backend | Google Maps API key |
| `SMTP_HOST` | Backend | SMTP server hostname |
| `SMTP_PORT` | Backend | SMTP server port |
| `SMTP_USER` | Backend | Sender email address |
| `SMTP_PASS` | Backend | Gmail App Password |
| `SMTP_FROM` | Backend | Sender display name and email |
| `VITE_BASE_URL` | Frontend | Backend API base URL |

> **Security Note:** Never commit `.env` files, API keys, database credentials, or email passwords to GitHub. Add environment files to `.gitignore`.

---

## 🌐 Deployment

Deployment instructions are available in:

[`vercel_deployment_guide.md`](./vercel_deployment_guide.md)

The deployment guide covers the Vercel frontend deployment and MongoDB Atlas configuration.

---

## 🎯 Project Goals

ZUUUP! was developed to demonstrate practical full-stack development skills, including:

- Building a complete MERN stack application.
- Implementing authentication and authorization.
- Integrating Google Maps and location-based services.
- Developing real-time features using Socket.IO.
- Implementing live GPS tracking.
- Managing ride booking and payment confirmation workflows.
- Creating responsive and interactive user interfaces.

---

## 🏁 ZUUUP! — Ride. Book. Go.

**Your Ride. Full Throttle.**