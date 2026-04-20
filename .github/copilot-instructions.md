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

If you want, configure MCP servers for web testing (e.g., Playwright) for this project — should I set that up?