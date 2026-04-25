<div align="center">

# ✈️ Airline Reservation System

### A full-featured desktop application for managing airline flight bookings — built with Java Swing & MySQL.

<br/>

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-blue?style=for-the-badge&logo=mysql&logoColor=white)
![Eclipse](https://img.shields.io/badge/Eclipse-IDE-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)
![iTextPDF](https://img.shields.io/badge/iTextPDF-5.5-brightgreen?style=for-the-badge)
![JavaMail](https://img.shields.io/badge/JavaMail-1.6-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

<br/>

</div>

---

## 📋 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Setup & Installation](#-setup--installation)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [External Libraries](#-external-libraries)
- [Contributing](#-contributing)

---

## 🌟 About the Project

The **Airline Reservation System** is a desktop-based Java application that streamlines the process of searching, booking, and managing airline flights. It features a clean **Java Swing GUI**, persistent data storage via **MySQL**, automated **PDF ticket generation**, and **email confirmation** with the ticket attached — all in one cohesive application.

> Built as a practical, end-to-end demonstration of Java GUI development, JDBC database integration, and third-party library usage.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **User Registration** | Sign up with name, email, and password |
| 🔑 **Secure Login** | Authenticate with credentials stored in MySQL |
| 🛫 **Flight Browsing** | View all available flights with seat count and price |
| 🪑 **Seat Booking** | Select a flight and choose the number of seats (up to 10) |
| 📊 **Real-time Seat Updates** | Available seats are instantly updated after each booking |
| 🧾 **PDF Ticket Generation** | Auto-generates a professional PDF ticket using iTextPDF |
| 📧 **Email Confirmation** | Sends the PDF ticket directly to the passenger's email |
| 💰 **Cost Calculation** | Automatically calculates total booking cost |

---

## 🏗️ Architecture

The application follows a clean **layered architecture** (similar to MVC):

```
┌──────────────────────────────────────────┐
│             GUI Layer (Swing)             │
│   LoginFrame | RegisterFrame | BookingFrame│
└───────────────────┬──────────────────────┘
                    │
┌───────────────────▼──────────────────────┐
│              DAO Layer (JDBC)             │
│       UserDAO | FlightDAO | BookingDAO    │
└───────────────────┬──────────────────────┘
                    │
┌───────────────────▼──────────────────────┐
│           Database Layer (MySQL)          │
│       users | flights | bookings tables   │
└──────────────────────────────────────────┘
                    │
┌───────────────────▼──────────────────────┐
│            Utility Layer                  │
│   TicketPDFGenerator | EmailSender        │
└──────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

- **Language:** Java 21
- **GUI Framework:** Java Swing (AWT)
- **Database:** MySQL 8.4 via JDBC (`mysql-connector-j`)
- **PDF Generation:** iTextPDF 5.5.13
- **Email:** JavaMail API 1.6.2 + JavaBeans Activation Framework 1.2
- **IDE:** Eclipse (Java SE project)
- **Build:** Eclipse classpath + manual JAR management

---

## 📦 Prerequisites

Before running the project, ensure you have the following installed:

- ✅ **Java Development Kit (JDK) 21+**
- ✅ **MySQL Server 8.x** (running locally on port `3306`)
- ✅ **Eclipse IDE** (or any Java IDE that supports classpath configuration)
- ✅ The following **JAR files** (add to your classpath):
  - `mysql-connector-j-8.4.0.jar`
  - `javax.mail-1.6.2.jar`
  - `javax.activation-1.2.0.jar`
  - `itextpdf-5.5.13.2.jar`

---

## 🚀 Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/airline-reservation.git
cd airline-reservation
```

### 2. Set Up the MySQL Database

Log in to MySQL and run the following SQL:

```sql
CREATE DATABASE airlinedb;
USE airlinedb;

-- Users table
CREATE TABLE users (
    user_id   INT AUTO_INCREMENT PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    email     VARCHAR(100) UNIQUE NOT NULL,
    password  VARCHAR(255) NOT NULL
);

-- Flights table
CREATE TABLE flights (
    flight_id       INT AUTO_INCREMENT PRIMARY KEY,
    flight_number   VARCHAR(20) NOT NULL,
    source          VARCHAR(100) NOT NULL,
    destination     VARCHAR(100) NOT NULL,
    departure_time  DATETIME NOT NULL,
    arrival_time    DATETIME NOT NULL,
    seats_available INT NOT NULL,
    price           DOUBLE NOT NULL
);

-- Bookings table
CREATE TABLE bookings (
    booking_id    INT AUTO_INCREMENT PRIMARY KEY,
    user_id       INT NOT NULL,
    flight_id     INT NOT NULL,
    booking_time  DATETIME NOT NULL,
    seats_booked  INT NOT NULL,
    total_cost    DOUBLE NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (flight_id) REFERENCES flights(flight_id)
);
```

### 3. Seed Some Sample Flights

```sql
INSERT INTO flights (flight_number, source, destination, departure_time, arrival_time, seats_available, price)
VALUES
  ('AI-101', 'Delhi', 'Mumbai',    '2025-06-01 06:00:00', '2025-06-01 08:00:00', 50, 4500.00),
  ('AI-202', 'Mumbai', 'Bangalore','2025-06-02 09:00:00', '2025-06-02 11:00:00', 30, 3200.00),
  ('AI-303', 'Chennai', 'Kolkata', '2025-06-03 14:00:00', '2025-06-03 17:00:00', 20, 5100.00);
```

### 4. Configure Database Credentials

Update the credentials in `DBConnection.java`:

```java
String url      = "jdbc:mysql://localhost:3306/airlinedb";
String username = "your_mysql_username";
String password = "your_mysql_password";
```

### 5. Configure Email (Optional)

Update `EmailSender.java` with a Gmail account and [App Password](https://support.google.com/accounts/answer/185833):

```java
final String fromEmail = "your_email@gmail.com";
final String password  = "your_app_password";
```

### 6. Add JARs to Eclipse Classpath

Right-click project → **Build Path** → **Add External JARs** → select all four JAR files.

### 7. Run the Application

Run `Main.java` (or `LoginFrame.java`) as a **Java Application** from Eclipse.

---

## 🗄️ Database Schema

```
┌─────────────┐       ┌──────────────┐       ┌─────────────────┐
│    users    │       │   bookings   │       │    flights      │
├─────────────┤       ├──────────────┤       ├─────────────────┤
│ user_id  PK │──┐    │ booking_id PK│    ┌──│ flight_id    PK │
│ name        │  └───►│ user_id   FK │    │  │ flight_number   │
│ email       │       │ flight_id FK │◄───┘  │ source          │
│ password    │       │ booking_time │       │ destination     │
└─────────────┘       │ seats_booked │       │ departure_time  │
                      │ total_cost   │       │ arrival_time    │
                      └──────────────┘       │ seats_available │
                                             │ price           │
                                             └─────────────────┘
```

---

## 📁 Project Structure

```
Airline_Reservation/
│
├── src/
│   └── com/
│       └── airline/
│           ├── Main/
│           │   └── Main.java              # 🚀 Application entry point
│           │
│           ├── connection/
│           │   └── DBConnection.java      # 🔗 MySQL connection manager
│           │
│           ├── model/                     # 📦 Data models (POJOs)
│           │   ├── User.java
│           │   ├── Flight.java
│           │   └── Booking.java
│           │
│           ├── dao/                       # 🗃️ Database Access Objects (JDBC)
│           │   ├── UserDAO.java
│           │   ├── FlightDAO.java
│           │   └── BookingDAO.java
│           │
│           ├── gui/                       # 🖥️ Java Swing GUI frames
│           │   ├── LoginFrame.java
│           │   ├── RegisterFrame.java
│           │   └── BookingFrame.java
│           │
│           └── utils/                     # 🛠️ Utility classes
│               ├── TicketPDFGenerator.java
│               └── EmailSender.java
│
├── .classpath                             # Eclipse classpath config
├── .project                               # Eclipse project config
└── README.md
```

---

## 🔄 How It Works

```
User launches app
      │
      ▼
┌─────────────┐     Register?    ┌─────────────────┐
│  LoginFrame │ ───────────────► │  RegisterFrame  │
└─────────────┘                  └────────┬────────┘
      │ Login success                     │ Saves to DB
      ▼                                   ▼
┌──────────────┐                    Back to Login
│ BookingFrame │
│  ┌─────────────────────────────────────┐
│  │ 1. Fetch flights from DB            │
│  │ 2. User selects flight + seats      │
│  │ 3. Validate seat availability       │
│  │ 4. Save booking to DB               │
│  │ 5. Update seat count in DB          │
│  │ 6. Generate PDF ticket (iTextPDF)   │
│  │ 7. Email ticket to user (JavaMail)  │
│  └─────────────────────────────────────┘
└──────────────┘
```

---

## 📚 External Libraries

| Library | Version | Purpose |
|---|---|---|
| [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) | 8.4.0 | JDBC driver for MySQL connectivity |
| [iTextPDF](https://github.com/itext/itextpdf) | 5.5.13.2 | PDF ticket generation |
| [JavaMail API](https://javaee.github.io/javamail/) | 1.6.2 | Sending confirmation emails via SMTP |
| [JavaBeans Activation](https://github.com/javaee/activation) | 1.2.0 | Required by JavaMail for MIME handling |

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## ⚠️ Security Notice

> This project is intended for **educational purposes only**.  
> Passwords are currently stored in plain text — do **not** deploy this in a production environment without implementing password hashing (e.g., BCrypt) and securing credentials via environment variables or a config file.

---

<div align="center">

Made with ☕ and ♥ using Java

</div>
