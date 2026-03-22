# API Documentation — ORYN Campus Hub

*Base URL:* http://localhost:3000  
*Server:* Node.js + Express  
*Database:* MySQL (via mysql2 connection pool)  
*Sprint:* 1

> ⚠️ This is the Sprint 1 API reference. Authentication (JWT) and additional endpoints will be added in Sprint 2.

---

## 📋 Endpoint Summary

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| POST | /register | Register a new student | ✅ Sprint 1 |
| POST | /login | Student login | 🔄 Sprint 2 |
| POST | /booking | Create a facility booking | 🔄 Sprint 2 |
| GET | /bookings/:studentId | Get student bookings | 🔄 Sprint 2 |
| GET | /events | Get all campus events | 🔄 Sprint 2 |

---

## 📌 POST /register

Registers a new student in the system. Called by Register.html on form submission.

### Request

*Headers:*

Content-Type: application/json


*Body (JSON):*
json
{
  "fullName":   "Medhani Niwoda",
  "email":      "medhani@university.ac.lk",
  "mobile":     "0771234567",
  "nic":        "200212345678",
  "address":    "123 Main Street, Colombo",
  "indexNo":    "CS2021001",
  "faculty":    "Computing",
  "programme":  "BSc Computer Science",
  "year":       "2",
  "username":   "medhani21",
  "password":   "securepassword123",
  "dob":        "2002-05-14",
  "gender":     "Female"
}


### Field Reference

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| fullName | string | ✅ | Full name of student |
| email | string | ✅ | Must be unique |
| mobile | string | ✅ | Mobile number |
| nic | string | ✅ | National ID card number |
| address | string | ❌ | Home address |
| indexNo | string | ✅ | Student index number — must be unique |
| faculty | string | ✅ | Faculty name |
| programme | string | ✅ | Degree programme |
| year | string | ✅ | Academic year (1–4) |
| username | string | ✅ | Login username — must be unique |
| password | string | ✅ | ⚠️ Stored as plain text in Sprint 1. bcrypt in Sprint 2. |
| dob | string | ✅ | Date of birth — format: YYYY-MM-DD |
| gender | string | ✅ | Male / Female / Other |

### Response — Success (200)

json
{
  "success": true,
  "message": "Student registered successfully"
}


### Response — Error (400/500)

json
{
  "success": false,
  "message": "Username or email already exists"
}


### Frontend Integration

Register.html calls this endpoint using the Fetch API:

javascript
fetch('http://localhost:3000/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ fullName, email, mobile, ... })
})
.then(res => res.json())
.then(result => {
  if (result.success) {
    alert('Registration successful!');
    window.location.href = 'student-login.html';
  } else {
    alert('Error: ' + result.message);
  }
});


---

## 🔄 Sprint 2 — Planned Endpoints

### POST /login

json
// Request
{ "username": "medhani21", "password": "securepassword123" }

// Response
{ "success": true, "token": "JWT_TOKEN_HERE", "studentId": 1 }


### POST /booking

json
// Request
{
  "studentId": 1,
  "facilityId": "sports-hall",
  "date": "2026-04-01",
  "timeSlot": "10:00-12:00"
}

// Response
{ "success": true, "bookingId": 42, "message": "Booking confirmed" }


---

## ⚙️ Server Configuration

javascript
// server.js
const express = require('express');
const cors    = require('cors');
const app     = express();

app.use(cors());                         // Allow all origins (dev mode)
app.use(express.json());                 // Parse JSON request bodies

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});


---

## 🔒 Security Notes (Sprint 2 Priorities)

| Issue | Current (Sprint 1) | Fix (Sprint 2) |
|-------|-------------------|----------------|
| Passwords | Plain text in DB | bcrypt hashing |
| Auth | None | JWT tokens |
| CORS | Open (*) | Restrict to frontend origin |
| SQL | Parameterised queries | ✅ Already using mysql2 prepared statements |
| Input validation | Basic server-side | Add express-validator |

---

Maintained by: Pulindu Balasooriya (Backend Developer) & Medhani Niwoda (PM) | 5CS024