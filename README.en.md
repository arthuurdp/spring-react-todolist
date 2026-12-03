# To-Do List

**English** | [Português](README.md)

A full-stack to-do list application: a **RESTful API in Node.js** with **JWT** authentication and a **React front-end** that consumes it. Each user manages their own tasks, organizes them into categories, marks what is done and keeps track of due dates.

The user interface is in Brazilian Portuguese.

## Technologies

| Part           | Technologies |
|----------------|--------------|
| API            | Node.js, TypeScript, Express 5, JWT (`jsonwebtoken`), `bcryptjs`, Zod |
| Database       | PostgreSQL 17, **Prisma** (ORM) and **Prisma Migrate** (migrations) |
| Front-end      | React 19, Vite, TypeScript, React Router, Tailwind CSS, **shadcn/ui** |
| Tests          | Vitest + Supertest + Testcontainers (API) and Playwright (front-end) |
| Infrastructure | Docker, Docker Compose and nginx |

## Running with Docker

**Requirement:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) running.

```bash
docker compose up -d --build
```

This starts three services: `postgres`, `backend` and `frontend`. The backend applies the migrations on startup.

| What       | Address |
|------------|---------|
| App        | http://localhost:5173 |
| API        | http://localhost:8080/api/v1 |
| Swagger    | http://localhost:8080/api/v1/docs |
| PostgreSQL | `localhost:5432`, database, user and password `todolist` |

Open http://localhost:5173, create an account under **Criar conta** (Sign up) and use the app.

