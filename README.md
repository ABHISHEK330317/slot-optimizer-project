# Slot Optimizer – Smart Appointment Booking System

Slot Optimizer is a web-based appointment scheduling system built using PHP, MySQL, JavaScript, and Bootstrap.
It provides customer self-booking, real-time slot availability, staff and admin dashboards, conflict-free booking logic, slot blocking, cancellations, and reporting with CSV export.

## Features

### Customer Booking

- Public customer booking page without login
- Date-wise slot availability
- Real-time booking with conflict prevention

### Staff Dashboard

- View daily schedule
- Book appointments for customers
- Live updates after booking or cancellation

### Admin Dashboard

- Configure working hours and breaks
- Block and unblock slots
- Cancel bookings
- View complete daily schedule with color-coded slots

### Slot Management

- Dynamic slot generation (no slots stored permanently)
- Breaks and blocked slots handled automatically
- Prevents double booking using backend validation and database constraints

### Reports

- Date-range based booking reports
- Booking summary and history
- Generates a CSV File
  
## Technology Stack

### Frontend:

- HTML
- CSS
- JavaScript
- Bootstrap

### Backend:

- PHP

### Database:

- MySQL

### Server:

- XAMPP (Apache + MySQL)

## Project Structure

slot_optimizer/
│
├── admin/
│   ├── dashboard.php
│   ├── config_slots.php
│   └── reports.php
│
├── staff/
│   └── dashboard.php
│
├── public/
│   ├── booking.php
│   ├── login.php
│   └── logout.php
│
├── api/
│   ├── available_slots.php
│   ├── book.php
│   ├── cancel.php
│   ├── block.php
│   ├── unblock.php
│   ├── report.php
│   └── export_csv.php
│
├── config/
│   ├── db.php
│   ├── auth.php
│   └── slot_service.php
│
├── assets/
│   ├── css/
│   └── js/
│
├── database.sql
├── task.md
└── implementation_plan.md

## How to Run the Project Using XAMPP (From ZIP File)

### Step 1: Extract the ZIP

Extract the ZIP file and rename the folder to:

slot_optimizer

### Step 2: Move to XAMPP htdocs

Copy the folder into:
C:\xampp\htdocs\

### Step 3: Start XAMPP

Open XAMPP Control Panel and start:

Apache

MySQL

### Step 4: Create Database

Open browser and go to:
http://localhost/phpmyadmin

Create a new database named:

smart_appointment_optimizer

### Step 5: Import Database

Select the database smart_appointment_optimizer
Click Import
Choose the file database.sql
Click Go

### Step 6: Configure Database Connection
Open:
config/db.php

Ensure values are:
host: localhost
username: root
password: (empty)
database: smart_appointment_optimizer

## Accessing the Application

Customer Booking Page:
http://localhost/slot_optimizer/public/booking.php

Admin Login:
http://localhost/slot_optimizer/public/login.php

Admin Dashboard:
http://localhost/slot_optimizer/admin/dashboard.php

Staff Dashboard:
http://localhost/slot_optimizer/staff/dashboard.php


## Default Login Credentials

### Admin
- Email: admin@example.com
- Password: Admin@123

### Staff
- Email: staff@example.com
- Password: Staff@123

## Slot Status Color Legend
- Green: Available
- Blue: Booked
- Red: Blocked
- Grey: Break or Unavailable

## Booking Rules
- Slots are generated dynamically based on admin configuration
- Double booking is prevented using backend validation and database checks
- Slot status updates instantly across Customer, Staff, and Admin dashboards
- Conflict attempts return proper error responses

## Reports and Analytics
- Filter bookings by date range
- View booking history and status
- Export booking data as CSV

## Notes
- Slots are not stored permanently in the database
- Availability is calculated in real time
- Designed to handle race conditions safely

## Future Enhancements
- Email or SMS notifications
- Customer rescheduling
- Mobile UI optimization
- Advanced analytics and charts


