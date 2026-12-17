# Library-Management-System_
# PROJECT 5 – LIBRARY MANAGEMENT SYSTEM

## 1. Project Introduction

The **Library Management System** is a software application designed to manage library activities digitally. It helps librarians maintain book records, manage members, issue books, process returns, and track due dates.

The main purpose of this project is to reduce manual paperwork and make library operations faster, easier, and more organized.

## 2. Project Objectives

- Maintain digital records of books.
- Manage student and member information.
- Record book issue and return transactions.
- Track available and issued books.
- Calculate late return fines when applicable.
- Search books quickly by title, author, or category.
- Generate useful library reports.

## 3. Main Modules

### A. Book Management
- Add new books.
- Update book information.
- Delete book records.
- View all available books.
- Maintain book quantity and details.

### B. Member Management
- Register new library members.
- Update member information.
- View member records.
- Maintain member details.

### C. Book Issue Management
- Issue books to registered members.
- Store issue dates.
- Set book return dates.
- Maintain issue transaction records.

### D. Book Return Management
- Record returned books.
- Update available book quantity.
- Check return dates.
- Calculate late fees if applicable.

### E. Search Management
- Search books by book name.
- Search by author name.
- Search by category or book ID.
- Find member records.

### F. Reports Management
- View total books.
- View available books.
- View issued books.
- View overdue books.
- View member records and transaction history.

## 4. Project Architecture

The application can follow the **MVC (Model-View-Controller)** architecture with a DAO layer.

- **Model:** Defines the data structure.
- **View:** Provides the graphical user interface.
- **Controller:** Handles application logic and user actions.
- **DAO:** Manages database operations.
- **Database:** Stores books, members, and transaction records.

## 5. Suggested Project Folder Structure

```text
Library_Management_System/
│
├── main.py
├── config.py
├── requirements.txt
├── README.md
│
├── database/
│   ├── connection.py
│   └── library_db.sql
│
├── models/
│   ├── book.py
│   ├── member.py
│   └── issue.py
│
├── dao/
│   ├── book_dao.py
│   ├── member_dao.py
│   └── issue_dao.py
│
├── controllers/
│   ├── book_controller.py
│   ├── member_controller.py
│   └── issue_controller.py
│
├── views/
│   ├── dashboard.py
│   ├── book_view.py
│   ├── member_view.py
│   └── issue_view.py
│
└── utils/
    └── validation.py
```

## 6. Database Design

The database can contain the following tables:

### Books Table
- book_id
- book_name
- author
- category
- quantity
- available_quantity

### Members Table
- member_id
- member_name
- email
- phone
- registration_date

### Issue Records Table
- issue_id
- book_id
- member_id
- issue_date
- due_date
- return_date
- status

### Fine Records Table
- fine_id
- issue_id
- fine_amount
- payment_status

These tables help maintain organized records and relationships between books, members, and transactions.

## 7. CRUD Operations

The system supports basic database operations:

- **Create:** Add books and register members.
- **Read:** Display book, member, and transaction records.
- **Update:** Modify existing information.
- **Delete:** Remove records when required.

## 8. Technologies Used

- **Python:** Main programming language.
- **Tkinter:** Graphical user interface.
- **MySQL:** Database management.
- **MySQL Connector:** Python and MySQL connectivity.
- **SQL:** Database queries and operations.
- **MVC Architecture:** Application structure.
- **DAO Layer:** Database access management.

## 9. Project Workflow

1. Start the application.
2. Open the library dashboard.
3. Add or manage book records.
4. Register library members.
5. Issue books to members.
6. Store issue and due-date information.
7. Process returned books.
8. Update book availability.
9. Generate library reports.

## 10. Key Features

- User-friendly graphical interface.
- Digital book records.
- Member registration and management.
- Book issue and return tracking.
- Book availability management.
- Search functionality.
- Due-date and fine tracking.
- Database connectivity.
- Organized record management.

## 11. Project Benefits

- Reduces manual paperwork.
- Saves time in library operations.
- Improves record accuracy.
- Makes book searching easier.
- Helps track issued and returned books.
- Keeps library information organized.

## 12. Conclusion

The **Library Management System** provides a structured way to manage library operations digitally. It demonstrates the use of Python programming, GUI development, database connectivity, CRUD operations, and software architecture concepts in a practical application.
