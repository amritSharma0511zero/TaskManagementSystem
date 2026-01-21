# Task Management API

A secure RESTful API built with Node.js, TypeScript, Express, and Prisma for managing tasks with JWT authentication.

## Features

- **User Authentication**: Register, login, logout with JWT tokens
- **Token Management**: Access tokens (short-lived) and refresh tokens (long-lived)
- **Task CRUD Operations**: Create, read, update, and delete tasks
- **Task Filtering**: Filter tasks by status (pending, in_progress, completed)
- **Task Search**: Search tasks by title
- **Pagination**: Load tasks in batches
- **Security**: Password hashing with bcrypt, HTTP-only cookies for refresh tokens

## Tech Stack

- **Runtime**: Node.js
- **Language**: TypeScript
- **Framework**: Express.js
- **ORM**: Prisma
- **Database**: SQLite (can be easily switched to PostgreSQL/MySQL)
- **Authentication**: JWT (jsonwebtoken)
- **Password Hashing**: bcrypt
- **Validation**: Zod

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn

## Installation

1. Clone the repository and navigate to the project directory:
```bash
cd "D:\OneDrive\Desktop\New folder (3)"
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
Create a `.env` file in the root directory:
```env
DATABASE_URL="file:./dev.db"
JWT_ACCESS_SECRET=your-access-token-secret-key-change-this-in-production
JWT_REFRESH_SECRET=your-refresh-token-secret-key-change-this-in-production
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
PORT=3000
```

4. Generate Prisma Client:
```bash
npm run prisma:generate
```

5. Run database migrations:
```bash
npm run prisma:migrate
```

## Running the Application

### Development Mode
```bash
npm run dev
```

### Production Mode
```bash
npm run build
npm start
```

The server will start on `http://localhost:3000` (or the port specified in your `.env` file).

## API Endpoints

### Authentication Endpoints

#### Register User
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

Response includes:
- `accessToken`: Short-lived token for API access
- `refreshToken`: Stored as HTTP-only cookie
- `user`: User information

#### Refresh Token
```http
POST /auth/refresh
```

Returns a new access token using the refresh token from cookies.

#### Logout
```http
POST /auth/logout
```

Clears the refresh token from the database and cookies.

### Task Endpoints

All task endpoints require authentication. Include the access token in the Authorization header:
```
Authorization: Bearer <access_token>
```

#### Get All Tasks (with pagination, filtering, and search)
```http
GET /tasks?page=1&limit=10&status=pending&search=task
```

Query Parameters:
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `status` (optional): Filter by status (pending, in_progress, completed)
- `search` (optional): Search tasks by title

#### Get Single Task
```http
GET /tasks/:id
```

#### Create Task
```http
POST /tasks
Content-Type: application/json

{
  "title": "My Task",
  "description": "Task description (optional)"
}
```

#### Update Task
```http
PATCH /tasks/:id
Content-Type: application/json

{
  "title": "Updated Title",
  "description": "Updated description",
  "status": "in_progress"
}
```

#### Delete Task
```http
DELETE /tasks/:id
```

#### Toggle Task Status
```http
PATCH /tasks/:id/toggle
```

Cycles through: pending → in_progress → completed → pending

## Error Handling

The API returns standard HTTP status codes:
- `200`: Success
- `201`: Created
- `400`: Bad Request (validation errors)
- `401`: Unauthorized (invalid/missing token)
- `404`: Not Found
- `500`: Internal Server Error

Error responses follow this format:
```json
{
  "error": "Error message",
  "details": [] // Optional, for validation errors
}
```

## Database Schema

### User
- `id`: UUID (primary key)
- `email`: String (unique)
- `password`: String (hashed)
- `refreshToken`: String (nullable)
- `createdAt`: DateTime
- `updatedAt`: DateTime

### Task
- `id`: UUID (primary key)
- `title`: String
- `description`: String (nullable)
- `status`: String (default: "pending")
- `userId`: UUID (foreign key to User)
- `createdAt`: DateTime
- `updatedAt`: DateTime

## Security Features

1. **Password Hashing**: All passwords are hashed using bcrypt before storage
2. **JWT Tokens**: Access tokens expire after 15 minutes (configurable)
3. **Refresh Tokens**: Long-lived tokens stored in HTTP-only cookies
4. **Token Validation**: All protected routes verify JWT tokens
5. **User Isolation**: Users can only access their own tasks

## Development

### Prisma Studio
View and edit your database using Prisma Studio:
```bash
npm run prisma:studio
```

### Database Migrations
Create a new migration:
```bash
npm run prisma:migrate
```

## Notes

- The default database is SQLite for easy setup. For production, consider using PostgreSQL or MySQL.
- Search functionality is case-sensitive with SQLite. For case-insensitive search, switch to PostgreSQL or MySQL.
- Refresh tokens are stored as HTTP-only cookies for enhanced security.
- Access tokens should be stored securely on the client side (e.g., in memory or secure storage).

## License

ISC
