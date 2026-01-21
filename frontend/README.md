# Task Management Frontend

A modern, responsive web application built with Next.js, TypeScript, and Tailwind CSS for managing tasks.

## Features

- 🔐 **Authentication**: Login and Registration pages with JWT token management
- 📋 **Task Dashboard**: View all tasks with pagination, filtering, and search
- ✏️ **CRUD Operations**: Create, Read, Update, Delete, and Toggle task status
- 🔔 **Toast Notifications**: User-friendly notifications for all operations
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- 🔄 **Auto Token Refresh**: Automatically refreshes access tokens using refresh tokens

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **Notifications**: react-hot-toast
- **Date Formatting**: date-fns

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Backend API running on `http://localhost:3000`

## Installation

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file (already created) with:
```env
NEXT_PUBLIC_API_URL=http://localhost:3000
```

## Running the Application

### Development Mode
```bash
npm run dev
```

The application will be available at `http://localhost:3000` (or the next available port if 3000 is taken).

### Production Build
```bash
npm run build
npm start
```

## Project Structure

```
frontend/
├── app/
│   ├── dashboard/      # Task dashboard page
│   ├── login/          # Login page
│   ├── register/       # Registration page
│   ├── layout.tsx      # Root layout with providers
│   ├── page.tsx        # Home page (redirects to dashboard)
│   └── globals.css     # Global styles
├── components/
│   ├── TaskCard.tsx    # Task card component
│   └── TaskModal.tsx   # Modal for creating/editing tasks
├── contexts/
│   └── AuthContext.tsx  # Authentication context
├── lib/
│   └── api.ts          # API client and utilities
└── package.json
```

## Features Overview

### Authentication
- **Login**: Users can log in with email and password
- **Registration**: New users can create an account
- **Token Management**: Access tokens stored in localStorage, refresh tokens in HTTP-only cookies
- **Auto Refresh**: Automatically refreshes expired access tokens

### Task Management
- **View Tasks**: Display tasks in a responsive grid layout
- **Create Task**: Add new tasks with title and description
- **Edit Task**: Update task details and status
- **Delete Task**: Remove tasks with confirmation
- **Toggle Status**: Quickly cycle through task statuses (pending → in_progress → completed → pending)
- **Filter**: Filter tasks by status (pending, in_progress, completed)
- **Search**: Search tasks by title
- **Pagination**: Navigate through multiple pages of tasks

### Responsive Design
- Mobile-first approach
- Responsive grid layout (1 column on mobile, 2 on tablet, 3 on desktop)
- Touch-friendly buttons and inputs
- Optimized for all screen sizes

## Usage

1. **Register/Login**: Start by creating an account or logging in
2. **View Tasks**: See all your tasks on the dashboard
3. **Create Task**: Click "New Task" to add a task
4. **Filter/Search**: Use the search bar and status filter to find tasks
5. **Manage Tasks**: Edit, delete, or toggle task status using the buttons on each task card

## API Integration

The frontend connects to the backend API at the URL specified in `NEXT_PUBLIC_API_URL`. All API calls are handled through the `lib/api.ts` file, which includes:

- Automatic token injection in request headers
- Automatic token refresh on 401 errors
- Error handling and user feedback

## Environment Variables

- `NEXT_PUBLIC_API_URL`: Backend API URL (default: http://localhost:3000)

## Notes

- Access tokens are stored in localStorage
- Refresh tokens are stored as HTTP-only cookies (handled by the backend)
- The app automatically redirects to login if not authenticated
- Toast notifications provide feedback for all operations
