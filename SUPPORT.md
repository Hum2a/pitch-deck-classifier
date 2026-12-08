# Support

Pitch Deck Classifier is maintained by [Humza Butt](https://github.com/Hum2a).

## Where to look first

| Question | Start here |
| --- | --- |
| Install, environment variables, and how to run | [README](README.md) |
| How the two apps fit together | [docs/architecture.md](docs/architecture.md) |
| Day-to-day development | [docs/development.md](docs/development.md) |
| Hosting the API and the client | [docs/deployment.md](docs/deployment.md) |
| HTTP routes | [docs/api.md](docs/api.md) |
| What Round 1 and Round 2 score | [docs/scoring-criteria.md](docs/scoring-criteria.md) |
| How to contribute | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Security reports | [SECURITY.md](SECURITY.md) |

## Getting help

- **Setup problems.** Open a [bug report](https://github.com/Hum2a/pitch-deck-classifier/issues/new?template=bug_report.yml) and include your OS, Python version, and Node version. Redact API keys and Firebase JSON.
- **Ideas.** Open a [feature request](https://github.com/Hum2a/pitch-deck-classifier/issues/new?template=feature_request.yml).
- **Private security issues.** Follow [SECURITY.md](SECURITY.md). Do not file those as public issues.

There is no paid support channel. Replies happen when the maintainer is available.

## Common checks

1. The Flask server is running and the browser can reach it (local default `http://localhost:5000`).
2. `OPENAI_API_KEY` is set and the Firebase credential file exists at `FIREBASE_CREDENTIALS_PATH`. The server exits on startup if that file is missing.
3. The React app has every `REACT_APP_FIREBASE_*` variable from the README. The client uploads PDFs directly to Firebase Storage, then asks the API to analyse them.
4. CORS on the API allows `http://localhost:3000`. A browser opened from another origin will be blocked until that setting is changed in code.
5. The model calls use `gpt-4-turbo` through the OpenAI Python SDK pinned in `flask-server/requirements.txt` (`openai==0.27.0`). A newer account or SDK will not drop in without a code change.
