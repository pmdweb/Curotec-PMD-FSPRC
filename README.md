# Full-Stack Python + React Assessment

This project is a **Full-Stack application** built with **Django (Python 3.11, SQLAlchemy, PostgreSQL 15)** on the backend and **React 18** on the frontend.  
It demonstrates clean architecture, efficient data management, and best practices for modern web development.

![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Coverage](https://img.shields.io/badge/coverage-90%25-green)

## 📑 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [Evaluation Criteria](#evaluation-criteria)
- [License](#license)


## 🚀 Features

- Django REST API with **SQLAlchemy ORM**
- RESTful endpoints with CRUD for at least two related entities
- Data validation, error handling, and proper status codes
- Authentication using **JWT tokens**
- React frontend consuming API endpoints
- Client-side state management with React hooks and context
- Optimized data fetching with loading and error states
- Dockerized environment (backend, frontend, database)
- Tests using **pytest** and React Testing Library

## 📂 Project Structure
📦 project-root  
┣ 📂 backend # Django + SQLAlchemy API  
┣ 📂 frontend # React app   
┣ 📂 docker # Docker configuration  
┣ 📂 tests # Backend and frontend tests  
┗ 📜 README.md  



## 🛠️ Tech Stack
- **Backend:** Django 4.2, SQLAlchemy 2.0, PostgreSQL 15
- **Frontend:** React 18, Context API, TypeScript
- **Infra:** Docker, docker-compose
- **Testing:** pytest, React Testing Library

## ⚙️ Installation

### 1. Clone repository
````
git clone <repo-url>
cd <repo-folder>
````

### 2. Environment Variable
````
DATABASE_URL=postgresql+psycopg2://user:password@db:5432/app_db
SECRET_KEY=your-secret-key
JWT_SECRET=your-jwt-secret
````
### 3. Run with Docker

````
docker-compose up --build
````
This will start:
 - Backend(Django+SQLAlchemy)
 - Frontend(React)
 - PostgreSQL DB

### 4. Backend Tests
````
docker-compose exec backend pytest --cov=.
````

## 🗺️ Roadmap
- [x] API with SQLAlchemy
- [x] JWT Authentication
- [ ] React frontend with hooks and context
- [ ] Deployment with CI/CD

## 🎯 Evaluation Criteria
- Clean architecture and separation of concerns
- SQLAlchemy ORM integration
- RESTful API with CRUD and relationships
- JWT authentication and validation
- React state management (hooks, context)
- Error handling and loading states
- Test coverage and documentation
