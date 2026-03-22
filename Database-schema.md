# Database Schema — ORYN Campus Hub

*Database:* oryn_campus_hub  
*Engine:* MySQL 8.0  
*Managed by:* Udara Nethmi (Database Administrator)  
*Sprint:* 1

---

## 📊 Tables Overview

| Table | Description | Status |
|-------|-------------|--------|
| students | Registered student accounts | ✅ Sprint 1 |
| bookings | Facility and event bookings | 🔄 Sprint 2 |
| facilities | Bookable campus facilities | 🔄 Sprint 2 |
| events | Campus events listings | 🔄 Sprint 2 |
| admins | Admin user accounts | 🔄 Sprint 2 |

---

## 🗄️ students Table

Stores all registered student account information.

sql
CREATE TABLE students (
  id          INT           AUTO_INCREMENT PRIMARY KEY,
  fullName    VARCHAR(100)  NOT NULL,
  email       VARCHAR(100)  NOT NULL UNIQUE,
  mobile      VARCHAR(20),
  nic         VARCHAR(20),
  address     TEXT,
  indexNo     VARCHAR(30)   NOT NULL UNIQUE,
  faculty     VARCHAR(100),
  programme   VARCHAR(100),
  year        VARCHAR(10),
  username    VARCHAR(50)   NOT NULL UNIQUE,
  password    VARCHAR(255)  NOT NULL,
  dob         DATE,
  gender      VARCHAR(20),
  createdAt   TIMESTAMP     DEFAULT CURRENT_TIMESTAMP
);


### Field Descriptions

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | INT | PK, AUTO_INCREMENT | Unique student record ID |
| fullName | VARCHAR(100) | NOT NULL | Student's full name |
| email | VARCHAR(100) | NOT NULL, UNIQUE | University email address |
| mobile | VARCHAR(20) | — | Mobile phone number |
| nic | VARCHAR(20) | — | National Identity Card number |
| address | TEXT | — | Home address |
| indexNo | VARCHAR(30) | NOT NULL, UNIQUE | University index number |
| faculty | VARCHAR(100) | — | Faculty (e.g. Computing) |
| programme | VARCHAR(100) | — | Degree programme |
| year | VARCHAR(10) | — | Academic year (1–4) |
| username | VARCHAR(50) | NOT NULL, UNIQUE | Login username |
| password | VARCHAR(255) | NOT NULL | ⚠️ Plain text Sprint 1 → bcrypt Sprint 2 |
| dob | DATE | — | Date of birth |
| gender | VARCHAR(20) | — | Male / Female / Other |
| createdAt | TIMESTAMP | DEFAULT NOW() | Account creation timestamp |

---

## 🔄 Sprint 2 — Planned Tables

### facilities Table

sql
CREATE TABLE facilities (
  id          INT           AUTO_INCREMENT PRIMARY KEY,
  name        VARCHAR(100)  NOT NULL,
  category    VARCHAR(50),
  capacity    INT,
  location    VARCHAR(100),
  available   BOOLEAN       DEFAULT TRUE
);


### bookings Table

sql
CREATE TABLE bookings (
  id            INT         AUTO_INCREMENT PRIMARY KEY,
  student_id    INT         NOT NULL,
  facility_id   INT         NOT NULL,
  booking_date  DATE        NOT NULL,
  time_slot     VARCHAR(30),
  status        ENUM('pending','confirmed','cancelled') DEFAULT 'pending',
  createdAt     TIMESTAMP   DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (student_id)  REFERENCES students(id),
  FOREIGN KEY (facility_id) REFERENCES facilities(id)
);


### events Table

sql
CREATE TABLE events (
  id          INT           AUTO_INCREMENT PRIMARY KEY,
  title       VARCHAR(150)  NOT NULL,
  description TEXT,
  event_date  DATE,
  location    VARCHAR(100),
  capacity    INT,
  category    VARCHAR(50)
);


---

## 🗃️ Database Setup Commands

sql
-- 1. Create database
CREATE DATABASE oryn_campus_hub;
USE oryn_campus_hub;

-- 2. Run schema
SOURCE database/schema.sql;

-- 3. Verify tables
SHOW TABLES;

-- 4. Check students table structure
DESCRIBE students;


---

## 🔒 Database Security Notes

| Issue | Sprint 1 | Sprint 2 Plan |
|-------|----------|--------------|
| Passwords | Plain text | bcrypt (cost factor 12) |
| Connection | Hardcoded credentials | .env environment variables |
| Access | Open localhost | Restricted host + user privileges |
| Backups | None | Scheduled MySQL dump |

> ⚠️ *Important:* Never commit database credentials to GitHub. Use a .env file and add it to .gitignore.

---

## 📁 File Location


oryn-campus-hub/
└── database/
    └── schema.sql    ← Run this to create all tables


---

Maintained by: Udara Nethmi (Database Administrator) | Reviewed by: Medhani Niwoda (PM) | 5CS024
