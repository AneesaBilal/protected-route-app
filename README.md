# React Protected Routes

A simple React application demonstrating client-side routing and route protection using **React Router DOM** and the **Context API**. The project includes Home, About, Login, and Dashboard pages, where the Dashboard route is accessible only to authenticated users.

---

## Features

- Home page
- About page
- Login page
- Protected Dashboard route
- React Router DOM for navigation
- Context API for authentication state management
- Redirects unauthenticated users to the Login page
- Logout functionality

---

## Technologies Used

- React
- Vite
- React Router DOM
- Context API
- JavaScript
- CSS

---

## Folder Structure

```
src/
│
├── components/
│   ├── Navbar.jsx
│   └── ProtectedRoute.jsx
│
├── context/
│   └── AuthContext.jsx
│
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Login.jsx
│   └── Dashboard.jsx
│
├── App.jsx
├── main.jsx
└── index.css
```

---

## Installation

1. Clone the repository

```bash
git clone <repository-url>
```

2. Navigate to the project folder

```bash
cd protected-route-app
```

3. Install dependencies

```bash
npm install
```

4. Start the development server

```bash
npm run dev
```

5. Open your browser and visit

```
http://localhost:5173
```

---

## How It Works

- Users can freely access the Home and About pages.
- Attempting to visit the Dashboard without authentication redirects the user to the Login page.
- Clicking the Login button updates the authentication state using the Context API.
- Once authenticated, the Dashboard becomes accessible.
- Clicking Logout clears the authentication state and restricts access to the Dashboard again.

---

## Learning Objectives

This project demonstrates:

- React Router DOM
- Protected Routes
- Context API
- Authentication Flow
- Conditional Rendering
- Navigation using React Router

---

## Future Improvements

- JWT Authentication
- Local Storage Persistence
- Firebase Authentication
- Supabase Authentication
- Role-Based Authorization
- User Registration
- API Integration

---

## License

This project is created for learning purposes.