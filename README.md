<div align="center">

# Polytechnic Tapah Hostel Management System

A Java web application that manages hostel applications, room bookings, maintenance requests and bills for students and staff at Politeknik Tapah.

<img src="https://skillicons.dev/icons?i=java,mysql,html,css,js" alt="Java, MySQL, HTML, CSS, JavaScript" />

</div>

## Overview

Students use the system to apply for a hostel place, book a room, report problems and check their bills. Staff use it to manage rooms, students, appeals and maintenance work. The app follows the MVC pattern: Java Servlets as controllers, plain Java classes as models and JSP pages as views, backed by a MySQL database.

## Features

### For students

- Register, log in and update profile details, email, phone number and password.
- Apply for a college place. Eligibility is checked against the student's total activity merit points.
- Submit an appeal if not eligible, and follow its status (pending, approved or rejected).
- Browse available rooms and book one.
- Submit maintenance requests and follow their progress.
- View hostel bills.

### For staff

- Separate staff registration and login, with an admin dashboard.
- Add rooms and view room and student lists.
- Review student appeals and update their status.
- View maintenance requests and update their status.
- Add staff and manage staff profiles.

## Tech stack

| Area | Tools |
| :--- | :--- |
| Back end | Java Servlets (`javax.servlet`), JDBC |
| Views | JSP, HTML, CSS, JavaScript |
| Database | MySQL (Connector/J) |
| Server | GlassFish |
| IDE | Apache NetBeans |
| Architecture | MVC |

## Getting started

### Prerequisites

- JDK 8 or later
- GlassFish (or another Java EE 8 server that supports `javax.servlet`)
- MySQL 8 and MySQL Connector/J
- Apache NetBeans (recommended, the project uses its layout)

### Set up

1. Clone the repository:

   ```bash
   git clone https://github.com/siddiqrossli/Polytechnic-Tapah-Hostel-Management-System.git
   ```

2. Create a MySQL database named `hostel_management` with the tables the app uses: `student`, `staff`, `rooms`, `bills`, `student_appeal`, `maintenance`, `activity`, `merit`, `notices` and `collegeblocks`. The SQL schema is not included in this repository.
3. Set your MySQL user and password in `src/java/util/DBConnection.java`.
4. Open the project in NetBeans, add MySQL Connector/J to the libraries, set GlassFish as the server and run it.
5. Open the app in your browser at the address NetBeans shows (usually `http://localhost:8080/<project-name>/`).

## Project structure

```text
.
├── src/java/
│   ├── controller/     # 22 servlets: login, booking, appeals, maintenance, bills, profiles
│   ├── model/          # Student, Staff, Room, RoomBooking, Bill, Maintenance, Merit, Activity, StudentAppeal
│   └── util/
│       └── DBConnection.java   # MySQL connection
└── web/
    ├── *.jsp           # 40 JSP views for students and staff
    ├── *.html          # Static pages
    ├── style.css
    ├── javascript.js
    ├── img/
    └── WEB-INF/        # web.xml, glassfish-web.xml
```

## Author

**Muhamad Siddiq Rossli** · [Portfolio](https://siddiqrossli.vercel.app/) · [GitHub](https://github.com/siddiqrossli)
