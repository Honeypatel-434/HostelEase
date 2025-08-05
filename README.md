# 🏫 HostelEase – College Hostel and Complaint Management System

**HostelEase** is a full-stack web application designed to streamline the process of hostel applications, room allocations, room change requests, and student complaints within college hostels. It features dedicated dashboards for both students and admin users, ensuring smooth, secure, and role-specific interaction.

---

## 🚀 Features

### 🎓 Student Panel:
- 🧾 Apply for hostel accommodation
- 🔁 Request room change (with reason)
- 📣 Submit complaints (e.g., maintenance, food)
- 📋 Track hostel application & complaint status
- 🔒 Protected login & dashboard access

### 👨‍💼 Admin Panel:
- 📥 View & verify hostel applications
- ✅ Approve/reject applications
- 🏠 Auto room allocation (based on gender, course & room capacity)
- ⚒ Resolve student complaints
- 🔁 Manage room change requests

---

## 🧠 How It Works

1. **Authentication** using JWT and bcrypt for security.
2. **Role-based access** for students and admins.
3. **Student dashboard** enables application, complaints, and status tracking.
4. **Admin dashboard** handles verification, room allocation, complaints, and room changes.
5. **Automatic Room Allocation**:
   - Each room has a capacity of 2
   - Gender-separated
   - Preference for same course students

---

## 🛠️ Tech Stack

### 🔹 Frontend
- React.js
- Axios
- React Router DOM
- CSS 

### 🔹 Backend
- Node.js
- Express.js
- MongoDB + Mongoose
- JWT (Authentication)
- bcrypt (Password hashing)
- dotenv (Environment variables)

---

## 🔐 Authentication

- JWT tokens used for secure login sessions
- Passwords hashed with bcrypt before saving
- LocalStorage is used to persist tokens and role-based redirection
- Protected routes using custom `<PrivateRoute />` component

---

## 🌟 Benefits

- ✅ Paperless and organized hostel management
- ✅ Student transparency and real-time updates
- ✅ Centralized complaint and application tracking
- ✅ Easy admin workflow for approvals and room handling
- ✅ Mobile-friendly and clean UI (pure CSS-based)

---
