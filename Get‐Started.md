# Get Started

## Prerequisites

| Tool | Version |
|---|---|
| Node.js | `^22.18.0` or `>=24.12.0` |
| npm | bundled with Node |
| [mkcert](https://github.com/FiloSottile/mkcert) | 1.4+ |
| The API | running locally — see [backend Get Started](https://github.com/danielmuntyanu/cadence-music-release-planner-backend/wiki/Get-Started) |

## 1. Clone and install

```bash
git clone https://github.com/danielmuntyanu/cadence-music-release-planner-frontend.git
cd cadence-music-release-planner-frontend
npm install
```

## 2. Local HTTPS

The app runs on HTTPS locally, like in production: auth cookies are `Secure`, and the browser blocks HTTP media on an HTTPS page.

```bash
mkcert -install   # once per machine
mkdir -p .certs
mkcert -cert-file .certs/localhost.pem -key-file .certs/localhost-key.pem localhost 127.0.0.1 ::1
```

<!-- TODO: match the certificate paths to the https option in vite.config.js -->

## 3. Environment

Create `.env.local`:

```env
VITE_API_URL=https://localhost:8443/api/v1
```

| Variable | Meaning |
|---|---|
| `VITE_API_URL` | Base URL of the API, including `/api/v1` |

## 4. Run

```bash
npm run dev
```

Open **https://localhost:5173**. Demo account: `user1` / `<PASSWORD>`.

## Scripts

| Command | Does |
|---|---|
| `npm run dev` | Dev server with hot reload |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run test:unit` | Vitest in watch mode |
| `npx vitest run --coverage` | One run with a coverage report |
| `npm run test:e2e` | Playwright end-to-end tests |
| `npm run lint` | Oxlint, then ESLint, with fixes |
| `npm run format` | Prettier over `src/` |

## Troubleshooting

| Symptom | Fix |
|---|---|
| Every request fails with a network error | The API is not running, or its certificate is not trusted: open `https://localhost:8443` once |
| Images and audio fail to load, console shows *Mixed Content* | Storage runs on HTTP: start MinIO with TLS (backend Get Started, step 2) |
| Audio upload fails with *blocked by CORS policy* | MinIO must allow `https://localhost:5173` (`MINIO_API_CORS_ALLOW_ORIGIN`) |
| A `401` appears in the console now and then | Expected: the access token expired and was refreshed; the request was retried |
