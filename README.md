# 🛴 ScootWise: Cloud-Based Electric Scooter Fleet & Mobility Management Platform

## 🚀 ScootWise
Author: Karim Chebbi


## 🎯 What You're Aiming For

ScootWise is a modern, cloud-based web system designed to solve real-world urban mobility challenges.
This project demonstrates mastery of:

Software engineering principles
Cloud deployment (Vercel + Render + MongoDB Atlas)
Real-time systems (Socket.IO)
Independent problem-solving
Full-stack MERN architecture

It provides a production-ready SaaS platform for managing electric scooter fleets in smart cities.

## 1️⃣ Real-World Problem & Research Justification

## 🚨 Problem

Urban electric scooter systems face multiple operational challenges:

Lack of real-time fleet visibility
Inefficient scooter distribution
Theft and misuse of scooters
Poor maintenance tracking systems
No live ride monitoring for operators
Fragmented data across systems

These issues reduce profitability for companies and negatively affect user experience and safety.

## 💡 Solution


ScootWise (https://scootwise-frontend.vercel.app/login) is a cloud-native mobility platform that enables:

### 🚴 Real-time scooter tracking using WebSockets (Socket.IO)

### 📍 Live ride monitoring and cost calculation

### 🛠️ Maintenance reporting and issue tracking system

### 📊 Admin dashboard for fleet analytics

### 🔐 Secure authentication with role-based access control

### ☁️ Scalable cloud deployment architecture

### 📚 Research / Industry Context


Modern micro-mobility platforms (e.g., Lime, Bird) rely heavily on:


Real-time GPS tracking systems
Cloud-based fleet orchestration
Event-driven architectures
Scalable NoSQL databases

ScootWise replicates these concepts using modern open-source technologies (MERN + Socket.IO).

See [About ScootWise](https://scootwise-frontend.vercel.app/about)

## 2️⃣ System Architecture & Technology Choices

## 🏗️ Architecture Diagram


                 ┌────────────────────────────┐
                 │        FRONTEND            │
                 │   React + Vite + Tailwind │
                 └─────────────┬──────────────┘
                               │
                 REST API + Socket.IO
                               │
                 ┌─────────────▼──────────────┐
                 │         BACKEND            │
                 │ Node.js + Express + JWT   │
                 │ Socket.IO Real-Time Engine│
                 └─────────────┬──────────────┘
                               │
               ┌───────────────┴───────────────┐
               ▼                               ▼
     ┌──────────────────────┐      ┌──────────────────────┐
     │      DATABASE        │      │   REAL-TIME LAYER    │
     │   MongoDB Atlas      │      │     Socket.IO        │
     └──────────────────────┘      └──────────────────────┘

    
## ⚙️ Technology Stack

Frontend
React (Vite)
Tailwind CSS
Axios
Socket.IO Client
React Router
Backend
Node.js
Express.js
MongoDB + Mongoose
JWT Authentication
Socket.IO (real-time engine)
Database
MongoDB Atlas (cloud database)
Deployment
Vercel → Frontend
Render → Backend
MongoDB Atlas → Database

## 🧠 Justification of Choices

React + Vite → fast UI rendering & modern developer experience
Node.js + Express → scalable REST API architecture
MongoDB → flexible schema for rides, scooters, and users
Socket.IO → real-time scooter tracking and ride updates
Cloud deployment → scalability, availability, and production readiness

## 3️⃣ Application Development & Implementation

### Front-end Github repo : https://github.com/karim-chebbi/scootwise-frontend.git
### Back-end Github repo : https://github.com/karim-chebbi/scootwise-backend.git


ScootWise follows a modular and scalable architecture:

🔧 Backend Structure

MVC architecture (Models / Controllers / Routes)
Middleware-based authentication (JWT + RBAC)
Service-based logic separation
Socket.IO event system for real-time updates

## 🚴 Core Features

User System
Registration / Login
JWT authentication
Role-based access (Rider / Admin / Technician)
Scooter Management
Add / update / remove scooters
Track status (AVAILABLE / IN_RIDE / MAINTENANCE)
Battery and GPS tracking simulation
Ride System
Start / End ride
Real-time duration tracking
Dynamic cost calculation
Ride history storage
Maintenance System
Report scooter issues
Track repair status
Maintenance dashboard
Real-Time System
Live scooter tracking via Socket.IO
Ride room events
Instant status updates

## 🔐 Security Implementation

JWT authentication
Password hashing (bcrypt)
CORS protection
Role-based authorization
Environment variable protection

## ⚙️ CI/CD

GitHub → Auto deployment
Render → Backend deployment
Vercel → Frontend deployment
MongoDB Atlas → managed DB


## 4️⃣ Cloud Deployment

## 🌐 Live Architecture

Frontend: Vercel
Backend: Render
Database: MongoDB Atlas
Real-time layer: Socket.IO

## 🚀 Public Access

### Frontend: https://scootwise-frontend.vercel.app

### Backend: https://scootwise-backend.onrender.com

## 📡 Deployment Flow

Code pushed to GitHub
Vercel auto-builds frontend
Render auto-deploys backend
MongoDB Atlas stores persistent data
Socket.IO handles real-time communication

## 5️⃣ Documentation & Presentation

## 📄 Documentation

This project includes:

System design documentation (PRD)
Architecture diagrams
Backend API structure
Frontend UI structure
Deployment guide

## 🎤 Presentation

A 10-minute demo presentation includes:

Project introduction
Problem explanation
Live demo (login, ride, tracking)
Admin dashboard overview
Socket.IO real-time updates
Deployment architecture explanation

## 🌟 Conclusion

ScootWise is a production-ready smart mobility platform that simulates real-world scooter fleet management systems used in modern smart cities.

It demonstrates:

Real-time distributed system design
Full-stack MERN development
Cloud deployment strategy
Scalable SaaS architecture

🚀 ScootWise is not just a project — it's a real-world SaaS system prototype ready for production scaling.
