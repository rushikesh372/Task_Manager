# Task Manager API Testing Guide

## Overview
This document provides instructions for testing all API endpoints with different user roles.

## Base URL
```
http://localhost:3000
```

## Authentication

All task-related endpoints require JWT token in the Authorization header:
```
Authorization: Bearer <your_token_here>
```

---

## 1. Authentication Endpoints

### 1.1 Signup (Create User)

**Endpoint:** `POST /api/auth/signup`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123",
  "role": "developer"
}
```

**Roles:** `admin`, `developer`, `qa`

**Response:**
```json
{
  "message": "User registered successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "developer"
  }
}
```

---

### 1.2 Login

**Endpoint:** `POST /api/auth/login`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "developer"
  }
}
```

---

### 1.3 Get Current User

**Endpoint:** `GET /api/auth/me`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "username": "john_doe",
  "email": "john@example.com",
  "role": "developer",
  "createdAt": "2026-04-04T10:30:00.000Z"
}
```

---

### 1.4 Get All Users (Admin Only)

**Endpoint:** `GET /api/auth/users`

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Response:**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "username": "admin",
    "email": "admin@example.com",
    "role": "admin",
    "createdAt": "2026-04-04T10:00:00.000Z"
  },
  {
    "_id": "507f1f77bcf86cd799439012",
    "username": "developer1",
    "email": "dev@example.com",
    "role": "developer",
    "createdAt": "2026-04-04T10:15:00.000Z"
  }
]
```

---

## 2. Task Endpoints

### 2.1 Get All Tasks

**Endpoint:** `GET /api/tasks`

**Headers:**
```
Authorization: Bearer <token>
```

**Notes:**
- Admin: sees all tasks
- Developer/QA: sees only tasks they created or are assigned to

**Response:**
```json
[
  {
    "_id": "507f1f77bcf86cd799439013",
    "title": "Implement Authentication",
    "description": "Add JWT authentication",
    "status": "in-progress",
    "priority": "high",
    "dueDate": "2026-04-15T00:00:00.000Z",
    "createdBy": {
      "_id": "507f1f77bcf86cd799439011",
      "username": "developer1",
      "email": "dev@example.com",
      "role": "developer"
    },
    "assignedTo": {
      "_id": "507f1f77bcf86cd799439012",
      "username": "qa1",
      "email": "qa@example.com",
      "role": "qa"
    },
    "createdAt": "2026-04-04T10:00:00.000Z",
    "updatedAt": "2026-04-04T11:30:00.000Z"
  }
]
```

---

### 2.2 Get Task By ID

**Endpoint:** `GET /api/tasks/:id`

**Headers:**
```
Authorization: Bearer <token>
```

**Response:** Same as single task object above

---

### 2.3 Create Task (Developer/Admin Only)

**Endpoint:** `POST /api/tasks`

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Fix Login Bug",
  "description": "Users cannot login with special characters in password",
  "status": "pending",
  "priority": "high",
  "dueDate": "2026-04-10",
  "assignedTo": "507f1f77bcf86cd799439012"
}
```

**Fields:**
- `title` (required): string
- `description` (optional): string
- `status` (optional): "pending" | "in-progress" | "completed" (default: "pending")
- `priority` (optional): "low" | "medium" | "high" (default: "medium")
- `dueDate` (optional): ISO date string
- `assignedTo` (optional): User ID to assign task

**Response:** Created task object

---

### 2.4 Update Task

**Endpoint:** `PUT /api/tasks/:id`

**Headers:**
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Notes:**
- Only admin or task creator can update
- All fields are optional

**Request Body:**
```json
{
  "title": "Fix Login Bug - Updated",
  "description": "Issue resolved in password validation",
  "status": "completed",
  "priority": "high",
  "dueDate": "2026-04-10",
  "assignedTo": "507f1f77bcf86cd799439012"
}
```

**Response:** Updated task object

---

### 2.5 Delete Task

**Endpoint:** `DELETE /api/tasks/:id`

**Headers:**
```
Authorization: Bearer <token>
```

**Notes:**
- Only admin or task creator can delete

**Response:**
```json
{
  "message": "Task deleted successfully"
}
```

---

## 3. Role-Based Access Control

### Admin Role
- ✅ Can create tasks
- ✅ Can view all tasks
- ✅ Can update any task
- ✅ Can delete any task
- ✅ Can view all users

### Developer Role
- ✅ Can create tasks
- ✅ Can view tasks they created or are assigned to
- ✅ Can update tasks they created
- ✅ Can delete tasks they created
- ❌ Cannot view all users

### QA Role
- ❌ Cannot create tasks
- ✅ Can view tasks they created or are assigned to
- ✅ Can update tasks they created
- ✅ Can delete tasks they created
- ❌ Cannot view all users

---

## 4. Testing Workflow

### Step 1: Create Test Users
```bash
# Create Admin User
POST /api/auth/signup
{
  "username": "admin",
  "email": "admin@example.com",
  "password": "admin123",
  "role": "admin"
}

# Create Developer User
POST /api/auth/signup
{
  "username": "developer1",
  "email": "dev@example.com",
  "password": "dev123",
  "role": "developer"
}

# Create QA User
POST /api/auth/signup
{
  "username": "qa1",
  "email": "qa@example.com",
  "password": "qa123",
  "role": "qa"
}
```

### Step 2: Login and Save Tokens
Login with each user and save their tokens for testing.

### Step 3: Test Task Creation
- ✅ Login as Developer → Create Task (Should work)
- ✅ Login as Admin → Create Task (Should work)
- ❌ Login as QA → Create Task (Should fail with 403)

### Step 4: Test Task Viewing
- Admin sees all tasks
- Developer sees only their tasks
- QA sees only their tasks

### Step 5: Test Task Updates/Deletion
- Test updating/deleting own tasks
- Test updating/deleting others' tasks (should fail for non-admin)

---

## 5. Error Responses

### 400 Bad Request
```json
{
  "message": "Error creating task",
  "error": "Validation error details"
}
```

### 401 Unauthorized
```json
{
  "message": "No token, authorization denied"
}
```

### 403 Forbidden
```json
{
  "message": "Access denied. Required role: admin or developer"
}
```

### 404 Not Found
```json
{
  "message": "Task not found"
}
```

### 500 Server Error
```json
{
  "message": "Server error",
  "error": "Error details"
}
```

---

## 6. Using Postman Collection

1. Import `Task_Manager_API_Collection.postman.json`
2. Create a new environment with variable: `auth_token`
3. Login requests automatically save tokens to `auth_token`
4. All protected routes use `{{auth_token}}` for authorization

---

## 7. Using cURL Examples

### Signup
```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"username":"john","email":"john@example.com","password":"pass123","role":"developer"}'
```

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"pass123"}'
```

### Get Tasks (with token)
```bash
curl -X GET http://localhost:3000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Create Task
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Task","status":"pending","priority":"medium"}'
```
