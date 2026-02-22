# How to Run the Project

## 1. MySQL

- Create database: `CREATE DATABASE impact_analyzer;` (e.g. in MySQL Workbench or CLI).
- Optional: run `backend/database/schema.sql` to create tables by hand; otherwise Sequelize will create/alter them on first backend start.

## 2. Backend (port 5000)

```bash
cd backend
cp .env.example .env
# Edit .env: set DB_PASSWORD and JWT_SECRET
npm install
npm run dev
```

## 3. Frontend (port 5173)

From the **project root**:

```bash
npm run dev
```

- Frontend: http://localhost:5173  
- Backend: http://localhost:5000  
- API calls from the UI are proxied from 5173 to 5000 via Vite.

## 4. First use

1. Open http://localhost:5173  
2. Click **Get Started** or **Sign In**  
3. **Register** with name, email, password (min 6 chars)  
4. You’ll be on the Dashboard; use **Generate Report** to create an analysis and see data from the API.
