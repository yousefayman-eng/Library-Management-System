# MNU Library Management System (Independent Bookstore Inventory)

![Cover](https://github.com/user-attachments/assets/0123e5f7-af7e-489e-badd-985c358a3cff)

## Overview
This is a desktop application I built to manage a library or independent bookstore inventory. I developed this project as part of my Computer Engineering studies at Menoufia National University (MNU).

The goal was to build a functional system with a clean interface using CustomTkinter, backed by a relational Oracle Database to handle data for authors, books, physical copies, customers, staff, and events.

### Application Interface
![GUI Dashboard](https://github.com/user-attachments/assets/9488977e-dc2a-4560-b332-95e1f78f818a)

## Key Features
* Interactive Dashboard: Shows real-time statistics, top-selling books, and upcoming events.
* Inventory Management: Tracks books, authors, and physical copies (including their condition and if they are signed).
* User & Staff Management: Handles customer data, purchase history, and staff roles.
* Sales & Transactions: Allows staff to sell book copies and log the transaction dates.
* Recommendations: Staff members can write book recommendations for customers.
* Event Tracking: Manages author events and schedules.
* Data Export: Generates reports and tables in PDF and Excel formats.

## Technology Stack
* Language: Python 3.x
* GUI Framework: CustomTkinter
* Database: Oracle Database 19c (Thick Mode via oracledb)
* Data Visualization: Matplotlib
* Reporting: ReportLab (for PDFs) & OpenPyXL (for Excel files)
* Other Libraries: Pillow (for images), tkcalendar (for date selection)

## Database Architecture
The database is normalized and manages the following core entities: AUTHOR, EVENT, BOOK, COPY, CUSTOMER, and STAFF. 

![Entities Summary](https://github.com/user-attachments/assets/181b688b-6e8e-46f2-bf21-c2ea52d93a79)

### Entity-Relationship Diagram (ERD)
![ER Diagram](https://github.com/user-attachments/assets/a5d993d1-58e3-44cd-9b0d-f4fea434f592)

### Database Schema
![Schema](https://github.com/user-attachments/assets/50d26b57-aacf-4def-99e3-034f0c9a648f)

## How to Run the Project

### 1. Clone the repository
```bash
git clone [https://github.com/yousefayman-eng/Library-Management-System.git](https://github.com/yousefayman-eng/Library-Management-System.git)
```

### 2. Install the required dependencies
```bash
pip install customtkinter oracledb pillow matplotlib tkcalendar openpyxl reportlab
```

### 3. Setup the Oracle Database
* Make sure your Oracle DB is running (e.g., localhost:1521/XE).
* Create a schema named LIBRARY with the password sys.
* Run the provided DDL scripts to create the tables.

### 4. Run the application
```bash
python main.py
```

## Author
**Yousef Ayman Sobhy**
Computer Engineering Student at Menoufia National University (Class of 2027)
Interested in DevOps and Cloud Engineering.
LinkedIn: https://linkedin.com/in/yousefaymann
GitHub: https://github.com/yousefayman-eng
