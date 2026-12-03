# 🚀 UniCore System – Smart Campus Management Platform

UniCore is a full-stack university operations management platform developed to simplify campus activities, optimize resource utilization, and improve collaboration among students, staff, and administrators.

The system provides a centralized digital environment that combines resource reservations, maintenance management, notifications, and administrative operations within a single platform.

## ✨ Core Features

### 🔐 1. User Management & Authentication
- Secure login and authentication using JWT and Google OAuth2
- Role-Based Access Control (RBAC) for students/users and administrators
- Personalized dashboards and user profile management
- Secure API endpoints implemented with Spring Security

### 🏢 2. Resource & Reservation Management
- Real-time availability of campus resources, including laboratories, rooms, and equipment
- Smart reservation system with conflict detection, capacity validation, and time-slot selection
- Structured booking lifecycle: Pending → Approved → Cancel Requested → Cancelled
- Visual representation of available, booked, and pending time slots
- Downloadable booking confirmation PDFs

### 🛠️ 3. Maintenance & Incident Management
- Create, manage, and monitor maintenance requests
- Complete ticket lifecycle: Open → In Progress → Resolved → Closed / Rejected
- Communication and collaborative updates between users and administrators
- Ticket activity history and timeline tracking
- Priority-based incident management, from Low to Critical
- Export incident reports in PDF format

### 🔔 4. Notification Management
- Near real-time notifications with automatic refresh
- Event-driven alerts for booking requests, approvals, cancellation requests, and ticket updates
- Individual read/unread notification tracking
- Direct navigation to relevant system pages through notifications

### 📊 5. Administrative Dashboard
- Centralized overview of total bookings, pending approvals, active resources, and registered users
- Quick access to booking approvals, cancellation requests, and maintenance ticket management
- Clean, responsive, and user-friendly dashboard interface

### 📄 6. Reporting & PDF Export
- Booking confirmation reports
- Maintenance and incident reports
- Resource information reports
- Administrative reports in list-view format
- Efficient PDF generation through backend services

### 🎨 7. User Interface & Experience
- Responsive dashboard with sidebar navigation
- Modern card-based interface
- Consistent, color-coded status indicators
- Breadcrumb navigation for improved usability
- Role-specific interface elements, including restricted chatbot visibility for administrators
- Clear validation messages and error-handling feedback

## 💻 Technology Stack

**Backend**
- Java 17+
- Spring Boot 3
- Spring Security (JWT & OAuth2)
- Hibernate / JPA
- MySQL

**Frontend**
- React (Vite)
- Vanilla CSS (Custom Styling)
- Axios (API Communication)

## ⚙️ System Architecture

UniCore follows a RESTful, client-server architecture with a modular backend structure to support scalability and maintainability.

**Core Service Modules:**
- Booking Service
- Ticket Service
- Resource Service
- Notification Service

The system incorporates role-based API security and separation between frontend and backend components, ensuring a structured and scalable application architecture.
