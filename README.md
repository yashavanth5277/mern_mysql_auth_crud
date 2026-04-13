# 🚀 MERN MySQL Auth + CRUD Application

---

## 📌 Project Description

This is a full-stack web application built using:

* **Frontend:** React.js (Vite) + Tailwind CSS
* **Backend:** Node.js + Express.js
* **Database:** MySQL

### ✨ Features

* User authentication (Register, Login)
* Profile management (update name, image)
* Task management (CRUD operations)
* Search & filter functionality
* Pagination
* Dark mode toggle
* Export tasks to CSV

---

## 🗄️ MySQL Database Setup Instructions

### Step 1: Open MySQL Workbench

### Step 2: Run the following SQL

```sql
CREATE DATABASE mern_auth_db;
USE mern_auth_db;

CREATE TABLE users (
 id INT AUTO_INCREMENT PRIMARY KEY,
 name VARCHAR(100) NOT NULL,
 email VARCHAR(100) NOT NULL UNIQUE,
 phone VARCHAR(20),
 password VARCHAR(255) NOT NULL,
 created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE items (
 id INT AUTO_INCREMENT PRIMARY KEY,
 user_id INT,
 title VARCHAR(255) NOT NULL,
 description TEXT,
 status ENUM('active','pending','completed') DEFAULT 'active',
 created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
 updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
 FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_user_id ON items(user_id);
CREATE INDEX idx_email ON users(email);
CREATE INDEX idx_status ON items(status);
```

---

## ⚙️ Backend Installation Instructions

### Step 1: Navigate to backend folder

```bash
cd backend
```

### Step 2: Install dependencies

```bash
npm install
```

### Step 3: Create `.env` file

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=mern_auth_db
JWT_SECRET=your_secret_key
```

### Step 4: Run backend

```bash
npm start
```

👉 Backend runs on:
http://localhost:5000

---

## 🎨 Frontend Installation Instructions

### Step 1: Navigate to frontend folder

```bash
cd frontend
```

### Step 2: Install dependencies

```bash
npm install
```

### Step 3: Run frontend

```bash
npm run dev
```

👉 Frontend runs on:
http://localhost:5173

---

## ▶️ How to Run the Project

1. Start MySQL server
2. Run backend:

   ```bash
   cd backend
   npm start
   ```
3. Run frontend:

   ```bash
   cd frontend
   npm run dev
   ```
4. Open browser:

   ```
   http://localhost:5173
   ```

---

## 🔗 API Endpoint Documentation

### 🔐 Auth Routes

| Method | Endpoint                  | Description       |
| ------ | ------------------------- | ----------------- |
| POST   | /api/auth/register        | Register new user |
| POST   | /api/auth/login           | Login user        |
| POST   | /api/auth/forgot-password | Forgot password   |
| POST   | /api/auth/reset-password  | Reset password    |

---

### 📋 Item Routes

| Method | Endpoint       | Description        |
| ------ | -------------- | ------------------ |
| GET    | /api/items     | Get all user items |
| POST   | /api/items     | Create new item    |
| PUT    | /api/items/:id | Update item        |
| DELETE | /api/items/:id | Delete item        |

---

## 📱 Responsive Design

* Desktop ✅
* Tablet ✅
* Mobile ✅

---

## 📸 Screenshots of Working Application

### 🔐 Login Page

![Login](./screenshots/login.png)

### 📝 Register Page

![Register](./screenshots/register.png)

### 📊 Dashboard

![Dashboard](./screenshots/dashboard.png)

### 👤 Profile Page

![Profile](./screenshots/profile.png)

---

## 🔒 Security Features

* Password hashing using bcrypt
* JWT authentication
* Protected routes
* Environment variables (.env not exposed)
* SQL injection prevention using prepared statements

---

## 📦 Technologies Used

* React.js
* Node.js
* Express.js
* MySQL (mysql2)
* Tailwind CSS
* Axios
* JWT (jsonwebtoken)
* bcrypt

---

## 🏁 Conclusion

This project demonstrates a complete full-stack application with:

* Secure authentication system
* CRUD operations with MySQL
* Responsive UI using Tailwind CSS
* Clean and scalable architecture

---

## 👨‍💻 Author

Yashavanth (Campus pe)
