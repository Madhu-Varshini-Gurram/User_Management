# Full Stack User Management System

A Full Stack User Management application developed using React.js for the frontend and Spring Boot for the backend. The application allows users to perform CRUD (Create, Read, Update, Delete) operations.

## Technologies Used

**Frontend**

- React.js
- JavaScript
- HTML5
- CSS3
- Bootstrap
- Axios
- React Router DOM

**Backend**

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven

## Features

- Add new users.
- View all users.
- View individual user details.
- Edit existing user information.
- Delete users.
- REST API integration between frontend and backend.

## Project Structure

```text
FullStack_User_Management/
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── src/
│   └── pom.xml
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Madhu-Varshini-Gurram/User_Management.git
cd User_Management
```

### 2. Run the Backend

- Open the backend folder in IntelliJ IDEA.
- Configure your MySQL database and update the database credentials in `application.properties`.
- Run the Spring Boot application.

Backend URL:

```text
http://localhost:8080
```

### 3. Run the Frontend

Open a terminal inside the frontend folder.

Install dependencies:

```bash
npm install
```

Start the React application:

```bash
npm start
```

Frontend URL:

```text
http://localhost:3000
```

## API Endpoints

| Method | Endpoint     | Description    |
| ------ | ------------ | -------------- |
| POST   | `/user`      | Add a new user |
| GET    | `/users`     | Get all users  |
| GET    | `/user/{id}` | Get user by ID |
| PUT    | `/user/{id}` | Update user    |
| DELETE | `/user/{id}` | Delete user    |

## Author

**Madhu Varshini Gurram**

- GitHub: [Madhu-Varshini-Gurram](https://github.com/Madhu-Varshini-Gurram)
