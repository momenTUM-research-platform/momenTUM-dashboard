# momenTUM Researcher Dashboard

The momenTUM Researcher Dashboard lets researchers inspect data from their assigned ecological momentary assessment (EMA) studies. It shows questionnaire and task responses, participant activity timelines, and adherence to scheduled assessments. Researchers can add calendar notes and export responses as CSV. Administrators manage researcher accounts, invitations, and study assignments.

The frontend uses Next.js and TypeScript. The FastAPI backend reads study and participant data from the momenTUM MongoDB database. PostgreSQL stores dashboard accounts and study assignments. Caddy routes the frontend and API under the same origin.

## Local development

Use Docker with Compose and a reachable development MongoDB instance. Copy `backend/.env.example` to `backend/.env` and add the following settings:

| Setting | Purpose |
| --- | --- |
| `MONGO_URL`, `MONGO_DB` | Connection URI and database for momenTUM study data. |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Credentials and database name for the Compose PostgreSQL service. |
| `DATABASE_URL` | Matching SQLAlchemy URL in the form `postgresql+asyncpg://user:password@postgres:5432/dbname`. |
| `SECRET_KEY` | Secret used to sign session tokens. |
| `ADMIN_PASSWORD`, `ADMIN_USERNAME` | Bootstrap password and optional username, which defaults to `admin`. |

From the repository root, start the development stack:

```sh
docker compose -f docker-compose.dev.yml up --build
```

Open `http://localhost` through Caddy so that browser requests to `/api` reach the backend. The backend runs Alembic migrations and seeds the admin account at startup. See [Account administration](docs/authentication.md) for invitations, optional SMTP settings, and access controls.

## Build and test

From `frontend/`, run `npm ci` and `npm run build`. Run `node --test tests/invitation.test.cjs` in the same directory to test invitation email formatting.

From `backend/`, install `requirements-test.txt` in a Python virtual environment and run `python -m pytest`. See the [test database instructions](docs/authentication.md#verification) for PostgreSQL-specific tests.

## Acknowledgments

Thanks to Lorna Caddick, Raahat Manrai, and Duncan Swiffen for their feedback on the dashboard.

## Citation and license

Manuel Spitschan supervised the project.

See [CITATION.cff](CITATION.cff) for citation metadata and [LICENSE](LICENSE) for the GNU General Public License v3.0.
