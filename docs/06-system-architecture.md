# BorrowCircle – System Architecture

## 1. Overview

BorrowCircle follows a three-tier client-server architecture consisting of a frontend, backend API, and database.

The architecture separates user interface responsibilities, business logic, and data storage to improve maintainability, security, and scalability.

## 2. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js + React | User interface |
| Styling | Tailwind CSS | Responsive design |
| Backend | Python FastAPI | Business logic and REST APIs |
| Database | PostgreSQL | Persistent data storage |
| Authentication | JWT | User authentication |
| Version Control | Git + GitHub | Source code management |

## 3. High-Level Architecture

The application follows this communication flow:

User → Next.js Frontend → FastAPI Backend → PostgreSQL Database.

The backend validates requests, executes business logic, and communicates with the database.

## 4. Architecture Components

### 4.1 Frontend Layer

The frontend is responsible for:
- User registration and login.
- User dashboard.
- Item browsing and searching.
- Item listing management.
- Borrowing request management.
- User profile management.

### 4.2 Backend Layer

FastAPI handles the application's core business logic.

Backend modules:

- Authentication Module
- User Management Module
- Item Management Module
- Search and Discovery Module
- Borrowing Request Module
- Transaction Management Module

### 4.3 Database Layer

PostgreSQL stores structured application data.

Main entities:

- Users
- Items
- Categories
- Borrowing Requests
- Borrowing Transactions
- Reviews

## 5. Application Data Flow

### User Registration

1. User submits registration details.
2. Frontend sends an API request.
3. Backend validates the input.
4. Password is hashed securely.
5. User information is stored in PostgreSQL.
6. Backend returns the registration result.

### Item Listing

1. User enters item information.
2. Frontend sends the item details to FastAPI.
3. Backend validates the request.
4. Item information is saved in PostgreSQL.
5. The item becomes available for discovery.

### Borrowing Request

1. Borrower selects an item.
2. Borrower submits a request.
3. Backend verifies item availability.
4. Request is stored with pending status.
5. Lender reviews the request.
6. Lender accepts or rejects it.
7. The borrowing status is updated.

## 6. Security Considerations

- Passwords will be hashed using a secure password-hashing algorithm.
- JWT-based authentication will protect secured endpoints.
- Role and ownership checks will restrict unauthorized actions.
- Input validation will be implemented.
- Sensitive configuration values will be stored in environment variables.
- Database queries will use safe parameterized operations.
- CORS will be configured for trusted frontend origins.

## 7. Scalability and Maintainability

- Use modular backend architecture.
- Separate API routes, services, and database models.
- Implement reusable frontend components.
- Use database indexes for frequently searched fields.
- Maintain clear documentation.
- Keep configuration separate from application code.

## 8. Future Architecture Improvements

- Redis caching.
- Cloud-based image storage.
- Email and push notifications.
- Real-time messaging.
- Location-based discovery.

## 9. Conclusion

BorrowCircle will use a modular three-tier architecture that separates presentation, application logic, and data persistence. This provides a maintainable foundation for the MVP and allows future functionality to be introduced incrementally.
