# Customer Portal Backend

**FinTech Backend Development Project | Node.js · Express.js · JavaScript · REST API**

## Project Overview

Customer Portal Backend is a server-side application developed to support a banking platform focused on simplifying international money transfers and payment management.

The platform is designed to provide backend functionality for managing customer-related operations, processing payment requests and supporting international payment workflows.

The application follows a modular backend architecture, separating controllers, routes, middleware, models and database-related functionality to improve maintainability and scalability.

## The Problem

International money transfers can involve complicated processes, multiple payment requirements and different financial institutions.

Customers need a streamlined digital platform that makes it easier to manage international payment requests and access relevant payment information.

## The Solution

I contributed to the development of a backend system designed to support a customer-facing banking portal.

The backend provides structured API functionality for handling payment-related operations, validating incoming requests and managing application data.

The project also includes payment-related logic for handling payments that have not been submitted to the SWIFT network.

## Key Features

- Backend API architecture for a banking customer portal.
- Payment-related request handling.
- International payment workflow support.
- Payment status and processing functionality.
- Input validation middleware.
- Centralised request handling through controllers.
- Structured database models.
- Employee data management.
- Seed data for initial application records.
- Error handling within payment operations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | Backend framework |
| JavaScript | Application logic |
| REST API | Client-server communication |
| Middleware | Request validation and processing |
| Database | Application data management |
| Git | Version control |
| GitHub | Source code management |

## Application Architecture

The backend follows a modular architecture that separates different application responsibilities.

- **Config:** Application and database configuration.
- **Controllers:** Handle incoming requests and coordinate application responses.
- **Middleware:** Validate incoming requests and process application-level requirements.
- **Models:** Define the structure of application data, including employee records.
- **Routes:** Define API endpoints and connect requests to their respective controllers.
- **Seed:** Contains initial data used to populate the application during setup.
- **Server:** Initialises the backend application and manages server execution.

## Project Structure

```text
customer-portal-backend/
│
├── config/
│   └── Application configuration
│
├── controllers/
│   └── Payment and application controllers
│
├── middleware/
│   └── Input validation middleware
│
├── models/
│   └── Employee and application models
│
├── routes/
│   └── API route definitions
│
├── seed/
│   └── Initial application data
│
├── server.js
│
├── package.json
├── package-lock.json
│
└── README.md
```

## Getting Started

Follow these instructions to run the backend locally.

### Prerequisites

- Node.js installed.
- npm package manager.
- A compatible database configured for the application.
- Visual Studio Code or another code editor.

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd customer-portal-backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

Configure the required environment variables based on the application's implementation.

Example:

```env
PORT=5000
DATABASE_URL=YOUR_DATABASE_CONNECTION
JWT_SECRET=YOUR_SECRET_KEY
```

The example variables are placeholders. Check the actual configuration and source code for the required variable names.

Never commit database credentials, authentication secrets, API keys or other sensitive configuration to GitHub.

### 5. Start the Backend

Check `package.json` for the available scripts.

For example:

```bash
npm start
```

Alternatively, if the application is configured for direct Node.js execution:

```bash
node server.js
```

### 6. Test the API

Use Postman or another API testing tool to send requests to the available endpoints.

The local API address will depend on the configured server port.

## Payment Processing

The application includes payment-related backend functionality designed to support international payment workflows.

A notable part of the implementation involves handling payments that have not been submitted to SWIFT.

This functionality contributes to the management and handling of payment requests within the banking platform.

## Input Validation and Error Handling

The backend includes middleware for validating incoming application requests.

Payment-related controller functionality also includes error handling to manage unsuccessful operations and improve the reliability of API responses.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing backend applications using Node.js.
- Building RESTful API functionality.
- Organising backend applications using modular architecture.
- Working with controllers, routes and middleware.
- Implementing input validation.
- Handling payment-related application logic.
- Working with database models and seed data.
- Implementing error handling.
- Understanding financial technology and international payment workflows.

## Developer Contribution

My development contributions included working on the backend functionality of the customer banking portal.

This involved:

- Working with the Node.js backend architecture.
- Developing and maintaining API functionality.
- Working with payment-related controllers.
- Implementing and updating request validation.
- Working with database models.
- Supporting payment workflow functionality.
- Improving error handling within payment operations.
- Organising backend components for maintainability.

## Future Improvements

Potential improvements include:

- Comprehensive API documentation using Swagger/OpenAPI.
- Automated backend and integration testing.
- Enhanced payment validation.
- Improved transaction monitoring and audit logging.
- More comprehensive error handling.
- Additional security and authentication controls.
- Improved payment workflow tracking.

## Project Information

**Project:** Customer Portal Backend

**Category:** Backend Development / FinTech

**Primary Technologies:** Node.js, Express.js, JavaScript

**Application Domain:** Banking and International Payments

---

**Developed as part of my software development experience.**
