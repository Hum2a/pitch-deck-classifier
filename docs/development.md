# Development

## Prerequisites

- Node.js 18 or newer (the client uses `react-scripts` 5) and npm
- Python 3.11 (bytecode in the tree was produced with 3.11; 3.10+ is a reasonable floor for these dependencies)
- A Firebase project with Storage enabled
- An OpenAI API key that can call `gpt-4-turbo` with the legacy Chat Completions shape used by `openai` 0.27

MongoDB is not used.

## Install

```bash
git clone https://github.com/Hum2a/pitch-deck-classifier.git
cd pitch-deck-classifier
```

Backend:

```bash
cd flask-server
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create the virtual environment yourself. Do not reuse a `venv` directory that was committed with the repository. `flask-server/.gitignore` already ignores `venv/`, but a previously committed tree can still be in the checkout. Activate a fresh environment so imports come from packages you installed.

Frontend:

```bash
cd client
npm install
```

## Environment

`flask-server/.env` (never commit it):

```bash
OPENAI_API_KEY=sk-your-key
FIREBASE_CREDENTIALS_PATH=./your-service-account.json
FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
PORT=5000
```

`FIREBASE_CREDENTIALS_PATH` defaults to a service-account filename beside `app.py` if unset. `FIREBASE_STORAGE_BUCKET` defaults to `pitchdeckclassifier.firebasestorage.app`. Override both when you use your own Firebase project. The service-account pattern `*-firebase-adminsdk-*.json` is gitignored.

`client/.env.local`:

```bash
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

Use the Firebase web app config. These values are not secret in the same way a service account is, but they still should not be invented in documentation or committed if your project treats the web key as private. Restart `npm start` after changing them. Create React App only inlines variables that start with `REACT_APP_`.

Apply `cors.json` to the Storage bucket with `gsutil cors set cors.json gs://YOUR_BUCKET` if the browser cannot upload. Flask-CORS is separate and only allows `http://localhost:3000`.

## Run

Two terminals:

```bash
# flask-server/, venv active
python app.py
```

```bash
# client/
npm start
```

Open `http://localhost:3000`. The API listens on `0.0.0.0` and `PORT` (default 5000).

Production-style API process, from `flask-server/`:

```bash
gunicorn --bind 0.0.0.0:${PORT:-5000} app:app
```

## Scripts

| Location | Command | Purpose |
| --- | --- | --- |
| `client/` | `npm start` | Dev server on port 3000 |
| `client/` | `npm test` | Jest via react-scripts. Add `-- --watchAll=false` for a single run |
| `client/` | `npm run build` | Production bundle in `client/build` |
| `client/` | `npm run eject` | Irreversible. Copies the CRA toolchain into the repo. Avoid unless you mean it |
| `flask-server/` | `python app.py` | Dev API |
| `flask-server/` | `pip install -r requirements.txt` | Python dependencies |

## Working agreement

- PDF text is sent to OpenAI. Use decks you have the right to upload.
- Keep credentials out of commits. See [../SECURITY.md](../SECURITY.md).
- UI copy and layout live under `client/src`. Scoring copy lives in the prompt strings in `flask-server/app.py` and is mirrored in [scoring-criteria.md](scoring-criteria.md). Update both when a criterion changes.
- The checked-in Create React App README in `client/README.md` only points back at the root README. Put project docs here, not in a second getting-started guide.
