# Task Manager Application

A full-stack task management system with **JWT Authentication** and **Role-Based Access Control** built with MongoDB, Node.js, Express, and Angular 15.

## 🚀 Features

### Authentication & Authorization
- ✅ **JWT Token-based Authentication**
- ✅ **Three User Roles**: Admin, Developer, QA
- ✅ **Role-Based Access Control (RBAC)**
- ✅ **Protected API Routes**
- ✅ **Secure Password Hashing** (bcryptjs)

### Task Management
- ✅ **CRUD Operations** for tasks
- ✅ **Task Assignment** to users
- ✅ **Priority Levels** (Low, Medium, High)
- ✅ **Status Tracking** (Pending, In Progress, Completed)
- ✅ **Due Date Management**
- ✅ **Filter Tasks by Status**
- ✅ **User-specific Task Views**

### UI/UX
- ✅ **Modern Responsive Design**
- ✅ **Login/Signup Pages**
- ✅ **Protected Routes** with Angular Guards
- ✅ **Role Badges**
- ✅ **HTTP Interceptor** for automatic token injection

```
Task_Manager/
├── backend/           # Node.js + Express API
│   ├── controllers/   # Request handlers
│   ├── models/        # MongoDB models
│   ├── routes/        # API routes
│   ├── .env          # Environment variables
│   ├── package.json
│   └── server.js     # Entry point
│
└── frontend/          # Angular application
    ├── src/
    │   ├── app/
    │   │   ├── components/  # UI components
    │   │   ├── models/      # TypeScript interfaces
    │   │   └── services/    # API services
    │   ├── index.html
    │   └── main.ts
    ├── angular.json
    ├── package.json
    └── tsconfig.json
```

## 📋 User Roles & Permissions

### 👨‍💼 Admin
- ✅ Create, view, update, and delete **all tasks**
- ✅ View all users
- ✅ Full system access

### 👨‍💻 Developer
- ✅ Create new tasks
- ✅ View tasks they created or are assigned to
- ✅ Update/delete their own tasks
- ❌ Cannot view all users

### 🧪 QA
- ✅ View tasks they created or are assigned to
- ✅ Update/delete their own tasks
- ❌ Cannot create new tasks
- ❌ Cannot view all users

---

## 📁 Project Structure

- Node.js (v16 or higher)
- MongoDB (running locally or remote)
- npm or yarn
- Angular CLI (optional, included in project dependencies)

## Backend Setup

1. Navigate to the backend folder:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
   - Edit the `.env` file
   - Set `JWT_SECRET` to a secure random string
   - Default MongoDB: `mongodb://localhost:27017/taskmanager`

4. Start the backend server:
```bash
npm run dev    # Development mode with nodemon
# OR
npm start      # Production mode
```

The API will run on `http://localhost:3000`

## Frontend Setup

1. Navigate to the frontend folder:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the Angular development server:
```bash
npm start
```

The application will open at `http://localhost:4201`

---

## 🔐 API Endpoints

### Authentication Endpoints
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/auth/signup` | Public | Register new user |
| POST | `/api/auth/login` | Public | User login |
| GET | `/api/auth/me` | Protected | Get current user |
| GET | `/api/auth/users` | Admin Only | Get all users |

### Task Endpoints
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/tasks` | Protected | Get all accessible tasks |
| GET | `/api/tasks/:id` | Protected | Get task by ID |
| POST | `/api/tasks` | Developer/Admin | Create new task |
| PUT | `/api/tasks/:id` | Protected | Update task |
| DELETE | `/api/tasks/:id` | Protected | Delete task |

### Health Check
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/health` | Public | Server health check |

**Note:** All protected endpoints require JWT token in Authorization header:
```
Authorization: Bearer <your_token>
```

---

## 📝 API Testing

### Using Postman
1. Import `Task_Manager_API_Collection.postman.json`
2. Create environment with variable: `auth_token`
3. Run signup/login requests (tokens auto-save)
4. Test protected endpoints

### Using cURL

**Signup:**
```bash
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"username":"john","email":"john@example.com","password":"pass123","role":"developer"}'
```

**Login:**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"pass123"}'
```

