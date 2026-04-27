# 🚍 Karachi Smart Transit System (KSTS)

## 📌 Overview
**Karachi Smart Transit System (KSTS)** is a Software Design and Analysis project focused on modeling and optimizing public transportation in Karachi.

This repository contains **system design artifacts only**, including UML diagrams and architectural concepts.

---

## 🧩 Software Design Approach

### 🔄 Process Model
- Iterative / Agile Model
- Supports incremental development and continuous feedback
- Suitable for modular systems (Booking, Payment, Tracking, etc.)

---

## 📊 System Modeling & Diagrams

### 1. Use Case Diagram
Represents interactions between system actors and functionalities.

**Actors:**
- Passenger
- Admin
- Driver
- Payment Service

**Key Use Cases:**
- Register/Login
- Book Trip
- Cancel Booking
- Make Payment
- Generate Ticket
- Manage Routes & Trips

---

### 2. Class Diagram
Defines system structure with classes, attributes, methods, and relationships.

**Core Entities:**
- User (Base Class)
- Passenger, Admin, Driver (Inheritance)
- Route, Trip, Bus, Stop
- Booking, Ticket, Payment, Report

**Key Relationships:**
- Inheritance (User → Passenger/Admin/Driver)
- Composition (Route → Stops)
- Association (Trip ↔ Bus, Driver)
- Aggregation (Route → Trips)

---

### 3. BCE (Boundary-Control-Entity) Model

**Boundary Classes (UI Layer):**
- PassengerUI
- DriverUI
- AdminUI

**Control Classes (Logic Layer):**
- BookingController
- PaymentController
- TripController
- RouteController
- ReportController

**Entity Classes (Data Layer):**
- User, Trip, Booking, Payment, Ticket, etc.

---

### 4. Activity Diagrams
Describe workflows and user actions.

- Passenger Booking Flow
- Driver Ticket Validation

---

### 5. Sequence Diagrams
Show interaction between components over time.

- Passenger Trip Booking
- Admin Trip Management
- Real-Time Bus Tracking

---

### 6. Deployment Diagram
Illustrates physical system deployment.

**Components:**
- Client (Browser / React App)
- Application Server (Flask)
- Database Server (MySQL)

---

### 7. Timing Diagrams
Represents system behavior over time.

- Trip Scheduling
- Booking Flow
- Real-Time Tracking Updates

---

## 🏗️ System Architecture (4+1 Model)

### Logical View
- Object-oriented structure (Class Diagram)
- Defines core system entities and relationships

### Process View
- Handles concurrency (booking, payments)
- Real-time updates using WebSockets
- Background tasks (notifications, tracking)

### Development View
- Organized into layers:
  - Presentation Layer
  - Application Layer
  - Domain Layer
  - Data Layer

### Physical View
- 3-Tier Architecture:
  - Client Tier (Frontend)
  - Application Tier (Backend)
  - Data Tier (Database)

### +1 Use Case View
- Captures system functionality from user perspective

---

## ⚙️ Key Concepts Used

- UML Modeling (Use Case, Class, Sequence, Activity, Deployment, Timing)
- Object-Oriented Design (Inheritance, Composition, Aggregation)
- Layered Architecture
- 3-Tier Architecture
- Real-Time Systems (WebSockets)
- Database Design & ORM
- Agile Development Methodology

---

## 📚 References
- UML 2.5.1 Specification
- React Documentation
- Flask Documentation
- MySQL Documentation
- SQLAlchemy ORM
- WebSocket Protocol (RFC 6455)

---

## 📌 Note
This repository focuses on **software design and system modeling only**.  
Implementation code is not included.
