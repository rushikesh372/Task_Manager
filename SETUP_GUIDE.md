# Quick Setup Guide

## First Time Setup

### 1. Install Backend Dependencies
```bash
cd backend
npm install
```

### 2. Install Frontend Dependencies
```bash
cd frontend
npm install
```

### 3. Configure Environment
Edit `backend/.env`:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=change_this_to_a_secure_random_string
JWT_EXPIRE=7d
```

### 4. Start MongoDB
Make sure MongoDB is running on your system.

### 5. Start Servers

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```
✅ Backend: http://localhost:3000

**Terminal 2 - Frontend:**
```bash
cd frontend
npm start
```
✅ Frontend: http://localhost:4201

---

## Create Test Users

### Option 1: Using Frontend
1. Go to http://localhost:4201
2. Click "Sign up"
3. Create users with different roles

### Option 2: Using Postman/cURL

**Create Admin:**
```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "email": "admin@test.com",
    "password": "admin123",
    "role": "admin"
  }'
```

**Create Developer:**
```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "username": "developer1",
    "email": "dev@test.com",
    "password": "dev123",
    "role": "developer"
  }'
```

**Create QA:**
```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "username": "qa1",
    "email": "qa@test.com",
    "password": "qa123",
    "role": "qa"
  }'
```

---

## Test Authentication

**Login:**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@test.com",
    "password": "admin123"
  }'
```

Save the token from response!

---

## Test Task Operations

**Create Task (need token from login):**
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test Task",
    "description": "This is a test task",
    "status": "pending",
    "priority": "high",
    "dueDate": "2026-04-15"
  }'
```

**Get All Tasks:**
```bash
curl -X GET http://localhost:3000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

---

## Verification Checklist

- [ ] MongoDB is running
- [ ] Backend server started (port 3000)
- [ ] Frontend server started (port 4201)
- [ ] Can access http://localhost:4201
- [ ] Can signup new user
- [ ] Can login with created user
- [ ] Can see tasks page after login
- [ ] Can create a task (as developer or admin)
- [ ] Can update task status
- [ ] Can delete task
- [ ] Logout works correctly

---

## Common Issues

### "Cannot connect to MongoDB"
- Ensure MongoDB is running
- Check connection string in `.env`

### "Port already in use"
- Frontend: Use `ng serve --port 4202`
- Backend: Change PORT in `.env`

### "Token not valid"
- Login again to get new token
- Check token expiration (7 days default)

### "403 Forbidden"
- Check user role has permission
- QA cannot create tasks
- Only admin can view all users

---

## Import Postman Collection

1. Open Postman
2. Import `Task_Manager_API_Collection.postman.json`
3. Create environment
4. Add variable: `auth_token`
5. Login requests auto-save tokens
6. Test all endpoints!

---

## Next Steps

1. Create multiple users with different roles
2. Test role-based permissions
3. Create and assign tasks
4. Test task filters
5. Review API documentation in `API_TESTING_GUIDE.md`

Happy coding! 🚀