To log in with sample data, run the seed (see [Sample data](#sample-data-seed)):

```bash
docker compose exec backend npm run db:seed:prod
```

```bash
docker compose down        # stops the containers and keeps the data
docker compose down -v     # stops them and DELETES the database data
```

To change ports or passwords, copy `.env.example` to `.env` in the root folder and edit it.

## Running in development mode

**Requirements:** Node.js 22.13 or later and Docker (for the database only).

Start only the database:

```bash
docker compose up -d postgres
```

In one terminal, start the API:

```bash
cd backend
cp .env.example .env
npm install
npm run db:deploy
npm run db:seed
npm run dev
```

`npm run db:seed` is optional: it creates the sample user with categories and tasks.

In another terminal, start the front-end:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The front-end calls `/api`, and Vite forwards it to the API on port 8080.

### API variables (`backend/.env`)

| Variable             | Default in `.env.example`                                | Description |
|----------------------|----------------------------------------------------------|-------------|
| `DATABASE_URL`       | `postgresql://todolist:todolist@localhost:5432/todolist` | PostgreSQL connection |
| `JWT_SECRET`         | development key                                          | Key that signs the tokens |
| `JWT_EXPIRES_IN`     | `15m`                                                    | Access token lifetime |
| `REFRESH_TOKEN_DAYS` | `7`                                                      | Refresh token lifetime, in days |
| `COOKIE_SECURE`      | `false`                                                  | Set to `true` when the app runs over HTTPS |
| `PORT`               | `8080`                                                   | API port |

## Database and migrations

The tables are described in [backend/prisma/schema.prisma](backend/prisma/schema.prisma). Every schema change becomes a versioned SQL file in [backend/prisma/migrations](backend/prisma/migrations), and Prisma records which ones were applied in the `_prisma_migrations` table.

Commands, inside `backend/`:

| Command | What it does |
|---------|--------------|
| `npm run db:migrate -- --name <name>` | Creates a migration from the schema changes and applies it to the development database |
| `npm run db:deploy`   | Applies pending migrations (used by Docker and the tests) |
| `npm run db:generate` | Regenerates the Prisma Client (types and queries) |
| `npm run db:seed`     | Creates or recreates the sample data (see below) |
| `npm run db:studio`   | Opens a UI to browse and edit the data |

### Sample data (seed)

The seed in [backend/src/seed.ts](backend/src/seed.ts) creates a sample user:

| Email | Password |
|-------|----------|
| `demo@todolist.com` | `Demo@12345` |

It comes with 4 categories (Faculdade, Trabalho, Casa, Saúde) and 14 tasks: some done, some pending, some without a category, with past and future due dates. Due dates are calculated from the day the seed runs.

It can run as many times as needed: each run deletes and recreates the sample user's tasks and categories. Other users' data is not touched.

| Where | Command |
|-------|---------|
| Development, inside `backend/` | `npm run db:seed` |
| Docker, with the stack running | `docker compose exec backend npm run db:seed:prod` |

## Tests

The tests require **Docker running**: each run starts a disposable PostgreSQL with Testcontainers and applies the migrations, so the development database is never touched.

**API** (83 tests):

```bash
cd backend
npm test
```

**Front-end** (40 Playwright E2E tests). The first time, install the test browser:

```bash
cd frontend
npx playwright install chromium
npm run test:e2e
```

Playwright starts its own API (port 3100, with a disposable database) and front-end (port 5174) just for the tests. To watch the tests run: `npm run test:e2e:ui`.

| File | What it covers |
|------|----------------|
| `backend/tests/users.test.ts`      | Sign-up, login, token, `/me`, validation, 401 and 404 |
| `backend/tests/sessions.test.ts`   | Refresh token cookie, renewal, rotation, token reuse, logout |
| `backend/tests/categories.test.ts` | Category CRUD, `/categories/:id/todos`, isolation between users |
| `backend/tests/todos.test.ts`      | Task CRUD, filters, validation, isolation between users |
| `frontend/e2e/auth.spec.ts`        | Login, sign-up, token in the header, httpOnly cookie, automatic renewal, logout, protected route |
| `frontend/e2e/todos.spec.ts`       | **Full task CRUD**: create, list, edit, complete, filter, delete |
| `frontend/e2e/categories.spec.ts`  | Category CRUD and a category's tasks |
| `frontend/e2e/theme.spec.ts`       | Dark mode by default, switching to light and keeping the choice after reload |

## API routes

Interactive documentation (Swagger UI): http://localhost:8080/api/v1/docs. OpenAPI spec in JSON: http://localhost:8080/api/v1/docs.json.

To try it in Swagger: run `POST /auth/login`, copy the `token`, click **Authorize** and paste it.

Base URL: `http://localhost:8080/api/v1`. Protected routes require the `Authorization: Bearer <token>` header.

### Versioning

All routes live under `/api/v1`. The prefix is defined once in [backend/src/config.ts](backend/src/config.ts) (`API_PREFIX`), and the version's routes are mounted on their own `Router` in [backend/src/app.ts](backend/src/app.ts).

To ship a new version without breaking current clients, another `Router` is created and mounted at `/api/v2` with the controllers that changed. `v1` stays up until clients migrate. The health check (`/api/health`) sits outside the version because it is used by the infrastructure (Docker), not by API clients.

| Method | Route                    | Access    | Description |
|--------|--------------------------|-----------|-------------|
| POST   | `/auth/register`         | Public    | Sign-up. Returns the user and the token |
| POST   | `/auth/login`            | Public    | Login. Returns the JWT |
| POST   | `/auth/refresh`          | Cookie    | Exchanges the refresh token in the cookie for a new access token |
| POST   | `/auth/logout`           | Cookie    | Revokes the refresh token and clears the cookie |
| GET    | `/users/me`              | Protected | Data of the user in the token |
| GET    | `/categories`            | Protected | Lists the categories |
| POST   | `/categories`            | Protected | Creates a category |
| GET    | `/categories/:id`        | Protected | Gets a category |
| PUT    | `/categories/:id`        | Protected | Renames a category |
| DELETE | `/categories/:id`        | Protected | Deletes a category (its tasks become uncategorized) |
| GET    | `/categories/:id/todos`  | Protected | **Relationship:** the category's tasks |
| GET    | `/todos`                 | Protected | Lists tasks, paginated. Filters: `completed` (`true` or `false`), `categoryId` (id or `none`) and `dueBefore` (due before the date, used by the overdue tab). Pagination: `page` (from 1) and `size` (default 10, max 50) |
| GET    | `/todos/summary`         | Protected | Total tasks and how many are done |
| POST   | `/todos`                 | Protected | Creates a task |
| GET    | `/todos/:id`             | Protected | Gets a task |
| PUT    | `/todos/:id`             | Protected | Updates a task |
| DELETE | `/todos/:id`             | Protected | Deletes a task |

### Authentication

There are two tokens, each with its own role:

| Token | Format | Lifetime | Where it lives in the browser | How it is sent |
|-------|--------|----------|-------------------------------|----------------|
| Access token | JWT | 15 minutes | Page memory only | `Authorization: Bearer <token>` header |
| Refresh token | Random string | 7 days | `httpOnly`, `SameSite=Strict` cookie, restricted to `/api/v1/auth` | Automatically, by the browser |

- **Login and sign-up** return the access token in the body and the refresh token in the cookie. The page's JavaScript cannot read that cookie, so a malicious script cannot steal it.
- **Renewal:** when the page opens, or when the API responds `401`, the front-end calls `POST /auth/refresh`, gets a new access token and retries the request.
- **Rotation:** each renewal invalidates the refresh token used and issues a new one.
- **Revocation:** `POST /auth/logout` invalidates the refresh token in the database (`refresh_tokens` table, which stores only the hash). If an already-exchanged refresh token is used again, all of that user's sessions are ended.
- **Limitation:** an access token already issued stays valid until it expires, hence the short lifetime.

**Relationships:** a user has many categories and many tasks; a category has many tasks. Each user only sees their own data: another person's resource responds `404`.

**Task order** (in `GET /todos` and `GET /categories/:id/todos`): pending before done; within each group, the closest due date first (overdue tasks on top) and tasks without a due date last. Ties go to the newest task.

**Errors** are always JSON, with a message for the client (messages are in Portuguese):

```json
{
  "error": "Dados inválidos",
  "details": { "title": "Título é obrigatório" }
}
```

| Status | When |
|--------|------|
| 400 | Invalid fields or malformed JSON |
| 401 | No token, invalid or expired token, expired session, wrong email or password |
| 404 | Resource or route not found |
| 409 | Email or category name already taken |

Every request is ready in [backend/requests.http](backend/requests.http), for the VS Code [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) extension.

## Assignment requirements

| Requirement | Where |
|-------------|-------|
| Three resources with a relationship | `users`, `categories` and `todos`; route `GET /categories/:id/todos` |
| Sign-up, JWT login and protected routes | [backend/src/services/auth.service.ts](backend/src/services/auth.service.ts), [backend/src/services/token.service.ts](backend/src/services/token.service.ts) and [backend/src/middlewares/auth.middleware.ts](backend/src/middlewares/auth.middleware.ts). The token goes in the `Authorization` header; see [Authentication](#authentication) |
| Database | PostgreSQL with Prisma: [backend/prisma/schema.prisma](backend/prisma/schema.prisma) and [backend/src/repositories](backend/src/repositories) |
| Error handling | [backend/src/middlewares/error.middleware.ts](backend/src/middlewares/error.middleware.ts) and [backend/src/validators](backend/src/validators) |
| Tests for every API resource | [backend/tests](backend/tests) |
| Login page that stores and uses the token | [frontend/src/pages/LoginPage.tsx](frontend/src/pages/LoginPage.tsx), [frontend/src/lib/auth.tsx](frontend/src/lib/auth.tsx) and [frontend/src/api](frontend/src/api) (token in memory, header and renewal) |
| UI framework | Tailwind CSS with shadcn/ui |
| Consistent, responsive layout | Header with navigation and footer in [frontend/src/components/AppLayout.tsx](frontend/src/components/AppLayout.tsx) |
| Third-party component (shadcn/ui) | [frontend/src/components/ui](frontend/src/components/ui): Dialog, Alert Dialog, Sheet, Select, Tabs, Checkbox, Progress, Dropdown Menu, Pagination, Sonner and others |
| Front-end tests with a full CRUD | [frontend/e2e/todos.spec.ts](frontend/e2e/todos.spec.ts) |
| Page about the group members | **Sobre** (About) page; the names are in [frontend/src/data/members.ts](frontend/src/data/members.ts) |

## Backend architecture

The backend follows the layered **Controller → Service → Repository** pattern, the same one used in Spring projects. Each layer only talks to the one below it:

| Layer | Folder | Responsibility |
|-------|--------|----------------|
| Routes | `routes/` | Maps each URL and HTTP method to a controller method |
| Controller | `controllers/` | Reads the request, validates the input and returns the HTTP response |
| Service | `services/` | Business rules: unique email, resource ownership, password, token |
| Repository | `repositories/` | The only place that talks to the database, through Prisma Client |
| Model | `prisma/schema.prisma` | `User`, `Category` and `Todo` entities; Prisma generates the types |
| DTO | `dtos/` | Response shapes and entity → response conversion |
| Validators | `validators/` | Input rules (Zod) |
| Middlewares | `middlewares/` | JWT authentication and error handling |

The objects are created and wired together in [backend/src/app.ts](backend/src/app.ts) (manual dependency injection through constructors).

## Structure

```
.
├── docker-compose.yml       # postgres + backend + frontend
├── backend/                 # RESTful API (Node.js + Express + TypeScript)
│   ├── Dockerfile
│   ├── prisma/
│   │   ├── schema.prisma    # entities and relationships
│   │   └── migrations/      # versioned SQL migrations
│   ├── src/
│   │   ├── server.ts        # starts the server
│   │   ├── app.ts           # builds the Express app and injects dependencies
│   │   ├── config.ts        # environment variables
│   │   ├── database.ts      # creates the Prisma Client
│   │   ├── errors.ts        # HttpError
│   │   ├── routes/          # user, category and todo
│   │   ├── controllers/     # HTTP input and output
│   │   ├── services/        # business rules and JWT
│   │   ├── repositories/    # database access
│   │   ├── dtos/            # response shapes
│   │   ├── validators/      # input validation (Zod)
│   │   └── middlewares/     # JWT authentication and error handling
│   ├── tests/               # API tests
│   └── requests.http        # ready-made requests
└── frontend/                # front-end (React + Vite)
    ├── Dockerfile
    ├── nginx.conf           # serves the build and forwards /api to the backend
    ├── src/
    │   ├── pages/           # Login, Sign-up, Tasks, Categories, About
    │   ├── components/      # layout, forms and shadcn/ui components (ui/)
    │   ├── api/             # axios client, session (token and renewal) and errors
    │   ├── services/        # API calls per resource: auth, category, todo
    │   ├── types/           # User, Category and Todo types
    │   ├── lib/             # auth context and utilities
    │   └── data/            # group members
    └── e2e/                 # Playwright tests
```
