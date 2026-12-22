# Transio: Student Database Manager

A small **Node.js / Express + PostgreSQL** app for managing student records, with a server-rendered web UI (EJS) and a JSON REST API. The UID-keyed API is meant to be called by RFID/IoT devices that identify a student by card UID.

## Features

- Web UI to list, add, edit and delete students
- REST API keyed by student UID
- PostgreSQL storage with an auto-created `students` table (seeded with one test row when empty)
- Input validation with express-validator, CORS enabled for device clients

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/students` | List all students |
| GET | `/api/student/:uid` | Get one student by UID (returns `uid`, `name`, `semester`, `branch`, `status`) |
| POST | `/api/student` | Create a student |
| PUT | `/api/student/:uid` | Update a student |
| DELETE | `/api/student/:uid` | Delete a student |

Student fields: `uid`, `first_name`, `last_name`, `email`, `enrollment_date`, `semester`, `branch`, `status` (`active` / `inactive`).

## Run locally

```bash
npm install
export DATABASE_URL=postgres://user:password@localhost:5432/transio
npm start            # http://localhost:3000   (npm run dev for auto-reload)
```

`PORT` is read from the environment (default 3000). The database connection uses SSL, as required by most hosted Postgres providers such as Render; change `database.js` if your local Postgres has SSL turned off.

## Deploy

`render.yaml` is included for Render. Set `DATABASE_URL` in the service environment; never commit credentials.

## Stack

Node.js, Express, EJS (+ layouts), PostgreSQL (`pg`), express-validator.

## License

MIT. See [LICENSE](LICENSE).
