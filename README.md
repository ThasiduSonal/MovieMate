
# 🎬 MovieMate — Movie Booking Application

MovieMate is a full-stack movie ticket booking application developed using **React Native, Expo, Node.js, Express.js, and MongoDB**.

The application provides a user-friendly platform for discovering movies, selecting showtimes, reserving seats, and managing bookings. It also includes administrative features for managing movies, showtimes, reservations, and snack orders.

## ✨ Features

### 👤 User Features
- User registration and login
- Browse available movies and view movie details
- Select showtimes and reserve seats
- Submit bookings with payment-slip uploads
- View and manage booking history
- Browse snacks and view snack order history
- Manage user profiles

### 🛠️ Admin Features
- Add, update, and manage movies
- Create and manage showtimes
- Configure seating arrangements and seat categories
- View and manage customer bookings
- Review and verify booking submissions
- View booking statistics
- Manage snacks and snack orders

## 💻 Tech Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React Native, Expo, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| API Communication | Axios, REST API |
| Navigation | React Navigation |
| File Uploads | Multer |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
MovieMate/
│
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── package.json
│   └── server.js
│
└── mobile-app/
    ├── assets/
    ├── src/
    │   ├── components/
    │   ├── context/
    │   ├── navigation/
    │   ├── screens/
    │   └── utils/
    ├── App.js
    └── package.json
```

## 🚀 Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas
- Expo Go or an Android/iOS emulator
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/ThasiduSonal/MovieMate-MovieBooking-App.git
cd MovieMate-MovieBooking-App
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
```

Start the backend server:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal and navigate to the mobile application directory:

```bash
cd mobile-app
npm install
npm start
```

Open the application using Expo Go or an Android/iOS emulator.

Update the API URL in `mobile-app/src/utils/constants.js` to point to your backend server.

## 🔐 Authentication and Database

MovieMate uses JSON Web Tokens (JWT) for authentication and bcryptjs for password hashing.

MongoDB stores application data, including user information, movie details, showtimes, bookings, and snack orders.

Mongoose is used to define schemas and interact with the database.

## ⚠️ Development Notes

- This project is a React Native mobile application with a separate Node.js backend.
- The cleaned project package requires the missing `backend/utils/seedAdmin.js` dependency to be restored or its import removed before running.
- Do not upload `.env` files, database credentials, JWT secrets, or customer payment information to GitHub.
- Review administrator registration and authorization before deploying the backend publicly.
- Test all features before using the application in production.

## 🎯 Project Objectives

- Develop a full-stack movie ticket booking application.
- Implement user authentication and authorization.
- Integrate MongoDB for efficient data management.
- Build RESTful APIs for communication between the frontend and backend.
- Provide an interactive and user-friendly booking experience.
- Develop administrative functionality for managing cinema operations.

## 👨‍💻 Developer

**Thasidu Sonal Gunawardhana**

BSc (Hons) in Data Science  
Sri Lanka Institute of Information Technology (SLIIT)

**GitHub:** [ThasiduSonal](https://github.com/ThasiduSonal)

---

⭐ If you find this project interesting, consider giving the repository a star!
