# Task Management Application

A comprehensive Angular-based task management application with user authentication, dashboard analytics, and advanced task management features.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Application Structure](#application-structure)
- [Components Documentation](#components-documentation)
- [Services Documentation](#services-documentation)
- [Routing](#routing)
- [Authentication](#authentication)
- [Data Models](#data-models)
- [Usage Guide](#usage-guide)
- [Development](#development)
- [Build & Deployment](#build--deployment)
- [Troubleshooting](#troubleshooting)

## Overview

This Task Management Application is built with Angular 14 and provides a complete solution for managing tasks with user authentication, dashboard analytics, and CRUD operations. The application uses Bootstrap 5 for responsive UI design and DataTables for enhanced table functionality.

## Features

### 🔐 Authentication & User Management
- **User Registration**: New users can create accounts with validation
- **User Login**: Secure login with static admin credentials and registered users
- **Session Management**: Persistent login sessions using localStorage
- **Protected Routes**: Route guards ensure only authenticated users access protected pages

### 📊 Dashboard
- **Total Task Count**: Overview of all tasks in the system
- **Category Statistics**: Task counts by priority (High, Medium, Low)
- **Type Statistics**: Task counts by type (Front End, Back End)
- **Visual Cards**: Bootstrap-styled cards with color-coded categories

### ✅ Task Management
- **Create Tasks**: Add new tasks with name, description, type, category, and active status
- **Edit Tasks**: Update existing task information
- **Delete Tasks**: Remove tasks with confirmation dialog
- **Task Filtering**: Filter tasks by name, type, and category
- **DataTables Integration**: Advanced table with pagination, sorting, and search

### 🎨 User Interface
- **Bootstrap 5**: Modern, responsive design
- **Responsive Layout**: Works on desktop, tablet, and mobile devices
- **Navigation Bar**: Top navigation with menu items and logout functionality
- **Form Validation**: Real-time form validation with error messages

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14.x or higher)
- **npm** (v6.x or higher) or **yarn**
- **Angular CLI** (v14.x or higher)

To install Angular CLI globally:
```bash
npm install -g @angular/cli@14
```

## Installation

1. **Clone the repository** (if applicable) or navigate to the project directory:
```bash
cd task-management-application
```

2. **Install dependencies**:
```bash
npm install
```

This will install all required packages including:
- Angular 14 framework
- Bootstrap 5.3.8
- jQuery and DataTables
- RxJS for reactive programming

## Getting Started

1. **Start the development server**:
```bash
ng serve
# or
npm start
```

2. **Open your browser** and navigate to:
```
http://localhost:4200
```

3. **Default Login Credentials**:
   - Username: `admin`
   - Password: `admin123`

4. **Register a New User**:
   - Click "Register here" link on the login page
   - Fill in the registration form
   - After successful registration, you'll be redirected to login

## Application Structure

```
src/
├── app/
│   ├── components/
│   │   ├── dashboard/          # Dashboard component
│   │   ├── login/               # Login component
│   │   ├── register/            # Registration component
│   │   ├── navbar/              # Navigation bar component
│   │   ├── task-form/           # Task creation/edit form
│   │   └── task-list/           # Task list with DataTables
│   ├── guards/
│   │   └── auth.guard.ts        # Route protection guard
│   ├── models/
│   │   └── task.ts              # Task interface/model
│   ├── services/
│   │   ├── auth.service.ts      # Authentication service
│   │   └── task.service.ts      # Task management service
│   ├── app-routing.module.ts    # Application routing
│   ├── app.module.ts            # Root module
│   └── app.component.ts         # Root component
├── assets/                       # Static assets
├── environments/                 # Environment configurations
├── index.html                    # Main HTML file
├── styles.css                    # Global styles
└── main.ts                       # Application entry point
```

## Components Documentation

### Login Component (`/login`)

**Location**: `src/app/components/login/`

**Purpose**: User authentication interface

**Features**:
- Username and password input fields
- Form validation
- Error message display
- Link to registration page

**Usage**:
- Navigate to `/login` or root URL
- Enter credentials and click "Login"
- Invalid credentials show an alert message

### Register Component (`/register`)

**Location**: `src/app/components/register/`

**Purpose**: New user registration

**Features**:
- First name and last name fields
- Email validation
- Username (minimum 3 characters)
- Password (minimum 6 characters)
- Password confirmation with match validation
- Duplicate username/email checking
- Success message and auto-redirect to login

**Form Fields**:
- First Name (required, min 2 chars)
- Last Name (required, min 2 chars)
- Email (required, valid email format)
- Username (required, min 3 chars, unique)
- Password (required, min 6 chars)
- Confirm Password (required, must match password)

### Dashboard Component (`/dashboard`)

**Location**: `src/app/components/dashboard/`

**Purpose**: Display task statistics and overview

**Features**:
- Total task count card
- Category-wise statistics (High, Medium, Low)
- Type-wise statistics (Front End, Back End)
- Link to task management page
- Protected route (requires authentication)

**Statistics Displayed**:
- Total Tasks
- High Priority Tasks
- Medium Priority Tasks
- Low Priority Tasks
- Front End Tasks
- Back End Tasks

### Navbar Component

**Location**: `src/app/components/navbar/`

**Purpose**: Top navigation bar

**Features**:
- Application branding
- "Task" menu link (routes to `/tasks`)
- Logout functionality
- Responsive mobile menu
- Only visible when user is authenticated

### Task Form Component

**Location**: `src/app/components/task-form/`

**Purpose**: Create and edit tasks

**Features**:
- Task name input (required)
- Task description textarea (required)
- Task type dropdown (Front End, Back End)
- Task category dropdown (High, Medium, Low)
- Active status checkbox
- Form validation
- Edit mode detection
- Cancel button in edit mode

**Form Fields**:
- Task Name (required)
- Task Description (required)
- Task Type (Front End / Back End)
- Task Category (High / Medium / Low)
- Is Active (checkbox)

### Task List Component (`/tasks`)

**Location**: `src/app/components/task-list/`

**Purpose**: Display and manage tasks

**Features**:
- DataTables integration with pagination
- Search functionality
- Column sorting
- Filter by name, type, and category
- Edit task button
- Delete task button with confirmation
- Task form integration
- Back to dashboard link

**DataTables Features**:
- Pagination (10 items per page)
- Search across all columns
- Column sorting
- Responsive design
- Custom styling with Bootstrap

## Services Documentation

### Auth Service

**Location**: `src/app/services/auth.service.ts`

**Purpose**: Handle authentication and user management

**Methods**:

#### `register(userData)`
Registers a new user
- **Parameters**: `{ username, password, email, firstName, lastName }`
- **Returns**: `{ success: boolean, message: string }`
- **Validations**: 
  - Username uniqueness
  - Email uniqueness
  - Stores users in localStorage

#### `login(username, password)`
Authenticates a user
- **Parameters**: `username: string, password: string`
- **Returns**: `boolean`
- **Features**:
  - Checks registered users
  - Falls back to default admin credentials
  - Sets authentication status
  - Stores current user info

#### `logout()`
Logs out the current user
- Clears authentication data
- Redirects to login page

#### `isLoggedIn()`
Checks if user is authenticated
- **Returns**: `boolean`

#### `getCurrentUser()`
Gets the currently logged-in user
- **Returns**: `User | null`

#### `getAuthStatus()`
Returns authentication status observable
- **Returns**: `Observable<boolean>`

**Data Storage**:
- Users stored in localStorage key: `registeredUsers`
- Authentication status: `isAuthenticated`
- Current user: `currentUser`

### Task Service

**Location**: `src/app/services/task.service.ts`

**Purpose**: Manage task CRUD operations

**Methods**:

#### `getTasks()`
Retrieves all non-deleted tasks
- **Returns**: `Task[]`

#### `addTask(task)`
Adds a new task
- **Parameters**: `Task`
- Auto-generates ID
- Sets created/modified dates

#### `updateTask(task)`
Updates an existing task
- **Parameters**: `Task`
- Updates modified date

#### `deleteTask(id)`
Soft deletes a task
- **Parameters**: `id: number`
- Sets `isDeleted` flag to true

#### `setSelectedTask(task)`
Sets task for editing
- **Parameters**: `Task`

#### `clearSelectedTask()`
Clears selected task

**Data Storage**:
- Tasks stored in localStorage key: `TASKS_DATA`
- Uses JSON serialization

## Routing

**Location**: `src/app/app-routing.module.ts`

### Routes

| Path | Component | Guard | Description |
|------|-----------|-------|-------------|
| `/` | - | - | Redirects to `/login` |
| `/login` | LoginComponent | - | Login page |
| `/register` | RegisterComponent | - | Registration page |
| `/dashboard` | DashboardComponent | AuthGuard | Dashboard (protected) |
| `/tasks` | TaskListComponent | AuthGuard | Task management (protected) |

### Route Guards

**AuthGuard** (`src/app/guards/auth.guard.ts`):
- Protects routes requiring authentication
- Redirects to `/login` if not authenticated
- Used for `/dashboard` and `/tasks` routes

## Authentication

### Default Admin Account

- **Username**: `admin`
- **Password**: `admin123`

### User Registration

Users can register with:
- Unique username (minimum 3 characters)
- Unique email address
- Password (minimum 6 characters)
- First and last name

### Authentication Flow

1. User enters credentials on login page
2. AuthService validates against registered users or default admin
3. On success:
   - Sets authentication flag in localStorage
   - Stores current user information
   - Redirects to dashboard
4. On failure:
   - Shows error alert
   - User remains on login page

### Session Management

- Authentication persists across browser sessions using localStorage
- Logout clears all authentication data
- Protected routes check authentication status

## Data Models

### Task Interface

**Location**: `src/app/models/task.ts`

```typescript
interface Task {
  id: number;
  taskName: string;
  taskDescription: string;
  taskType: 'Front End' | 'Back End';
  taskCategory: 'High' | 'Medium' | 'Low';
  isActive: boolean;
  createdDate: Date;
  modifiedDate: Date;
  isDeleted: boolean;
}
```

### User Interface

**Location**: `src/app/services/auth.service.ts`

```typescript
interface User {
  id: number;
  username: string;
  password: string;
  email: string;
  firstName: string;
  lastName: string;
  createdAt: Date;
}
```

## Usage Guide

### For End Users

#### Registering a New Account

1. Navigate to the login page
2. Click "Register here" link
3. Fill in all required fields:
   - First Name
   - Last Name
   - Email (must be valid format)
   - Username (must be unique, min 3 characters)
   - Password (min 6 characters)
   - Confirm Password (must match password)
4. Click "Register"
5. On success, you'll be redirected to login page
6. Login with your new credentials

#### Logging In

1. Navigate to `/login` or root URL
2. Enter username and password
3. Click "Login"
4. On success, you'll be redirected to dashboard

#### Managing Tasks

1. **View Dashboard**:
   - After login, you'll see the dashboard with task statistics
   - Click "Manage Tasks" to go to task management

2. **Create a Task**:
   - Navigate to `/tasks`
   - Fill in the task form:
     - Task Name (required)
     - Task Description (required)
     - Select Task Type
     - Select Task Category
     - Check "Is Active" if needed
   - Click "Add Task"

3. **Edit a Task**:
   - Click "Edit" button on any task row
   - Form will populate with task data
   - Modify fields as needed
   - Click "Update Task" or "Cancel"

4. **Delete a Task**:
   - Click "Delete" button on any task row
   - Confirm deletion in the dialog
   - Task will be removed from the list

5. **Filter Tasks**:
   - Use filter inputs at the top:
     - Filter by Name: Type task name
     - Filter by Type: Select from dropdown
     - Filter by Category: Select from dropdown
   - Table updates automatically

6. **Using DataTables**:
   - Use search box to search across all columns
   - Click column headers to sort
   - Use pagination controls to navigate pages
   - Adjust items per page from dropdown

#### Logging Out

1. Click "Logout" link in the top navigation bar
2. You'll be redirected to login page
3. All session data is cleared

### For Developers

#### Adding New Features

1. **Create a Component**:
```bash
ng generate component components/feature-name
```

2. **Create a Service**:
```bash
ng generate service services/feature-name
```

3. **Add Route**:
   - Update `app-routing.module.ts`
   - Add route configuration
   - Apply guards if needed

4. **Update Module**:
   - Add component to `app.module.ts` declarations
   - Import required modules

#### Modifying Styles

- Global styles: `src/styles.css`
- Component styles: Component-specific `.css` files
- Bootstrap customization: Override Bootstrap variables in `styles.css`

#### Adding New Task Fields

1. Update `Task` interface in `src/app/models/task.ts`
2. Update `TaskFormComponent` form
3. Update `TaskListComponent` table columns
4. Update `TaskService` if needed

## Development

### Running Tests

```bash
ng test
```

### Code Linting

The project uses Angular's built-in linting. Check for errors:

```bash
ng lint
```

### Building for Production

```bash
ng build --configuration production
```

Output will be in `dist/task-management-application/`

### Development Server Options

```bash
# Default port (4200)
ng serve

# Custom port
ng serve --port 4300

# Open browser automatically
ng serve --open

# Watch mode
ng serve --watch
```

## Build & Deployment

### Production Build

```bash
ng build --configuration production
```

### Build Output

- Location: `dist/task-management-application/`
- Contains optimized, minified files
- Ready for deployment to any static hosting service

### Deployment Options

1. **Static Hosting** (Netlify, Vercel, GitHub Pages):
   - Build the project
   - Upload `dist/task-management-application/` contents

2. **Apache/Nginx**:
   - Configure server to serve Angular app
   - Set up routing for SPA (redirect all routes to index.html)

3. **Docker**:
   - Create Dockerfile
   - Build and deploy container

### Environment Configuration

- Development: `src/environments/environment.ts`
- Production: `src/environments/environment.prod.ts`

## Troubleshooting

### Common Issues

#### 1. **Application won't start**
- **Solution**: Run `npm install` to ensure all dependencies are installed
- Check Node.js version: `node --version` (should be 14.x or higher)

#### 2. **Login not working**
- **Solution**: 
  - Check browser console for errors
  - Verify localStorage is enabled
  - Clear browser cache and localStorage
  - Try default admin credentials: `admin` / `admin123`

#### 3. **DataTables not working**
- **Solution**:
  - Verify jQuery and DataTables scripts are loaded
  - Check browser console for JavaScript errors
  - Ensure table has proper structure with `<thead>` and `<tbody>`

#### 4. **Routing issues**
- **Solution**:
  - Verify `AppRoutingModule` is imported in `app.module.ts`
  - Check route paths match exactly
  - Ensure `RouterModule` is imported

#### 5. **Form validation not working**
- **Solution**:
  - Ensure `ReactiveFormsModule` or `FormsModule` is imported
  - Check form control names match template bindings
  - Verify validators are properly set

#### 6. **Bootstrap styles not applying**
- **Solution**:
  - Verify Bootstrap CSS is included in `angular.json`
  - Check for CSS conflicts
  - Ensure Bootstrap classes are spelled correctly

#### 7. **Data not persisting**
- **Solution**:
  - Check localStorage is enabled in browser
  - Verify service methods are saving to localStorage
  - Check browser storage quota

### Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

### Performance Tips

1. **Large Task Lists**:
   - DataTables pagination handles large datasets efficiently
   - Consider server-side processing for very large datasets

2. **LocalStorage Limits**:
   - Browser localStorage typically limited to 5-10MB
   - Consider implementing data cleanup for old tasks

3. **Build Optimization**:
   - Use production build for deployment
   - Enable AOT compilation
   - Use lazy loading for large applications

## Technology Stack

- **Framework**: Angular 14.2.0
- **UI Library**: Bootstrap 5.3.8
- **Table Plugin**: DataTables 2.3.6
- **JavaScript Library**: jQuery 3.7.1
- **Language**: TypeScript 4.7.2
- **Build Tool**: Angular CLI 14.2.13
- **Package Manager**: npm

## Dependencies

### Production Dependencies
- `@angular/*` - Angular framework
- `bootstrap` - CSS framework
- `jquery` - JavaScript library
- `datatables.net` - DataTables plugin
- `rxjs` - Reactive programming

### Development Dependencies
- `@angular/cli` - Angular command-line interface
- `@angular/compiler-cli` - Angular compiler
- `typescript` - TypeScript compiler
- `karma`, `jasmine` - Testing framework

## License

This project is private and proprietary.

## Support

For issues or questions:
1. Check the Troubleshooting section
2. Review browser console for errors
3. Verify all dependencies are installed
4. Check Angular version compatibility

## Version History

- **v1.0.0** - Initial release
  - User authentication (login/register)
  - Task management (CRUD)
  - Dashboard with statistics
  - DataTables integration
  - Bootstrap UI

---

**Last Updated**: January 2025

**Author**: Task Management Application Team
