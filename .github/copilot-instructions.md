# Copilot instructions for images-gallery

## Quick commands

- Frontend (frontend/)
  - Install: cd frontend && npm install
  - Dev server: npm start (CRA on http://localhost:3000)
  - Build: npm run build
  - Run tests (watch): npm test
  - Run a single test file: npm test -- src/path/to/Your.test.js
  - Run a single test by name (pattern): npm test -- -t "test name regex"
  - Lint: npm run lint
  - Auto-fix lint issues: npm run lint-fix

- Backend (api/)
  - Use Pipfile (pipenv): cd api && pipenv install --dev
  - Run the API: pipenv run python main.py  (serves on 0.0.0.0:5050)
  - Lint / format (dev tools in Pipfile):
    - pipenv run pylint main.py
    - pipenv run pycodestyle main.py
    - pipenv run black .

- Docker (per-directory Dockerfiles)
  - Build API image: docker build -t images-gallery-api ./api
  - Build frontend image: docker build -t images-gallery-frontend ./frontend


## High-level architecture

- Two separate components:
  1. frontend/ — Create React App UI (React 17). Runs on port 3000 in dev. Uses react-scripts, Bootstrap, and client-side code in `src/`.
  2. api/ — Flask app that proxies Unsplash requests. Exposes `/new-image` which expects a `query` param and returns Unsplash JSON.

- Runtime flow: frontend calls api:/new-image?query=<term> → api uses UNSPLASH_KEY to call Unsplash API → api returns Unsplash JSON to frontend.
- CORS is enabled in the Flask app. Default Flask port in this repo: 5050.

## Important repo conventions

- Secrets: place the Unsplash access key in `api/.env.local` as `UNSPLASH_KEY`. README instructs creating this file. Do NOT commit `.env.local`.
- Backend env: the Flask app loads `./.env.local` from the api/ directory (load_dotenv with that relative path).
- Endpoint convention: backend exposes `/new-image` and forwards the Unsplash JSON as-is.
- Python tooling: project uses a Pipfile. Prefer `pipenv install` and `pipenv run ...` for running linters and the app in development.
- Frontend tooling: CRA + eslint + prettier. Lint scripts in `frontend/package.json` target `./src/**/*.{js,jsx}`.

## Files to check first when troubleshooting

- api/main.py — Unsplash integration, required UNSPLASH_KEY enforcement, and server settings.
- frontend/src/ — UI code; check network calls here when images don't load.
- frontend/package.json and api/Pipfile — scripts and dev tools.


---

Additional repo-specific notes

- API behavior: GET /new-image expects a required query parameter named `query` and proxies Unsplash's random-photo response as JSON. No retry/pagination or detailed error handling is implemented; callers should handle rate-limit and error cases. Example: curl "http://localhost:5050/new-image?query=cat"

- Environment: the backend loads environment variables from api/.env.local (load_dotenv with dotenv_path="./.env.local"). Place UNSPLASH_KEY=your_key there and do NOT commit the file.

- Running the backend:
  - Using pipenv (recommended for dev):
    cd api && pipenv install --dev
    pipenv run python main.py
  - Without pipenv: install requirements.txt into a venv and run python main.py

- Docker examples:
  - Build: docker build -t images-gallery-api ./api
  - Run: docker run -p 5050:5050 --env-file api/.env.local images-gallery-api

- Tests and linting:
  - Frontend tests: cd frontend && npm test (watch). Run a single test file: npm test -- src/path/to/Your.test.js. Run by name: npm test -- -t "test name regex".
  - Frontend lint: npm run lint; autofix: npm run lint-fix.
  - Backend lint/format: pipenv run pylint main.py; pipenv run pycodestyle main.py; pipenv run black .

- AI assistant / tooling files checked: CLAUDE.md, .cursorrules, CONVENTIONS.md, .windsurfrules, AGENTS.md, .clinerules — none present other than this file. Add any project-specific assistant docs here if created.

Would you like configuring MCP servers for browser testing (Playwright) for this repository?  