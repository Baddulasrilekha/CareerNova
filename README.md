# CareerNova starter project

A beginner-friendly CareerNova registration/login demo:
- Frontend: HTML, CSS, JavaScript
- Backend: Java 17, Spring Boot, Spring Data JPA
- Database: MySQL
- Passwords are stored using BCrypt hashing.

## 1. Requirements
Install:
- Java 17 or newer
- Maven
- MySQL Server
- VS Code (optional)

## 2. Create the database
Open MySQL Workbench or your MySQL terminal and run:

```sql
CREATE DATABASE careernova;
```

## 3. Configure database credentials
Open `backend/src/main/resources/application.properties`.
Set the `DB_USERNAME`, `DB_PASSWORD`, and `GEMINI_API_KEY` environment variables. You can also set `DB_URL` if your database uses a different URL. Keep API keys and database passwords out of source files.

Do not commit real database passwords to a public repository.

## 4. Start the backend
Open a terminal in the `backend` folder and run:

```bash
mvn spring-boot:run
```

The API runs at `http://localhost:8080`.

## 5. Start the frontend
Use VS Code Live Server to open `frontend/login.html`.
The default Live Server ports allowed by the backend are 5500 on localhost and 127.0.0.1.

For Gemini features, set `GEMINI_API_KEY` in your terminal environment before starting Spring Boot. The application will start without it, but ChatAI and AI Interview features will return an API-key configuration error until it is set.

## API endpoints
- `POST /api/register` JSON:
  `{"fullName":"Demo User","email":"demo@example.com","phone":"9876543210","password":"ExamplePass123!"}`
- `POST /api/login` JSON:
  `{"email":"demo@example.com","password":"ExamplePass123!"}`

This is a learning starter, not a production authentication system. Login currently returns a success message and the frontend navigates to the dashboard; it does not issue a JWT or create a server-side session. Add proper session/token authentication and authorization before using this for real users.