**Create Task:**
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Fix Bug","status":"pending","priority":"high"}'
```

**Get Tasks:**
```bash
curl -X GET http://localhost:3000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN"
```

📖 **Complete API Documentation:** See [API_TESTING_GUIDE.md](./API_TESTING_GUIDE.md)

---

## 🧪 Testing Workflow

1. **Create Test Users**
   ```bash
   # Admin
   POST /api/auth/signup
   {"username":"admin","email":"admin@test.com","password":"admin123","role":"admin"}
   
   # Developer
   POST /api/auth/signup
   {"username":"dev1","email":"dev@test.com","password":"dev123","role":"developer"}
   
   # QA
   POST /api/auth/signup
   {"username":"qa1","email":"qa@test.com","password":"qa123","role":"qa"}
   ```

2. **Login and Save Tokens**
   - Login with each user
   - Save JWT tokens for testing

3. **Test Role-Based Access**
   - ✅ Developer creates task → Success
   - ❌ QA creates task → 403 Forbidden
   - ✅ Admin sees all tasks → Success
   - ✅ Developer sees only their tasks → Success

---

## 🎨 Frontend Features

### Pages
- **Login Page** (`/login`) - User authentication
- **Signup Page** (`/signup`) - New user registration
- **Task List** (`/tasks`) - Main dashboard (protected)

### Components
- **Task List** - Grid view with filtering
- **Task Form** - Modal for create/edit
- **Task Item** - Individual task card with actions

### Services
- **AuthService** - Authentication & user management
- **TaskService** - Task CRUD operations

### Guards
- **AuthGuard** - Route protection and role-based access

---

## 🔒 Security Features

- ✅ **Password Hashing** with bcryptjs (salt rounds: 10)
- ✅ **JWT Token Expiration** (7 days default)
- ✅ **HTTP-only Token Storage** in localStorage
- ✅ **Route Protection** with Angular guards
- ✅ **API Authorization** middleware on all protected routes
- ✅ **Input Validation** with express-validator
- ✅ **Role-Based Access Control** on backend and frontend

---

## 📦 Technologies Used

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database with Mongoose ODM
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **express-validator** - Request validation
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment configuration

### Frontend
- **Angular 15** - Frontend framework
- **TypeScript** - Type-safe JavaScript
- **RxJS** - Reactive programming
- **Angular Forms** - Reactive forms
- **HttpClient** - HTTP communication
- **Router** - Navigation and guards

---

## 🚦 Quick Start (Both Servers)

**Terminal 1 (Backend):**
```bash
cd backend
npm install
npm run dev
```
✅ Backend running on `http://localhost:3000`

**Terminal 2 (Frontend):**
```bash
cd frontend
npm install
npm start
```
✅ Frontend running on `http://localhost:4201`

**Default Login:**
Create an account via `/signup` or use Postman to create test users.

---

## 📊 Data Models

### User Schema
```javascript
{
  username: String (required, unique, min: 3)
  email: String (required, unique)
  password: String (required, hashed, min: 6)
  role: String (enum: ['admin', 'developer', 'qa'])
  createdAt: Date
}
```

### Task Schema
```javascript
{
  title: String (required)
  description: String
  status: String (enum: ['pending', 'in-progress', 'completed'])
  priority: String (enum: ['low', 'medium', 'high'])
  dueDate: Date
  createdBy: ObjectId (ref: User, required)
  assignedTo: ObjectId (ref: User)
  createdAt: Date
  updatedAt: Date
}
```

---

## 🐛 Troubleshooting

### Backend Issues
- **MongoDB connection failed**: Ensure MongoDB is running
- **JWT errors**: Check JWT_SECRET in `.env`
- **Module not found**: Run `npm install` in backend folder

### Frontend Issues
- **Compilation errors**: Run `npm install` in frontend folder
- **Port 4201 in use**: Change port with `ng serve --port 4202`
- **CORS errors**: Check backend CORS configuration

### Authentication Issues
- **401 Unauthorized**: Check if token is valid and not expired
- **403 Forbidden**: User doesn't have required role
- **Token not sent**: Check if Authorization header is set

---

## 📄 Environment Variables

Create `.env` file in backend folder:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=your_super_secret_jwt_key_change_in_production
JWT_EXPIRE=7d
```

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

---

## 📜 License

ISC

---

## 👨‍💻 Author

Built with ❤️ using MERN Stack + Angular

---

## 🎯 Future Enhancements

- [ ] Email verification
- [ ] Password reset functionality
- [ ] Task comments and attachments
- [ ] Real-time notifications
- [ ] Task activity logs
- [ ] Export tasks to PDF/Excel
- [ ] Dark mode theme
- [ ] Mobile app (React Native)

---

## 📞 Support

For issues or questions:
1. Check [API_TESTING_GUIDE.md](./API_TESTING_GUIDE.md)
2. Review error messages in console
3. Verify MongoDB is running
4. Ensure all dependencies are installed
