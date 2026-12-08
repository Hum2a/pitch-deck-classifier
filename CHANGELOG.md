# Changelog

All notable changes to Pitch Deck Classifier are documented here. Dates follow the repository history on `master`. The app has no version tags yet.

## [Unreleased]

- Replaced the README with one that matches the React client, Flask API, and Firebase storage layout.
- Added community files: licence, contributing guide, code of conduct, security policy, support guide, issue templates, pull request template, code owners, and editor config.
- Documented architecture, local development, deployment, the HTTP API, and the Round 1 and Round 2 scoring criteria.

## 2025-03-21

- Adjusted client and Flask `.gitignore` rules, including Firebase service-account JSON.
- Pointed Firebase setup in `flask-server/app.py` at environment variables for local development, with a storage-bucket default.

## 2024-11-18

- Switched the client API base URL so production builds call the Render host and development builds call `http://localhost:5000`.
- Updated Firebase web configuration to read `REACT_APP_FIREBASE_*` variables.
- Tightened Flask CORS to `http://localhost:3000` and refreshed `cors.json` for Firebase Storage.
- Marked the API for production-style hosting (binds `0.0.0.0` and reads `PORT`).

## 2024-11-14 – 2024-11-15

- Initial React client and Flask server.
- PDF text extraction, OpenAI overview and detailed analysis, and Firebase Storage upload of decks and JSON results.
- Home page (upload plus analysis, overview, response, and compare widgets) and a Round 2 page.
- Added `python-dotenv`, pinned Python dependencies, and the first README.
- Removed a Docker setup that had been added during early experiments.
