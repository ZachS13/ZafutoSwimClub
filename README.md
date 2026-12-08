
# Swim Lesson Management System

## Overview

A full-stack web application designed to manage swim lesson scheduling,
swimmer registration, electronic waivers, and payments.

Parents and guardians can view available lessons, register their children
for Levels 1–3, sign liability waivers, and either pay online through
Square or choose to pay cash at the lesson.

The application will include an administrative dashboard that allows
instructors to manage lesson availability, registered swimmers,
parent contact information, signed waivers, and payment records.

## Project Status

Currently in planning and initial development.

## Features

### Public Website

- Responsive website for desktop and mobile devices
- Homepage with swimming pictures and business information
- About section with instructor information and qualifications
- Lesson descriptions, pricing, and duration
- Interactive availability calendar
- Frequently asked questions
- Contact information

### Lesson Registration

- Level 1, Level 2, and Level 3 swim lessons
- Date and time selection
- Real-time lesson availability
- Configurable lesson capacity
- Parent or guardian contact information
- Swimmer registration information
- Emergency contact information
- Electronic liability waiver signing
- Registration confirmation
- Prevention of duplicate registrations and overbooking

### Payment Processing

- Square payment integration
- Secure online credit and debit card payments
- Option to pay cash at the lesson
- Automatic Square customer creation
- Payment confirmation
- Payment status tracking
- Refund management
- Square webhook integration
- No duplicate entry of customer information

### Administrative Dashboard

- Secure administrator authentication
- View and manage registered swimmers
- View parent and guardian contact information
- Create, modify, and cancel lessons
- Manage calendar availability
- Configure lesson capacity
- View signed waivers
- Track online and cash payments
- Mark cash payments as received
- View upcoming lessons
- Manage cancellations and refunds
- Export lesson rosters
- Track swimmer attendance

## Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | MySQL |
| Styling | CSS |
| Payment Processing | Square Payments API |
| Payment Interface | Square Web Payments SDK |
| Customer Management | Square Customers API |
| Payment Synchronization | Square Webhooks |
| Authentication | Session-based Authentication |
| Version Control | Git, GitHub |

## System Architecture

```mermaid
flowchart TD
    P[Parent or Guardian] --> F[React Website]
    A[Administrator] --> D[Admin Dashboard]

    F --> B[Node.js / Express API]
    D --> B

    B --> M[(MySQL Database)]
    B --> W[Private Waiver Storage]

    F --> S[Square Web Payments SDK]
    S -->|Payment Token| F

    B -->|Customers API| Q[Square]
    B -->|Payments API| Q
    Q -->|Webhooks| B
```

The MySQL database will serve as the source of truth for lesson
availability, swimmer information, registrations, and waivers.

Square will be used primarily for customer management and online
payment processing rather than lesson scheduling.

## Registration Process

1. Parent selects a swimming level.
2. Parent selects an available date and time.
3. Backend verifies availability and temporarily reserves a spot.
4. Parent enters their contact information.
5. Parent enters the swimmer's information.
6. Parent reviews and signs the liability waiver.
7. Parent selects a payment method.
   - Pay online through Square.
   - Pay cash at the lesson.
8. Backend confirms the registration.
9. Parent receives a registration confirmation.

All registration information will be collected directly through the
website. Necessary customer information will be sent to Square
through the backend, eliminating the need to enter information twice.

## Database Design

### Entity Relationship Diagram

```mermaid
erDiagram
    PARENTS ||--o{ SWIMMERS : registers
    SWIMMERS ||--o{ REGISTRATIONS : has
    LESSON_LEVELS ||--o{ LESSON_SESSIONS : defines
    LESSON_SESSIONS ||--o{ REGISTRATIONS : contains
    REGISTRATIONS ||--o{ WAIVERS : requires
    REGISTRATIONS ||--o{ PAYMENTS : has
```

### Parents

Stores parent and guardian contact information.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| first_name | VARCHAR | Parent first name |
| last_name | VARCHAR | Parent last name |
| email | VARCHAR | Email address |
| phone | VARCHAR | Phone number |
| square_customer_id | VARCHAR | Associated Square customer ID |
| created_at | DATETIME | Record creation date |

### Swimmers

Stores information about registered swimmers.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| parent_id | INT | Foreign key to parents |
| first_name | VARCHAR | Swimmer first name |
| last_name | VARCHAR | Swimmer last name |
| date_of_birth | DATE | Swimmer date of birth |
| emergency_contact | VARCHAR | Emergency contact information |
| notes | TEXT | Additional relevant information |
| created_at | DATETIME | Record creation date |

