# 🌍 Ni-Swarth: NGO Discovery & Donation Platform

> A full-stack platform that connects donors, volunteers, and NGOs through a centralized ecosystem for donations, volunteering opportunities, campaigns, and community engagement.

## Overview

Ni-Swarth is a social impact platform designed to bridge the gap between individuals willing to contribute and organizations working toward meaningful causes. The platform enables users to discover NGOs, make donations, participate in volunteering opportunities, and engage in community-driven campaigns through a seamless and user-friendly interface.

By integrating location-based NGO discovery, secure authentication, donation management, volunteer coordination, and campaign administration, Ni-Swarth promotes transparency, accessibility, and social participation.

---

## Key Features

### Authentication & User Management

* Secure user registration and login
* JWT-based authentication
* Google OAuth integration using NextAuth
* Role-based access control

  * Donor
  * Volunteer
  * NGO Administrator

### NGO Discovery

* Search and browse NGOs
* Filter NGOs by category and location
* View detailed NGO profiles
* Discover nearby NGOs using geolocation

### Donation Management

* Donation tracking system
* Donation history management
* Contribution records
* Campaign-based donations

### Volunteer Management

* Volunteer registration
* Event participation tracking
* Volunteer opportunity listings
* NGO-volunteer coordination

### Campaign & Event Management

* Fundraising campaign creation
* Event organization and registration
* Campaign progress tracking
* Community engagement features

### Location-Based Recommendations

* Browser Geolocation API
* OpenStreetMap integration
* Distance calculation using Haversine Formula
* Nominatim geocoding services

### Interactive Dashboards

* Donor Dashboard
* Volunteer Dashboard
* NGO Dashboard
* Activity and contribution tracking

---

## Technology Stack

### Frontend

* Next.js 15
* React 19
* TypeScript
* Tailwind CSS
* shadcn/ui
* Radix UI
* Framer Motion
* React Hook Form
* Zod

### Backend

* Node.js
* Express.js
* RESTful APIs
* JWT Authentication
* bcryptjs
* express-async-handler
* dotenv
* CORS

### Database

* MongoDB
* Mongoose ODM

### Machine Learning

* Python
* Recommendation System
* NGO Recommendation Engine
* Data Processing & Analytics

### Maps & Geolocation

* Leaflet
* React Leaflet
* OpenStreetMap
* Nominatim Geocoding
* Browser Geolocation API
* Haversine Distance Formula

### Authentication & Security

* NextAuth
* Google OAuth
* JWT Tokens
* Password Hashing

### Deployment & Tools

* Vercel
* GitHub
* npm
* TypeScript

---

## System Architecture

```mermaid
flowchart TD

U[Users<br/>Donors • Volunteers • NGOs]

F[Frontend<br/>Next.js + React + TypeScript]

B[Backend API<br/>Node.js + Express.js]

DB[(MongoDB)]

ML[Python Recommendation Engine]

AUTH[Authentication<br/>JWT + Google OAuth]

MAPS[Maps & Geolocation<br/>OpenStreetMap + Nominatim]

U --> F

F --> B

B --> DB

B <--> ML

B --> AUTH

B --> MAPS
```

---

## Project Workflow

1. Users register or log in securely.
2. The frontend communicates with backend REST APIs.
3. The backend manages authentication, NGOs, donations, campaigns, and volunteers.
4. MongoDB stores application data.
5. The Python recommendation engine processes NGO-related data and generates recommendations.
6. Location services provide nearby NGO suggestions.
7. Users can donate, volunteer, or participate in campaigns.

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/shashwatthapliyal/Ni-Swarth.git
cd Ni-Swarth
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

NEXTAUTH_SECRET=your_nextauth_secret
```

### Run the Application

Frontend

```bash
npm run dev
```

Backend

```bash
cd backend
npm install
npm start
```

---

## Future Enhancements

* AI-powered NGO recommendations
* Integrated payment gateway
* NGO verification system
* Real-time notifications
* Chat system for NGO-volunteer communication
* Analytics dashboard
* Mobile application support

---

## Impact

Ni-Swarth simplifies the process of discovering NGOs, donating to social causes, participating in volunteering activities, and managing campaigns through a unified digital platform. The project promotes transparency, accessibility, and stronger community engagement while helping NGOs reach a broader audience.

---

## Author

**Shashwat Thapliyal**

* LinkedIn: https://www.linkedin.com/in/shashwat-thapliyal-0a799a295
* GitHub: https://github.com/shashwatthapliyal

---

⭐ If you found this project useful, consider giving it a star.
