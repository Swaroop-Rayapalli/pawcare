# PawCare - Premium Pet Care Booking Platform
📖 Overview

**PawCare** is a full-stack pet care booking platform that streamlines the process of scheduling pet services, managing customer data, and tracking bookings. The application features a responsive frontend, a secure backend API, and a JSON-based database system for reliable data persistence.

---

✨ Features

Customer-Facing Features
- **Service Discovery**: Browse available pet care services with descriptions and pricing
- **Booking System**: Create bookings for pets with selected services, dates, and times
- **Customer Authentication**: Secure login/logout with session management
- **Customer Portal**: View booking history and manage registered pets
- **Feedback System**: Submit and view public feedback/rating for services

Admin Features
- **Admin Dashboard**: Full control panel for managing customers, pets, services, and bookings
- **User Authentication**: Secure admin login with password protection
- **Profile Management**: Update admin username and email
- **Password Security**: Password validation with complexity requirements
- **Booking Management**: Update booking status (pending, confirmed, completed, cancelled)
- **Data Export**: Export full database to Excel format for analysis
- **Service Management**: Add and manage available pet care services

Technical Features
- **Responsive Design**: Mobile-first interface working across all devices
- **RESTful API**: Well-structured endpoints for all operations
- **Rate Limiting**: Protection against API abuse
- **Security Headers**: Helmet.js for enhanced security
- **CORS Configuration**: Cross-origin support for hybrid Netlify + Render deployment
- **Session Management**: Express sessions with MemoryStore (local) or PostgreSQL/MySQL options
- **Email Notifications**: Booking confirmations and status updates sent via Nodemailer
- **Data Validation**: Express-validator for input sanitization

---
🛠️ Technologies

| Category | Technologies |
|----------|------------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Backend** | Node.js, Express.js |
| **Database** | JSON-based database (pawcare-data.json) with better-sqlite3 support |
| **API** | RESTful architecture with Express routing |
| **Authentication** | Express-session, bcrypt password hashing |
| **Validation** | express-validator |
| **Security** | Helmet.js, rate limiting, CORS |
| **Email** | Nodemailer |
| **Data Export** | exceljs for Excel generation |
| **Charts/Visualization** | Chart.js (imported, ready for use) |
| **Deployment** | Railway, Vercel, Netlify |

---
🚀 Setup & Installation

Prerequisites
- Node.js (v14 or higher)
- npm or yarn

1. Clone the Repository
```bash
git clone https://github.com/your-username/pawcare.git
cd pawcare
```

2. Install Dependencies
```bash
npm install
```

3. Environment Configuration
Create a `.env` file in the root directory:
```
PORT=3000
ADMIN_EMAIL=admin@pawcare.com
ADMIN_PASSWORD=PawCareAdmin2025!
SESSION_SECRET=pawcare-secret-key-change-this
```

4. Initialize the Database
```bash
npm run init-db
```
This will:
- Load default services (Pet Sitting, Dog Walking, Pet Boarding, Grooming, Vet Visits, Training Support)
- Create the default admin account

5. Run the Application
```bash
npm start
```

Or for development with auto-restart:
```bash
npm run dev
```

The server will start at `http://localhost:3000`

---
📖 API Endpoints

Health & Status
- `GET /api/health` - API health check

Authentication
- `POST /api/auth/login` - Admin login
- `POST /api/auth/logout` - Admin logout
- `GET /api/auth/check` - Check authentication status

Admin Account
- `PUT /api/admin/profile` - Update admin profile
- `PUT /api/admin/password` - Change admin password
- `POST /api/admin/forgot-password` - Request admin password reset

Customer Accounts
- `POST /api/customer/register` - Register a new customer account
- `POST /api/customer/login` - Customer login
- `POST /api/customer/logout` - Customer logout
- `GET /api/customer/check` - Check customer session status
- `POST /api/customer/forgot-password` - Request password reset email
- `PUT /api/customer/profile` - Update customer profile
- `PUT /api/customer/password` - Change customer password

Customers & Pets
- `GET /api/customers` - List all customers (Admin)
- `POST /api/customers` - Create new customer (also creates pet + booking)
- `GET /api/customer/bookings` - Get the logged-in customer's bookings

Services
- `GET /api/services` - List all services
- `GET /api/services/:id` - Get service by ID

