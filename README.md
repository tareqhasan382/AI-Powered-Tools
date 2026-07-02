# AI-Powered Tools

## Overview

This is a Mini Full Stack Application that allows users to purchase AI-powered tools and items. It's built with Frontend (Next.js) and Backend (Express.js + MongoDB).

## Tech Stack

### Frontend
- **Next.js 16** (App Router)
- **TypeScript**
- **Tailwind CSS
- **Redux Toolkit (RTK Query) with Zustand**
- **React Hook Form
- **Zod** (Validation)
- **Lucide React** (Icons)

### Backend
- **Express.js**
- **TypeScript**
- **MongoDB** (Mongoose ODM)
- **JWT Authentication**
- **bcryptjs** (Password Hashing)
- **CORS**

## Project Structure

```
AI-Powered-Tools/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── modules/
│   │   │   ├── activities/
│   │   │   ├── ai/
│   │   │   ├── items/
│   │   │   ├── orders/
│   │   │   ├── reviews/
│   │   │   └── users/
│   │   ├── types/
│   │   └── utils/
│   ├── package.json
│   └── tsconfig.json
└── frontend/
    ├── app/
    │   ├── about/
    │   ├── ai/
    │   ├── blog/
    │   ├── checkout/
    │   ├── contact/
    │   ├── dashboard/
    │   ├── explore/
    │   ├── items/
    │   ├── login/
    │   ├── orders/
    │   ├── privacy/
    │   ├── signup/
    │   └── terms/
    ├── components/
    ├── dummy/
    ├── lib/
    ├── package.json
    └── tsconfig.json
```

## Features

### Frontend Features
- **Responsive UI with dark/light theme support
- Authentication (Login/Signup)
- Dashboard with Analytics, Orders, Items management
- Product browsing and purchasing
- AI tools generation
- User profile management
- Order history
- Admin dashboard for managing products, orders, and users

### Backend Features
- RESTful API with modular architecture
- JWT-based authentication
- Role-based access control (Admin, Manager, User)
- MongoDB integration
- Items, Orders, Users, Activities, Reviews management
- AI recommendations
- Default admin and demo users auto-created on startup


## Getting Started

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the backend directory with your MongoDB connection string:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/
   JWT_SECRET=your-jwt-secret-key
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

Backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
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

Frontend will run on `http://localhost:3000`

## Build

### Backend Build
```bash
cd backend
npm run build
npm start
```

### Frontend Build
```bash
cd frontend
npm run build
npm start
```

## API Endpoints

Key API endpoints available at `http://localhost:5000/api`:

- `/health` - Health check
- `/items` - Items management
- `/users` - User authentication and management
- `/orders` - Order management
- `/ai` - AI tools and recommendations
- `/activities` - User activities
- `/reviews` - Product reviews

## License

ISC