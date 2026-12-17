# PawCare - Premium Pet Care Booking Platform
📖 Description

**PawCare** is a full-stack pet care booking platform that streamlines the process of scheduling pet services, managing customer data, and tracking bookings. The application features a responsive frontend, a secure backend API, and a JSON-based database system for reliable data persistence.

---

## ✨ Features

### Customer-Facing Features
- **Service Discovery**: Browse available pet care services with descriptions and pricing
- **Booking System**: Create bookings for pets with selected services, dates, and times
- **Customer Authentication**: Secure login/logout with session management
- **Customer Portal**: View booking history and manage registered pets
- **Feedback System**: Submit and view public feedback/rating for services

### Admin Features
- **Admin Dashboard**: Full control panel for managing customers, pets, services, and bookings
- **User Authentication**: Secure admin login with password protection
- **Profile Management**: Update admin username and email
- **Password Security**: Password validation with complexity requirements
- **Booking Management**: Update booking status (pending, confirmed, completed, cancelled)
- **Data Export**: Export full database to Excel format for analysis
- **Service Management**: Add and manage available pet care services

### Technical Features
- **Responsive Design**: Mobile-first interface working across all devices
- **RESTful API**: Well-structured endpoints for all operations
- **Rate Limiting**: Protection against API abuse
- **Security Headers**: Helmet.js for enhanced security
- **CORS Configuration**: Cross-origin support for hybrid Vercel + Render deployment
- **Session Management**: Express sessions with MemoryStore (local) or PostgreSQL/MySQL options
- **Email Notifications**: Booking confirmations and status updates sent via Nodemailer
- **Data Validation**: Express-validator for input sanitization

---
## 🛠️ Technologies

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
| **Charts/Visualization** | Chart.js|
| **Deployment** |Vercel, Render|

---
## 🚀 Setup & Installation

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
## 📖 API Endpoints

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
### 🌐 Deployment

PawCare uses a separate frontend and backend deployment architecture.

Frontend – Vercel

Deploy the React application through GitHub integration.
Configure the production API URL using environment variables.
Configure vercel.json for React Router navigation.
Enable automatic deployments.

Backend – Render

Deploy the Node.js and Express.js application as a Web Service.
Configure the build command: npm install.
Configure the start command: npm start.
Set environment variables through Render.
Configure CORS for the Vercel frontend.
Attach a persistent disk for SQLite database storage.


Sample Data
- **6 Default Services**: Pet Sitting ($45/60min), Dog Walking ($25/30min), Pet Boarding ($75/1440min), Grooming ($60/90min), Vet Visits ($35/120min), Training Support ($50/60min)
- **Default Admin**: `admin` / `PawCareAdmin2025!`

---
## 🤖 AI Development Experience with CodeZero

During the development of PawCare, CodeZero assisted in accelerating development, improving code quality, designing application architecture, and implementing full-stack functionality.
The following are five key areas where AI-assisted development contributed to the project:

### 1. Database Architecture and Management

CodeZero assisted in designing the relational database architecture using SQLite 3 and `better-sqlite3`.

Key contributions included:
- Designing database tables for users, pets, services, appointments, and feedback.
- Defining primary keys, foreign keys, and table relationships.
- Implementing database initialization and connection management.
- Developing CRUD operations for database records.
- Maintaining data integrity through database constraints and validation.
- Improving database query organization and error handling.

### 2. RESTful API Development

CodeZero assisted in developing the backend API using Node.js and Express.js.

Key contributions included:
- Implementing RESTful API routes and controllers.
- Developing user registration and login endpoints.
- Implementing JWT-based authentication.
- Creating customer and administrator management endpoints.
- Developing pet profile management APIs.
- Implementing service management and appointment booking functionality.
- Creating appointment status update and cancellation endpoints.
- Adding request validation and centralized error handling.

### 3. Frontend and Backend Integration

CodeZero assisted in connecting the React.js frontend with the Express.js backend.

Key contributions included:
- Integrating frontend components with backend REST APIs.
- Implementing API requests using Axios.
- Managing authentication tokens and user sessions.
- Connecting customer and administrator dashboards with database-backed APIs.
- Implementing loading states, error messages, and form validation.
- Configuring CORS for cross-origin communication between Vercel and Render.
- Improving responsive layouts across desktop, tablet, and mobile devices.

### 4. Security and Application Hardening

CodeZero assisted in strengthening application security and implementing appropriate backend protections.

Key contributions included:
- Implementing password hashing using bcrypt.
- Configuring JWT-based authentication and authorization.
- Implementing role-based access control for customers and administrators.
- Protecting private API endpoints using authentication middleware.
- Adding input validation and sanitization.
- Configuring Helmet.js security headers.
- Implementing rate limiting for sensitive authentication endpoints.
- Managing sensitive credentials through environment variables.
- Configuring secure CORS policies.

### 5. Testing, Debugging, and Deployment

CodeZero assisted in testing application workflows, identifying bugs, and preparing deployment configurations.

Key contributions included:
- Debugging frontend and backend integration issues.
- Testing REST API endpoints using Postman.
- Validating SQLite database operations.
- Testing authentication and authorization workflows.
- Identifying and fixing application errors.
- Preparing Vercel configuration for frontend deployment.
- Preparing Render configuration for backend deployment.
- Configuring production environment variables.
- Setting up persistent disk storage for SQLite database files on Render.
- Preparing project documentation and deployment instructions.

### AI-Assisted Development Approach

CodeZero was used as a development assistant to improve productivity, troubleshoot implementation issues, and support code organization. Generated code and suggestions were reviewed and tested as part of the development process.
