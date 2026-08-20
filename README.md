# 📝 Blog Webs ite(Inkwell)

A modern full-stack **Blog Application** developed using the **MERN stack**. The application allows users to securely register and log in, create and manage blog posts, upload images, and interact with a responsive blogging interface.

## 🚀 Features

* User registration and login
* JWT-based authentication and authorization
* Secure password hashing
* Create, read, update, and delete blog posts
* Rich text editor for creating blog content
* Image upload functionality
* User-specific post management
* Responsive and modern UI
* MongoDB database integration
* RESTful API using Node.js and Express.js
* Admin dashboard for managing content

## 🛠️ Technologies Used

### Frontend

* React.js
* Vite
* HTML
* CSS
* JavaScript

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcryptjs
* REST API

## 📂 Project Structure

```text
blog-application/
│
├── src/
│   ├── components/
│   ├── pages/
│   └── ...
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   └── .env
│
├── public/
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project

```bash
cd blog-application
```

### 3. Install frontend dependencies

```bash
npm install
```

### 4. Install backend dependencies

```bash
cd backend
npm install
```

### 5. Configure environment variables

Create a `.env` file inside the `backend` folder:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/blogApp
JWT_SECRET=your_secret_key
```

### 6. Start the backend

```bash
npm run dev
```

The backend will run on:

```text
http://localhost:5000
```

### 7. Start the frontend

Open another terminal in the main project folder and run:

```bash
npm run dev
```

The frontend will be available at the localhost URL provided by Vite.

## 🔐 Authentication

The application uses **JWT (JSON Web Token)** for authentication and authorization. Passwords are securely hashed before being stored in MongoDB.

## 🗄️ Database

MongoDB is used to store:

* User information
* Blog posts
* Post metadata
* Authentication-related data

## 🎯 Internship Project

This project was developed as **Task 4** during my Web Development Internship at **Syntecx Hub**, focusing on full-stack development, authentication, database integration, and CRUD functionality.

## 👩‍💻 Author

**Areeba**

Built as part of a hands-on web development internship project.
