<div align="center">
  <h1>🐾 Catferia Task Manager</h1>
  <p>A full-stack task management application built with SvelteKit and Node.js.</p>
</div>

---

## Overview

Catferia is a modern task management application designed with a sleek UI on the frontend, powered by a robust Node.js and MongoDB backend. It features secure user authentication (JWT), task creation and tracking, and a responsive design tailored for a great user experience.

## Features

- **User Authentication:** Secure signup, login, and session management using JWT.
- **Task Management:** Create, update, and manage your daily tasks.
- **Responsive UI:** A mobile-first, modern design powered by Framework7.
- **File Uploads:** Upload and process images using Multer and Sharp.
- **Data Visualization:** View task insights with D3.js.

## Technology Stack

### Frontend (Client-side)

- **SvelteKit & Svelte 4:** Modern, reactive frontend framework.
- **Vite:** Next-generation frontend tooling.
- **Framework7:** Mobile-first UI components for a native app feel.
- **D3.js & Moment.js:** Data visualization and time manipulation.
- **Axios:** Promise-based HTTP client.

### Backend (Server-side)

- **Node.js & Express:** Fast, scalable web server.
- **MongoDB & Mongoose:** NoSQL database for flexible data storage.
- **JWT (JSON Web Tokens):** Secure authentication and session management.
- **Bcrypt:** Password hashing and security.
- **Multer & Sharp:** Image upload handling and processing.

---

## System Requirements

To run this project locally, ensure you have the following installed:

- **Node.js:** (v18.0.0 or higher recommended) - [Download Node.js](https://nodejs.org/)
- **npm:** (comes with Node.js)
- **MongoDB:** A running local MongoDB instance or a cloud database like [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).

---

## Getting Started

Follow these instructions to get the project up and running on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/CarageaAdrian/catferia.git
cd catferia
```

### 2. Backend Setup

Navigate to the backend directory, install dependencies, and configure the environment variables.

```bash
cd backend
npm install
```

**Environment Variables:**
Create a `.env` file in the `backend` directory based on the provided `.env.example`:

```env
DB_CONNECTION=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
PORT=8080 # Optional, defaults to 8080
```

**Start the Backend Server:**

```bash
# For development (uses nodemon)
npm run dev

# For production
npm start
```

The backend server will run on `http://localhost:8080`.

### 3. Frontend Setup

Open a new terminal window/tab, navigate to the frontend directory, and install dependencies.

```bash
cd frontend
npm install
```

**Start the Frontend Development Server:**

```bash
npm run dev
```

The frontend application will run on `http://localhost:5173`.

---

## Project Structure

```text
catferia/
├── backend/                  # Express.js REST API
│   ├── src/
│   │   ├── controllers/      # Route logic
│   │   ├── database/         # MongoDB connection config
│   │   ├── middleware/       # Custom Express middlewares (e.g., Auth)
│   │   ├── models/           # Mongoose schemas (User, Task)
│   │   ├── routers/          # API endpoints
│   │   └── server.js         # Entry point for backend
│   ├── .env.example          # Template for environment variables
│   └── package.json
└── frontend/                 # SvelteKit Application
    ├── src/
    │   ├── lib/              # Reusable Svelte components and utilities
    │   ├── routes/           # Pages (login, register, tasks, forgot)
    │   └── app.html          # Main HTML template
    ├── static/               # Static assets
    ├── svelte.config.js      # Svelte configuration
    ├── vite.config.js        # Vite configuration
    └── package.json
```

## Authentication Flow

The application uses JWT (JSON Web Tokens) stored securely in `httpOnly` cookies for managing user sessions. Upon successful login or registration, the backend issues a token, ensuring secure communication for protected routes like creating and viewing tasks.