### Lesson Levels

Stores information about the three swimming levels.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| name | VARCHAR | Level 1, Level 2, or Level 3 |
| description | TEXT | Lesson description |
| price_cents | INT | Lesson price in cents |
| duration_minutes | INT | Lesson duration |
| active | BOOLEAN | Whether the level is offered |

### Lesson Sessions

Stores individual scheduled swim lessons.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| level_id | INT | Foreign key to lesson levels |
| start_at | DATETIME | Lesson start date and time |
| end_at | DATETIME | Lesson end date and time |
| capacity | INT | Maximum number of swimmers |
| status | VARCHAR | Session status |
| created_at | DATETIME | Record creation date |

### Registrations

Associates swimmers with scheduled lesson sessions.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| swimmer_id | INT | Foreign key to swimmers |
| session_id | INT | Foreign key to lesson sessions |
| status | VARCHAR | Registration status |
| price_cents | INT | Agreed registration price |
| hold_expires_at | DATETIME | Temporary reservation expiration |
| created_at | DATETIME | Registration creation date |

### Waivers

Stores signed liability waiver information.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| registration_id | INT | Foreign key to registrations |
| signed_by | VARCHAR | Parent or guardian signature |
| signed_at | DATETIME | Date and time signed |
| waiver_version | VARCHAR | Version of the signed waiver |
| document_key | VARCHAR | Private waiver storage location |

### Payments

Stores online and cash payment information.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| registration_id | INT | Foreign key to registrations |
| method | VARCHAR | CARD or CASH |
| amount_cents | INT | Payment amount in cents |
| status | VARCHAR | Payment status |
| square_payment_id | VARCHAR | Associated Square transaction |
| idempotency_key | VARCHAR | Unique payment attempt identifier |
| paid_at | DATETIME | Payment completion date |
| created_at | DATETIME | Record creation date |

### Administrators

Stores authorized administrative accounts.

| Field | Type | Description |
|-------|------|-------------|
| id | INT | Primary key |
| first_name | VARCHAR | Administrator first name |
| last_name | VARCHAR | Administrator last name |
| email | VARCHAR | Administrator email |
| password_hash | VARCHAR | Secure password hash |
| role | VARCHAR | Administrator permissions |
| created_at | DATETIME | Account creation date |

## Registration Statuses

| Status | Description |
|--------|-------------|
| PENDING | Registration is awaiting completion |
| CONFIRMED | Registration has been accepted |
| EXPIRED | Temporary reservation has expired |
| CANCELLED | Registration has been cancelled |

## Payment Statuses

| Status | Description |
|--------|-------------|
| PENDING | Online payment processing or cash payment outstanding |
| PAID | Payment successfully received |
| FAILED | Payment was unsuccessful |
| CANCELLED | Payment was cancelled |
| PARTIALLY_REFUNDED | A portion of the payment was refunded |
| REFUNDED | Payment has been fully refunded |

Registration and payment statuses are managed independently.

A swimmer can have a confirmed registration while their cash
payment remains pending.

## API Endpoints

### Lesson Levels

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/levels | Retrieve all lesson levels |
| GET | /api/levels/:id | Retrieve a specific lesson level |

### Lesson Sessions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/sessions | Retrieve available lesson sessions |
| GET | /api/sessions/:id | Retrieve a specific session |
| POST | /api/admin/sessions | Create a lesson session |
| PATCH | /api/admin/sessions/:id | Update a lesson session |

### Registrations

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/registrations | Create a pending registration |
| GET | /api/registrations/:id | Retrieve an authorized registration |
| POST | /api/registrations/:id/waiver | Submit a signed waiver |
| POST | /api/registrations/:id/pay | Process an online payment |
| POST | /api/registrations/:id/cash | Confirm a cash registration |

### Square Integration

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/webhooks/square | Receive Square webhook events |

### Administration

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/admin/login | Administrator login |
| POST | /api/admin/logout | Administrator logout |
| GET | /api/admin/registrations | Retrieve all registrations |
| GET | /api/admin/swimmers | Retrieve all swimmers |
| GET | /api/admin/parents | Retrieve parent information |
| GET | /api/admin/payments | Retrieve payment information |
| GET | /api/admin/waivers/:id | Retrieve a signed waiver |
| PATCH | /api/admin/registrations/:id | Update a registration |
| PATCH | /api/admin/payments/:id/cash | Record a cash payment |
| PATCH | /api/admin/levels/:id | Update lesson level information |

