# LinkUp (Monorepo)

This workspace contains a backend (Spring Boot) and frontend (React) for the LinkUp social app.

Structure
```
linkup/
├─ backend/   # Spring Boot Maven app
└─ frontend/  # React app (create-react-app compatible)
```

Quickstart (Windows PowerShell)

Backend:
```powershell
cd backend
mvn -B spring-boot:run
```

Frontend (dev):
```powershell
cd frontend
npm install
npm start
```

Next steps:
- Migrate existing Java code to `backend/src/main/java/org/link/linkup` with layered packages (controller, service, repository, dto, entity).
- Convert Thymeleaf views to REST endpoints and implement React pages.
- Add JWT authentication and CORS config.

If you want, I can now migrate files from your previous project into this scaffold and begin refactoring. Say "migrate now" to continue.