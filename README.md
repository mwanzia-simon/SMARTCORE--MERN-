# SmartCore

> A full-stack e-commerce and delivery management platform built with the MERN stack.

**SmartCore** is a full-stack e-commerce application designed to manage the complete online shopping and order-delivery workflow. The project includes customer management, product and inventory management, order processing, authentication, payment handling, delivery operations, and administrative functionality.

![banner_image](./docs/smartcore.png)

The application is currently **deployed and actively under development**. Core e-commerce functionality is operational, while payment integration and some production features continue to be developed and tested.

---

## Project Status

**Status: Deployed — Active Development**

SmartCore has been deployed to a production environment and is connected to a MongoDB Atlas database.

The current production application supports core functionality such as:

* User registration and authentication
* Account verification
* Product browsing
* Product management
* Inventory management
* Order creation and management
* Order status tracking
* Administrative functionality
* Delivery management
* Transactional email functionality

### Current Limitations

Payment processing is **not currently operational in the deployed production environment**.

The payment architecture and API functionality are being developed and tested, but live payment processing has not yet been fully completed.

This means users may be able to create and manage orders, but payment transactions are currently unavailable or incomplete depending on the selected payment method.

---

## Features

### Authentication & User Management

* User registration and login
* Account verification
* Password reset and recovery
* Password change
* Profile management
* Profile picture uploads
* Account activation/deactivation
* Role-based authorization
* Secure authentication using HTTP-only cookies and tokens

### Products & Inventory

* Product management
* Product categories
* Product images
* Stock management
* Product availability
* Inventory tracking
* Admin product management

### Orders

* Customer order creation
* Order management
* Order status tracking
* Order details
* Order assignment for delivery
* Delivery workflow
* Cash on Delivery (COD) support

### Payments

SmartCore is designed to support multiple payment methods.

The payment system is being developed around:

* M-Pesa payment integration
* Cash on Delivery
* Transaction tracking
* Linking payments to orders
* Payment status management
* Payment verification

### Current Payment Status

**Payment processing is currently not working in production.**

The payment functionality is still under development and requires additional configuration and integration work before it can be used reliably in the deployed application.

Cash on Delivery workflows are also being refined as part of the overall order and delivery system.

---

## Email Services

SmartCore uses transactional email functionality for account-related operations such as:

* Account verification
* Password reset
* Password recovery
* Account reactivation
* Other transactional emails

The email functionality is structured so that email providers and templates can be managed independently from the core application logic.

---

## File & Image Management

Product and user profile images are handled through **Cloudinary**.

The application separates image-upload functionality from the rest of the business logic to make the system easier to maintain and extend.

---

## Admin Dashboard

Administrators can manage different aspects of the platform, including:

* Customers
* Products
* Inventory
* Orders
* Payments
* Delivery operations
* User accounts
* Application statistics

The dashboard is designed to provide administrators with a centralized view of the application's operations.

---

## Delivery Management

SmartCore includes functionality for managing delivery operations.

Delivery personnel can:

* View orders assigned to them
* Manage delivery-related order status
* Handle Cash on Delivery orders
* Confirm collected payments where applicable

The delivery workflow is still being refined as part of the ongoing development of the platform.

---

## Architecture

SmartCore follows a layered backend architecture designed to keep business logic separate from HTTP handling and database operations.

```text
smartcore/
│
├── config/
│   └── Configuration and external service setup
│
├── controllers/
│   └── HTTP request/response handling
│
├── middleware/
│   └── Authentication, authorization and request middleware
│
├── models/
│   └── MongoDB/Mongoose data models
│
├── routes/
│   └── API route definitions
│
├── services/
│   └── Application and business logic
│
├── lib/
│   └── Shared utilities and helper functionality
│
├── templates/
│   └── Reusable application templates
│
└── server.js
    └── Application entry point
```

The goal of this structure is to keep controllers lightweight while moving reusable business logic into services.

---

## Tech Stack

### Frontend

* React
* JavaScript
* Tailwind CSS
* HTML5
* CSS3
* Vite

### Backend

* Node.js
* Express.js
* REST APIs

### Database

* MongoDB
* MongoDB Atlas
* Mongoose

### Authentication & Security

* Token-based authentication
* HTTP-only cookies
* Role-based authorization
* Password hashing
* Account verification

### External Services

* Cloudinary — image and file management
* M-Pesa — payment integration
* Brevo SMTP — transactional email delivery

### Development & Deployment Tools

* Git
* GitHub
* npm
* Postman
* Visual Studio Code
* Render

---

## User Roles

SmartCore is designed around different levels of access.

### Customer

Customers can:

* Create an account
* Manage their profile
* Browse products
* Place orders
* Track orders
* Make payments when payment functionality is available
* Manage their account

### Delivery Personnel

Delivery personnel can:

* View assigned orders
* Manage delivery operations
* Update delivery status
* Handle COD orders
* Confirm collected payments

### Administrator

Administrators have elevated permissions to:

