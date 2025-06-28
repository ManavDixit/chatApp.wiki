# ⚙️ Architecture

This document outlines the technical structure of the MERN Social Media App.

---

## 📁 Folder Structure

```
/ (Root)
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── db.js
│   └── index.js
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── extraFunctions/
│   │   ├── Reducers/
│   │   ├── App.css
│   │   ├── App.jsx
│   │   ├── MainElement.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   └── Dockerfile
│
├── screenshots/
├── LICENSE
└── README.md
```

---

## 🧩 Backend (Express + MongoDB)

* **Express.js** handles HTTP routes and middleware
* **MongoDB** with **Mongoose** used for data models
* **JWT-based authentication** with email/password and Google OAuth
* **Nodemailer** for email verification
* **Multer** for file uploads
* **Crypto** for secure token generation (email verification)
* **Video streaming** using HTTP Range headers

---

## 🖥️ Frontend (React + Vite)

* **React** for building UI components
* **Vite** for faster development and bundling
* **Axios** for API requests
* **Routing** via page components (login, feed, post view, profile)
* Key folders:

  * `components/`: All reusable UI components
  * `Reducers/`: Global state management logic
  * `api/`: Axios API logic and base URLs
  * `assets/`: Icons, images, other static files
  * `extraFunctions/`: Utility functions used across app

---

## 🗂️ Models (Mongoose)

* `User`: authentication, profile, followers
* `Post`: text, media, author
* `Comment`: linked to Post and User
* (Planned) `Message`, `Notification`

---

## 🔄 API Routes

* `/api/auth` → login, register, verify, Google login
* `/api/posts` → create, like, comment, fetch posts
* `/api/Profile` → profile data, follow/unfollow

---

## 🔐 Auth Workflow

* User registers → receives email with token link
* Server verifies token using hashed version (Crypto)
* JWT stored in localStorage/cookie for session
* Google login handled via backend redirect & token exchange

---

## 🔮 Planned Additions

* Real-time chat with Socket.IO
* In-app notifications system
* Cloud media storage (Cloudinary or AWS S3)
* Modularize backend for scaling
