# Property Listing Website

A full-stack property listing application built with React, Node.js, Express, and MongoDB.

## Features

- **User Portal**: Browse, search, and filter properties.
- **Admin Dashboard**: Manage property listings (Add, Edit, Delete).
- **Authentication**: Secure login/registration for users and admins.
- **Responsive Design**: Works on mobile, tablet, and desktop.

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (Local or Atlas)

## Setup Instructions

### 1. Backend Setup

1. Navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file (already created) with your MongoDB URI and JWT Secret.
4. Start the server:
   ```bash
   npm start
   ```
   The server will run on `http://localhost:5000`.

### 2. Frontend Setup

1. Open a new terminal and navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   The application will open at `http://localhost:5173`.

## Usage

1. **Register** a new account.
   - Select "User" to browse properties.
   - Select "Admin" to manage properties.
2. **Login** with your credentials.
3. **Admins** can access the dashboard to add new properties with images.
4. **Users** can view property details and contact agents.

## Tech Stack

- **Frontend**: React.js, Vite, React Router, Axios
- **Backend**: Node.js, Express.js, MongoDB, Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Styling**: Modern CSS
