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
│   ├── pom.xml
│   └── mvnw.cmd
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Madhu-Varshini-Gurram/User_Management.git
cd User_Management
```

### 2. Database Configuration

- Make sure MySQL is installed and running.
- Create the required database in MySQL.
- Update the database name, username, and password in the backend's `application.properties` file.

### 3. Run the Backend

**Using IntelliJ IDEA:**
- Open the backend folder in IntelliJ IDEA.
- Run the main Spring Boot application class.

**Using Terminal (Windows):**

Navigate to the backend folder:

```powershell
cd backend
```

Run the application using Maven Wrapper:

```powershell
.\mvnw.cmd spring-boot:run
```

Alternatively, if Maven is installed globally:

```bash
mvn spring-boot:run
```

Backend URL:

```text
http://localhost:8080
```

### 4. Run the Frontend

Open a new terminal and navigate to the frontend folder:

```powershell
cd frontend
```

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

### 5. Run Both Applications

Run the backend and frontend in two separate terminals.

| Application | Command | Port |
|---|---|---|
| Spring Boot | `.\mvnw.cmd spring-boot:run` | 8080 |
| React | `npm start` | 3000 |

**Note:** Make sure the MySQL server is running before starting the backend application.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/user` | Add a new user |
| GET | `/users` | Get all users |
| GET | `/user/{id}` | Get user by ID |
| PUT | `/user/{id}` | Update user |
| DELETE | `/user/{id}` | Delete user |

## Author

**Madhu Varshini Gurram**

- GitHub: [Madhu-Varshini-Gurram](https://github.com/Madhu-Varshini-Gurram)
