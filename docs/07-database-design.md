# BorrowCircle – Database Design

## 1. Overview

BorrowCircle uses PostgreSQL as its relational database.

The database is designed to manage users, item listings, categories, borrowing requests, transactions, and reviews.

The design uses primary keys, foreign keys, constraints, and relationships to maintain data integrity.

## 2. Database Tables

### 2.1 Users

Stores registered user information.

| Column | Data Type | Constraint |
|---|---|---|
| user_id | UUID | Primary Key |
| full_name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password_hash | VARCHAR(255) | NOT NULL |
| phone | VARCHAR(20) | NULL |
| profile_image_url | TEXT | NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

### 2.2 Categories

Stores item categories.

| Column | Data Type | Constraint |
|---|---|---|
| category_id | UUID | Primary Key |
| category_name | VARCHAR(100) | UNIQUE, NOT NULL |
| description | TEXT | NULL |

### 2.3 Items

Stores items listed by users for lending.

| Column | Data Type | Constraint |
|---|---|---|
| item_id | UUID | Primary Key |
| owner_id | UUID | Foreign Key → users |
| category_id | UUID | Foreign Key → categories |
| title | VARCHAR(150) | NOT NULL |
| description | TEXT | NOT NULL |
| image_url | TEXT | NULL |
| condition | VARCHAR(50) | NOT NULL |
| availability_status | VARCHAR(30) | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

### 2.4 Borrow Requests

Stores borrowing requests submitted by users.

| Column | Data Type | Constraint |
|---|---|---|
| request_id | UUID | Primary Key |
| item_id | UUID | Foreign Key → items |
| borrower_id | UUID | Foreign Key → users |
| owner_id | UUID | Foreign Key → users |
| requested_start_date | DATE | NOT NULL |
| requested_end_date | DATE | NOT NULL |
| request_status | VARCHAR(30) | NOT NULL |
| message | TEXT | NULL |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |

### 2.5 Transactions

Stores approved borrowing activities.

| Column | Data Type | Constraint |
|---|---|---|
| transaction_id | UUID | Primary Key |
| request_id | UUID | Foreign Key → borrow_requests |
| borrowed_at | TIMESTAMP | NULL |
| expected_return_at | TIMESTAMP | NOT NULL |
| returned_at | TIMESTAMP | NULL |
| transaction_status | VARCHAR(30) | NOT NULL |
| created_at | TIMESTAMP | NOT NULL |

### 2.6 Reviews

Stores feedback after completed borrowing transactions.

| Column | Data Type | Constraint |
|---|---|---|
| review_id | UUID | Primary Key |
| transaction_id | UUID | Foreign Key → transactions |
| reviewer_id | UUID | Foreign Key → users |
| reviewed_user_id | UUID | Foreign Key → users |
| rating | INTEGER | NOT NULL (1–5) |
| comment | TEXT | NULL |
| created_at | TIMESTAMP | NOT NULL |

## 3. Database Relationships

- One user can list multiple items.
- One category can contain multiple items.
- One user can submit multiple borrowing requests.
- One item can receive multiple borrowing requests over time.
- One approved borrowing request creates one transaction.
- One transaction can have multiple reviews, subject to review rules.

## 4. Relationship Constraints

- Every item must belong to an existing owner.
- Every item must belong to an existing category.
- A borrower cannot request their own item.
- A borrowing request must have a valid date range.
- A transaction must reference an approved borrowing request.
- A review can only be submitted for a completed transaction.
- Duplicate reviews from the same reviewer for the same transaction must be prevented.

## 5. Important Database Rules

### User Management
- Email addresses must be unique.
- Passwords must never be stored as plain text.

### Item Management
- Every item must have an owner.
- Deleted or unavailable items must not be offered for new borrowing requests.

### Borrowing Management
- Only the lender can approve or reject requests for their items.
- An item cannot have overlapping approved borrowing periods.
- Only one transaction can be created for each approved request.

### Reviews
- Ratings must be between 1 and 5.
- Only participants in a completed transaction can review each other.

## 6. Indexing Strategy

Indexes will be created on frequently queried fields:

- users.email
- items.owner_id
- items.category_id
- items.availability_status
- borrow_requests.borrower_id
- borrow_requests.owner_id
- borrow_requests.request_status
- transactions.request_id

## 7. Entity Relationship Diagram

The database follows these relationships:

```text
USERS
  |
  | 1:M
  v
ITEMS -------- M:1 -------- CATEGORIES
  |
  | 1:M
  v
BORROW_REQUESTS
  |
  | 1:1 (approved request)
  v
TRANSACTIONS
  |
  | 1:M
  v
REVIEWS

USERS also connect to:
- Borrow Requests (as borrower)
- Borrow Requests (as owner)
- Reviews (as reviewer)
- Reviews (as reviewed user)
```

## 8. Future Improvements

- Add item location and location-based search.
- Add item image storage integration.
- Add borrowing history analytics.
- Add notifications and reminders.
- Add audit logs for important transactions.

## 9. Conclusion

The BorrowCircle database design establishes a relational foundation for managing users, items, requests, transactions, and reviews. It prioritizes data integrity, consistency, and future scalability.
