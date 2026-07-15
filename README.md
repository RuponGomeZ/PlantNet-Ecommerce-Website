# 🌿 PlantNet E-commerce Website

[🌐 Live Site](https://plantnet-d1f24.web.app/)

## 📋 Overview

PlantNet is a modern, full-stack e-commerce platform specializing in plants and gardening products. It offers a seamless shopping experience with user roles including customers, sellers, and admins.

## ✨ Features

- 🔐 User authentication with JWT and role-based access control (Customer, Seller, Admin)
- 🛍️ Product catalog with search and filtering
- 📦 Seller inventory management
- 📋 Order placement and tracking
- 💳 Payment processing via Stripe
- 📧 Email notifications using Nodemailer
- 📊 Admin dashboard with user and order management
- 📱 Responsive and user-friendly UI

## 🛠️ Technologies Used

- **Frontend:** React, Tailwind CSS, Vite
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas
- **Authentication:** JWT
- **Payment Gateway:** Stripe
- **Email Service:** Nodemailer
- **Deployment:** Firebase Hosting

## 📦 Dependencies

### Client Dependencies

#### Core Framework & UI
- **react** (^18.3.1) - UI library
- **react-dom** (^18.3.1) - React DOM rendering
- **react-router-dom** (^6.23.0) - Client-side routing

#### Styling & UI Components
- **tailwindcss** (^3.4.17) - Utility-first CSS framework
- **daisyui** (^4.12.23) - Tailwind CSS component library
- **@headlessui/react** (^2.2.0) - Unstyled, accessible UI components
- **react-icons** (^5.4.0) - Icon library

#### State Management & Data Fetching
- **@tanstack/react-query** (^5.62.11) - Server state management
- **axios** (^1.7.9) - HTTP client

#### Payment & Authentication
- **@stripe/react-stripe-js** (^3.1.1) - Stripe React components
- **@stripe/stripe-js** (^5.5.0) - Stripe JavaScript library
- **firebase** (^11.1.0) - Firebase services (authentication & hosting)

#### Utilities & Enhancements
- **react-helmet-async** (^2.0.5) - Manage document head
- **react-hot-toast** (^2.4.1) - Toast notifications
- **react-spinners** (^0.15.0) - Loading spinners
- **react-date-range** (^2.0.1) - Date range picker
- **recharts** (^2.15.0) - Chart library
- **prop-types** (^15.8.1) - Runtime type checking

### Client Dev Dependencies

#### Build & Development
- **vite** (^6.0.5) - Frontend build tool
- **@vitejs/plugin-react** (^4.3.4) - Vite React plugin

#### Code Quality
- **eslint** (^9.17.0) - JavaScript linter
- **@eslint/js** (^9.17.0) - ESLint configuration
- **eslint-plugin-react** (^7.37.2) - React ESLint plugin
- **eslint-plugin-react-hooks** (^5.0.0) - React hooks ESLint plugin
- **eslint-plugin-react-refresh** (^0.4.16) - React refresh ESLint plugin

#### Styling Tools
- **postcss** (^8.4.49) - CSS transformation tool
- **autoprefixer** (^10.4.20) - Add vendor prefixes to CSS

#### TypeScript Support
- **@types/react** (^18.3.18) - React TypeScript types
- **@types/react-dom** (^18.3.5) - React DOM TypeScript types
- **globals** (^15.14.0) - Global type definitions

## 🚀 Getting Started

### Prerequisites

- Node.js (v16+)
- MongoDB Atlas account
- Stripe account
- Gmail account for email notifications

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/RuponGomeZ/PlantNet-Ecommerce-Website.git
   cd PlantNet-Ecommerce-Website
   ```

2. Install server dependencies:

   ```bash
   cd server
   npm install
   ```

3. Install client dependencies:

   ```bash
   cd ../client
   npm install
   ```

4. Create a `.env` file in the `server` directory with the following variables:

   ```
   DB_USER=your_mongodb_username
   DB_PASS=your_mongodb_password
   ACCESS_TOKEN_SECRET=your_jwt_secret_key
   PAYMENT_SECRET_KEY=your_stripe_secret_key
   NODEMAILER_USER=your_email@gmail.com
   NODEMAILER_PASS=your_email_app_password
   NODE_ENV=development
   PORT=9000
   ```

### Running the Application

1. Start the backend server:

   ```bash
   cd server
   npm start
   ```

2. Start the frontend development server:

   ```bash
   cd ../client
   npm run dev
   ```

3. Open your browser and navigate to `http://localhost:5173` to use the app.

## 📁 Folder Structure

- `client/` - React frontend source code
- `server/` - Express backend source code
- `server/.env` - Environment variables (not committed to git)
