# Job Portal Frontend

A modern Job Portal frontend application built using Angular.
This application allows job seekers and employers to interact through a responsive and user-friendly platform.

## Features

### Job Seeker Features

* User Registration & Login
* JWT Authentication
* Browse & Search Jobs
* Apply for Jobs
* Upload Resume
* Save Jobs
* Profile Management
* Skills & Experience Management
* Responsive Dashboard

### Employer Features

* Employer Registration & Login
* Post New Jobs
* Manage Posted Jobs
* View Applicants
* Download Candidate Resumes
* Update Job Listings

### General Features

* Responsive UI Design
* Protected Routes using Auth Guards
* Toast Notifications
* Lazy Loading Modules
* API Integration with Backend
* Form Validation
* Pagination & Filtering

---

# Tech Stack

## Frontend

* Angular
* TypeScript
* HTML5
* CSS3
* Bootstrap
* RxJS

## Backend API

* Node.js / Express.js

---

# Project Structure

```bash
src/
│── app/
│   ├── components/
│   ├── services/
│   ├── guards/
│   ├── interceptors/
│   ├── models/
│   ├── pages/
│   ├── shared/
│   └── app-routing.module.ts
│
│── assets/
│── environments/
│── styles/
```

---

# Installation & Setup

## Clone Repository

```bash
git clone <your-frontend-repository-url>
cd <project-folder>
```

## Install Dependencies

```bash
npm install
```

## Run Development Server

```bash
ng serve
```

Application will run on:

```bash
http://localhost:4200
```

---

# Environment Configuration

Update API Base URL inside:

```bash
src/environments/environment.ts
```

Example:

```ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api/'
};
```

---

# Authentication

The application uses:

* JWT Access Token Authentication
* Route Guards
* HTTP Interceptors
* Secure API Communication

---

# Key Modules

| Module          | Description                   |
| --------------- | ----------------------------- |
| Auth Module     | Login & Registration          |
| Job Module      | Job Listings & Applications   |
| Employer Module | Employer Dashboard            |
| Profile Module  | User Profile Management       |
| Shared Module   | Shared Components & Utilities |

---

# UI Highlights

* Clean Dashboard Interface
* Mobile Responsive Design
* Modern Card Layouts
* Dynamic Forms
* Real-time Feedback Notifications

---

# Future Enhancements

* Real-time Chat System
* Video Interview Scheduling
* AI-based Job Recommendations
* Resume Analyzer
* Email Notifications
* Dark Mode Support

---

# Build for Production

```bash
ng build --configuration production
```

Generated build files will be available inside:

```bash
dist/
```

---


# Author

Developed as an MCA Final Year Project.

---

# License

This project is developed for educational purposes.
