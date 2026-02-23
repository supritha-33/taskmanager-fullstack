# ✅ Task Manager — Full Stack Application

A complete full-stack Task Manager built with **Java Spring Boot 3 + MySQL** (backend) and **vanilla HTML/CSS/JS** (frontend).

---

## 📁 Folder Structure

```
taskmanager/
│
├── pom.xml
├── README.md
│
├── src/main/
│   ├── java/com/example/taskmanager/
│   │   ├── TaskManagerApplication.java
│   │   ├── config/
│   │   │   ├── SecurityConfig.java
│   │   │   ├── JwtAuthenticationFilter.java
│   │   │   └── JwtUtil.java
│   │   ├── controller/
│   │   │   ├── AuthController.java
│   │   │   └── TaskController.java
│   │   ├── service/
│   │   │   ├── AuthService.java
│   │   │   ├── TaskService.java
│   │   │   └── impl/
│   │   │       ├── AuthServiceImpl.java
│   │   │       └── TaskServiceImpl.java
│   │   ├── repository/
│   │   │   ├── UserRepository.java
│   │   │   └── TaskRepository.java
│   │   ├── entity/
│   │   │   ├── User.java
│   │   │   ├── Task.java
│   │   │   └── TaskStatus.java
│   │   ├── dto/
│   │   │   ├── AuthRequest.java
│   │   │   ├── AuthResponse.java
│   │   │   ├── RegisterRequest.java
│   │   │   └── TaskDto.java
│   │   └── exception/
│   │       ├── GlobalExceptionHandler.java
│   │       └── ResourceNotFoundException.java
│   │
│   └── resources/
│       └── application.properties
│
└── frontend/
    ├── login.html
    ├── register.html
    ├── tasks.html
    └── style.css
```

---

## 🚀 How to Run the Backend

### Prerequisites
- Java 17+
- Maven 3.8+
- MySQL 8+

### Step 1 — Start MySQL and create the database

```sql
mysql -u root -p
CREATE DATABASE taskmanager_db;
```

### Step 2 — Configure database credentials

Edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/taskmanager_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=root       # ← change to your MySQL username
spring.datasource.password=root       # ← change to your MySQL password
```

### Step 3 — Build and run

```bash
cd taskmanager/
mvn clean install
mvn spring-boot:run
```

The backend starts at: **http://localhost:8080**

> Tables are auto-created by Hibernate (`ddl-auto=update`).

---

## 🌐 How to Open the Frontend

No build step needed! Just open the HTML files directly in a browser:

```bash
# Option 1: Open directly
open frontend/login.html       # macOS
start frontend/login.html      # Windows
xdg-open frontend/login.html   # Linux

# Option 2: Use Python's simple server (recommended to avoid CORS issues)
cd frontend/
python3 -m http.server 3000
# Then visit: http://localhost:3000/login.html
```

---

## 🔄 Example Login Flow

1. **Register** — Go to `register.html`, enter name + email + password → account created, JWT stored in `localStorage`
2. **Login** — Go to `login.html`, enter credentials → JWT stored in `localStorage`
3. **Tasks** — Redirected to `tasks.html`:
   - View all tasks in a table with status badges
   - Create a new task using the form on the left
   - Edit any task using the ✏️ button (opens modal)
   - Delete a task using the 🗑️ button
   - Filter tasks by status
   - See live stats (total, todo, in-progress, done)
4. **Logout** — Clears JWT from `localStorage`, redirects to login

---

## 🔌 REST API Reference

### Auth Endpoints (Public)

| Method | URL | Body | Description |
|--------|-----|------|-------------|
| POST | `/auth/register` | `{ name, email, password }` | Register a new user |
| POST | `/auth/login` | `{ email, password }` | Login, returns JWT |

### Task Endpoints (Protected — requires `Authorization: Bearer <token>`)

| Method | URL | Body | Description |
|--------|-----|------|-------------|
| GET | `/tasks` | — | Get all tasks |
| GET | `/tasks/{id}` | — | Get single task |
| POST | `/tasks` | TaskDto | Create task |
| PUT | `/tasks/{id}` | TaskDto | Update task |
| DELETE | `/tasks/{id}` | — | Delete task |
| PUT | `/tasks/{id}/assign/{userId}` | — | Assign task to user |

### Example API Calls (curl)

```bash
# Register
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@test.com","password":"password123"}'

# Login
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@test.com","password":"password123"}'

# Create Task (replace TOKEN with actual JWT)
curl -X POST http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"title":"My First Task","description":"Test task","status":"TODO","dueDate":"2025-12-31"}'

# Get All Tasks
curl http://localhost:8080/tasks \
  -H "Authorization: Bearer TOKEN"
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Java 17, Spring Boot 3.2 |
| Security | Spring Security + JWT (jjwt 0.12) |
| Database | MySQL 8 + Spring Data JPA |
| Password | BCrypt |
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| HTTP Client | Fetch API |

---

## ⚠️ Common Issues

**Port conflict**: If 8080 is taken, change `server.port=8081` in `application.properties` AND update `const API = 'http://localhost:8081'` in each HTML file.

**CORS errors**: The backend is configured to allow all origins. If issues persist, use the Python HTTP server for frontend.

**MySQL connection refused**: Make sure MySQL is running: `brew services start mysql` (Mac) or `sudo service mysql start` (Linux).

**JWT errors**: The JWT secret in `application.properties` is a 64-char hex string. Don't shorten it — JJWT 0.12 requires 256+ bit keys.
