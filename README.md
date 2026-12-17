# SmartQueue: hospital queue management

React + Tailwind (client/) and Node + Express + PostgreSQL REST API (server/).
The API is stateless JSON under /api/v1 with `Authorization: Bearer <JWT>`, so a Java/Android app can reuse it as is.

## Run it
1. Create the database: `psql -U postgres -c "CREATE DATABASE smartqueue;"`
2. Backend:
   cd server && cp .env.example .env     (edit DATABASE_URL, JWT_SECRET, ADMIN_*)
   npm install && npm run migrate && npm run seed:admin && npm run dev
   Check http://localhost:5000/api/v1/health
3. Frontend (new terminal): cd client && npm install && npm run dev  -> http://localhost:5173
4. (Optional) Bulk-load hospitals/services from the Excel files in server/data/excel: `cd server && npm run import:excel`
5. Log in with the ADMIN_EMAIL / ADMIN_PASSWORD from .env. Then:
   Hospitals -> add hospital; Services -> add service; Users -> create a staff account and assign it to a service.
   Patients sign up themselves on the login page.

## API summary (prefix /api/v1)
Auth: POST /auth/register, /auth/login, GET /auth/me
Public: GET /hospitals, /services?q=, /queue/:serviceId
Patient: POST /appointments, GET /appointments/mine, POST /appointments/:id/cancel, /reschedule, GET /notifications, POST /notifications/read-all
Staff: GET /staff/services, /staff/queue/:sid, POST /staff/call-next, /staff/walkin, /staff/appointments/:id/status
Admin: CRUD /admin/hospitals, /admin/services; /admin/users, /admin/assignments, GET /admin/reports?from=&to=
Errors always look like { "message": "..." }.

## Notes
- Live queue updates use polling every 4-5 seconds (simple, and works the same from Android).
- Dates use the server's timezone; set TZ (e.g. TZ=Asia/Kolkata) when starting the server in production.
- Use `npm run migrate:reset` to wipe and recreate the schema (development only).
