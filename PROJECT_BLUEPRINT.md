# 🚚 PacketFlow – Project Blueprint

## 1. Project Description

PacketFlow is a package tracking and delivery management system.  
Senders can create packages, carriers scan them at checkpoints during delivery, and recipients can track the full delivery history.

The goal is to simulate a real-world logistics system with role-based access control and clear tracking functionality.

---

## 2. Users & Roles (RBAC)

### Admin
- Full access to the system
- Manage users, packages, and routes

### Sender
- Register and login
- Create packages
- View own packages

### Carrier
- Login
- Scan packages at checkpoints
- Update package status

### Recipient
- View package tracking
- Read-only access to delivery history

---

## 3. MVP (Minimum Viable Product)

The MVP includes the core functionality:

- User authentication (register & login)
- Role-based access control (RBAC)
- Create package
- Create route
- Add checkpoints to a route
- Scan packages at checkpoints
- Track full package history

### Not included in MVP:
- Webhooks
- Batch import
- Delivery estimation
- Notifications
- Advanced dashboards

---

## 4. Core User Flow

1. Sender logs in  
2. Sender creates a package  
3. A route with checkpoints is assigned  
4. Carrier scans the package at checkpoints  
5. Each scan updates the package status  
6. Recipient views tracking history  

---

## 5. Data Models

### User
- id
- name
- email
- password (hashed)
- role (Admin | Sender | Carrier | Recipient)
- createdAt

---

### Package
- id
- trackingNumber
- sender (User)
- recipient (User)
- weight
- dimensions
- status
- route (Route)
- createdAt
- updatedAt
- isDeleted (soft delete for GDPR)

---

### Route
- id
- name
- checkpoints (array of Checkpoint)
- createdAt

---

### Checkpoint
- id
- name
- location
- order (position in route)

---

### Scan
- id
- package (Package)
- checkpoint (Checkpoint)
- status
- timestamp
- location (optional GPS)

---

## 6. Package Status Flow

- created  
- assigned  
- picked_up  
- in_transit  
- at_checkpoint  
- out_for_delivery  
- delivered  

---

## 7. API Design (Draft)

### Auth
- POST /auth/register  
- POST /auth/login  
- GET /auth/me  

---

### Packages
- POST /packages  
- GET /packages  
- GET /packages/:id  
- PATCH /packages/:id/status  

---

### Routes
- POST /routes  
- GET /routes/:id  
- POST /routes/:id/checkpoints  

---

### Scans
- POST /scans  

---

### Tracking
- GET /tracking/:trackingNumber  

---

## 8. Frontend Pages (Basic Structure)

- Login Page  
- Register Page  
- Dashboard  
- Create Package Page  
- Package Tracking Page  
- Scan Page (Carrier)  
- Admin Dashboard  

---

## 9. Tech Stack

### Backend
- Node.js  
- Express  
- TypeScript  
- MongoDB (Mongoose)  
- JWT (authentication)  
- bcrypt (password hashing)  
- Zod (validation)  
- Jest + Supertest (testing)  

---

### Frontend
- React  
- Vite  
- TypeScript  
- React Router  
- Fetch / Axios  

---

## 10. Development Plan

### Phase 1 – Setup
- Backend project setup
- Frontend project setup
- GitHub workflow

---

### Phase 2 – Authentication
- User model
- Register & login
- JWT authentication
- RBAC middleware

---

### Phase 3 – Core Models
- Package
- Route
- Checkpoint
- Scan

---

### Phase 4 – Core Features
- Create package
- Assign route
- Scan system
- Tracking API

---

### Phase 5 – Frontend
- Build pages
- Connect to backend APIs

---

### Phase 6 – Testing & Deployment
- API testing
- Bug fixing
- Deployment
- Documentation

---

## 📌 Final Note

This blueprint defines the structure and direction of the project.  
All development tasks should be based on this document.
