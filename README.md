# University HR Management System

A full ASP.NET web application and SQL Server database system developed for the Databases I course at the German University in Cairo (GUC).

## Project Overview

This project implements a complete Human Resources Management System for a university environment. The system supports:

- Admin functionalities
- HR employee functionalities
- Academic employee functionalities
- Attendance management
- Payroll generation
- Leave management
- Employee evaluation
- Database integration with SQL Server

The project was developed across multiple milestones involving database design, stored procedures, functions, views, and a connected web application UI.

---

## Technologies Used

- ASP.NET Web Forms
- C#
- SQL Server
- HTML
- CSS
- Visual Studio

---

## Features

### Admin Features
- Employee profile management
- Attendance management
- Holiday management
- Employment status updates
- Attendance initialization
- Rejected medical leave retrieval

### HR Features
- Leave approval/rejection
- Deduction management
- Payroll generation
- Attendance issue handling

### Academic Employee Features
- Leave applications
- Payroll retrieval
- Attendance tracking
- Performance tracking

---

## Database Features

- Stored Procedures
- Functions
- Views
- Constraints and validations
- Payroll calculations
- Attendance calculations
- Leave approval workflows

---

## Project Structure

```text
HRapp/
├── HRapp.sln
├── Final (1).sql
├── README.md
├── .gitignore
└── HRapp/
    ├── Web.config
    ├── Content/
    ├── Properties/
    ├── *.aspx
    ├── *.cs
    └── packages.config
```

---

## How to Run

### Requirements
- Visual Studio
- SQL Server
- .NET Framework 4.8

### Setup Steps
1. Open the solution file in Visual Studio
2. Execute the SQL script on SQL Server
3. Update the database connection string in `Web.config`
4. Run the project using IIS Express

---

## Database Script

The SQL implementation is included in:

```text
Final (1).sql
```

---

## Course Information

Course: Databases I  
Institution: German University in Cairo (GUC)

---

## Contributors

- Abdullah Ihab