# CareerNest – Full Stack Career & Application Tracker

A portfolio project using React, Java, Spring Boot and MySQL.

## Features
- Dashboard with total applications, interviews and offers
- Add, edit, delete and search job applications
- Filter by application status
- Responsive interface
- Spring Boot REST API with CRUD endpoints
- MySQL persistence

## Run
1. Create the database by running `database/careernest.sql` in MySQL.
2. Update `backend/src/main/resources/application.properties` with your MySQL password.
3. In `backend`, run `mvn spring-boot:run`.
4. In `frontend`, run `npm install` and `npm run dev`.

Backend: http://localhost:8080  
Frontend: http://localhost:5173

The frontend has a demo fallback so you can preview the interface even before the backend is connected.