* Manage users
* Manage products
* Manage inventory
* Manage orders
* Manage payments
* Assign deliveries
* View platform statistics
* Manage user roles and account status

---

## API Design

SmartCore uses a RESTful API architecture.

Example API areas include:

```text
/api/auth
/api/users
/api/products
/api/orders
/api/payments
```

The API is protected using authentication and role-based authorization where required.

---

## Installation

### Prerequisites

Make sure you have the following installed:

* Node.js
* npm
* MongoDB

### Clone the repository

```bash
git clone https://github.com/mwanzia-simon/SMARTCORE--MERN-
```

Navigate into the project:

```bash
cd SMARTCORE--MERN-
```

Install dependencies:

```bash
npm install
```

---

## Environment Variables

Create the required `.env` files for the backend and development environment.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLIENT_URL=your_frontend_url
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
NODE_ENV=development/production
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Additional environment variables may be required for payment providers and other external services.

For production deployments, environment variables are configured through the hosting platform rather than committed to the repository.

> Never commit your `.env` file or expose API keys, secrets, credentials, or other sensitive configuration in the repository.

---

## Running the Application

Start the development server with:

```bash
npm run dev
```

Or:

```bash
npm start
```

The application will run locally at:

```text
http://localhost:5000
```

For the production deployment, the frontend is built and served through the backend application.

---

## Deployment

SmartCore is currently deployed using **Render**.

The production deployment uses:

* Render for application hosting
* MongoDB Atlas for the production database
* Cloudinary for image management
* Brevo SMTP for transactional email
* Vite for building the frontend

The React frontend is built into static assets and served by the Express backend, allowing the application to run as a single deployed service.

### Production Status

The deployed application is operational for its core e-commerce functionality.

Current production limitations include:

* Payment processing is not yet operational
* Payment provider integration requires additional development and configuration
* Some delivery and payment workflows are still being refined

---

## Testing

API endpoints can be tested during development using tools such as **Postman**.

Testing currently focuses on:

* Authentication
* Authorization
* User management
* Product management
* Inventory
* Orders
* Payment workflows
* Delivery workflows
* Email functionality
* External service integrations

Production testing is also being performed to identify deployment-specific issues that may not appear in the local development environment.

---

## Roadmap

### Completed

* [x] Build MERN application architecture
* [x] Implement authentication
* [x] Implement account verification
* [x] Implement password recovery
* [x] Implement product management
* [x] Implement inventory functionality
* [x] Implement order management
* [x] Implement role-based authorization
* [x] Implement admin functionality
* [x] Implement delivery functionality
* [x] Integrate Cloudinary
* [x] Integrate transactional email
* [x] Migrate production database to MongoDB Atlas
* [x] Deploy SmartCore to Render

### In Progress

* [ ] Complete M-Pesa payment integration
* [ ] Make production payment processing operational
* [ ] Complete payment transaction tracking
* [ ] Improve payment-to-order reconciliation
* [ ] Finalize Cash on Delivery workflow
* [ ] Finalize delivery management workflow
* [ ] Improve inventory management
* [ ] Expand admin dashboard
* [ ] Add comprehensive API validation
* [ ] Improve automated testing
* [ ] Add production error monitoring

### Future Improvements

* [ ] Improve application performance
* [ ] Expand payment options
* [ ] Improve delivery tracking
* [ ] Add advanced analytics
* [ ] Improve automated testing coverage
* [ ] Add additional production monitoring
* [ ] Improve user experience across devices

---

## Project Goals

SmartCore is being developed to provide practical experience with:

* Full-stack application development
* MERN stack architecture
* REST API development
* Authentication and authorization
* Database design
* Third-party API integrations
* Payment processing
* File and image management
* Role-based systems
* Production deployment
* Scalable backend architecture
* Clean and maintainable project structure

---

## What I'm Learning Through SmartCore

This project is more than just an e-commerce application. It is also a practical learning project where I am exploring how to design, build, deploy, and maintain a complete full-stack system.

Some of the concepts I'm working with include:

* Separation of concerns
* Service-layer architecture
* Dependency management
* API design
* Secure authentication
* Authorization and permissions
* Database relationships
* External service integrations
* Payment integrations
* Error handling
* Production deployment
* Environment configuration
* Maintainable project structure

One of the major lessons from deploying SmartCore has been understanding that an application working locally does not necessarily mean it will work identically in production. Deployment has introduced additional considerations around environment variables, cookies, frontend builds, routing, external services, and production infrastructure.

---

## Known Issues

### Payments

Payment processing is currently unavailable in the deployed production environment.

The payment system is still being integrated and tested. This is currently the main incomplete part of the application's production workflow.

### Production Configuration

Some integrations require production-specific configuration and credentials that differ from the local development environment.

---

## Author

**Simon Mwanzia**

MERN Stack Developer & IT Student

GitHub: mwanzia-simon/smartcore

---

## License

This project is currently being developed as a personal project.

License information will be added when the project reaches its initial release.
