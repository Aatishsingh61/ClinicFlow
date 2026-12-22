# ClinicFlow

Clinic appointment booking and queue operations for small clinics. This is not an electronic medical record and stores no clinical notes.

## Run locally

1. Install Node.js and run MongoDB locally (or provision a MongoDB database).
2. Copy `server/.env.example` to `server/.env` and set a random `JWT_SECRET`.
3. From this folder run `npm run install:all`, then `npm run dev`.
4. Open http://localhost:5173. API is at http://localhost:4000/api/v1.

No demo accounts are seeded. Register to create a patient account. For staff, create an account and set its role through trusted database administration; never accept a role from public registration.

## API

`POST /auth/register`, `POST /auth/login`, `GET /settings`, `GET/POST /appointments`, `PATCH /appointments/:id`, `GET /notifications`, `GET /reports` (admin). Send `Authorization: Bearer <token>`. Appointments accept `{date:"YYYY-MM-DD",start:"HH:MM"}`; mutations accept `{action:"cancel"}` or `{queueStatus:"called"}`. Reports accept `?date=YYYY-MM-DD`.

Socket.IO authenticates using `auth.token`; authenticated patients join a private user room and staff join the staff room. REST remains the source of truth. Notifications are in-app only; email/SMS are optional future integrations.

## Notes

Appointment duration, business days and hours are held in settings; the defaults are weekdays 09:00–17:00, 30 minutes. Queue wait estimate is not provided until enough operational timestamps exist. This starter does not yet offer full admin staff/settings screens, rescheduling UI, date-range reports, or atomic slot reservations under heavy concurrent load. Production needs a jurisdiction-specific privacy and security review; this project makes no compliance claim.
