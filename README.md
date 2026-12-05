# Ride Booking and Trip Management System

## Project Overview

The Ride Booking and Trip Management System is a MySQL-based database project designed to manage the essential operations of a ride-booking platform.

The system maintains information about users, drivers, vehicles, ride bookings, payments, and customer reviews. It uses relational database concepts to organize data efficiently and maintain relationships between different entities.

## Features

- User information management
- Driver information management
- Vehicle registration and management
- Ride booking and trip status tracking
- Payment management
- Customer ratings and reviews
- Primary key and foreign key constraints
- Unique constraints to prevent duplicate records

## Technologies Used

- **Database:** MySQL
- **Database Management Tool:** MySQL Workbench
- **Query Language:** SQL

## Database Structure

The database name is `ride_booking_system`.

| Table | Description |
|---|---|
| users | Stores user registration and account details |
| drivers | Stores driver information and availability |
| vehicles | Stores vehicle details associated with drivers |
| rides | Stores ride booking and trip information |
| payments | Stores ride payment details |
| reviews | Stores customer ratings and feedback |
| couriers | Stores courier sender, receiver, and tracking information |

## Database Relationships

- A user can book multiple rides.
- A driver can be associated with multiple rides.
- Each vehicle is associated with a driver.
- Each payment is linked to a ride.
- Reviews are linked to rides, users, and drivers.

## How to Install and Run

### Step 1: Install MySQL

Install MySQL Server and MySQL Workbench.

### Step 2: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Ride-Booking-and-Trip-Management-System.git
```

### Step 3: Create the Database

Open MySQL Workbench and execute:

```sql
CREATE DATABASE ride_booking_system;
```

### Step 4: Import the SQL File

1. Open MySQL Workbench.
2. Select Server → Data Import.
3. Choose Import from Self-Contained File.
4. Select `database/ride_booking_system.sql`.
5. Select the target database.
6. Click Start Import.

### Step 5: Verify the Tables

```sql
USE ride_booking_system;

SHOW TABLES;
```

## Project Objectives

- Understand relational database management.
- Implement primary keys and foreign keys.
- Design relationships between multiple database tables.
- Practice SQL database creation and management.
- Understand real-world ride-booking database structures.

## Future Enhancements

- Add stored procedures and triggers.
- Implement advanced SQL queries and joins.
- Add revenue and ride analytics.
- Integrate the database with a Java application.
- Implement user authentication and role management.

## Author

**DEEPAK D**

## License

This project is available for educational and learning purposes.
