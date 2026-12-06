# E-Library AI

An integrated **web + Android digital library** with an **embedded agentic AI assistant**, built for
IPT102 – Integrative Programming and Emerging Technologies 2 (Final Practical Examination).

- 300 public-domain books from Project Gutenberg (minimum required: 200), shared by both apps
- Guest Mode (5 downloads per session) and Registered Mode (10 downloads per account), **enforced by the backend**
- Search and filtering by title, author, category; book details; legal EPUB downloads
- My Library + favorites synchronized between web and Android
- AI Librarian embedded in both apps: searches the real database through tools, compares, recommends,
  understands follow-ups, and **asks for confirmation before saving** a book to My Library
- Administrator dashboard with analytics, book management and user management
- Docker, docker-compose, GitHub Actions CI (tests, web build, Docker smoke test, APK build), Wasmer Edge deployment

## Repository layout

| Folder | Contents |
| --- | --- |
| `backend/` | Node.js + Express REST API, PostgreSQL schema, AI agent, automated tests |
| `web/` | React (Vite) website, served by the backend in production |
| `android/` | Native Android app: Kotlin + Jetpack Compose + Retrofit |
| `docs/` | Technical documentation, API reference, presentation outlines |
| `.github/workflows/ci.yml` | CI pipeline |

## Quick start (local)

Requirements: Node.js 22+ (24 recommended). Android: JDK 17+ and the Android SDK (Android Studio).

```bash
# 1. Backend API (embedded PostgreSQL via PGlite – no database install needed)
cd backend
npm install
cp .env.example .env        # optional: add GEMINI_API_KEY
npm run dev                 # http://localhost:3000

# 2. Website (in another terminal)
cd web
npm install
npm run dev                 # http://localhost:5173 (proxies /api to :3000)
```

Default administrator (development only): `admin@elibrary.local` / `Admin@12345`.

Without `GEMINI_API_KEY` the assistant runs an offline rule-based planner that calls the same tools,
so the demo still works. Add a free key from [Google AI Studio](https://aistudio.google.com/apikey) to use Gemini.

### Android

```bash
cd android
./gradlew assembleDebug                                   # emulator → http://10.0.2.2:3000/
./gradlew assembleRelease -Pelibrary.apiBaseUrl=https://YOUR-APP.wasmer.app/
```

APKs are written to `android/app/build/outputs/apk/`. Copy one to `backend/downloads/elibrary-ai.apk`
and the website serves it at `/download/elibrary-ai.apk` (Home, the navigation bar, and the footer).
The server URL can also be changed inside the app (Profile → Server), which is useful when demoing
on a physical phone against a laptop.

### Docker

```bash
docker compose up --build    # PostgreSQL + API + website on http://localhost:3000
```

### Tests

```bash
npm --prefix backend test            # 28 API, security, download-limit and AI-agent tests
cd android && ./gradlew testDebugUnitTest
```

## Deployment (Wasmer Edge)

```bash
npm run build:web                    # builds web/ and copies it into backend/public
cd backend
wasmer login
wasmer app secrets create JWT_SECRET "<long random string>"
wasmer app secrets create ADMIN_PASSWORD "<strong password>"
wasmer app secrets create GEMINI_API_KEY "<key>"
wasmer deploy                        # uses backend/app.yaml (provisions managed PostgreSQL)
```

See [docs/TECHNICAL_DOCUMENTATION.md](docs/TECHNICAL_DOCUMENTATION.md) for architecture, database,
API, AI agent, security, deployment and testing details.

## Licensing of books

All books are public domain in the USA and are downloaded from Project Gutenberg's official servers.
The app never hosts or links copyrighted material; administrators may only add books with a legal download URL.
