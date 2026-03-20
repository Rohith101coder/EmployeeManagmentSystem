# Employee Management System (EMS)

A full-stack web application for managing employee records, built with Spring Boot for the backend and React for the frontend.

## Project Overview

This project demonstrates a complete Employee Management System with CRUD (Create, Read, Update, Delete) operations. The backend provides RESTful APIs for employee management, while the frontend offers a user-friendly interface to interact with the system.

## Demo

![Employee Management System Demo](EMS.gif)

## Features

- **Employee CRUD Operations**: Add, view, update, and delete employee records
- **RESTful API**: Well-structured REST endpoints for backend operations
- **Responsive UI**: Bootstrap-styled React components for a clean user experience
- **Database Integration**: MySQL database with JPA/Hibernate for data persistence

## Tech Stack

### Backend

- **Spring Boot 4.0.2**: Framework for building the REST API
- **Java 21**: Programming language
- **Spring Data JPA**: For database operations
- **MySQL**: Database management system
- **Lombok**: For reducing boilerplate code
- **Maven**: Build tool and dependency management

### Frontend

- **React 19**: JavaScript library for building user interfaces
- **Vite**: Build tool and development server
- **Axios**: HTTP client for API calls
- **React Router DOM**: For client-side routing
- **Bootstrap 5**: CSS framework for responsive design

## Prerequisites

Before running this application, make sure you have the following installed:

- **Java 21** or higher
- **Maven** (for building the backend)
- **Node.js** (version 16 or higher) and npm
- **MySQL Server** (running on localhost:3306)

## Installation and Setup

### Database Setup

1. Install and start MySQL Server
2. Create a database named `ems`
3. Update the database credentials in `ems-backend/src/main/resources/application.properties` if needed:
   ```
   spring.datasource.username=root
   spring.datasource.password=2003
   ```

### Backend Setup

1. Navigate to the backend directory:

   ```bash
   cd ems-backend/ems-backend
   ```

2. Build the project:

   ```bash
   mvn clean install
   ```

3. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

The backend will start on `http://localhost:8080`

### Frontend Setup

1. Navigate to the frontend directory:

   ```bash
   cd frontend/ems-frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

The frontend will start on `http://localhost:5173` (default Vite port)

## API Endpoints

The backend provides the following REST API endpoints:

- `GET /api/employees` - Get all employees
- `GET /api/employees/{id}` - Get employee by ID
- `POST /api/employees` - Create a new employee
- `PUT /api/employees/{id}` - Update an existing employee
- `DELETE /api/employees/{id}` - Delete an employee

### Employee Data Structure

```json
{
  "id": "number",
  "firstName": "string",
  "lastName": "string",
  "email": "string"
}
```

## Usage

1. Start the backend server
2. Start the frontend development server
3. Open your browser and navigate to `http://localhost:5173`
4. Use the interface to:
   - View the list of employees
   - Add new employees
   - Edit existing employee information
   - Delete employees

## Project Structure

```
Employee Management System/
├── ems-backend/
│   └── ems-backend/
│       ├── src/
│       │   ├── main/
│       │   │   ├── java/com/example/ems_backend/
│       │   │   │   ├── controller/          # REST controllers
│       │   │   │   ├── dto/                 # Data Transfer Objects
│       │   │   │   ├── entity/              # JPA entities
│       │   │   │   ├── exception/           # Custom exceptions
│       │   │   │   ├── mapper/              # Object mappers
│       │   │   │   ├── repository/          # JPA repositories
│       │   │   │   ├── service/             # Business logic
│       │   │   │   └── EmsBackendApplication.java
│       │   │   └── resources/
│       │   │       └── application.properties
│       │   └── test/                        # Unit tests
│       └── pom.xml
└── frontend/
    └── ems-frontend/
        ├── src/
        │   ├── components/                  # React components
        │   ├── services/                    # API service functions
        │   └── main.jsx                     # App entry point
        ├── package.json
        └── vite.config.js
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

This project is licensed under the MIT License.