Bookings
- `POST /api/bookings` - Create new booking
- `GET /api/bookings` - List all bookings (Admin)
- `GET /api/bookings/:id` - Get booking by ID
- `PUT /api/bookings/:id` - Update booking status
- `DELETE /api/bookings/:id` - Delete booking

Feedback
- `POST /api/feedback` - Submit feedback
- `GET /api/feedback` - Get all feedback (Admin)
- `GET /api/feedback/public` - Get public feedback

Export
- `GET /api/export/excel` - Export database to Excel

Static
- `GET /` - Serve frontend index page

---
🏃‍♂️ Running the Application

Development Mode
```bash
npm run dev
```
Starts the server on `http://localhost:3000` with hot-reload capability.

Production Mode
```bash
npm start
```
Starts the server in production mode.

Docker (if applicable)
N/A - Deploy directly to Railway, Vercel, or Netlify.

---
🌐 Deployment

Railway
The project includes `railway.json` for easy Railway deployment. Uses Nixpacks builder.

Vercel
Configure with `vercel.json`. API routes are rewrote to `/api/index.js`.
Frontend is deployed to Vercel; the backend runs as a server‑rendered Express.js API.

Netlify
Deploy the `public/` folder for the frontend and connect the backend as a separate service.

---
📸 Screenshots & Demonstration

Homepage
![PawCare Homepage](public/index.html) - Modern, responsive homepage with service showcase

Admin Dashboard
![PawCare Admin](public/admin.html) - Complete management interface for administrators

Booking Interface
![PawCare Booking](public/customer-login.html) - User-friendly booking form with service selection

Sample Data
- **6 Default Services**: Pet Sitting ($45/60min), Dog Walking ($25/30min), Pet Boarding ($75/1440min), Grooming ($60/90min), Vet Visits ($35/120min), Training Support ($50/60min)
- **Default Admin**: `admin` / `PawCareAdmin2025!`

---
🤖 AI Development Experience with CodeZero

During the development of PawCare, CodeZero was instrumental in accelerating development and ensuring code quality. Here are 5 specific tasks where CodeZero was used effectively:

1. **Database Architecture Design**
CodeZero helped design the JSON database schema in `database-json.js`, ensuring proper data modeling for customers, pets, services, bookings, users, and feedback. The agent assisted in creating CRUD operations that maintain data integrity and provide seamless read/write operations.

2. **API Route Implementation**
CodeZero implemented the complete RESTful API in `server.js`, including:
- Authentication routes with rate limiting
- Customer and admin management endpoints
- Booking creation and status update functionality
- Feedback submission and retrieval systems
- Excel export functionality for database export

3. **Frontend Integration**
CodeZero connected the frontend (`public/`) with the backend API, ensuring:
- CORS configuration for hybrid Netlify + Render deployment
- Static file serving with proper MIME types for mobile compatibility
- Responsive design integration across all HTML pages
- JavaScript fetch interactions with the API

4. **Security Hardening**
CodeZero enhanced application security by:
- Configuring Helmet.js with appropriate CSP settings
- Implementing rate limiting on authentication and booking endpoints
- Adding password validation with complexity requirements
- Setting up secure session management with multiple store options (MemoryStore, PostgreSQL, MySQL)

5. **Deployment Configuration**
CodeZero set up deployment configurations for multiple platforms:
- `Procfile` for Railway/Heroku deployment
- `vercel.json` for Vercel deployment with API route rewrites
- `railway.json` for Railway Nixpacks configuration
- CORS configuration supporting cross-domain cookies

---
👤 Author

Developed with ❤️ using CodeZero AI assistance.

**Connect & Discuss**:
- Feel free to explore the codebase, contribute, or ask questions about the implementation.
- This project demonstrates modern full-stack development practices with a focus on maintainability, security, and scalability.

---
🔧 Future Enhancements

- **Database Migration**: Replace JSON database with PostgreSQL for production scaling
- **Payment Integration**: Stripe/PayPal integration for service payments
- **Notification System**: SMS notifications via Twilio
- **Advanced Booking**: Calendar integration and availability checking
- **User Accounts**: Customer registration and profile management
- **Mobile App**: React Native or Flutter mobile application
- **Analytics**: Dashboard with booking trends and revenue charts