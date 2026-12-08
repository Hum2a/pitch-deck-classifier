# Pitch Deck Classifier

Score startup pitch decks with a two-round venture rubric. Upload a PDF, extract the text, and review structured scores for team, market, product, impact, and the investment case.

[![Licence: MIT](https://img.shields.io/github/license/Hum2a/pitch-deck-classifier)](LICENSE)

The React client uploads decks to Firebase Storage. A Flask API downloads each PDF, sends the text to OpenAI (`gpt-4-turbo`), and writes JSON results back to Storage. Round 1 is a first-pass scorecard. Round 2 is a stricter pass on team, market, and product for decks you have already marked successful.

Maintained by [Humza Butt](https://github.com/Hum2a).

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Usage](#usage)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- Upload one or more PDFs from the browser into Firebase Storage, with progress and delete
- Round 1 overview: geography, industry, stage, and an overall score out of 10
- Round 1 scorecard across Team, Market, Product/Technology, Impact, and Investment Opportunity
- Widgets to read analyses, overviews, raw model responses, and a side-by-side compare view
- Round 2 page with a longer rubric (higher TAM bar, founder-market fit, defensibility, and related checks)
- Local JSON copies plus Firebase copies of every saved result
- A sync check that diffs local Round 1 files against the bucket

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 18, React Router 6, Material UI 6, Axios |
| Files in the browser | Firebase JS SDK (Storage) |
| API | Flask 2.0, Flask-CORS, Gunicorn |
| PDF text | pdfminer.six |
| Model | OpenAI Chat Completions, `gpt-4-turbo`, Python SDK 0.27 |
| Config | python-dotenv, `REACT_APP_*` variables |

The API does not use MongoDB. Persistence is Firebase Storage plus local folders created at startup.

## Getting started

### Prerequisites

- Git
- Node.js 18+ and npm
- Python 3.11 (3.10 or newer should install the pinned requirements)
- A Firebase project with Storage
- An OpenAI API key allowed to call `gpt-4-turbo`

### Install

```bash
git clone https://github.com/Hum2a/pitch-deck-classifier.git
cd pitch-deck-classifier
```

```bash
cd flask-server
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate with `venv\Scripts\activate`. Create this environment locally. `flask-server/.gitignore` ignores `venv/`, and a virtual environment that is already in the git tree should not be the one you run.

```bash
cd ../client
npm install
```

### Environment variables

Create `flask-server/.env`:

```bash
OPENAI_API_KEY=your-openai-key
FIREBASE_CREDENTIALS_PATH=./your-service-account.json
FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
PORT=5000
```

If `FIREBASE_CREDENTIALS_PATH` is unset, the server looks for a service-account JSON beside `app.py`. If `FIREBASE_STORAGE_BUCKET` is unset, it uses `pitchdeckclassifier.firebasestorage.app`. The process raises `ValueError` and exits when the credential file is missing. Files matching `*-firebase-adminsdk-*.json` are listed in `flask-server/.gitignore`. Do not commit them.

Create `client/.env.local`:

```bash
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

Fill these from the Firebase web app settings for your project. `client/.gitignore` ignores `.env.local`. The API origin is not one of these variables: `client/src/config.js` uses `http://localhost:5000` in development and `https://pitch-deck-classifier.onrender.com` in a production build.

Browser uploads also need Storage CORS. `cors.json` in the repo root is a permissive policy you can apply with `gsutil`. Flask itself only allows the origin `http://localhost:3000`.

### Run

Terminal A, from `flask-server/` with the virtual environment active:

```bash
python app.py
```

Terminal B, from `client/`:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000). The API listens on [http://localhost:5000](http://localhost:5000).

## Scripts

| Where | Command | What it does |
| --- | --- | --- |
| `client/` | `npm start` | Development server with reload |
| `client/` | `npm test` | Jest (`react-scripts test`) |
| `client/` | `npm run build` | Static bundle in `client/build` |
| `flask-server/` | `python app.py` | API on `0.0.0.0:$PORT` (default 5000) |
| `flask-server/` | `gunicorn --bind 0.0.0.0:${PORT:-5000} app:app` | Production-style API process |

There is no root `package.json` script. Run each app from its own directory.

## Project structure

```text
pitch-deck-classifier/
├── client/                  React application
│   ├── public/              CRA index.html and icons
│   └── src/
│       ├── pages/           Home and Round 2
│       ├── components/      Upload form, Omni widget, Round 2 panels
│       ├── config.js        API origin
│       └── firebaseconfig.js
├── flask-server/
│   ├── app.py               Routes, prompts, Firebase and OpenAI calls
│   └── requirements.txt
├── cors.json                Firebase Storage CORS document
├── docs/                    Architecture, API, scoring, development, deployment
└── LICENSE
```

At runtime the API also creates `uploads/`, `analyses/`, `overviews/`, `responses/`, `r1_successful_pitchdecks/`, `r2_analysis/`, and `r2_response/` in the working directory.

## Usage

1. Start both processes and open the home page.
2. Choose one or more PDFs. Optionally type a file name; otherwise the original name is kept. Upload sends each file to Storage under `uploads/<name>.pdf`.
3. Run analysis on a stored deck. The client calls `POST /api/analyze-firebase` with the file name. The server downloads the PDF, scores it, and stores JSON.
4. Use the Omni widget to switch between Analysis, Overview, Responses, and Compare.
5. When a deck should go to the second pass, place it in the Storage prefix `successful_pitchdecks/` and open **Round 2**. Round 2 calls `POST /api/round_two_analysis`.
6. Delete a deck from the upload list when you are finished with it. Collection delete routes clear the local JSON folders. They do not, by themselves, empty the bucket.

The rubric for both rounds is written up in [docs/scoring-criteria.md](docs/scoring-criteria.md).

Only upload decks you are allowed to send to OpenAI and store in your Firebase project.

## Deployment

Build the client with `npm run build` and host `client/build` as a static site. Run the API with gunicorn, bound to `0.0.0.0:$PORT`, from `flask-server/`. Set the same environment variables as local development on the host, including a service-account file that is not in git.

`npm run build` points the UI at `https://pitch-deck-classifier.onrender.com`. Deploy the Flask app to that host, or edit `client/src/config.js`, before sharing a production bundle. Hosting details, Storage prefixes, and the CORS limit are in [docs/deployment.md](docs/deployment.md).

Screenshots are omitted. Run the app locally to see the current UI.

## Documentation

| Guide | Contents |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | How the browser, API, and bucket divide the work |
| [docs/development.md](docs/development.md) | Local setup in more detail |
| [docs/api.md](docs/api.md) | HTTP routes |
| [docs/scoring-criteria.md](docs/scoring-criteria.md) | Round 1 and Round 2 questions |
| [docs/deployment.md](docs/deployment.md) | Static client, gunicorn, Firebase |

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go to the maintainer in private; see [SECURITY.md](SECURITY.md). Questions about setup are covered in [SUPPORT.md](SUPPORT.md).

## Licence

[MIT](LICENSE). Copyright (c) 2026 Humza Butt.

## Contact

Humza Butt — GitHub [@Hum2a](https://github.com/Hum2a) — repository [Hum2a/pitch-deck-classifier](https://github.com/Hum2a/pitch-deck-classifier).
