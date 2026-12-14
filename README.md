# DataClassifyPro Solo

An Express and MongoDB backend for account authentication, dataset uploads and summaries, and report retrieval.

## Run locally

1. Install Node.js and start MongoDB.
2. In `backend/`, run `npm ci`.
3. Copy `.env.example` to `.env`. Set `MONGO_URI` for your database and replace the `JWT_SECRET` placeholder with a strong random secret.
4. Run `npm start` from `backend/`. The example environment file sets the port to 5002.

## API

| Method and path | Purpose |
| --- | --- |
| POST /api/auth/register | Create an account |
| POST /api/auth/login | Sign in and receive a bearer token |
| GET /api/auth/profile | Get the current user's profile |
| POST /api/upload/file | Upload a CSV, XLSX, or JSON dataset in the `file` form field and return its summary |
| GET /api/history | List the current user's uploads |
| GET /api/report/:id | Retrieve a report owned by the current user |
| DELETE /api/report/:id | Delete a report owned by the current user |

Send `Authorization: Bearer <token>` for profile, upload, history, and report requests.

The backend comes from commit `c10a01b` of `RishitDas0407/DataClassifyPro`.
