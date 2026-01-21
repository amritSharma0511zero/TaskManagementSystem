# Quick Setup Guide

## Step 1: Install Dependencies
```bash
npm install
```

## Step 2: Create .env File
Create a `.env` file in the root directory with the following content:

```env
DATABASE_URL="file:./dev.db"
JWT_ACCESS_SECRET=your-super-secret-access-key-change-in-production
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-in-production
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
PORT=3000
```

**Important**: Change the JWT secrets to strong, random strings in production!

## Step 3: Initialize Database
```bash
npm run prisma:generate
npm run prisma:migrate
```

When prompted for a migration name, you can use: `init`

## Step 4: Start the Server
```bash
npm run dev
```

The API will be available at `http://localhost:3000`

## Testing the API

### 1. Register a new user:
```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```

### 2. Login:
```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}' \
  -c cookies.txt
```

Save the `accessToken` from the response.

### 3. Create a task:
```bash
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{"title":"My First Task","description":"This is a test task"}'
```

### 4. Get all tasks:
```bash
curl -X GET "http://localhost:3000/tasks?page=1&limit=10" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### 5. Refresh token:
```bash
curl -X POST http://localhost:3000/auth/refresh \
  -b cookies.txt
```

## Using Postman or Similar Tools

1. Set up environment variables:
   - `base_url`: http://localhost:3000
   - `access_token`: (will be set after login)

2. For protected routes, add header:
   - Key: `Authorization`
   - Value: `Bearer {{access_token}}`

3. For refresh token endpoint, enable cookies in your request settings.
