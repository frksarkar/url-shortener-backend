# URL Shortener — Backend API

A secure URL shortening REST API built with **Node.js**, **Express 5**, **TypeScript** and **MongoDB**. It handles user authentication, URL shortening, redirects with click tracking, link management and interactive API documentation.

[![Live API](https://img.shields.io/badge/Live_API-url--s--bend--two--theta.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://url-s-bend-two-theta.vercel.app)
[![Swagger Docs](https://img.shields.io/badge/API_Docs-Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://url-s-bend-two-theta.vercel.app/api-docs/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com)

## Live Links

| Resource       | URL                                                     |
| -------------- | ------------------------------------------------------- |
| **API base**   | https://url-s-bend-two-theta.vercel.app                 |
| **Swagger UI** | https://url-s-bend-two-theta.vercel.app/api-docs/       |
| **Health**     | https://url-s-bend-two-theta.vercel.app/api/health      |
| **Frontend**   | [url-shortener-frontend](https://github.com/frksarkar/url-shortener-frontend) · https://url-s-fend-lemon.vercel.app |

## Features

- **JWT authentication** — register, login and fetch the current user; passwords are hashed with `bcrypt` (cost factor 12) before saving.
- **Shorten URLs** — validates the input URL, rejects duplicates, generates a random 6-character code with `nanoid` and returns a ready-to-share short link.
- **Per-user limits** — each account can create up to 100 links.
- **Click tracking** — every redirect increments the link's click count.
- **Link management** — list a user's links with aggregate stats (`totalLinks`, `totalClicks`) and delete links by ID.
- **Health check** — lightweight `/api/health` endpoint for uptime monitoring.
- **API documentation** — Swagger UI served at `/api-docs`, plus a written endpoint reference in [`docs/API_DOC.md`](./docs/API_DOC.md).
- **Security & logging** — `helmet`, configurable CORS, JSON body parsing and `morgan` request logs.

## Tech Stack

| Layer              | Technologies                                                         |
| ------------------ | -------------------------------------------------------------------- |
| **Runtime**        | Node.js                                                              |
| **Framework**      | Express 5                                                            |
| **Language**       | TypeScript (strict mode, compiled to CommonJS in `dist/`)            |
| **Database**       | MongoDB with Mongoose 9                                              |
| **Authentication** | JSON Web Tokens (`jsonwebtoken`), `bcrypt`                           |
| **Security**       | `helmet`, `cors`                                                     |
| **API Docs**       | `swagger-jsdoc`, `swagger-ui-express`, OpenAPI definition in `swagger.json` |
| **Utilities**      | `dotenv`, `morgan`, `nanoid`                                         |
| **Dev Tooling**    | `nodemon`, `ts-node`, TypeScript compiler (`tsc`)                    |

## API Endpoints

Base URL (local): `http://localhost:5000`

### Public

| Method | Endpoint             | Description                                          |
| ------ | -------------------- | ---------------------------------------------------- |
| `GET`  | `/`                  | API welcome message                                  |
| `GET`  | `/api/health`        | Health check (`{ status: "OK", timestamp }`)         |
| `GET`  | `/api-docs`          | Swagger UI                                           |
| `POST` | `/api/auth/register` | Register a user — body: `{ name, email, password }`  |
| `POST` | `/api/auth/login`    | Login — body: `{ email, password }` → `{ user, token }` |
| `GET`  | `/:shortCode`        | Redirect (302) to the original URL and count the click |

### Protected (`Authorization: Bearer <token>`)

| Method   | Endpoint            | Description                                                                 |
| -------- | ------------------- | --------------------------------------------------------------------------- |
| `GET`    | `/api/auth/me`      | Current user profile                                                        |
| `POST`   | `/api/url/shorten`  | Create a short link — body: `{ originalUrl }` → link details with `shortUrl` |
| `GET`    | `/api/url/me`       | List the user's links with `totalLinks`, `totalClicks` and `urls[]`          |
| `DELETE` | `/api/url/:id`      | Delete a short link by ID                                                    |

### Example

```bash
# Register
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com","password":"secret123"}'

# Shorten a URL using the returned token
curl -X POST http://localhost:5000/api/url/shorten \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"originalUrl":"https://www.frksarkar.com"}'
```

The response includes a `shortUrl` in the form `${BASE_URL}/${shortCode}`.

## Project Structure

```text
url-shortener-backend/
├── docs/
│   └── API_DOC.md                 # Written API reference with request/response examples
├── src/
│   ├── config/
│   │   ├── db.config.ts           # MongoDB connection
│   │   ├── swagger.config.ts      # Swagger/OpenAPI setup
│   │   └── index.ts
│   ├── controllers/
│   │   ├── auth.controller.ts     # Register, login, current user
│   │   ├── url.controller.ts      # Shorten, redirect, list, delete
│   │   └── index.ts
│   ├── middleware/
│   │   ├── auth.middleware.ts     # JWT `protect` middleware
│   │   └── index.ts
│   ├── models/
│   │   ├── User.model.ts          # User schema + password hashing
│   │   ├── Url.model.ts           # URL schema with click counter
│   │   └── index.ts
│   ├── routes/
│   │   ├── auth.route.ts          # /api/auth/*
│   │   ├── url.route.ts           # /api/url/*
│   │   └── index.ts
│   ├── utils/
│   │   ├── generateShortId.ts     # 6-character nanoid generator
│   │   ├── jwt.utils.ts           # Token signing helper
│   │   └── index.ts
│   └── app.ts                     # Express app, middleware and server entry
├── swagger.json                   # OpenAPI document
├── package.json
├── tsconfig.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB running locally or a MongoDB Atlas cluster

### 1. Clone the repository

```bash
git clone https://github.com/frksarkar/url-shortener-backend.git
cd url-shortener-backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/url-shortener
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=604800
BASE_URL=http://localhost:5000
CLIENT_URL=http://localhost:3000
```

| Variable     | Purpose                                                                                      |
| ------------ | -------------------------------------------------------------------------------------------- |
| `PORT`       | Port the API listens on (default `5000`)                                                     |
| `MONGO_URI`  | MongoDB connection string                                                                    |
| `JWT_SECRET` | Secret used to sign and verify access tokens                                                 |
| `JWT_EXPIRE` | Token lifetime in **seconds** (defaults to `604800`, i.e. 7 days)                            |
| `BASE_URL`   | Public origin used to build short links and Swagger server URLs (no trailing slash)          |
| `CLIENT_URL` | Allowed CORS origin for the frontend (defaults to `http://localhost:3000`)                   |

When deploying, set `BASE_URL` to your deployed API origin (for example `https://url-s-bend-two-theta.vercel.app`) and `CLIENT_URL` to the deployed frontend origin.

### 4. Run the development server

```bash
npm run dev
```

The API starts on `http://localhost:5000`. Open [http://localhost:5000/api-docs](http://localhost:5000/api-docs) for Swagger UI.

### 5. Build and run for production

```bash
npm run build
npm start
```

## Available Scripts

| Command         | Description                                              |
| --------------- | -------------------------------------------------------- |
| `npm run dev`   | Start `src/app.ts` with nodemon + ts-node (development)  |
| `npm run build` | Compile TypeScript into `dist/`                          |
| `npm start`     | Run the compiled server from `dist/app.js`               |

## Design Decisions

- **Layered structure** — controllers, routes, models, middleware and utilities are separated for clarity and maintainability.
- **Stateless authentication** — signed JWTs with a 7-day default lifetime; protected routes use a reusable `protect` middleware.
- **Short codes** — `nanoid(6)` produces compact, URL-safe codes with a very low collision probability.
- **Input validation** — URLs are parsed with the WHATWG `URL` constructor before saving, and duplicates are rejected per original URL.
- **Click analytics** — clicks are tracked on each redirect and returned with every link listing.
- **API-first docs** — the OpenAPI definition powers Swagger UI in development and production.

## Known Limitations

- No refresh-token rotation — access tokens simply expire after `JWT_EXPIRE` seconds.
- No rate limiting is configured.
- No automated test suite is included; endpoints are verified manually through Swagger UI and the companion frontend.
- Analytics are intentionally basic: total click count per link, with no IP, device, referrer or time-series data.

## Author

**Omar Faruk Sarkar** — Full-Stack Engineer

- GitHub: [@frksarkar](https://github.com/frksarkar)
- Portfolio: [frksarkar.com](https://www.frksarkar.com)
- LinkedIn: [frk-sarkar](https://www.linkedin.com/in/frk-sarkar/)
- Email: [frksarkar1@gmail.com](mailto:frksarkar1@gmail.com)
