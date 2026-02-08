# Todo API with Express & MongoDB

A RESTful API for a todo application with user authentication built using Express.js and MongoDB.

## Features

- User authentication (register, login, logout)
- JWT-based authorization
- CRUD operations for todos
- User-specific todo lists
- Password hashing with bcrypt

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas)

## Installation

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

3. Update the `.env` file with your configuration:

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/todo-app
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=30d
```

## Running the Application

Development mode with auto-restart:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

## API Endpoints

### Authentication (`/api/auth`)

- **POST** `/api/auth/register` - Register a new user

  ```json
  {
    "username": "john",
    "email": "john@example.com",
    "password": "password123"
  }
  ```

- **POST** `/api/auth/login` - Login user

  ```json
  {
    "email": "john@example.com",
    "password": "password123"
  }
  ```

- **POST** `/api/auth/logout` - Logout user (requires authentication)

- **GET** `/api/auth/me` - Get current user (requires authentication)

### Todos (`/api/todos`)

All todo endpoints require authentication. Include the JWT token in the Authorization header:

```
Authorization: Bearer <your_token>
```

- **GET** `/api/todos` - Get all todos for logged-in user

- **GET** `/api/todos/:id` - Get a specific todo

- **POST** `/api/todos` - Create a new todo

  ```json
  {
    "title": "Buy groceries",
    "description": "Milk, eggs, bread",
    "completed": false
  }
  ```

- **PUT** `/api/todos/:id` - Update a todo

  ```json
  {
    "title": "Buy groceries",
    "description": "Milk, eggs, bread, butter",
    "completed": true
  }
  ```

- **DELETE** `/api/todos/:id` - Delete a todo

## Project Structure

```
.
├── config/
│   └── database.js          # Database connection
├── controllers/
│   ├── authController.js    # Authentication logic
│   └── todoController.js    # Todo CRUD logic
├── middleware/
│   └── auth.js              # JWT authentication middleware
├── models/
│   ├── User.js              # User model
│   └── Todo.js              # Todo model
├── routes/
│   ├── auth.js              # Auth routes
│   └── todos.js             # Todo routes
├── .env.example             # Environment variables template
├── .gitignore
├── package.json
├── server.js                # Entry point
└── README.md
```

## Response Format

Success Response:

```json
{
  "success": true,
  "data": { ... }
}
```

Error Response:

```json
{
  "success": false,
  "message": "Error message"
}
```
