# Library Management System Database

## Objective
This project is a **relational database** for a Library Management System built using **MySQL**. It allows the management of books, authors, members, and book loans. The database schema includes properly defined tables, constraints, and relationships.

---

## Database Schema

### Tables

1. **Authors**
   - `author_id` (Primary Key, Auto Increment)
   - `name` (Unique, Not Null)

2. **Books**
   - `book_id` (Primary Key, Auto Increment)
   - `title` (Not Null)
   - `isbn` (Unique)
   - `published_year` (Year)

3. **Members**
   - `member_id` (Primary Key, Auto Increment)
   - `full_name` (Not Null)
   - `email` (Unique, Not Null)
   - `join_date` (Default: Current Date)

4. **Loans**
   - `loan_id` (Primary Key, Auto Increment)
   - `book_id` (Foreign Key → Books.book_id)
   - `member_id` (Foreign Key → Members.member_id)
   - `loan_date` (Default: Current Date)
   - `return_date` (Nullable)

5. **BookAuthors** (Many-to-Many Relationship)
   - `book_id` (Foreign Key → Books.book_id)
   - `author_id` (Foreign Key → Authors.author_id)
   - Composite Primary Key (`book_id`, `author_id`)

---

## Features

- **One-to-Many Relationship**: Members → Loans  
- **Many-to-Many Relationship**: Books ↔ Authors  
- Enforces **data integrity** using `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, and `UNIQUE` constraints.

---

## How to Run

1. Open **MySQL Workbench** or any MySQL client.  
2. Execute the SQL script `library.sql`:

```sql
source path/to/library.sql;
