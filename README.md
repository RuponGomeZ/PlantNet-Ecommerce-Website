# 🌿 PlantNet E-commerce Website

[🌐 Live Site](https://plantnet-d1f24.web.app/)

## 📋 Overview

PlantNet is a modern, full-stack e-commerce platform specializing in plants and gardening products. It offers a seamless shopping experience with user roles including customers, sellers, and admins. The platform features secure authentication, product management, order processing, and payment integration.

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
