# Frontend Integration with JWT APIs (Session-Based UI)

## Objective
Build a React frontend that connects to Spring Boot JWT APIs and implements session-based authentication.

## Technologies Used
- React.js
- Bootstrap
- Axios
- Spring Boot
- JWT (sample token)
- sessionStorage

## Features Implemented
### 1. Login Page
- User enters username and password.
- Frontend sends POST request to `/login`.
- On successful login:
  - JWT token stored in `sessionStorage`
  - Redirects to dashboard

### 2. Protected Dashboard
- Accessible only if token exists.
- Fetches protected data from `/protected`.
- Sends token in Authorization header.

### 3. Logout
- Removes token from `sessionStorage`
- Redirects to login page

## Project Structure
```text
frontend/
 ┣ src/
 ┃ ┣ components/
 ┃ ┃ ┣ Login.js
 ┃ ┃ ┗ Dashboard.js
 ┃ ┣ App.js
 ┃ ┗ index.js
