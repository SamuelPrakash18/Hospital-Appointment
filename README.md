# Hospital Appointment Booking System

A full-stack hospital appointment management system built with Django REST Framework, React, MySQL, and Docker.

## Features

* Patient registration and authentication
* Doctor appointment scheduling
* Slot management for doctors
* Appointment approval and rejection workflow
* Admin dashboard for managing doctors and appointments
* JWT-based authentication
* Role-based access control

## Tech Stack

| Layer            | Technology                    |
| ---------------- | ----------------------------- |
| Backend          | Django, Django REST Framework |
| Frontend         | React (Vite)                  |
| Database         | MySQL                         |
| Authentication   | JWT (SimpleJWT)               |
| Containerization | Docker, Docker Compose        |

## System Roles

### Patient

* Register and log in
* Browse doctors
* View available slots
* Book appointments
* Track appointment history

### Doctor

* Manage availability slots
* View assigned appointments
* Approve or reject bookings

### Admin

* Manage doctors
* Monitor appointments
* View patient records

## Project Structure

```text
backend/
├── hospital_backend/
├── booking/

frontend/
├── src/
├── public/

docker-compose.yml
README.md
```

## Running the Project

```bash
docker compose up --build
```

Application URLs:

* Frontend: http://localhost:3000
* Backend API: http://localhost:8000/api
* Django Admin: http://localhost:8000/admin

## API Documentation

Detailed API documentation is available in:

```text
docs/API.md
```

## Deployment

Deployment instructions for AWS EC2 are available in:

```text
docs/DEPLOYMENT.md
```

## Future Improvements

* Email notifications
* SMS reminders
* Video consultations
* Payment integration
* Doctor availability calendar

```
```