Administrative endpoints require authentication and authorization.
Registration-specific endpoints require a secure access token or
authenticated session.

## Square Integration

The application will integrate with Square to securely process online
payments without requiring parents to enter their registration
information multiple times.

### Square APIs and SDKs

- Square Web Payments SDK
- Square Customers API
- Square Payments API
- Square Refunds API
- Square Webhooks

### Online Payment Process

1. Parent completes the registration form.
2. Backend creates a pending registration.
3. Backend creates or retrieves the parent's Square customer profile.
4. Square Web Payments SDK securely tokenizes the card information.
5. Payment token is sent to the Express backend.
6. Backend calculates the payment amount from the database.
7. Backend submits the payment to Square.
8. Payment result is verified and stored in MySQL.
9. Registration is confirmed after successful payment.

The Square customer ID will be stored in the parents table.

The Square payment ID will be stored in the payments table.

The internal registration ID will be included as the Square payment
reference ID to associate transactions with registrations.

### Cash Payment Process

1. Parent selects the cash payment option.
2. Registration is confirmed.
3. A pending cash payment record is created.
4. Administrator receives payment at the lesson.
5. Administrator marks the payment as paid.

Cash payments will be tracked internally without requiring a Square
online payment transaction.

### Square Documentation

- [Square Developer Dashboard](https://developer.squareup.com/apps)
- [Web Payments SDK](https://developer.squareup.com/docs/web-payments/overview)
- [Payments API](https://developer.squareup.com/docs/payments-api/overview)
- [Customers API](https://developer.squareup.com/docs/customers-api/overview)
- [Webhooks](https://developer.squareup.com/docs/webhooks/overview)

## Project Structure

```text
swim-lesson-management/
├── client/
│   ├── public/
│   │   └── images/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Hero.jsx
│   │   │   ├── About.jsx
│   │   │   ├── LessonCard.jsx
│   │   │   ├── AvailabilityCalendar.jsx
│   │   │   ├── RegistrationForm.jsx
│   │   │   ├── WaiverForm.jsx
│   │   │   ├── PaymentForm.jsx
│   │   │   └── Footer.jsx
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Booking.jsx
│   │   │   ├── Confirmation.jsx
│   │   │   └── admin/
│   │   │       ├── Login.jsx
│   │   │       ├── Dashboard.jsx
│   │   │       ├── Swimmers.jsx
│   │   │       ├── Sessions.jsx
│   │   │       ├── Registrations.jsx
│   │   │       ├── Payments.jsx
│   │   │       └── Waivers.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── styles/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
├── server/
│   ├── src/
│   │   ├── config/
│   │   │   ├── database.js
│   │   │   └── square.js
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── middleware/
│   │   ├── services/
│   │   │   ├── registrationService.js
│   │   │   ├── paymentService.js
│   │   │   ├── squareService.js
│   │   │   └── waiverService.js
│   │   ├── jobs/
│   │   └── app.js
│   ├── tests/
│   ├── .env.example
│   └── package.json
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── migrations/
├── .gitignore
└── README.md
```

## Getting Started

The following setup instructions describe the intended development
environment once the project has been initialized.

### Prerequisites

- Node.js
- npm
- MySQL
- Git
- Square Developer Account

### Clone the Repository

```bash
git clone <repository-url>
cd swim-lesson-management
```

### Install Frontend Dependencies

```bash
cd client
npm install
```

### Install Backend Dependencies

```bash
cd ../server
npm install
```

### Database Setup

Create the MySQL database.

```sql
CREATE DATABASE swim_lessons;
```

Once implemented, execute the schema and seed files.

```bash
mysql -u <username> -p swim_lessons < database/schema.sql
mysql -u <username> -p swim_lessons < database/seed.sql
```

Run these commands from the repository root.

## Environment Variables

### Backend

Create a `.env` file inside the `server` directory.

```env
NODE_ENV=development
PORT=3000
CLIENT_URL=http://localhost:5173
BUSINESS_TIME_ZONE=America/New_York

DB_HOST=localhost
DB_PORT=3306
DB_USER=swim_app
DB_PASSWORD=your_database_password
DB_NAME=swim_lessons

SESSION_SECRET=your_session_secret
REGISTRATION_HOLD_MINUTES=10

SQUARE_ENVIRONMENT=sandbox
SQUARE_ACCESS_TOKEN=your_square_access_token
SQUARE_LOCATION_ID=your_square_location_id
SQUARE_WEBHOOK_SIGNATURE_KEY=your_webhook_signature_key
SQUARE_WEBHOOK_NOTIFICATION_URL=your_public_webhook_url
```

### Frontend

Create a `.env` file inside the `client` directory.

```env
VITE_API_URL=http://localhost:3000/api
VITE_SQUARE_ENVIRONMENT=sandbox
VITE_SQUARE_APPLICATION_ID=your_square_application_id
VITE_SQUARE_LOCATION_ID=your_square_location_id
```

Sensitive credentials must never be exposed to the frontend or
committed to the GitHub repository.

## Running the Application

### Backend

```bash
cd server
npm run dev
```

### Frontend

```bash
cd client
npm run dev
```

### Local Development URLs

- Frontend: http://localhost:5173
- Backend: http://localhost:3000

## Security

- Parameterized SQL queries
- Server-side input validation
- Password hashing
- Secure session management
- Administrative authorization
- Registration access controls
- Cross-Site Request Forgery (CSRF) protection
- API rate limiting
- Secure environment variable management
- HTTPS in production
- Square webhook signature verification
- Payment idempotency to prevent duplicate charges
- Server-side payment amount validation
- Database transactions to prevent overbooking
- Private storage for signed liability waivers
- Restricted access to children's personal information
- Database backups and data retention policies

Credit card information will never be stored in the application's
database. All sensitive card information will be handled through
Square's secure payment components.

Temporary reservations must not be released while an associated
payment is processing or its outcome remains uncertain.

The exact waiver version, signature, and signing timestamp will
be preserved. Waiver and privacy policies must be reviewed before
the application is launched.

## Development Roadmap

### Phase 1 - Project Setup

- [ ] Initialize GitHub repository
- [ ] Initialize React frontend
- [ ] Initialize Express backend
- [ ] Configure environment variables
- [ ] Design database schema
- [ ] Create MySQL database
- [ ] Establish database connection

### Phase 2 - Public Website

- [ ] Create responsive navigation
- [ ] Create homepage
- [ ] Create about section
- [ ] Create lesson level descriptions
- [ ] Create contact section
- [ ] Create availability calendar
- [ ] Connect calendar to backend

### Phase 3 - Registration System

- [ ] Implement parent registration
- [ ] Implement swimmer registration
- [ ] Implement lesson session selection
- [ ] Implement registration endpoints
- [ ] Implement lesson capacity management
- [ ] Prevent duplicate registrations
- [ ] Prevent overbooking
- [ ] Implement temporary reservation holds
- [ ] Implement electronic waiver signing
- [ ] Implement private waiver storage

### Phase 4 - Payment Integration

- [ ] Create Square Developer application
- [ ] Configure Square Sandbox
- [ ] Integrate Square Web Payments SDK
- [ ] Integrate Square Customers API
- [ ] Integrate Square Payments API
- [ ] Implement cash payment option
- [ ] Implement payment status tracking
- [ ] Implement Square webhooks
- [ ] Implement refunds
- [ ] Implement registration confirmation emails

### Phase 5 - Administrative Dashboard

- [ ] Implement administrator authentication
- [ ] Create dashboard overview
- [ ] Implement swimmer management
- [ ] Implement parent management
- [ ] Implement lesson scheduling
- [ ] Implement availability management
- [ ] Implement registration management
- [ ] Implement waiver management
- [ ] Implement payment management
- [ ] Implement cash payment confirmation
- [ ] Implement roster exports

### Phase 6 - Testing and Deployment

- [ ] Test frontend components
- [ ] Test backend API endpoints
- [ ] Test database operations
- [ ] Test concurrent registrations
- [ ] Test Square Sandbox payments
- [ ] Test failed and duplicate payments
- [ ] Test payment webhook events
- [ ] Test cash payments
- [ ] Test administrator authorization
- [ ] Test mobile responsiveness
- [ ] Configure production database
- [ ] Configure production Square credentials
- [ ] Configure HTTPS
- [ ] Configure database backups
- [ ] Deploy application

## Future Enhancements

- Parent accounts and login
- Multiple swimmers per checkout
- Recurring lesson registration
- Multi-week lesson packages
- Swimmer progress tracking
- Attendance tracking
- Automated lesson reminders
- Waitlist management
- Discount and promotional codes
- Multiple instructor support
- Revenue and registration analytics
- Automated weather cancellation notifications
