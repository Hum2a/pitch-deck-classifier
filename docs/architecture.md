# Architecture

Pitch Deck Classifier is two processes plus Firebase Storage.

```text
Browser (React, :3000)
  │  PDF upload / list / delete          Firebase Storage
  ├─────────────────────────────────────►  uploads/
  │                                        analyses/  overviews/  responses/
  │                                        successful_pitchdecks/
  │                                        r2_analysis/  r2_responses/
  │
  │  JSON API (axios)                     Flask (gunicorn or app.py, :5000)
  └─────────────────────────────────────►  downloads the PDF, extracts text,
                                           calls OpenAI, writes JSON locally
                                           and uploads that JSON to Storage
```

The React app does not send the PDF bytes to Flask. `FileUploadForm` uploads the file to the `uploads/` prefix with the Firebase JS SDK. Analysis requests send only `{ "filename": "..." }`. The API downloads that object, runs `pdfminer.six`, and calls the Chat Completions API (`gpt-4-turbo`, Python SDK `openai==0.27.0`).

## Client

Create React App in `client/`. Routes in `client/src/App.js`:

| Path | Page | What it shows |
| --- | --- | --- |
| `/` | `pages/Home.js` | Upload form, the Omni widget, and a link to Round 2 |
| `/round2` | `pages/RoundTwo.js` | Round 2 analyse, saved analyses, raw responses, and compare |

`components/OmniWidget.js` switches among four views: Analysis, Overview, Responses, and Compare. Navigation is a small `react-router-dom` bar. Visual components use Material UI.

`src/config.js` chooses the API origin: `http://localhost:5000` unless `NODE_ENV` is `production`, in which case it uses `https://pitch-deck-classifier.onrender.com`. That host is compiled into the client. It is not read from an environment variable.

`src/firebaseconfig.js` initialises the Firebase web app from `REACT_APP_FIREBASE_*` and exports Storage. The page also initialises Analytics.

## API

`flask-server/app.py` is a single module. On import it:

1. Loads `flask-server/.env` via `python-dotenv`.
2. Creates local directories if they are missing: `uploads`, `analyses`, `responses`, `overviews`, `r1_successful_pitchdecks`, `r2_analysis`, `r2_response`. These live next to the process working directory and are not a database.
3. Requires a Firebase service-account file. Startup raises `ValueError` when the file is absent.
4. Lists `uploads/` in the bucket (informational log).

CORS allows only `http://localhost:3000`. `cors.json` at the repository root is a Firebase Storage CORS document (it allows `*`), separate from Flask-CORS.

Two analysis entry points exist:

- `POST /api/analyze` reads a PDF already on the local `uploads/` folder.
- `POST /api/analyze-firebase` downloads `uploads/<filename>` from the bucket. This is the path the UI uses.
- `POST /api/round_two_analysis` downloads `successful_pitchdecks/<filename>` and writes Round 2 JSON.

`POST /api/copy_successful_pitchdecks` copies local upload files into `r1_successful_pitchdecks` so they can be treated as Round 1 passes. The UI's Round 2 flow expects those decks to also exist under `successful_pitchdecks/` in the bucket, which is a manual or separate upload step today.

There is no MongoDB, no SQL database, and no `POST /api/upload` route. Older README text that mentioned those was out of date.

## Scoring

Round 1 asks for an overview (geography, industry, stage, overall score out of 10) and a category scorecard: Team, Market, Product/Technology, Impact, and Investment Opportunity. Round 2 rescores Team, Market, and Product/Technology with a longer rubric (for example a €10B top-down TAM check). The full criteria lists are in [scoring-criteria.md](scoring-criteria.md). They are copied from the prompts in `app.py` so the rubric can be read without scanning the server file. The prompts themselves still live in code. Changing a prompt changes product behaviour.

## What is not durable

Local JSON folders disappear when the host disk is ephemeral (Render's filesystem is). Firebase Storage is the copy that survives a restart. `GET /api/sync_check` compares the three Round 1 local folders with the matching bucket prefixes.
